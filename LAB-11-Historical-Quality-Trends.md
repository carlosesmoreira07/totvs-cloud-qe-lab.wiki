> [LAB] Pacote pessoal, público e não oficial de análise determinística de tendências históricas de qualidade para o Cloud Control Plane fictício. Não representa arquitetura, métricas ou postura de qualidade da TOTVS.

## Objetivo

Transformar a evolução temporal dos sinais de qualidade em um histórico determinístico, respondendo com precisão:

- A qualidade geral e dimensional está melhorando, estável ou degradando?
- Os riscos conhecidos estão sendo mais ou menos cobertos ao longo do tempo?
- Os controles aprovados permanecem íntegros?
- As jornadas críticas e SLAs sintéticos mantêm sua estabilidade?
- A resiliência e tempos de recuperação estão convergindo ou degradando?
- O desempenho está regredindo em relação aos checkpoints anteriores?
- Os achados de segurança estão diminuindo e as lacunas sendo resolvidas?

**Risco -> Controle -> Evidência -> Decisão humana**

## Regra fundamental: Comparação pontual vs. Tendência histórica

Para evitar falsas conclusões a partir de variações isoladas entre duas coletas sucessivas:

1. `comparisonStatus`:
   - Compara o checkpoint atual estritamente contra a execução imediatamente anterior (`prev`).
   - Pode assumir: `IMPROVED`, `STABLE`, `DEGRADED`, `UNKNOWN` ou `NO_PREVIOUS_CHECKPOINT`.
   - **Nunca** é apresentada como tendência consolidada.

2. `historicalTrend`:
   - Exige um mínimo de **3 checkpoints comparáveis** (>= 3).
   - Com menos de 3 checkpoints, a tendência é estritamente `UNKNOWN` e visualizada no scorecard como **"Histórico insuficiente"**.
   - Quando >= 3, avalia a direção sustentada (delta acumulado e coerência entre primeiro e último checkpoint) em `IMPROVING`, `STABLE`, `DEGRADING` ou `UNKNOWN`.

## Entrega

| Componente | Função | Artefato |
|---|---|---|
| Schema de Histórico | Validação Zod estrita de snapshots, série e tendências | `tools/history/history-schema.ts` |
| Calculador de Tendências | Algoritmos determinísticos por dimensão e status geral | `tools/history/trend-calculator.ts` |
| Captura de Snapshot | CLI e função para capturar estado pontual normalizado | `tools/history/history-snapshot.ts` |
| Construtor de Histórico | Consolidação de snapshots versionados e cálculo de tendências | `tools/history/history-builder.ts` |
| Snapshots Versionados | Snapshots históricos dos checkpoints LAB-09, LAB-10 e LAB-11 | `evidence/history/snapshots/*.json` |
| Séries Consolidadas | Histórico completo de snapshots e relatório de tendências | `evidence/history/history.json`, `trends.json` |
| Scorecard Integrado | Exibição de tendências históricas determinísticas e sparklines | `evidence/scorecard/executive-scorecard.html`, `.pdf`, `.md` |

## 9 Dimensões Avaliadas

1. **RISK_COVERAGE**: Variação da cobertura percentual de riscos conhecidos (delta >= +1.0% melhora, delta < -1.0% degrada).
2. **CONTROLS**: Preservação de 100% de controles aprovados e detecção de falhas determinísticas (`controlsFailed > 0` degrada).
3. **CRITICAL_JOURNEYS**: Taxa de sucesso de ponta a ponta e cumprimento de SLAs sintéticos (`journeysFailed > 0` ou `slaBreached > 0` degrada).
4. **RESILIENCE**: Taxa de sucesso de cenários distribuídos e tempo médio de recuperação sob tolerância de 15% (delta > 15% degrada, delta < -15% melhora).
5. **OBSERVABILITY**: Integridade das cadeias de traces W3C e ausência de falhas em métricas de observabilidade.
6. **PERFORMANCE**: Latência p95 comparada contra baseline inicial sob tolerância de 10% (delta > 10% degrada, delta < -10% melhora).
7. **REGRESSION**: Status de regressão contra o baseline de referência nos checkpoints.
8. **SECURITY**: Evolução de achados críticos/altos e scanners instrumentados. Não penaliza a introdução inicial de novos scanners quando achados são controlados/aceitos.
9. **KNOWN_GAPS**: Resolução progressiva de lacunas conhecidas (`count_latest < count_first` melhora).

## Resultado do checkpoint

- **Checkpoints analisados**: 3 (`d1a197d` / LAB-09, `2f95209` / LAB-10, `a67fa8a` / LAB-11).
- **Tendência geral**: `IMPROVING` (riscos aumentaram de 5 para 17 cobertos; controles aprovados de 5 para 20; scanners de segurança instrumentados; 0 falhas).
- **Comparação pontual recente**: `STABLE` (entre LAB-10 e LAB-11, mantendo todos os controles operacionais íntegros).
- **Scorecard executivo**: Atualizado com sparklines SVG integrados nos cards de dimensão, exibição de tendência determinística e preservação estrita do layout A4 landscape de 3 páginas.

## Executar

```bash
# Capturar snapshot do estado atual
npm run history:snapshot

# Consolidar histórico e calcular tendências determinísticas
npm run history:build

# Gerar scorecard com histórico integrado
npm run scorecard
```

## Limites

[LAB] As tendências calculadas baseiam-se em amostragem determinística por commit/checkpoint representativo e não em séries temporais de alta frequência (TSDB/Prometheus). Não há algoritmos probabilísticos, modelos estatísticos bayesianos ou LLM nesta camada. Toda evolução reflete estritamente a evidência registrada nos checkpoints do laboratório.

Detalhes técnicos: [`docs/12-historical-quality-trends.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/12-historical-quality-trends.md).
