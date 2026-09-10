> **[LAB] Guia de Execução Local da Suíte Completa**  
> *Passo a passo para reproduzir 100% das validações e gerar evidências frescas.*

---

## Pré-requisitos
- Node.js 22+ LTS e npm
- Docker e Docker Compose

---

## Execução em 3 Passos

```bash
# 1. Instalar dependências
npm ci

# 2. Subir infraestrutura completa (PostgreSQL, NATS JetStream, Toxiproxy, OTel Collector, Jaeger)
docker compose -f infra/docker-compose.yml up -d --wait

# 3. Executar validação determinística completa
npm run verify
```

---

## Comandos Individuais da Suíte

```bash
npm run typecheck            # Verificação estrita de tipagem TypeScript
npm run build                # Compilação da aplicação e workers
npm run validate:openapi     # Validação sintática e referencial do OpenAPI 3.1
npm run test:unit            # 130 testes unitários e testes baseados em propriedades (PBT)
npm run test:api             # Testes de API, idempotência e concorrência (Playwright)
npm run test:contract        # Testes de contrato OpenAPI contra o mock de referência
npm run test:security        # Testes comportamentais defensivos de API
npm run test:performance     # Execução de carga k6 contra baseline versionado
npm run test:journeys        # Validação das 4 jornadas sintéticas E2E
npm run test:resiliency      # Injeção de caos e partição com Toxiproxy
npm run test:observability   # Rastreabilidade distribuída e spans W3C
```

---

## Geração do Scorecard e Histórico

```bash
npm run history:build        # Processa checkpoints e consolida tendências históricas
npm run scorecard            # Gera o Executive Scorecard em JSON, Markdown, HTML e PDF
```
