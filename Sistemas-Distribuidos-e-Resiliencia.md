> **[LAB] Consistência Assíncrona, Transactional Outbox e Resiliência a Caos**  
> *Consolida os conceitos e entregas dos ciclos LAB-05 e LAB-06.*

---

## O que é?

A camada responsável por garantir a entrega confiável de eventos de domínio em sistemas assíncronos e testar a capacidade de auto-recuperação sob partições de rede e falhas de infraestrutura.

## Por que existe?

Em microsserviços, commits em banco de dados e publicações em mensageria não podem ser feitos em chamadas separadas ingênuas (dual write problem). Se a rede falhar entre o commit e o envio ao broker, o evento é perdido para sempre.

## Qual risco resolve?

- `RISK-OUTBOX-001`: Persistência confirmada no banco relacional sem evento gerado na mensageria.
- `RISK-RES-001`: Indisponibilidade do message broker causando indisponibilidade na API HTTP síncrona.
- `RISK-RES-002`: Queda temporária de consumers causando descarte de mensagens no broker.
- `RISK-RES-003`: Reentrega repetida de mensagens pelo JetStream violando a consistência do recurso.

## Onde se encaixa?

Nos serviços de background (`outbox-publisher.ts` e `consumer.ts`) e na suíte de testes de resiliência e integração (`tests/resiliency/`, `tests/integration/`).

---

## Arquitetura do Transactional Outbox com NATS

```text
1. API recebe POST
      │
      ▼
2. Transação Única PostgreSQL:
   ├── INSERT INTO instances (status: 'PENDING')
   ├── INSERT INTO operations (status: 'RUNNING')
   └── INSERT INTO outbox_events (status: 'PENDING', payload: domain_event)
      │
      ▼
3. API retorna 202 Accepted imediatamente (desacoplada da mensageria)
      │
      ▼
4. Outbox Publisher Worker (Polling Seguro com SKIP LOCKED):
   ├── SELECT * FROM outbox_events WHERE status = 'PENDING' FOR UPDATE SKIP LOCKED
   ├── Envia mensagem ao NATS JetStream com Nats-Msg-Id determinístico
   └── UPDATE outbox_events SET status = 'PUBLISHED'
      │
      ▼
5. Event Consumer Worker (JetStream Durable Consumer):
   ├── Recebe mensagem do Stream EVENTS
   ├── Verifica tabela processed_events (deduplicação)
   ├── Atualiza instância para 'RUNNING' e operação para 'SUCCEEDED'
   └── Confirma ACK ao JetStream
```

---

## Testes de Caos com Toxiproxy

A suíte `tests/resiliency/failure-recovery.spec.ts` injeta 6 cenários controlados de falha:
1. Queda abrupta do NATS JetStream (corte de TCP);
2. Parada e recuperação forçada do worker de publicação;
3. Indisponibilidade do consumidor assíncrono com acúmulo no Stream;
4. Reentrega repetida forçada no JetStream;
5. Timeout simulado de API sob concorrência;
6. Rollback atômico em falha interna antes do ACK.
