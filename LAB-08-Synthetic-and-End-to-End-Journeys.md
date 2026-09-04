> [LAB] Validação sintética e contínua do ciclo de vida assíncrono completo (API -> PostgreSQL -> Outbox -> NATS JetStream -> Consumer -> Final State -> Telemetry -> Journey Evidence) com SLAs explícitos.

## Objetivo

[LAB] Criar jornadas sintéticas automatizadas de ponta a ponta que validem o fluxo do ponto de vista do uso real:

```text
API -> PostgreSQL -> Outbox -> NATS JetStream -> Consumer -> Final State -> Telemetry -> Journey Evidence
```

O foco principal do LAB-08 é responder:
- A jornada inteira funciona em condições reais e degradadas?
- Quanto tempo leva cada etapa e a jornada completa?
- Onde ocorrem as degradações e retentativas?
- O estado final e as invariantes de cardinalidade estão estritamente corretos?
- A jornada é repetível, reproduzível e cumpre os SLAs sintéticos?

## Arquitetura das Jornadas Sintéticas

As jornadas sintéticas exercitam a esteira distribuída completa em porta HTTP efêmera com workers assíncronos contínuos e serviços reais em containers:

```text
[Cliente Sintético / Playwright]
   │
   ├─► 1. POST /v1/instances ──────────► [API HTTP Mock]
   │                                        │
   │                                        ▼ (Transação Atômica)
   │                                   [PostgreSQL: instances + operations + outbox_events]
   │                                        │
   │                                        ▼ (Polling contínuo 50ms)
   │                                   [OutboxPublisher Worker]
   │                                        │
   │                                        ▼ (Publicação JetStream)
   │                                   [NATS JetStream (Stream: INSTANCES)]
   │                                        │
   │                                        ▼ (Subscrição manualAck / ackExplicit)
   │                                   [EventConsumer Worker]
   │                                        │
   │                                        ▼ (Transação Atômica)
   │                                   [PostgreSQL: processed_events + UPDATE state]
   │                                        │
   ├─► 2. Polling GET /v1/operations/{id} ──┘
   │      (Validação de convergência de estado final)
   │
   ├─► 3. Verificação OpenTelemetry (6 spans conectados pelo traceId W3C)
   │
   └─► 4. Avaliação de SLA Sintético e Emissão de Evidência JSON
```

## Catálogo de Jornadas Sintéticas do LAB-08

| Jornada | Risco de Qualidade | Controle Executável | Falha Observada / Cenário | SLA Sintético | Evidência JSON |
|---|---|---|---|---|---|
| **Jornada 1: Provisionamento com Sucesso** | `RISK-JOURNEY-001` | `CTRL-JOURNEY-PROVISIONING-001` | Caminho feliz nominal | Latência API $\le 500\text{ms}$<br>E2E $\le 5000\text{ms}$ | `evidence/journeys/journey-1-successful-provisioning.json` |
| **Jornada 2: Retry Idempotente** | `RISK-JOURNEY-002` | `CTRL-JOURNEY-IDEMPOTENT-RETRY-001` | Retentativa cliente concorrente | Latência API $\le 500\text{ms}$<br>E2E $\le 5000\text{ms}$ | `evidence/journeys/journey-2-idempotent-retry.json` |
| **Jornada 3: Falha Transitória de NATS** | `RISK-JOURNEY-003` | `CTRL-JOURNEY-BROKER-RECOVERY-001` | Queda temporária de broker | Recuperação $\le 5000\text{ms}$<br>E2E $\le 5000\text{ms}$ | `evidence/journeys/journey-3-transient-nats-failure-recovery.json` |
| **Jornada 4: Falha do Consumer com Redelivery** | `RISK-JOURNEY-004` | `CTRL-JOURNEY-CONSUMER-REDELIVERY-001` | Exceção transitória no consumidor | Recuperação $\le 5000\text{ms}$<br>E2E $\le 5000\text{ms}$ | `evidence/journeys/journey-4-consumer-failure-redelivery.json` |

## SLAs Sintéticos de Referência [LAB]

Os limites de tempo foram calibrados para simulação em ambiente local/CI com margem segura contra falso-positivos:

```typescript
export const LAB_SYNTHETIC_SLA = {
  maxApiLatencyMs: 500,        // Resposta HTTP 202 síncrona
  maxEndToEndDurationMs: 5000, // Ciclo completo até SUCCEEDED
  maxRecoveryDurationMs: 5000, // Janela de recuperação pós-falha
};
```

## Estrutura da Evidência Estruturada JSON

Cada execução gera um artefato em `evidence/journeys/<nome-da-jornada>.json`:

```json
{
  "journey": "journey-1-successful-provisioning",
  "riskId": "RISK-JOURNEY-001",
  "controlId": "CTRL-JOURNEY-PROVISIONING-001",
  "startedAt": "2026-09-04T06:47:09.688Z",
  "acceptedAt": "2026-09-04T06:47:09.702Z",
  "completedAt": "2026-09-04T06:47:09.839Z",
  "apiLatencyMs": 14,
  "endToEndDurationMs": 151,
  "recoveryDurationMs": null,
  "traceId": "9b1adff65c0cf1489cb5103a891d4e08",
  "correlationId": "corr-journey-d1fbd995-bb04-41d3-a4c3-b4df85ca1e1d",
  "retries": 0,
  "redeliveries": 0,
  "finalState": {
    "instanceId": "cbcfb83b-9e8c-4f8a-9ee1-a968bb03b900",
    "operationId": "6d3c01bf-2d5f-460f-bce6-3984606114eb",
    "instanceStatus": "RUNNING",
    "operationStatus": "SUCCEEDED"
  },
  "slaAssessment": {
    "apiLatencyMet": true,
    "endToEndMet": true,
    "recoveryMet": true,
    "status": "MET",
    "targetSla": {
      "maxApiLatencyMs": 500,
      "maxEndToEndDurationMs": 5000,
      "maxRecoveryDurationMs": 5000
    }
  },
  "result": "PASSED"
}
```

## Como Executar

```bash
# Executa exclusivamente a suíte de jornadas sintéticas
npm run test:journeys

# Executa verificação completa de ponta a ponta (72 testes)
npm run verify
```

## Limites e Premissas

- [LAB] Este laboratório implementa jornadas sintéticas determinísticas em ambiente controlado;
- Não introduz testes de estresse/carga volumétrica (k6/JMeter);
- Não introduz AI-04 ou auto-remediação;
- Não altera os contratos nem as regras determinísticas do Quality Gate.
