> [LAB] Controles Playwright de API e conformidade com o contrato OpenAPI.

## Objetivo

[LAB] Criar uma suíte curta que detecte falhas relevantes com diagnóstico claro, sem perseguir volume de testes.

## Riscos e controles

| Risco | Controle |
|---|---|
| criação aceita sem recurso consultável | acompanhar a operação e consultar a instância final |
| payload inválido iniciar processamento | exigir `400` e detalhes dos campos inválidos |
| ausência de recurso ser ambígua | exigir `404` e erro estruturado |
| perda de rastreabilidade | preservar correlation ID e gerar request ID único |
| retry duplicar recurso | repetir chave e payload e comparar operação/recurso |
| contrato inválido ou resposta divergente | validar OpenAPI e corpos reais com os schemas publicados |

## Entregas

- [Testes de API](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master/tests/api)
- [Testes de contrato](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master/tests/contract)
- [Quality Gate mínimo](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/.github/workflows/quality-gate.yml)

## Evidência do checkpoint

[LAB] Typecheck, build e validação OpenAPI aprovados. A suíte executou **7 testes com 7 aprovações** contra o mock compilado.

Cada teste registra annotations `risk` e `control`, mantendo explícita a razão de existir do controle.

Veja o [checkpoint completo](Checkpoint-LAB-01-a-LAB-03).

