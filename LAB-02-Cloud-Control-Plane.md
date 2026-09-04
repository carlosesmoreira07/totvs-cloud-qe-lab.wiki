> [LAB] Contrato OpenAPI 3.1 e mock local executável de um Cloud Control Plane fictício.

## Objetivo

[LAB] Disponibilizar um sistema sob teste pequeno, executável e extensível para estudos de APIs Cloud.

## Riscos tratados pelo desenho

- solicitações duplicadas criarem mais de um recurso;
- operações assíncronas não poderem ser acompanhadas;
- falhas não possuírem identificação suficiente para diagnóstico;
- implementação e contrato divergirem.

## Entregas

- [OpenAPI 3.1 versionada](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/specs/openapi/cloud-control-plane.yaml)
- [Mock TypeScript](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master/apps/control-plane-mock)

Endpoints do MVP:

| Método | Endpoint | Papel |
|---|---|---|
| `GET` | `/health` | saúde do mock |
| `POST` | `/v1/instances` | solicitação idempotente de provisionamento |
| `GET` | `/v1/instances/{id}` | consulta da instância |
| `GET` | `/v1/operations/{id}` | acompanhamento da operação assíncrona |

## Decisões conscientes

- [LAB] Estado somente em memória e atraso curto de provisionamento.
- [LAB] `Idempotency-Key`, `X-Correlation-Id` e `X-Request-Id` pertencem ao contrato fictício.
- [LAB] Nenhuma integração com infraestrutura, conta ou produto real.

Próximo passo: [LAB-03 — API e Contrato](LAB-03-API-e-Contrato).

