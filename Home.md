# TOTVS Cloud QE Lab

> [LAB] Laboratório pessoal, público e não oficial de Quality Engineering aplicado a Cloud. Não representa arquitetura, processos, dados ou decisões da TOTVS.

O projeto transforma riscos em controles executáveis, evidências observáveis e decisões objetivas:

**Risco → Controle → Evidência → Decisão**

## Entenda em poucos minutos

1. [Visão Geral](Visao-Geral): propósito, limites e mapa da entrega.
2. [LAB-01 — Charter e Hipóteses](LAB-01-Charter-e-Hipoteses): base documental e proteção contra suposições.
3. [LAB-02 — Cloud Control Plane](LAB-02-Cloud-Control-Plane): contrato OpenAPI e mock fictício.
4. [LAB-03 — API e Contrato](LAB-03-API-e-Contrato): riscos protegidos pela suíte Playwright.
5. [LAB-04 — Idempotência e Retry](LAB-04-Idempotencia-e-Retry): proteção contra duplicidade em retries de APIs assíncronas.
6. [Como Executar](Como-Executar): instalação e validação local.

## Checkpoint atual

- Laboratórios: [commit e58c854](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/e58c854d57033ab9925e11e7313e0eab8bc0f937)
- Branch: [master](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Resultado: [Quality Gate aprovado](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/actions/runs/33831985735), com OpenAPI válida, build, typecheck e 10 testes aprovados.
- Escopo: LAB-01 a LAB-04.
- Registro atual: [Checkpoint LAB-04](Checkpoint-LAB-04).
- Histórico: [Checkpoint LAB-01 a LAB-03](Checkpoint-LAB-01-a-LAB-03).

## Classificação das informações

- [PUB]: informação pública confirmada e citada;
- [VAGA]: informação explicitamente publicada na vaga;
- [LAB]: decisão exclusiva deste laboratório;
- [VALIDAR]: hipótese para validação após onboarding.

## Limites conscientes

[LAB] Não há integração com ambientes reais, Jira, dashboards, performance, segurança, NATS ou Outbox. IA é apenas assistiva e nunca funciona como Quality Gate.

Consulte o [repositório principal](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab) para código e documentação versionada.
