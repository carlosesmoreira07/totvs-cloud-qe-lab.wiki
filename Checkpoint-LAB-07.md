> [LAB] Registro oficial do checkpoint LAB-07 no master branch.

## Código publicado

- Branch: [`master`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Commit: [`311b9c6`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/311b9c6)
- Mensagem: `feat: implementa o LAB-07 de observabilidade e telemetria distribuída`
- Execução remota: [Quality Gate CI](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/actions)

## Conteúdo do commit

- instrumentação OpenTelemetry cobrindo os 6 spans do ciclo assíncrono (`http.request`, `db.transaction.create_instance`, `outbox.create_event`, `nats.publish`, `nats.consume` e `db.transaction.update_state`);
- propagação de contexto distribuído W3C `traceparent` através de HTTP, banco de dados, tabela Outbox e NATS JetStream;
- separação semântica e estrutural estrita entre `correlationId` (negócio), `traceId` (rastreamento técnico 32 hex) e `spanId` (operação local 16 hex);
- instrumentos de métricas de valor direto para QE com baixa cardinalidade (`http_requests_total`, `http_errors_total`, `outbox_pending_count`, `outbox_publish_failures_total`, `messages_processed_total`, `consumer_failures_total`, `message_redeliveries_total`, `recovery_duration_seconds`);
- adição do OpenTelemetry Collector e Jaeger no Docker Compose via subida unificada (`docker compose -f infra/docker-compose.yml up -d --wait`);
- suíte Playwright de observabilidade com 7 controles executáveis em `tests/observability/observability.spec.ts`;
- geração de evidências estruturadas em JSON em `evidence/observability/`;
- especificação conceitual e operacional em [`docs/07-observability-telemetry.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/07-observability-telemetry.md);
- inclusão dos riscos `RISK-OBS-001` a `RISK-OBS-007` e controles `CTRL-OBS-*` no catálogo formal de qualidade;
- atualização do Quality Gate e contexto determinístico de impacto sem dependência bloqueante de interfaces visuais.

## Evidências executadas

| Comando/controle | Resultado |
|---|---|
| `docker compose -f infra/docker-compose.yml up -d --wait` | PostgreSQL, NATS, Toxiproxy, OTel Collector e Jaeger saudáveis |
| `npm run typecheck` | 0 erros |
| `npm run build` | aprovado |
| `npm run validate:openapi` | OpenAPI 3.1 válida |
| testes unitários (AI-01 e AI-02) | 22 de 22 aprovados |
| testes Playwright de contrato e API | 10 de 10 aprovados |
| testes Playwright de integração Outbox/NATS (LAB-05) | 7 de 7 aprovados |
| testes Playwright de resiliência distribuída (LAB-06) | 6 de 6 aprovados |
| testes Playwright de observabilidade e telemetria (LAB-07) | 7 de 7 aprovados |
| `npm run verify` | 52 de 52 testes aprovados |
| `git diff --check` | 0 erros de formatação |

## Fora deste checkpoint

[LAB] Prometheus completo, Grafana com dashboards, SLO/SLI avançado, Kubernetes, segurança/mTLS, testes de carga, RAG, embeddings, automação AI-03 e auto-remediation permanecem fora deste escopo.
