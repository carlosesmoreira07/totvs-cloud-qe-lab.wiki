> [LAB] Registro oficial do checkpoint LAB-06 no master branch.

## Código publicado

- Branch: [`master`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Commit: [`d57d2c1`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/d57d2c1)
- Mensagem: `feat: implementa o LAB-06 de resiliência e recuperação distribuída`
- Execução remota: [Quality Gate CI](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/actions)

## Conteúdo do commit

- adição do **Toxiproxy** via Docker Compose para simulação determinística de partições de rede TCP sem chaos frameworks externos;
- mitigação atômica de concorrência em consumers concorrentes via `INSERT INTO processed_events ... ON CONFLICT (event_id) DO NOTHING RETURNING event_id`;
- suporte a rollback transacional explícito e reentrega segura no consumer antes da emissão de ACK;
- 6 controles de resiliência distribuída Playwright cobrindo os cenários prioritários de degradação e recuperação;
- produção de artefatos estruturados em JSON em `evidence/resiliency/` para consumo futuro pela QE Intelligence Layer;
- especificação formal do modelo de falhas distribuídas em [`docs/06-distributed-failure-model.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/06-distributed-failure-model.md);
- atualização da documentação de deduplicação finita do JetStream em [`docs/05-outbox-nats.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/05-outbox-nats.md);
- inclusão dos riscos `RISK-RES-001` a `RISK-RES-006` no catálogo formal de qualidade.

## Evidências executadas

| Comando/controle | Resultado |
|---|---|
| `docker compose -f infra/docker-compose.yml up -d --wait` | PostgreSQL, NATS JetStream e Toxiproxy saudáveis |
| `npm run typecheck` | 0 erros |
| `npm run build` | aprovado |
| `npm run validate:openapi` | OpenAPI 3.1 válida |
| testes unitários | 8 de 8 aprovados |
| testes Playwright de contrato e API | 10 de 10 aprovados |
| testes Playwright de integração Outbox/NATS | 7 de 7 aprovados |
| testes Playwright de resiliência distribuída (LAB-06) | 6 de 6 aprovados |
| `npm run verify` | 31 de 31 testes aprovados |
| `git diff --check` | 0 erros de formatação |

## Fora deste checkpoint

[LAB] Cluster RAFT multi-nó de NATS, Dead Letter Queue (DLQ) avançada, Change Data Capture (CDC), OpenTelemetry distribuído, Kubernetes e automação AI-02 permanecem fora deste escopo.
