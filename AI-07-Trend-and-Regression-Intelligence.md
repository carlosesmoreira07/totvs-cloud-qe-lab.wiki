> [LAB] Camada consultiva, pública e não oficial. Não representa arquitetura, controles, dados ou decisões da TOTVS.

## Objetivo

Transformar a série histórica determinística de checkpoints do LAB-11 em análises narrativas de tendência, detecção de regressão e perguntas estruturadas para Quality Engineering e liderança técnica, preservando:

**Risco -> Controle -> Evidência -> Decisão humana**

## Como funciona

| Etapa | Responsabilidade |
|---|---|
| Controles do LAB-11 | Produzir `history.json` consolidado e `trends.json` determinístico |
| TypeScript determinístico | Extrair métricas que melhoraram/degradaram, deltas, regressões, gaps novos/persistentes, evolução de p95/p99 e conformidade de SLAs |
| LLM consultiva | Interpretar e contextualizar os sinais históricos recebidos sem recalcular tendências |
| Zod e guardrails | Validar a saída estruturada contra `aiTrendAdvisorySchema` e rejeitar linguagem de decisão proibida |
| Revisão humana | Avaliar se desvios ou regressões justificam intervenção antes de qualquer release |

A IA NÃO calcula tendências. Ela consome exclusivamente os resultados gerados pelo calculador determinístico do LAB-11. Se `historicalTrend = UNKNOWN` ou existirem menos de 3 checkpoints, a IA respeita essa condição e relata explicitamente histórico insuficiente.

## Saída

O advisory organiza:
- Resumo executivo (`executiveSummary`);
- Áreas em melhoria (`improvingAreas`);
- Áreas em degradação (`degradingAreas`);
- Riscos persistentes (`persistentRisks`);
- Achados de regressão (`regressionFindings`);
- Sinais de qualidade (`qualitySignals`);
- Investigações recomendadas (`recommendedInvestigations`);
- Ações recomendadas (`recommendedActions`);
- Perguntas para decisão humana (`humanQuestions`);
- Nível de confiança (`confidence`: `LOW`, `MEDIUM`, `HIGH`).

Cada finding possui `subject`, `rationale`, `evidence[]` e a classificação estrita: `[OBSERVED]`, `[INFERRED]` ou `[GAP]`.

## Guardrails

- A IA não calcula tendências, médias ponderadas ou indicadores;
- Proibido declarar que "a qualidade geral melhorou definitivamente", que "o sistema está saudável", que "o sistema está seguro" ou que uma "release está aprovada";
- Se a tendência histórica for `UNKNOWN`, a IA é obrigada a relatar histórico insuficiente sem inferir estabilidade ou melhoria espúria;
- Sem auto-remediação, alteração de código ou autoridade de release;
- Chave ausente, timeout, falha do provider ou resposta inválida produzem `AI_TREND_ADVISORY_UNAVAILABLE` sem afetar o Quality Gate.

## Execução

```bash
# Executar interpretação consultiva de tendências (sem chave, retorna fallback seguro)
npm run ai:trend-advisory
```

`OPENAI_API_KEY` é lida somente do ambiente. `QE_AI_MODEL` permite substituir o modelo; sem chave, o comando conclui com o fallback seguro `AI_TREND_ADVISORY_UNAVAILABLE` informando que o Quality Gate não foi afetado.

## Limites conscientes

[LAB] O AI-07 não implementa RAG, embeddings, banco de dados vetorial, auto-remediação, modelos preditivos bayesianos ou séries temporais contínuas de alta frequência (TSDB/Prometheus). Toda análise reflete estritamente os snapshots versionados dos checkpoints do laboratório.

Checkpoint: [AI-07](Historico-de-Evolucao).
