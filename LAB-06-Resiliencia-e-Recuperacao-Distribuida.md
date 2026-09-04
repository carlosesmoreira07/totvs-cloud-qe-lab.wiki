> [LAB] Validação determinística de resiliência sob falhas distribuídas reais e controladas (Toxiproxy, retenção, rollback e redelivery).

## Objetivo

[LAB] Demonstrar Quality Engineering aplicado a falhas distribuídas reais e controladas sobre o fluxo assíncrono:

```text
API -> PostgreSQL -> Outbox -> NATS JetStream -> Consumer
```

O foco central é comprovar não apenas a falha, mas primordialmente:
- o comportamento durante a degradação;
- a ausência de corrupção ou duplicidade de estado;
- a recuperação determinística;
- a consistência final dos agregados de negócio;
- a produção de evidências diagnósticas estruturadas para futura inteligência de QE.

## Arquitetura de injeção de falhas com Toxiproxy

[LAB] Para simular partições de rede e indisponibilidade de broker de forma determinística e reproduzível — sem adotar frameworks pesados de chaos engineering —, o laboratório utiliza o **Toxiproxy** integrado ao Docker Compose:

```text
Worker OutboxPublisher ──> Porta 4223 (Toxiproxy) ──> Porta 4222 (NATS JetStream)
                                    ▲
                                    │ (Controle de partição via HTTP API)
Testes Playwright (LAB-06) ─────────┴─ Porta 8474 (Toxiproxy API)
```

## Cenários prioritários de falha e recuperação

| # | Cenário | Falha induzida | Comportamento na degradação | Recuperação e consistência final |
|---|---|---|---|---|
| **1** | NATS indisponível durante publicação | Partição TCP via Toxiproxy | API responde 202; Outbox permanece `PENDING` com `retry_count` incrementado | Túnel restabelecido; worker publica; instância transiciona para `RUNNING` |
| **2** | Consumer indisponível durante emissão | Parada controlada do consumer | Mensagem retida durável no stream JetStream | Consumer reiniciado processa pendências com unicidade estrita |
| **3** | Redelivery da mesma mensagem | Re-emissão proposital do mesmo evento | Consumer detecta duplicidade via `processed_events` | Nenhuma mutação adicional executada; timestamps originais preservados |
| **4** | Reinício do publisher entre leitura e conclusão | Interrupção após `SELECT FOR UPDATE SKIP LOCKED` | Evento permanece `PENDING` no banco | Novo worker reprocessa; JetStream deduplica por `msgID` |
| **5** | Timeout / retry da API | Retransmissão com mesma chave após timeout | API reconhece chave no PostgreSQL e retorna operação existente (202) | Sem duplicação de instâncias; correlação uniforme |
| **6** | Falha no consumer antes do ACK | Exceção transacional controlada antes do ACK | Rollback atômico imediato no PostgreSQL; sem ACK prematuro | JetStream reentrega; reprocessamento conclui e emite ACK com sucesso |

## Risco, controle, evidência e decisão

| Risco de Qualidade | Controle Executável | Evidência Produzida | Decisão |
|---|---|---|---|
| Broker NATS indisponível corrompe resposta da API ou perde evento do Outbox (`RISK-RES-001`) | `CTRL-RES-NATS-OUTAGE-001` | JSON de partição NATS; transição atômica para `PUBLISHED` | Aprovado |
| Indisponibilidade do consumer descarta eventos ou gera perda definitiva (`RISK-RES-002`) | `CTRL-RES-CONSUMER-OUTAGE-001` | JSON de retenção durável; processamento unívoco após volta | Aprovado |
| Reentrega de mensagens gera duplicidade de instâncias ou operações (`RISK-RES-003`) | `CTRL-RES-REDELIVERY-001` | JSON de redelivery; cláusula `ON CONFLICT DO NOTHING` | Aprovado |
| Crash de publisher entre fetch e conclusão gera eventos órfãos (`RISK-RES-004`) | `CTRL-RES-PUBLISHER-CRASH-001` | JSON de crash de publisher; deduplicação por `msgID` | Aprovado |
| Retries HTTP sob latência criam registros concorrentes desnecessários (`RISK-RES-005`) | `CTRL-RES-API-PERSIST-RETRY-001` | JSON de retry persistente; cardinalidade 1 no banco | Aprovado |
| Falha no meio do consumer confirma ACK e deixa estado inconsistente (`RISK-RES-006`) | `CTRL-RES-CONSUMER-FAIL-BEFORE-ACK-001` | JSON de rollback e nack; convergência íntegra | Aprovado |

## Evidências estruturadas em JSON

A suíte Playwright de resiliência grava artefatos determinísticos em `evidence/resiliency/`:
- `nats-outage-during-publish.json`
- `consumer-outage-durable-retention.json`
- `message-redelivery-idempotency.json`
- `publisher-crash-recovery.json`
- `api-timeout-retry-persistence.json`
- `consumer-failure-before-ack.json`

Estrutura padronizada:
```json
{
  "scenario": "NATS indisponível durante publicação",
  "riskId": "RISK-RES-001",
  "controlId": "CTRL-RES-NATS-OUTAGE-001",
  "startedAt": "2026-09-04T05:09:44.208Z",
  "recoveredAt": "2026-09-04T05:09:44.285Z",
  "durationMs": 77,
  "observedFailure": "PUBLISH_FAILED_BROKER_DOWN",
  "finalState": {
    "outboxStatus": "PUBLISHED",
    "instanceStatus": "RUNNING",
    "operationStatus": "SUCCEEDED",
    "retryCount": 1
  },
  "result": "PASSED"
}
```

## Limites conscientes

- [LAB] NATS opera em instância única sem cluster RAFT de 3 nós.
- [LAB] A deduplicação por `msgID` do JetStream possui janela finita (2 minutos); a persistência em `processed_events` é a guardiã definitiva de idempotência de longo prazo.
- [LAB] Não há Dead Letter Queue avançada com roteamento automático de mensagens tóxicas nem instrumentação distribuída de OpenTelemetry.
