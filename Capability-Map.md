> **[LAB] Mapa de Capacidades de Engenharia de Qualidade (QE)**  
> *Matriz técnica das 12 capacidades demonstradas com controles executáveis e evidências.*

---

## Matriz das 12 Capabilities

| ID | Capacidade | Risco Mitigado | Controle Executável | Evidência Principal |
| :--- | :--- | :--- | :--- | :--- |
| **CAP-01** | Governança de Contratos OpenAPI | `RISK-API-001` (Breaking Changes) | `CTRL-CONTRACT-001` (Ajv + SwaggerParser) | `evidence/test-results/contract.json` |
| **CAP-02** | Idempotência & Concorrência | `RISK-API-005` (Cobrança Duplicada) | `CTRL-IDEMPOTENCY-001` (Replay) | `evidence/test-results/api.json` |
| **CAP-03** | Transactional Outbox Pattern | `RISK-OUTBOX-001` (Perda de Eventos) | `CTRL-OUTBOX-ATOMIC-001` (ACID) | `evidence/test-results/unit.json` |
| **CAP-04** | Testes de Propriedades (PBT) | `RISK-SEC-005` (Payloads Malformados) | `CTRL-REQUEST-001` (`fast-check`) | `evidence/test-results/unit.json` |
| **CAP-05** | Observabilidade Distribuída | `RISK-OBS-001` (Spans Quebrados) | `CTRL-OBS-TRACE-TREE-001` (OTel) | `evidence/observability/trace-summary.json` |
| **CAP-06** | Telemetria de Falhas em Mensageria | `RISK-OBS-004` (Gargalo Silencioso) | `CTRL-OBS-NATS-ERROR-VISIBILITY-001` | `evidence/observability/trace-summary.json` |
| **CAP-07** | Resiliência a Caos & Partições | `RISK-RES-001` (Queda de Broker) | `CTRL-RES-NATS-OUTAGE-001` (Toxiproxy) | `evidence/resiliency/resilience-summary.json` |
| **CAP-08** | Jornadas Sintéticas E2E | `RISK-JOURNEY-001` (Quebra de SLA) | `CTRL-JOURNEY-PROVISIONING-001` | `evidence/test-results/journey.json` |
| **CAP-09** | Baseline de Performance | `RISK-PERF-001` (Regressão de Latência) | `CTRL-PERF-LATENCY-001` (k6) | `evidence/performance/baseline.json` |
| **CAP-10** | Segurança Shift-Left & DAST | `RISK-SEC-001` (Vazamento de Chaves) | `CTRL-SEC-SECRET-001` (TruffleHog/npm audit/Semgrep/ZAP) | `evidence/security/summary.json` |
| **CAP-11** | Scorecard Executivo A4 | N/A (Desalinhamento Executivo) | `CTRL-SCORECARD-GATE-001` | `evidence/scorecard/executive-scorecard.html` |
| **CAP-12** | Histórico de Qualidade & IA | N/A (Acúmulo de Dívida Técnica) | `CTRL-HISTORY-TREND-001` (LAB-11) | `evidence/history/trends.json` |
