> **[LAB] Módulos Consultivos de Inteligência Artificial — AI-01 a AI-07**  
> *Visão integrada dos 7 módulos consultivos da QE Intelligence Layer.*

---

## Mapeamento dos 7 Módulos

| Módulo | Foco Técnico | Entrada Principal | Saída Consultiva |
| :--- | :--- | :--- | :--- |
| **AI-01: Impact Analysis** | Análise de impacto de PRs | Git diff + OpenAPI + Riscos | Riscos impactados, controles afetados e perguntas para code review. |
| **AI-02: Failure Intelligence** | Diagnóstico de falhas de teste | Relatórios de falhas de integração/resiliência | Causa raiz provável, componentes envolvidos e recomendações técnicas. |
| **AI-03: Telemetry Intelligence** | Análise de traces e métricas | Spans OpenTelemetry + Métricas NATS | Detecção de spans ausentes, gargalos de filas e anomalias de latência. |
| **AI-04: Journey Intelligence** | Conformidade de jornadas de usuário | Evidências das 4 jornadas E2E | Avaliação de cumprimento de SLA sintético e integridade do fluxo. |
| **AI-05: Scorecard Advisory** | Síntese executiva multidimensional | Scorecard determinístico (`current.json`) | Parecer narrativo em PT-BR para diretoria com divisão clara de fatos. |
| **AI-06: Security Intelligence** | Triagem consultiva de segurança | Findings consolidados dos 4 scanners | Priorização de correção, análise de falsos positivos e postura preventiva. |
| **AI-07: Trend Intelligence** | Interpretação de tendências históricas | `history.json` + `trends.json` | Explicação de tendências de regressão ou evolução em linguagem natural. |

---

## Garantia de Fallback em Toda a Camada

```text
                 Execução de Automação de IA
                             │
                             ▼
              Chave OPENAI_API_KEY presente?
                 ├── NÃO ──> Retorna AI_*_UNAVAILABLE (Sem erro em CI)
                 └── SIM
                      │
                      ▼
               Chamada ao Modelo LLM
                      │
                      ├── Timeout / Falha HTTP ──> Retorna AI_*_UNAVAILABLE
                      └── Resposta Recebida
                              │
                              ▼
                   Validação de Schema Zod
                      ├── Inválida ──> Retorna AI_*_UNAVAILABLE
                      └── Válida ────> Relatório Consultivo Disponível
```
