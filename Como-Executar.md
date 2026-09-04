# Como Executar

## Pré-requisitos

- Node.js 22 ou superior;
- npm;
- Docker com Docker Compose;
- porta local `4010` disponível, salvo configuração diferente.

Os testes usam o cliente HTTP do Playwright e não exigem navegador.

## Validação completa

```bash
git clone https://github.com/carlosesmoreira07/totvs-cloud-qe-lab.git
cd totvs-cloud-qe-lab
npm ci
docker compose -f infra/docker-compose.yml up -d --wait
npm run verify
```

O comando executa typecheck, build, validação OpenAPI, testes unitários, testes de API, contrato e testes de integração.

## Mock manual

```bash
npm run dev
curl http://127.0.0.1:4010/health
```

## Suítes isoladas

```bash
# Controles comportamentais de API HTTP
npm run test:api

# Controles de conformidade com OpenAPI
npm run test:contract

# Controles de integração Outbox e NATS JetStream (LAB-05)
npm run test:integration

# Validação do contrato OpenAPI
npm run validate:openapi
```

Para repetir somente os controles de integração Outbox/NATS:

```bash
npx playwright test tests/integration/outbox-nats.spec.ts
```

## Infraestrutura local

```bash
# Subir infraestrutura
docker compose -f infra/docker-compose.yml up -d --wait

# Derrubar infraestrutura
docker compose -f infra/docker-compose.yml down -v
```

## Contexto consultivo de impacto

```bash
npm run impact:context
```

[LAB] Esse comando não decide qualidade: apenas identifica superfícies alteradas, controles candidatos e perguntas para revisão humana.
