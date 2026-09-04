> [LAB] Análise consultiva de falhas distribuídas e recuperação correlacionando evidências reais do LAB-06 (`evidence/resiliency/*.json`).

## Objetivo

[LAB] Evoluir a QE Intelligence Layer para analisar evidências reais de resiliência e recuperação distribuída geradas pelo LAB-06, auxiliando o Quality Engineer a avaliar a degradação, gaps de cobertura e riscos residuais.

## Dados ingeridos e métricas locais

A camada de inteligência processa de ponta a ponta:
1. **Evidências de resiliência estruturadas:** arquivos JSON em `evidence/resiliency/*.json` com `scenario`, `riskId`, `controlId`, `observedFailure`, `startedAt`, `recoveredAt`, `durationMs`, `finalState` e `result`.
2. **Métricas determinísticas pré-calculadas:** calculadas localmente por `tools/ai/evidence-loader.ts` antes da chamada ao modelo (cenários totais, taxa de passed/failed, tempo mín/máx/médio de recuperação, catálogo de riscos e falhas observadas).
3. **Contexto de PR:** diff relevante de código, riscos catalogados e resumo de execução dos testes.

## Papel da LLM

A análise consultiva produz um parecer estruturado contendo:
- **Resumo executivo de falhas (`failureSummary`):** sintetiza a degradação e a convergência do pipeline;
- **Avaliação de recuperação (`recoveryAssessment`):** classifica a recuperação entre `RECOVERED_CONSISTENT`, `RECOVERED_DEGRADED`, `RECOVERY_FAILED` ou `INCONCLUSIVE`;
- **Preocupações de consistência (`consistencyConcerns`):** alerta sobre potenciais anomalias ou mutações espúrias;
- **Padrões recorrentes (`recurringPatterns`):** identifica tendências comportamentais entre falhas e recuperações;
- **Gaps de cobertura (`coverageGaps`):** aponta cenários de falha limite não cobertos pela suíte atual;
- **Experimentos recomendados (`recommendedExperiments`):** sugere novos testes de caos e resiliência com justificativa técnica;
- **Perguntas para revisão humana (`humanQuestions`):** provoca questionamentos críticos para a equipe durante o Code Review.

## Regras e guardrails estritos

- **Diferenciação mandatória:** a IA deve distinguir explicitamente evidência observada, inferência e ausência de cobertura.
- **Vedação de afirmações categóricas sem evidência:** a IA está proibida de declarar que o sistema é "resiliente" de forma ampla; qualquer qualificação é estritamente restrita aos cenários e invariantes executados.
- **Citação obrigatória de evidência:** todo item reportado deve conter `subject`, `rationale` e lista de `evidence` (identificadores de risco, arquivo ou cenário).
- **Sem autoridade de release:** em caso de falha de provider ou ausência de chave, o sistema emite `AI_FAILURE_ADVISORY_UNAVAILABLE` sem falhar o Quality Gate.

## Exemplo de advisory formatado

```markdown
### Métricas determinísticas observadas
- Cenários de resiliência executados: 6 (Passed: 6, Failed: 0)
- Tempo de recuperação: mín 51ms / máx 180ms / média 105ms
- Riscos exercitados: RISK-RES-001 a RISK-RES-006
- Falhas observadas: SIMULATED_PUBLISH_FAILURE, SIMULATED_CONSUMER_FAILURE

### Avaliação de recuperação (LLM)
- Avaliação: RECOVERED_CONSISTENT (Confiança: HIGH)
- Provedor: openai (Modelo: gpt-5.4-mini, Prompt: qe-failure-advisory-v1)
```
