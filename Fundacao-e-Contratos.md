> **[LAB] Fundação de Qualidade, Governança de Contratos e PBT**  
> *Consolida os conceitos e entregas dos ciclos LAB-01, LAB-02, LAB-03 e LAB-04.*

---

## O que é?

A camada fundamental de qualidade que valida o contrato de interface (OpenAPI 3.1), assegura a consistência das respostas HTTP e valida a robustez de parsers por meio de testes baseados em propriedades (Property-Based Testing).

## Por que existe?

Porque mudanças não coordenadas de contrato são a causa primária de quebra em ecossistemas de microsserviços. Validar schemas em tempo de build impede que campos obrigatórios sejam alterados ou removidos sem planejamento.

## Qual risco resolve?

- `RISK-API-001`: Quebra de retrocompatibilidade do contrato ou respostas em desacordo com os schemas publicados.
- `RISK-API-002`: Requisição inválida que inicia provisionamento indevido ou não retorna erro diagnosticável.
- `RISK-API-005`: Retries com a mesma chave gerando recursos duplicados ou faturamento incorreto.
- `RISK-SEC-005`: Payloads malformados ou corpos gigantes que causam travamento de servidor ou exceções 5xx não tratadas.

## Onde se encaixa?

É a primeira linha de defesa no pipeline (`npm run test:contract`, `npm run test:api`, `npm run test:unit`).

---

## Principais Controles Implementados

1. **Validação Estrita OpenAPI 3.1:** Validada via `@apidevtools/swagger-parser` e `ajv` com `ajv-formats`.
2. **Servidor HTTP Defensivo (`node:http`):** Implementação hermética com parsing seguro, validação de Content-Type (`application/json`), limite estrito de payload (16 KiB) e cabeçalhos defensivos.
3. **Idempotência Relacional:** Validação do cabeçalho `Idempotency-Key` garantindo que retries do cliente recebam resposta `202 Accepted` com cabeçalho `Idempotency-Replayed: true` e preservem o mesmo identificador de recurso.
4. **Property-Based Testing com `fast-check`:** Mais de 1.000 iterações com strings Unicode, bytes aleatórios, caracteres de controle e formatos de data inválidos, comprovando que nenhum payload anômalo provoca 500 Internal Server Error.
