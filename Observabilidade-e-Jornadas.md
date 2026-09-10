> **[LAB] Rastreabilidade Distribuída W3C e Jornadas Sintéticas E2E**  
> *Consolida os conceitos e entregas dos ciclos LAB-07 e LAB-08.*

---

## O que é?

A camada que correlaciona todas as etapas do ciclo de vida assíncrono através de telemetria padronizada (OpenTelemetry) e valida a experiência completa do usuário sob limites de tempo (SLAs didáticos).

## Por que existe?

Sem observabilidade distribuída, investigar uma falha em uma fila assíncrona exige correlacionar manualmente arquivos de log em servidores distintos. As jornadas sintéticas comprovam que os componentes funcionam em harmonia sob a perspectiva do cliente.

## Qual risco resolve?

- `RISK-OBS-001`: Quebra de rastreabilidade ou spans ausentes no fluxo assíncrono.
- `RISK-OBS-002`: Quebra da propagação de contexto W3C `traceparent` entre API e Consumer.
- `RISK-OBS-003`: Confusão entre correlation ID (negócio) e trace ID (técnico).
- `RISK-JOURNEY-001`: Quebra de SLA de provisionamento de ponta a ponta.

## Onde se encaixa?

Na instrumentação global (`telemetry.ts`, `otel-collector-config.yaml`) e nos testes sintéticos (`tests/observability/`, `tests/journeys/`).

---

## A Árvore Canônica de 6 Spans OpenTelemetry

Toda transação assíncrona perfeitamente rastreada gera exatamente 6 spans encadeados com o mesmo `traceId`:

1. `http.request`: Recebimento da requisição HTTP na API;
2. `db.transaction.instance_creation`: Gravação atômica da instância e do outbox no PostgreSQL;
3. `outbox.poll`: Busca de eventos pendentes pelo publisher worker;
4. `nats.publish`: Publicação do evento no NATS JetStream com injeção de contexto W3C;
5. `nats.consume`: Extração de contexto e consumo da mensagem pelo worker;
6. `db.transaction.update_state`: Atualização final do estado e deduplicação no banco.

---

## 4 Jornadas Sintéticas E2E

1. **Jornada 1 (Caminho Feliz):** POST -> 202 -> Polling -> 200 SUCCEEDED -> Rastreabilidade de 6 spans completa.
2. **Jornada 2 (Retry Idempotente sob Voo):** Cliente reenvia a mesma requisição enquanto o processamento ainda está ocorrendo; prova cardinalidade 1 no banco.
3. **Jornada 3 (Falha Transitória de Mensageria):** NATS cai durante a jornada; API aceita a requisição normalmente, outbox retém evento e converge assim que o broker retorna.
4. **Jornada 4 (Falha do Consumidor e Reentrega):** Consumidor falha no primeiro processamento; JetStream reentrega e o consumidor converge sem mutações colaterais duplicadas.
