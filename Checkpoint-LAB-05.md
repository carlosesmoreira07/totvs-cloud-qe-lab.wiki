> [LAB] Registro oficial do checkpoint LAB-05 no master branch.

## Código publicado

- Branch: [`master`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Commit: [`4d378a9`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/4d378a9)
- Mensagem: `feat: implementa o LAB-05 de Transactional Outbox e NATS JetStream`
- Execução remota: [Quality Gate CI](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/actions)

## Conteúdo do commit

- infraestrutura local via Docker Compose com PostgreSQL e NATS JetStream;
- persistência relacional para `instances`, `operations`, `idempotency_records`, `outbox_events` e `processed_events`;
- criação atômica de domínio e evento de Outbox na mesma transação PostgreSQL;
- worker `OutboxPublisher` com suporte a `SKIP LOCKED`, retries e simulação de falha controlada;
- `EventConsumer` com deduplicação idempotente via tabela de controle;
- 7 controles de integração Playwright cobrindo os riscos do fluxo assíncrono distribuído;
- documentação arquitetural [`docs/05-outbox-nats.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/05-outbox-nats.md).

## Evidências executadas

| Comando/controle | Resultado |
|---|---|
| `docker compose -f infra/docker-compose.yml up -d --wait` | containers saudáveis |
| `npm run typecheck` | 0 erros |
| `npm run build` | aprovado |
| `npm run validate:openapi` | OpenAPI 3.1 válida |
| testes unitários | 8 de 8 aprovados |
| testes Playwright de contrato e API | 10 de 10 aprovados |
| testes Playwright de integração Outbox/NATS | 7 de 7 aprovados |
| `npm run verify` | 25 de 25 testes aprovados |
| `git diff --check` | 0 erros de formatação |

## Fora deste checkpoint

[LAB] Dead Letter Queue (DLQ) avançada, Change Data Capture (CDC), OpenTelemetry distribuído, partições de rede caóticas, cluster NATS e Kubernetes permanecem fora do escopo.
