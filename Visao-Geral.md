## O problema

Um laboratório de testes pode acumular ferramentas sem esclarecer qual risco está sendo reduzido ou qual evidência sustenta uma decisão.

## A proposta

[LAB] Este projeto usa um Cloud Control Plane fictício para exercitar uma abordagem simples:

**Risco -> Controle -> Evidência -> Decisão**

## O que existe hoje

| Laboratório | Pergunta respondida | Entrega |
|---|---|---|
| [LAB-01](LAB-01-Charter-e-Hipoteses) | Como estudar um domínio público sem transformar hipótese em fato? | Charter, mapa público e Assumption Register |
| [LAB-02](LAB-02-Cloud-Control-Plane) | Qual sistema pequeno permite exercitar riscos reais de APIs Cloud? | OpenAPI 3.1 e mock local executável |
| [LAB-03](LAB-03-API-e-Contrato) | Quais controles produzem sinal útil com pouca manutenção? | Testes Playwright de API e contrato |
| [LAB-04](LAB-04-Idempotencia-e-Retry) | Como impedir que retries legítimos dupliquem provisionamentos assíncronos? | Semântica idempotente, mapa de riscos e controles de integração |
| [LAB-05](LAB-05-Outbox-e-NATS) | Como garantir consistência transacional e entrega desacoplada em mensageria? | PostgreSQL, Transactional Outbox, NATS JetStream e consumer idempotente |
| [LAB-06](LAB-06-Resiliencia-e-Recuperacao-Distribuida) | Como provar resiliência sob falhas distribuídas reais sem frameworks pesados? | Toxiproxy, falhas controladas no pipeline Outbox/NATS, invariantes e evidências JSON |
| [LAB-07](LAB-07-Observability-and-Telemetry) | Como diagnosticar falhas assíncronas e quebras de contexto com traces e métricas? | OpenTelemetry, 6 spans correlacionados, propagação W3C, métricas QE, OTel Collector e Jaeger |
| [LAB-08](LAB-08-Synthetic-and-End-to-End-Journeys) | Como validar o ciclo de vida assíncrono completo e SLAs sintéticos com jornadas sintéticas? | 4 jornadas automatizadas E2E, SLAs sintéticos, rastreabilidade ponta a ponta e evidências JSON |
| [LAB-09](LAB-09-Performance-and-Baseline) | Como avaliar capacidade, concorrência e regressão determinística contra baseline? | Scripts k6, corrida idempotente, baseline versionado, comparador 20% e evidências JSON |
| [LAB-10](LAB-10-Security-Quality-Pack) | Como transformar sinais básicos de segurança em controles e evidências reproduzíveis? | TruffleHog, npm audit, Semgrep, ZAP passivo, testes de API e Security Status determinístico |
| [AI-01](AI-01-QE-Intelligence-Layer) | Como usar LLM para ampliar a revisão sem entregar a ela a decisão de qualidade? | Provider substituível, JSON validado, contexto mínimo e fallback não bloqueante |
| [AI-02](AI-02-Failure-Intelligence) | Como avaliar a degradação e recuperação distribuída com IA sem dar a ela poder de gate? | Ingestão de evidências JSON do LAB-06, métricas determinísticas, análise de consistência e guardrails |
| [AI-03](AI-03-Telemetry-and-Trace-Intelligence) | Como correlacionar traces distribuídos e métricas sem alucinar causa raiz? | Ingestão de traces/métricas do LAB-07, correlação determinística, classificação rígida OBSERVED/INFERRED/GAP e guardrails |
| [AI-04](AI-04-Journey-Intelligence) | Como avaliar a conformidade de jornadas sintéticas e SLAs com IA sem autoridade de release? | Ingestão de jornadas do LAB-08, correlação com telemetria/resiliência, classificação rígida e identificação de gargalos |
| [AI-05](AI-05-Executive-Quality-Scorecard) | Como converter evidências heterogêneas em uma leitura executiva sem entregar a decisão à IA? | JSON determinístico e scorecard executivo em PT-BR no Markdown, HTML e PDF, com comparação pontual e advisory opcional |
| [AI-06](AI-06-Security-Intelligence) | Como transformar findings determinísticos em prioridades úteis sem usar IA como scanner ou gate? | Métricas TypeScript, correlação rastreável, Structured Outputs, guardrails e fallback não bloqueante |
| [AI-07](AI-07-Trend-and-Regression-Intelligence) | Como contextualizar e explicar a evolução temporal da qualidade sem permitir que a IA invente ou recalcule tendências? | Ingestão de history.json e trends.json do LAB-11, correlação pré-LLM, Structured Outputs Zod e fallback seguro |

## Limites

- [LAB] O projeto é pessoal, público e não oficial.
- [LAB] O mock não reproduz produto interno da TOTVS.
- [VALIDAR] Arquitetura, contratos, processos e Quality Gates reais somente podem ser conhecidos em contexto autorizado após onboarding.
- [LAB] Kubernetes, cluster NATS, Dead Letter Queue avançada, testes de estresse volumétrico extremo, IAM, pentest e DAST ativo permanecem fora deste checkpoint.

Checkpoint atual: [LAB-12 — Final Executive & Portfolio Pack](Checkpoint-LAB-12).
