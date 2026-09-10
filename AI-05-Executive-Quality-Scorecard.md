> [LAB] Scorecard executivo pessoal, público e não oficial. Não representa dashboard, SLA, identidade visual, processo ou decisão da TOTVS.

## Objetivo

Converter as evidências já produzidas pelo laboratório em uma leitura executiva rastreável, preservando a ordem:

**Evidências -> Normalização -> Regras determinísticas -> Scorecard -> HTML/PDF -> Advisory opcional -> Decisão humana**

O AI-05 responde, em poucas palavras:

- quais riscos possuem evidência na coleta;
- quais controles passaram, falharam ou não têm evidência serializada;
- como estão jornadas, resiliência, observabilidade e performance;
- se a comparação pontual contra baseline melhorou, ficou estável ou regrediu;
- quais gaps impedem uma conclusão mais forte.

## O que foi implementado

| Camada | Entrega |
|---|---|
| Normalização | leitura do mapa de riscos e das evidências de resiliência, observabilidade, jornadas e performance |
| Regras | status `GREEN`, `YELLOW`, `RED` e `UNKNOWN`; tendências `IMPROVING`, `STABLE`, `DEGRADING` e `UNKNOWN` |
| Schema | validação Zod das nove dimensões, indicadores, evidências, riscos e limites |
| Renderização | JSON como fonte da verdade, resumo Markdown e scorecard HTML/PDF de três páginas em PT-BR executivo |
| IA consultiva | OpenAI via `AiProvider`, Structured Outputs, classificação `OBSERVED`/`INFERRED`/`GAP` e fallback seguro |
| CI | scorecard determinístico no gate e job LLM separado, opcional e `continue-on-error` |

## Dimensões

1. Overall Quality;
2. Risk Coverage;
3. Controls;
4. Critical Journeys;
5. Resilience;
6. Observability;
7. Performance;
8. Regression;
9. Known Gaps.

Cada dimensão contém status, tendência, evidências, indicadores, explicação e riscos relacionados. Ausência de evidência nunca é convertida em aprovação.

## Leitura do scorecard atual

| Sinal | Resultado |
|---|---|
| Overall Quality | `YELLOW` |
| Tendência pontual | `IMPROVING` |
| Riscos exercitados | 22 de 34 (64,7%) |
| Controles com evidência | 22 aprovados, 0 falhos e 12 sem evidência nesta coleta |
| Jornadas críticas | 4 de 4 aprovadas |
| SLA sintético | 4 de 4 limites [LAB] atendidos |
| Resiliência | 6 de 6 cenários aprovados |
| Performance | thresholds [LAB] atendidos e comparação `IMPROVED` |

O `YELLOW` é intencional: mantém visíveis 12 riscos sem evidência serializada, uma cadeia parcial de rastreamento em cenário de falha e a ausência de série histórica. Não é uma decisão de release.

## Leitura executiva

O material apresenta no topo a situação geral, a direção observada, a principal atenção, o que está sob controle, as lacunas e a prioridade recomendada. As oito dimensões operacionais usam cartões com um status, uma métrica central e uma interpretação curta; detalhes de diagnóstico ficam em áreas secundárias.

[LAB] A linguagem visual combina azul cloud, azul escuro, ciano, neutros claros e cores semânticas. É uma aproximação própria inspirada em referências públicas de tecnologia/cloud, sem logotipo ou identidade oficial TOTVS/T-Cloud.

## Regras resumidas

- `GREEN`: evidência disponível e critério atendido;
- `YELLOW`: cobertura parcial relevante ou gap que exige interpretação;
- `RED`: controle/jornada falhou, SLA sintético/threshold foi violado ou houve regressão;
- `UNKNOWN`: não existe evidência válida suficiente.

Baseline + current é comparação pontual, não tendência histórica. SLAs sintéticos não representam SLA real da TOTVS.

## Execução

```bash
npm run scorecard
npm run ai:scorecard
```

Sem `OPENAI_API_KEY`, o segundo comando retorna `AI_EXECUTIVE_SCORECARD_UNAVAILABLE` e não afeta o Quality Gate.

## Guardrails da IA

- lê apenas o scorecard determinístico validado;
- não recalcula métricas nem altera status;
- não executa comandos nem modifica código;
- não aprova ou reprova release;
- classifica todo finding como `OBSERVED`, `INFERRED` ou `GAP`;
- rejeita linguagem como “aprovado pela IA”, “seguro para produção” ou “pronto para release”.

## Artefatos

- [JSON estruturado](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/current.json)
- [Resumo executivo Markdown](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/executive-summary.md)
- [Painel HTML](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/executive-scorecard.html)
- [Scorecard PDF](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/executive-scorecard.pdf)
- [Documento técnico](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/10-executive-quality-scorecard.md)

## Limites conscientes

[LAB] Permanecem fora deste checkpoint: série histórica, segurança automatizada, SAST/DAST, Kubernetes, SLA real, Grafana corporativo, auto-remediação, RAG, embeddings e vector database.

Checkpoint: [AI-05](Historico-de-Evolucao).
