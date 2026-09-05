> [LAB] Guia de execução rápida e reproduzível para o ambiente local de testes e infraestrutura.

## Pré-requisitos

- Node.js 22 ou superior;
- npm;
- Docker com Docker Compose;
- acesso para obter as imagens versionadas de TruffleHog, Semgrep e OWASP ZAP na primeira execução do pack de segurança;
- portas locais `4010` (API mock), `5432` (PostgreSQL), `4222` (NATS JetStream), `8474` e `4223` (Toxiproxy), `4317` e `4318` (OTel Collector) e `16686` (Jaeger UI) disponíveis.

Os testes usam o cliente HTTP do Playwright e não exigem navegador.

## Validação completa

```bash
git clone https://github.com/carlosesmoreira07/totvs-cloud-qe-lab.git
cd totvs-cloud-qe-lab
npm ci
docker compose -f infra/docker-compose.yml up -d --wait
npm run verify
```

O comando executa typecheck, build, validação OpenAPI, 103 testes unitários e 46 controles Playwright de API, contrato, integração, resiliência, observabilidade, jornadas, performance e segurança (Total: 149 testes).

## Mock manual

```bash
npm run dev
curl http://127.0.0.1:4010/health
```

## Suítes isoladas

```bash
# Controles Playwright de segurança da API local (LAB-10)
npm run test:security

# TruffleHog, npm audit, Semgrep e OWASP ZAP passivo (LAB-10)
npm run security:scan

# Testes de performance completos com k6 e comparador (LAB-09)
npm run test:performance

# Testes de performance rápidos em modo smoke (LAB-09)
npm run test:performance:smoke

# Controles Playwright de performance e capacidade (LAB-09)
npx playwright test tests/performance

# Jornadas sintéticas ponta a ponta e SLAs (LAB-08)
npm run test:journeys

# Controles de observabilidade e telemetria (LAB-07)
npm run test:observability

# Controles de resiliência distribuída e recuperação (LAB-06)
npm run test:resiliency

# Controles de integração Outbox e NATS JetStream (LAB-05)
npm run test:integration

# Controles comportamentais de API HTTP
npm run test:api

# Controles de conformidade com OpenAPI
npm run test:contract

# Validação do contrato OpenAPI
npm run validate:openapi

# Testes unitários, incluindo normalização e regras do pack de segurança
npm run test:unit
```

Evidências normalizadas do LAB-10: [`summary.json`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/security/summary.json) e [`findings.json`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/security/findings.json). O DAST é passivo e aponta somente para o mock local.

## Visualização local de traces (Jaeger)

```bash
# Acessar a interface Web do Jaeger após subir o Docker Compose
http://localhost:16686
```

## QE Intelligence Layer (IA assistiva)

```bash
# Executar AI advisory consultivo de PR
npm run ai:advisory

# Executar AI Failure Intelligence consultivo sobre evidências do LAB-06
npm run ai:failure-advisory

# Executar AI Telemetry Intelligence consultivo sobre traces e métricas do LAB-07
npm run ai:telemetry-advisory

# Executar AI Journey Intelligence consultivo sobre jornadas e SLAs do LAB-08
npm run ai:journey-advisory

# Gerar scorecard determinístico em JSON, Markdown, HTML e PDF
npm run scorecard

# Interpretar o scorecard com IA consultiva; sem chave usa fallback seguro
npm run ai:scorecard

# Interpretar findings determinísticos do LAB-10; sem chave usa fallback seguro
npm run ai:security-advisory
```

Artefatos: [`current.json`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/current.json), [`executive-summary.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/executive-summary.md), [`executive-scorecard.html`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/executive-scorecard.html) e [`executive-scorecard.pdf`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/evidence/scorecard/executive-scorecard.pdf). O JSON preserva os códigos determinísticos; os outros três formatos apresentam a leitura executiva em PT-BR.
