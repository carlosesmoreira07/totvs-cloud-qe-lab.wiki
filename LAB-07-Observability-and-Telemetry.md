> [LAB] Observabilidade distribuída mínima e útil com OpenTelemetry (spans nas 6 etapas do ciclo assíncrono, propagação de traceId, separação de IDs e métricas de QE).

## Objetivo

[LAB] Adicionar observabilidade distribuída mínima e útil ao pipeline assíncrono:

```text
API -> PostgreSQL -> Outbox -> NATS JetStream -> Consumer
```

O foco principal é permitir que um Quality Engineer diagnostique o comportamento distribuído por meio de traces e métricas, sem transformar o laboratório em uma plataforma complexa de observabilidade.

## Arquitetura de Observabilidade Distribuída

[LAB] O fluxo assíncrono é coberto por 6 spans instrumentados com OpenTelemetry e correlacionados por contexto W3C:

```text
1. Entrada HTTP: POST /v1/instances ─────────► span: http.request (SERVER)
2. Transação PostgreSQL de criação ──────────► span: db.transaction.create_instance (CLIENT)
3. Gravação do evento Outbox ────────────────► span: outbox.create_event (PRODUCER)
4. Publicação no JetStream (OutboxPublisher)─► span: nats.publish (PRODUCER)
5. Consumo da mensagem (EventConsumer)───────► span: nats.consume (CONSUMER)
6. Atualização final de estado (PostgreSQL)──► span: db.transaction.update_state (CLIENT)
```

### Componentes de Infraestrutura (Docker Compose)
- **OpenTelemetry Collector (`otel/opentelemetry-collector:0.110.0`)**: Receptor OTLP unificado nas portas `4317` (gRPC) e `4318` (HTTP).
- **Jaeger (`jaegertracing/all-in-one:1.60`)**: Visualização web local de traces na porta `16686`.
- **Exporters em memória e resilientes**: A telemetria é capturada deterministicamente pelos testes sem dependência externa obrigatória; falhas de conectividade com o coletor nunca quebram o fluxo de negócio da aplicação.

## Separação Semântica de Identificadores

O laboratório preserva estritamente três identificadores com semânticas, formatos e escopos distintos:

| Identificador | Formato | Escopo | Propósito |
|---|---|---|---|
| **`correlationId`** | String / UUID (ex: `corr-biz-order-8812`) | Negócio | Identificação da intenção de negócio de ponta a ponta, auditável pelo cliente. |
| **`traceId`** | 32 hexadecimais W3C (ex: `38e84021666e5a6d94183195e0c56a25`) | Técnico Distribuído | Rastreamento temporal da árvore causal compartilhada por todos os spans. |
| **`spanId`** | 16 hexadecimais W3C (ex: `4063ec54682e71cb`) | Operação Local | Identificador exclusivo de cada etapa atômica executada por um componente. |

## Métricas de Baixa Cardinalidade para Quality Engineering

Criadas especificamente para dar sinal diagnóstico imediato ao QE, sem labels de alta cardinalidade:

- `http_requests_total`: Total de requisições recebidas por método, rota e status code.
- `http_errors_total`: Total de erros HTTP (4xx/5xx) agrupados por código e rota.
- `outbox_pending_count`: Indicador de eventos pendentes na tabela Outbox.
- `outbox_publish_failures_total`: Total de falhas de envio ao NATS JetStream.
- `messages_processed_total`: Mensagens processadas com distinção entre sucesso e duplicatas.
- `consumer_failures_total`: Total de falhas durante execução da lógica do consumidor.
- `message_redeliveries_total`: Contagem de reentregas e duplicatas detectadas.
- `recovery_duration_seconds`: Histograma de duração do ciclo de recuperação após falha.

## Riscos, Controles e Evidências

| Risco de Qualidade | Controle Executável | Evidência Produzida | Decisão |
|---|---|---|---|
| Perda de rastreabilidade ou spans ausentes na cadeia assíncrona (`RISK-OBS-001`) | `CTRL-OBS-TRACE-TREE-001` | Presença ordenada dos 6 spans essenciais e hierarquia de contexto | Aprovado |
| Quebra da propagação do W3C `traceId` entre API, Outbox e NATS (`RISK-OBS-002`) | `CTRL-OBS-CONTEXT-PROPAGATION-001` | `traceId` unívoco e preservado em todos os 6 spans da esteira | Aprovado |
| Confusão semântica entre `correlationId`, `traceId` e `spanId` (`RISK-OBS-003`) | `CTRL-OBS-ID-SEPARATION-001` | Separação estrita dos identificadores em headers, payloads e atributos | Aprovado |
| Falha do NATS ocorre sem sinalização no trace e métricas (`RISK-OBS-004`) | `CTRL-OBS-NATS-ERROR-VISIBILITY-001` | Span `nats.publish` com status `ERROR` e incremento da métrica | Aprovado |
| Falha do consumidor não gera diagnóstico no trace (`RISK-OBS-005`) | `CTRL-OBS-CONSUMER-ERROR-VISIBILITY-001` | Spans `nats.consume` e `db.transaction.update_state` com status `ERROR` | Aprovado |
| Métricas de telemetria divergem dos eventos executados (`RISK-OBS-006`) | `CTRL-OBS-METRICS-ACCURACY-001` | Contadores de requests, errors, mensagens e redeliveries concordantes | Aprovado |
| Falha no pipeline de telemetria quebra fluxo principal (`RISK-OBS-007`) | `CTRL-OBS-TELEMETRY-FAULT-TOLERANCE-001` | Operações 202/200 concluem com sucesso mesmo com telemetria indisponível | Aprovado |

## Evidências Estruturadas em JSON

A suíte Playwright de observabilidade gera artefatos em `evidence/observability/`:
- `scenario-1-provisioning-trace.json`
- `scenario-2-trace-propagation.json`
- `scenario-3-id-separation.json`
- `scenario-4-nats-publish-failure.json`
- `scenario-5-consumer-processing-failure.json`
- `scenario-6-metrics-accuracy.json`
- `scenario-7-telemetry-fault-tolerance.json`

Cada arquivo consolida: `scenario`, `riskId`, `controlId`, `traceId`, `correlationId`, `spansObserved[]`, `metricsObserved`, `finalState` e `result`.

## Limitações do LAB

1. **[LAB] Amostragem 100%**: Em produção em larga escala, utiliza-se amostragem adaptativa para equilibrar custo de rede e armazenamento.
2. **[LAB] Sem Grafana/Prometheus**: O foco do LAB-07 permaneceu estritamente no OTel Collector, Jaeger local e inspeção em memória para testes determinísticos.
3. **[LAB] Visualização opcional**: Jaeger UI é puramente informativa para testes locais e nunca é dependência bloqueante do Quality Gate.
