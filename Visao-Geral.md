# Visão Geral

## O problema

Um laboratório de testes pode acumular ferramentas sem esclarecer qual risco está sendo reduzido ou qual evidência sustenta uma decisão.

## A proposta

[LAB] Este projeto usa um Cloud Control Plane fictício para exercitar uma abordagem simples:

**Risco → Controle → Evidência → Decisão**

## O que existe hoje

| Laboratório | Pergunta respondida | Entrega |
|---|---|---|
| [LAB-01](LAB-01-Charter-e-Hipoteses) | Como estudar um domínio público sem transformar hipótese em fato? | Charter, mapa público e Assumption Register |
| [LAB-02](LAB-02-Cloud-Control-Plane) | Qual sistema pequeno permite exercitar riscos reais de APIs Cloud? | OpenAPI 3.1 e mock local executável |
| [LAB-03](LAB-03-API-e-Contrato) | Quais controles produzem sinal útil com pouca manutenção? | Testes Playwright de API e contrato |

## Limites

- [LAB] O projeto é pessoal, público e não oficial.
- [LAB] O mock não reproduz produto interno da TOTVS.
- [VALIDAR] Arquitetura, contratos, processos e Quality Gates reais somente podem ser conhecidos em contexto autorizado após onboarding.
- [LAB] LAB-04 e posteriores não fazem parte deste checkpoint.

Próximo passo: [LAB-01 — Charter e Hipóteses](LAB-01-Charter-e-Hipoteses).

