> [LAB] Arquitetura transacional distribuída com persistência PostgreSQL, Transactional Outbox e NATS JetStream.

## Objetivo

[LAB] Evoluir o laboratório de um processo puramente em memória para uma arquitetura distribuída e transacional, demonstrando consistência eventual, entrega assíncrona com garantias *at-least-once*, retries resilientes e consumidor idempotente.

## Arquitetura e fluxo do evento

```text
API (POST /v1/instances)
  │
  ▼ [Mesma Transação ACID PostgreSQL - BEGIN / COMMIT]
  ├──> instances (PROVISIONING)
  ├──> operations (PENDING)
  ├──> idempotency_records
  └──> outbox_events (status: PENDING)
         │ (Resposta HTTP 202 emitida imediatamente após o COMMIT)
         │
         ▼ [Worker: OutboxPublisher - SELECT ... FOR UPDATE SKIP LOCKED]
NATS JetStream (Stream: EVENTS, Subject: instance.provisioning.requested, msgID)
  ├──> Sucesso: outbox_events atualizado para status='PUBLISHED' com published_at
  └──> Falha: outbox_events mantido como status='PENDING' com incremento em retry_count
         │
         ▼ [Inscrição Durável: EventConsumer]
PostgreSQL [Transação Idempotente]
  ├──> SELECT event_id FROM processed_events WHERE event_id = $1 FOR UPDATE
  │      ├─ Já processado: descarta mutações redundantes, confirma ACK
  │      └─ Não processado:
  ├──> UPDATE operations SET status = 'SUCCEEDED' WHERE id = $1 AND status = 'PENDING'
  ├──> UPDATE instances SET status = 'RUNNING' WHERE id = $1 AND status = 'PROVISIONING'
  └──> INSERT INTO processed_events (event_id, consumer_name, processed_at)
         │
         └──> msg.ack() emitido ao JetStream
```

## Risco, controle, evidência e decisão

| Risco | Controle | Evidência | Decisão |
|---|---|---|---|
| persistência confirmada sem evento Outbox | criar recurso via transação única e validar atomicidade | presença atômica no PostgreSQL e payload consistente | falha bloqueia o gate |
| falha de publicação perder o evento | simular falha de envio ao NATS e exigir status PENDING | `status = 'PENDING'`, `retry_count > 0` e reenvio no retry | falha bloqueia o gate |
| evento publicado ser reenviado indevidamente | executar novo ciclo do publisher e garantir deduplicação | zero eventos publicados no segundo ciclo | falha bloqueia o gate |
| perda de correlação através da cadeia distribuída | rastrear correlationId da API até DB, Outbox, NATS e consumer | correlationId idêntico em todas as fronteiras | falha bloqueia o gate |
| reentrega duplicada causar efeito colateral | submeter o mesmo payload ao consumer repetidamente | idempotência via `processed_events` e estado preservado | falha bloqueia o gate |

## Falhas controladas no laboratório

- **Falha de envio ao NATS**: `OutboxPublisher` com `{ simulatePublishFailure: true }` simula indisponibilidade de broker sem perder o evento no banco.
- **Consumer duplicado / Replay**: `consumer.processPayload(payload)` identifica mensagens duplicadas em `processed_events` e ignora mutações subsequentes.

## Entregas

- [Infraestrutura Docker Compose](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/infra/docker-compose.yml)
- [Schema PostgreSQL](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/infra/init-db.sql)
- [PostgresControlPlaneStore](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/apps/control-plane-mock/src/postgres-store.ts)
- [OutboxPublisher](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/apps/control-plane-mock/src/outbox-publisher.ts)
- [EventConsumer](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/apps/control-plane-mock/src/consumer.ts)
- [Controles de integração Playwright](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/tests/integration/outbox-nats.spec.ts)
- [Documento explicativo](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/05-outbox-nats.md)

## Limites conscientes

[LAB] Topologia em nó único, sem Dead Letter Queue (DLQ) avançada, sem Change Data Capture (CDC) e sem observabilidade OpenTelemetry completa.

Veja o [checkpoint do LAB-05](Historico-de-Evolucao).
