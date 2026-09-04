> [LAB] Inteligência consultiva de QE para análise de jornadas sintéticas completas de ponta a ponta (LAB-08), correlação determinística com traces (LAB-07) e resiliência (LAB-06), identificação de gargalos prováveis, conformidade de SLA sintético e guardrails anti-alucinação rígidos (`[OBSERVED]`, `[INFERRED]`, `[GAP]`).

## Objetivo

[LAB] Evoluir a QE Intelligence Layer para analisar evidências reais de jornadas sintéticas completas de ponta a ponta (`evidence/journeys/*.json`), correlacionando-as deterministicamente com traces OpenTelemetry (`evidence/observability/*.json`), falhas de resiliência (`evidence/resiliency/*.json`) e alterações de código no PR.

A inteligência de jornadas visa responder ao Quality Engineer:
- quais jornadas completaram com sucesso ou sofreram degradação;
- quais SLAs sintéticos de referência foram atendidos ou violados;
- onde provavelmente ocorreram os gargalos na esteira assíncrona;
- quais traces, spans e falhas de resiliência sustentam as hipóteses;
- quais riscos de negócio e técnicos foram efetivamente exercitados;
- quais gaps de teste ou instrumentação permanecem em aberto;
- quais investigações e testes adicionais são recomendados.

## Arquitetura de Journey Intelligence

```text
[evidence/journeys/*.json] + [evidence/observability/*.json] + [evidence/resiliency/*.json]
                                  │
                                  ▼
         [Carregador Determinístico: tools/ai/journey-evidence-loader.ts]
         - Totais de jornadas, status PASSED/FAILED e SLA MET/BREACHED
         - Agregação de latências (mín/máx/média): API, E2E e recuperação
         - Identificação da jornada mais lenta e riscos/controles exercitados
         - Mapeamento de falhas, erros de span e tendências entre execuções
                                  │
                                  ▼
         [Runner Consultivo: tools/ai/journey-intelligence.ts]
         - Prompt versionado: qe-journey-advisory-v1
         - Guardrails estritos e proibição de causa raiz categórica
         - Interface AiProvider -> OpenAiProvider (modelo: gpt-5.4-mini)
                                  │
                                  ▼
         [Validação de Schema Local: tools/ai/journey-schema.ts]
         - Zod Schema com Structured Outputs rígido
         - Classificação obrigatória por item: [OBSERVED], [INFERRED], [GAP]
                                  │
                                  ▼
         [GITHUB_STEP_SUMMARY / Console — Revisão Humana de QE]
```

## Dados Ingeridos

1. **Evidências de jornadas sintéticas normalizadas:** `evidence/journeys/*.json` (`journey`, `riskId`, `controlId`, `startedAt`, `acceptedAt`, `completedAt`, `apiLatencyMs`, `endToEndDurationMs`, `recoveryDurationMs`, `traceId`, `correlationId`, `retries`, `redeliveries`, `finalState`, `slaAssessment` e `result`).
2. **Evidências de observabilidade:** `evidence/observability/*.json` com árvore de spans, status de erro e propagação de contexto W3C.
3. **Evidências de resiliência:** `evidence/resiliency/*.json` com falhas simuladas (Toxiproxy / workers) e janelas de recuperação.
4. **Métricas determinísticas locais:** agregadas em TypeScript antes da invocação do modelo.
5. **Contexto de PR:** diff relevante limitado, riscos mapeados no catálogo e resumo de controles do Playwright.

## Correlações Determinísticas antes da LLM

[LAB] Para impedir alucinações aritméticas, o TypeScript calcula previamente:
- contagem total de jornadas e conformidade (`passed` / `failed`);
- contadores de SLA sintético (`MET` / `BREACHED`);
- estatísticas de latência de aceitação da API (`min`, `max`, `avg`);
- estatísticas de duração E2E completa (`min`, `max`, `avg`);
- estatísticas de duração de recuperação pós-falha (`min`, `max`, `avg`);
- total acumulado de retries de cliente e redeliveries do broker;
- identificação unívoca da jornada mais lenta e sua duração;
- catálogo consolidado de riscos e controles exercitados;
- lista unificada de `traceIds` e `correlationIds` associados;
- correlação entre cada jornada e eventuais spans em `ERROR` ou falhas simuladas;
- detecção de variações anormais de latência ou retries se houver múltiplos registros da mesma jornada.

## Regras Rígidas e Guardrails Anti-Alucinação

- **Classificação obrigatória por item (`OBSERVED`, `INFERRED`, `GAP`):**
  - **`OBSERVED`**: Evidência direta e mensurada nos JSONs (ex: `apiLatencyMs = 43ms`, `slaAssessment = MET`, span `nats.publish` com erro).
  - **`INFERRED`**: Hipótese provável sustentada pela correlação lógica de múltiplos sinais (ex: maior duração associada à recuperação da conexão NATS).
  - **`GAP`**: Ausência de métrica, baseline histórico ou cenário de teste.
- **Vedação de afirmações genéricas de desempenho:** A IA está proibida de afirmar que "o sistema está performático" ou que "atende SLA de produção". Deve utilizar formulações circunscritas: *"as N jornadas sintéticas executadas ficaram dentro dos limites [LAB] definidos"*.
- **Proibição de causa raiz definitiva sem evidência direta:** Hipóteses de gargalo devem ser sempre qualificadas como `INFERRED`.
- **Diferença entre SLA sintético e SLA real:** Os SLAs do laboratório (`LAB_SYNTHETIC_SLA`) são limites simulados locais para detecção de anomalias na suíte de testes, não correspondendo a SLAs contratuais de produção da TOTVS.
- **Sem autoridade de release:** A análise é puramente consultiva e não bloqueia o Quality Gate (`AI_JOURNEY_ADVISORY_UNAVAILABLE` em caso de indisponibilidade).

## Exemplo de Advisory Gerado

```markdown
## QE Intelligence Layer — Journey Intelligence (AI-04)

> [LAB] Análise consultiva de jornadas sintéticas de ponta a ponta e SLAs. Decisão de qualidade permanece humana.

- Confiança da IA: **HIGH**
- Provedor: `openai` (Modelo: `gpt-5.4-mini`, Prompt: `qe-journey-advisory-v1`)

### Correlação determinística de jornadas sintéticas

- Total de jornadas: **4** (Aprovadas: **4**, Falhas: **0**)
- Conformidade de SLA sintético: **4 MET** / **0 BREACHED**
- Latência da API (aceitação síncrona): mín **11ms** / máx **43ms** / média **22.8ms**
- Duração E2E completa: mín **114ms** / máx **198ms** / média **152.8ms**
- Duração de recuperação pós-falha: mín **67ms** / máx **110ms** / média **88.5ms**
- Retentativas e reentregas: **1 retries** de cliente / **1 redeliveries** de broker
- Jornada mais lenta: `journey-3-transient-nats-failure-recovery` (**198ms**)
- Riscos exercitados: `RISK-JOURNEY-001`, `RISK-JOURNEY-002`, `RISK-JOURNEY-003`, `RISK-JOURNEY-004`
- Controles exercitados: `CTRL-JOURNEY-BROKER-RECOVERY-001`, `CTRL-JOURNEY-CONSUMER-REDELIVERY-001`, `CTRL-JOURNEY-IDEMPOTENT-RETRY-001`, `CTRL-JOURNEY-PROVISIONING-001`

### Resumo executivo de jornadas

As 4 jornadas sintéticas executadas ficaram dentro dos limites [LAB] definidos, com convergência atômica após retentativas e falhas simuladas.

### Achados de SLA sintético

- `[OBSERVED]` **Conformidade integral de SLA nominal:** Todas as jornadas cumpriram os limites máximos de 500ms de API e 5000ms de E2E. Evidência: journey-1-successful-provisioning.json; apiLatencyMs <= 43.

### Gargalos prováveis identificados

- `[INFERRED]` **Recuperação do worker publisher sob partição NATS:** A jornada com falha transitória do broker apresentou a maior duração E2E (198ms). Evidência: journey-3-transient-nats-failure-recovery.json.

### Gaps de cobertura

- `[GAP]` **Ausência de baseline histórico persistido:** Não há repositório temporal de métricas para calcular desvio padrão entre commits. Evidência: docs/08-synthetic-journeys.md.

### Testes recomendados

- `[GAP]` **Jornada combinada de falha simultânea de publisher e consumer:** Validar idempotência e integridade quando ambas as pontas sofrem degradação concorrente. Evidência: CTRL-JOURNEY-BROKER-RECOVERY-001; CTRL-JOURNEY-CONSUMER-REDELIVERY-001.
```

## Como Executar Localmente

```bash
# Executa a análise consultiva de jornadas sintéticas (fallback seguro sem API key)
npm run ai:journey-advisory

# Com chave OpenAI configurada no ambiente
export OPENAI_API_KEY="sk-..."
npm run ai:journey-advisory
```

## Limitações Conscientes

- [LAB] Este laboratório não inclui repositório histórico persistente de métricas (Time Series DB);
- Análise de tendências ocorre somente se houver múltiplos registros de uma jornada na execução atual;
- A IA não possui acesso a credenciais, tokens, logs brutos completos nem ao código fora do diff;
- A saída é estritamente consultiva e não bloqueia nem altera status de testes no Quality Gate.
