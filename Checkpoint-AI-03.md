> [LAB] Registro oficial do checkpoint AI-03 no master branch.

## Código publicado

- Branch: [`master`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Commit: [`c503ea9`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/c503ea9)
- Mensagem: `feat: implementa o AI-03 de Telemetry & Trace Intelligence`
- Execução remota: [Quality Gate CI](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/actions)

## Conteúdo do commit

- `tools/ai/telemetry-schema.ts`: esquema Zod com classificação rígida obrigatória (`OBSERVED`, `INFERRED`, `GAP`) para findings de telemetria;
- `tools/ai/telemetry-evidence-loader.ts`: carregador e correlacionador determinístico de traces e métricas do LAB-07 e falhas do LAB-06;
- `tools/ai/telemetry-intelligence.ts`: prompt com vedação de causa raiz categórica, context builder, runner consultivo e formatador markdown com badges;
- `tests/unit/ai-telemetry-intelligence.test.ts`: 16 testes unitários cobrindo carregamento, agregação, detecção de spans ausentes e com erro, schemas e fallbacks;
- `tools/impact-context.ts`: regras de relevância e impacto atualizadas para incluir `evidence/observability/`;
- `package.json`: novo script `ai:telemetry-advisory`;
- `.github/workflows/quality-gate.yml`: novo job consultivo não bloqueante `ai-telemetry-advisory`;
- `docs/ai-assisted-impact-analysis.md`: documentação completa da arquitetura e governança do AI-03.

## Evidências executadas

| Comando/controle | Resultado |
|---|---|
| `docker compose -f infra/docker-compose.yml up -d --wait` | PostgreSQL, NATS JetStream, Toxiproxy, OTel Collector e Jaeger saudáveis |
| `npm run typecheck` | 0 erros |
| `npm run build` | aprovado |
| `npm run validate:openapi` | OpenAPI 3.1 válida |
| testes unitários (AI-01 + AI-02 + AI-03) | 38 de 38 aprovados |
| testes Playwright de contrato e API | 10 de 10 aprovados |
| testes Playwright de integração Outbox/NATS (LAB-05) | 7 de 7 aprovados |
| testes Playwright de resiliência distribuída (LAB-06) | 6 de 6 aprovados |
| testes Playwright de observabilidade e telemetria (LAB-07) | 7 de 7 aprovados |
| `npm run verify` | 68 de 68 testes aprovados |
| `npm run ai:telemetry-advisory` | fallback seguro `AI_TELEMETRY_ADVISORY_UNAVAILABLE` confirmado |
| `git diff --check` | 0 erros de formatação |

## Total atualizado de testes

- **Testes unitários:** 38
- **Controles Playwright:** 30
- **Total:** **68 testes**

## Fora deste checkpoint

[LAB] Prometheus completo, Grafana, clusters multi-nó, auto-remediação de código e autoridade de gate concedida a modelos probabilísticos permanecem expressamente fora do escopo.
