# TOTVS Cloud QE Lab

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
8. [AI-01 — QE Intelligence Layer](AI-01-QE-Intelligence-Layer): análise consultiva de mudanças, sem poder de gate.
9. [AI-02 — Failure Intelligence](AI-02-Failure-Intelligence): Failure Intelligence consultivo correlacionando métricas determinísticas e evidências de resiliência distribuída do LAB-06.
10. [Como Executar](Como-Executar): instalação e validação local.

## Checkpoint atual

- Entrega atual: [commit 554d083](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/554d083)
- Branch: [master](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Resultado: Quality Gate aprovado, com OpenAPI válida, build, typecheck, 22 testes unitários e 23 controles Playwright aprovados (Total: 45 testes).
- Escopo: LAB-01 a LAB-06 e AI-01 a AI-02.
- Registro atual: [Checkpoint AI-02](Checkpoint-AI-02).
- Histórico: [Checkpoint LAB-06](Checkpoint-LAB-06), [Checkpoint LAB-05](Checkpoint-LAB-05), [Checkpoint AI-01](Checkpoint-AI-01), [Checkpoint LAB-04](Checkpoint-LAB-04) e [Checkpoint LAB-01 a LAB-03](Checkpoint-LAB-01-a-LAB-03).

## Classificação das informações

- [PUB]: informação pública confirmada e citada;
- [VAGA]: informação explicitamente publicada na vaga;
- [LAB]: decisão exclusiva deste laboratório;
- [VALIDAR]: hipótese para validação após onboarding.

## Limites conscientes

[LAB] Não há integração com ambientes reais da TOTVS, Kubernetes, observabilidade avançada, DLQ ou segurança de produção. IA é apenas assistiva e nunca funciona como Quality Gate.

Consulte o [repositório principal](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab) para código e documentação versionada.
