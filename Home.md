> [LAB] Laboratório pessoal, público e não oficial de Quality Engineering aplicado a Cloud. Não representa arquitetura, processos, dados ou decisões da TOTVS.

O projeto transforma riscos em controles executáveis, evidências observáveis e decisões objetivas:

**Risco -> Controle -> Evidência -> Decisão**

## Entenda em poucos minutos

1. [Visão Geral](Visao-Geral): propósito, limites e mapa da entrega.
2. [LAB-01 — Charter e Hipóteses](LAB-01-Charter-e-Hipoteses): base documental e proteção contra suposições.
3. [LAB-02 — Cloud Control Plane](LAB-02-Cloud-Control-Plane): contrato OpenAPI e mock fictício.
4. [LAB-03 — API e Contrato](LAB-03-API-e-Contrato): riscos protegidos pela suíte Playwright.
5. [LAB-04 — Idempotência e Retry](LAB-04-Idempotencia-e-Retry): proteção contra duplicidade em retries de APIs assíncronas.
6. [LAB-05 — Outbox e NATS](LAB-05-Outbox-e-NATS): consistência transacional, Transactional Outbox e NATS JetStream.
7. [LAB-06 — Resiliência e Recuperação](LAB-06-Resiliencia-e-Recuperacao-Distribuida): Distributed Failure & Recovery Pack com Toxiproxy, consistência sob partição e evidências diagnósticas em JSON.
8. [LAB-07 — Observability & Telemetry](LAB-07-Observability-and-Telemetry): observabilidade distribuída com OpenTelemetry cobrindo os 6 spans do ciclo assíncrono, métricas de QE e rastreabilidade W3C.
9. [LAB-08 — Jornadas Sintéticas E2E](LAB-08-Synthetic-and-End-to-End-Journeys): validação contínua de ponta a ponta do ciclo assíncrono completo, tolerância a falhas, convergência atômica e SLAs sintéticos de referência.
10. [LAB-09 — Performance & Baseline](LAB-09-Performance-and-Baseline): testes de capacidade, latência sob concorrência, corrida idempotente e detecção determinística de regressão contra baseline.
11. [LAB-10 — Security Quality Pack](LAB-10-Security-Quality-Pack): controles determinísticos de secrets, dependências, SAST, DAST passivo e segurança da API local.
12. [LAB-11 — Historical Quality Trends](LAB-11-Historical-Quality-Trends): análise determinística de tendências históricas de qualidade com separação estrita de comparação pontual e série de múltiplos checkpoints.
13. [AI-01 — QE Intelligence Layer](AI-01-QE-Intelligence-Layer): análise consultiva de mudanças, sem poder de gate.
15. [AI-02 — Failure Intelligence](AI-02-Failure-Intelligence): Failure Intelligence consultivo correlacionando métricas determinísticas e evidências de resiliência distribuída do LAB-06.
16. [AI-03 — Telemetry & Trace Intelligence](AI-03-Telemetry-and-Trace-Intelligence): análise consultiva de rastros distribuídos, métricas agregadas e gaps de observabilidade com classificações explícitas `[OBSERVED]`, `[INFERRED]` e `[GAP]`.
17. [AI-04 — Journey Intelligence](AI-04-Journey-Intelligence): análise consultiva de jornadas sintéticas completas, conformidade de SLA sintético, correlação com telemetria/resiliência e detecção de gargalos.
18. [AI-05 — Executive Quality Scorecard](AI-05-Executive-Quality-Scorecard): síntese determinística em JSON e leitura executiva em PT-BR no Markdown, HTML e PDF, com advisory opcional.
19. [AI-06 — Security Intelligence](AI-06-Security-Intelligence): priorização consultiva de findings determinísticos de segurança, com contexto mínimo, saída estruturada e decisão humana.
20. [AI-07 — Trend & Regression Intelligence](AI-07-Trend-and-Regression-Intelligence): análise consultiva de tendências históricas determinísticas, detecção de regressão e perguntas estruturadas sem recálculo pela LLM.
21. [Como Executar](Como-Executar): instalação e validação local.

## Checkpoint atual

- Entrega atual: [commit 5c792e7](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/5c792e7c0b9487c9fe106c59b2aa9d91fbb60fa3)
- Branch: [master](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Resultado: Quality Gate local aprovado com OpenAPI 3.1 válida, build, typecheck, 129 testes unitários e 46 controles Playwright aprovados (Total: 175 testes). O laboratório atinge o status formal de **LAB SCOPE COMPLETE**, consolidando 12 capacidades de Quality Engineering e 7 módulos de IA consultiva governada.
- Escopo: **LAB SCOPE COMPLETE** (LAB-01 a LAB-12 e AI-01 a AI-07 finalizados).
- Registro atual: [Checkpoint LAB-12](Checkpoint-LAB-12).
- Histórico: [Checkpoint AI-07](Checkpoint-AI-07), [Checkpoint LAB-11](Checkpoint-LAB-11), [Checkpoint AI-06](Checkpoint-AI-06), [Checkpoint LAB-10](Checkpoint-LAB-10), [Checkpoint AI-05](Checkpoint-AI-05), [Checkpoint LAB-09](Checkpoint-LAB-09), [Checkpoint AI-04](Checkpoint-AI-04), [Checkpoint LAB-08](Checkpoint-LAB-08), [Checkpoint AI-03](Checkpoint-AI-03), [Checkpoint LAB-07](Checkpoint-LAB-07), [Checkpoint AI-02](Checkpoint-AI-02), [Checkpoint LAB-06](Checkpoint-LAB-06), [Checkpoint LAB-05](Checkpoint-LAB-05), [Checkpoint AI-01](Checkpoint-AI-01), [Checkpoint LAB-04](Checkpoint-LAB-04) e [Checkpoint LAB-01 a LAB-03](Checkpoint-LAB-01-a-LAB-03).

## Classificação das informações

- [PUB]: informação pública confirmada e citada;
- [VAGA]: informação explicitamente publicada na vaga;
- [LAB]: decisão exclusiva deste laboratório;
- [VALIDAR]: hipótese para validação após onboarding.

## Limites conscientes

[LAB] Não há integração com ambientes reais da TOTVS, Kubernetes, pentest, IAM, DAST ativo, testes de estresse volumétrico, repositório histórico de métricas ou DLQ. A Security Intelligence não detecta vulnerabilidades e a IA é apenas assistiva, nunca Quality Gate.

Consulte o [repositório principal](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab) para código e documentação versionada.
