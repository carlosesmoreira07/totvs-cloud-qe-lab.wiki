> [LAB] Semântica de concorrência, retries sequenciais e prevenção de duplicidade no provisionamento assíncrono.

## Objetivo

[LAB] Reduzir o risco de que uma repetição legítima, causada por timeout ou retry, crie instâncias ou operações duplicadas em uma API assíncrona.

## Comportamento escolhido

| Cenário | Resultado |
|---|---|
| mesma chave e mesmo payload | `202`; reutiliza a operação e a instância, sem duplicidade |
| mesma chave e payload diferente | `409 IDEMPOTENCY_CONFLICT`; preserva a criação original |
| retry após a operação concluir | retorna a mesma operação em seu estado atual e a mesma instância |
| requisições concorrentes com a mesma chave | uma criação original e replays do mesmo par operação/instância |

Cada tentativa ecoa seu `X-Correlation-Id` e recebe um `X-Request-Id` único. O campo `Operation.correlationId` preserva a correlação da criação original. O header `Idempotency-Replayed` distingue criação (`false`) de repetição (`true`).

## Risco, controle, evidência e decisão

| Risco | Controle | Evidência | Decisão |
|---|---|---|---|
| retry criar recursos duplicados | repetir chave e payload sequencialmente | mesmos IDs de operação e instância | aprovar somente sem duplicidade |
| payload diferente reutilizar uma chave | reenviar a chave com payload divergente | `409` estruturado e criação original preservada | rejeitar a repetição conflitante |
| concorrência quebrar a idempotência | disparar oito requisições concorrentes | um resultado original, sete replays e um único par de IDs | aprovar somente com unicidade |
| operação assíncrona perder consistência | fazer polling determinístico e repetir após conclusão | mesma operação concluída e mesma instância | aprovar somente com estado coerente |
| tentativas perderem diagnóstico | comparar correlation e request IDs | correlação por tentativa e request ID único | exigir rastreabilidade explícita |

## Entregas

- [Implementação do mock](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master/apps/control-plane-mock)
- [Contrato OpenAPI 0.2.0](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/specs/openapi/cloud-control-plane.yaml)
- [Controles de idempotência](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/tests/api/idempotency.spec.ts)
- [Mapa de riscos](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/04-quality-risk-map.md)

## Limites conscientes

[LAB] O registro de idempotência vive em memória e é atômico apenas dentro de um único processo Node.js. Reinício, múltiplas réplicas, persistência distribuída, TTL, NATS e Outbox ficam para laboratórios futuros.

Veja o [checkpoint do LAB-04](Historico-de-Evolucao).
