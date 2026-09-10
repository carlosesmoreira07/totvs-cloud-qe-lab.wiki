> **[LAB] Histórico Determinístico de Qualidade e Análise de Tendências**  
> *Consolida os conceitos e entregas dos ciclos LAB-11 e AI-07.*

---

## O que é?

Um motor matemático e determinístico que consome snapshots versionados de execuções anteriores, calcula deltas entre checkpoints e estabelece tendências em 9 dimensões de qualidade sem usar modelos de linguagem.

## Por que existe?

Para evitar o erro clássico de confundir uma oscilação pontual entre duas execuções com uma tendência de degradação estrutural da engenharia.

## Qual risco resolve?

Resolve o risco de **acúmulo invisível de dívida técnica** e degradação progressiva de latência ou segurança que passa despercebida no dia a dia.

---

## Regra de Separação Conceitual Estrita

O laboratório separa rigorosamente:

1. **`comparisonStatus` (Comparação Pontual):**
   - Compara o checkpoint atual estritamente contra o checkpoint anterior;
   - Status possíveis: `IMPROVED`, `STABLE`, `REGRESSED`, `NO_PREVIOUS_CHECKPOINT` ou `UNKNOWN`.

2. **`historicalTrend` (Tendência Histórica):**
   - Exige compulsoriamente **$\\ge 3$ checkpoints comparáveis** na série histórica;
   - Com menos de 3 checkpoints, a tendência é estritamente `UNKNOWN` (`canCalculateTrend = false`);
   - Com $\\ge 3$ checkpoints, calcula regressão linear e estabilidade em 9 dimensões: `IMPROVING`, `STABLE`, `DEGRADING` ou `UNKNOWN`.
