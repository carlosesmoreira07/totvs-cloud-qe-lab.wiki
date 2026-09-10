> **[LAB] Arquitetura Consolidada do Sistema e Esteira de Qualidade**  
> *Visão estrutural dos componentes sob teste, malha de testes e governança de release.*

---

## O que é?

É o desenho arquitetural do laboratório, cobrindo o sistema distribuído fictício (Cloud Control Plane) e a infraestrutura de automação, telemetria e governança de qualidade.

## Por que existe?

Para oferecer uma visão transparente e compreensível de como a requisição transita entre APIs síncronas, persistência relacional, workers e mensageria assíncrona, e onde cada camada de controle de qualidade atua.

## Qual risco resolve?

Resolve o risco de arquiteturas opacas (*black box*), onde falhas em componentes intermediários (como mensageria ou workers) não possuem observabilidade nem testes de isolamento de falhas.

## Onde se encaixa?

É a espinha dorsal de todo o repositório, servindo de mapa para desenvolvedores, arquitetos e lideranças de engenharia.

---

## Diagrama Ponta a Ponta

```text
+-------------------------------------------------------------------------------------------------------------+
|                                             SISTEMA SOB TESTE                                               |
|                                                                                                             |
|    [ 1. API ]                                                                                               |
|         | (POST /v1/instances com Idempotency-Key e Correlation-ID)                                         |
|         v (transação ACID atômica)                                                                          |
|    [ 2. PostgreSQL ] ----------------------------+                                                          |
|         | (estado inicial da instância)          | (registro outbox PENDING)                                |
|         v                                        v                                                          |
|    [ Instâncias ]                       [ 3. Outbox Table ]                                                 |
|                                                  |                                                          |
|                                                  v (polling seguro SKIP LOCKED)                             |
|                                         [ Outbox Publisher ]                                                |
|                                                  |                                                          |
|                                                  v (publish confiável com deduplicação)                     |
|                                         [ 4. NATS JetStream ]                                               |
|                                                  |                                                          |
|                                                  v (at-least-once durable stream)                           |
|                                         [ 5. Consumer Idempotente ]                                         |
|                                                  |                                                          |
|                                                  v (transição final SUCCEEDED e processed_events)           |
|                                         [ Instância RUNNING ]                                               |
+--------------------------------------------------+----------------------------------------------------------+
                                                   |
                                                   v
+-------------------------------------------------------------------------------------------------------------+
|                                            MALHA DE QUALIDADE                                               |
|                                                                                                             |
|    [ 6. Observability ]    [ 7. Journeys ]       [ 8. Performance ]    [ 9. Security ]                      |
|    - 6 spans OpenTelemetry - 4 jornadas E2E      - k6 concorrência     - TruffleHog (secrets)               |
|    - Rastreamento W3C      - SLAs sintéticos     - Baseline 20%        - npm audit (deps)                   |
|    - OTel Collector/Jaeger - Retries/Redelivery  - Corrida idempotente - Semgrep (SAST)                     |
|    - Métricas QE           - Validação atômica   - Latência p95/p99    - OWASP ZAP (DAST)                   |
+--------------------------------------------------+----------------------------------------------------------+
                                                   |
                                                   v
+-------------------------------------------------------------------------------------------------------------+
|                                    SÍNTESE, HISTÓRICO E GOVERNANÇA                                          |
|                                                                                                             |
|    [ 10. Evidências Normalizadas ]                                                                          |
|    - Arquivos JSON estruturados (evidence/history, journeys, performance, resiliency, security)             |
|         |                                                                                                   |
|         v                                                                                                   |
|    [ 11. Scorecard Executivo ]                                                                              |
|    - 9 dimensões avaliadas deterministicamente (GREEN / YELLOW / RED / UNKNOWN)                             |
|    - Série temporal baseada em checkpoints versionados (>= 3 snapshots para tendência)                      |
|    - Publicação em JSON, Markdown executivo, HTML A4 landscape e PDF executivo de 2 páginas                 |
|         |                                                                                                   |
|         v                                                                                                   |
|    [ 12. QE Intelligence Layer ]                                                                            |
|    - Análises consultivas de impacto, falhas, telemetria, jornadas, segurança e regressões (AI-01 a AI-07)  |
|    - Structured Outputs (Zod), classificação OBSERVED / INFERRED / GAP e guardrails estritos anti-alucinação|
|         |                                                                                                   |
|         v                                                                                                   |
|    [ 13. Decisão Humana ]                                                                                   |
|    - Quality Gate determinístico com bloqueio objetivo em CI                                                |
|    - Revisão e autoridade de release 100% humana (Risco -> Controle -> Evidência -> Decisão humana)         |
+-------------------------------------------------------------------------------------------------------------+
```
