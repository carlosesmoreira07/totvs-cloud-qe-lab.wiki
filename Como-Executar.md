# Como Executar

## Pré-requisitos

- Node.js 22 ou superior;
- npm;
- porta local `4010` disponível, salvo configuração diferente.

Os testes usam o cliente HTTP do Playwright e não exigem navegador.

## Validação completa

```bash
git clone https://github.com/carlosesmoreira07/totvs-cloud-qe-lab.git
cd totvs-cloud-qe-lab
npm ci
npm run verify
```

O comando executa typecheck, build, validação OpenAPI e testes.

## Mock manual

```bash
npm run dev
curl http://127.0.0.1:4010/health
```

## Suítes isoladas

```bash
npm run test:api
npm run test:contract
npm run validate:openapi
```

Para repetir somente os controles de idempotência:

```bash
npx playwright test tests/api/idempotency.spec.ts
```

## Contexto consultivo de impacto

```bash
npm run impact:context
```

[LAB] Esse comando não decide qualidade: apenas identifica superfícies alteradas, controles candidatos e perguntas para revisão humana.
