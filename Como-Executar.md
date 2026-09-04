# Como Executar

## Pré-requisitos

- Node.js 22 ou superior;
- npm;
- Docker com Docker Compose;
- portas locais `4010` (API mock), `5432` (PostgreSQL), `4222` (NATS JetStream), `8474` e `4223` (Toxiproxy) disponíveis.

Os testes usam o cliente HTTP do Playwright e não exigem navegador.

## Validação completa

```bash
git clone https://github.com/carlosesmoreira07/totvs-cloud-qe-lab.git
cd totvs-cloud-qe-lab
npm ci
docker compose -f infra/docker-compose.yml up -d --wait
npm run verify
```

O comando executa typecheck, build, validação OpenAPI, testes unitários, testes de API, contrato, integração e resiliência distribuída.

## Mock manual

```bash
npm run dev
curl http://127.0.0.1:4010/health
```

## Suítes isoladas

```bash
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
```

Para repetir somente a suíte de resiliência distribuída:

```bash
npx playwright test tests/resiliency/failure-recovery.spec.ts
```

## Infraestrutura local

```bash
# Subir infraestrutura (PostgreSQL, NATS JetStream e Toxiproxy)
docker compose -f infra/docker-compose.yml up -d --wait

# Verificar saúde e proxies configurados
curl http://127.0.0.1:8222/healthz
curl http://127.0.0.1:8474/proxies

# Derrubar infraestrutura
docker compose -f infra/docker-compose.yml down -v
```

## Contexto consultivo de impacto

```bash
npm run impact:context
```

[LAB] Esse comando não decide qualidade: apenas identifica superfícies alteradas, controles candidatos e perguntas para revisão humana.
