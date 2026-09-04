> [LAB] Análise consultiva de telemetria distribuída, rastros e métricas correlacionando evidências do LAB-07 (`evidence/observability/*.json`) e resiliência do LAB-06 (`evidence/resiliency/*.json`).

## Objetivo

[LAB] Evoluir a QE Intelligence Layer para correlacionar evidências de traces distribuídos OpenTelemetry, métricas agregadas de baixa cardinalidade, resultados de resiliência e alterações de código no Pull Request.

A IA atua como um assistente de diagnóstico para o Quality Engineer, identificando onde ocorreram anomalias, quais spans estão correlacionados, anomalias nas métricas e gaps de instrumentação — sem autoridade de gate e sem alterar código de forma autônoma.

## Fontes de evidência e ingestão

A camada de inteligência consome:
1. **Evidências de observabilidade estruturadas (`evidence/observability/*.json`):** cada cenário registra `traceId`, `correlationId`, a árvore de `spansObserved` (com `spanId`, `parentSpanId`, `status` e `attributes`), `metricsObserved` e anomalias (`observedIssue`).
2. **Evidências de resiliência (`evidence/resiliency/*.json`):** registros de degradação, durações de recuperação e falhas simuladas pelo LAB-06.
3. **Métricas determinísticas agregadas:** computadas localmente em TypeScript antes de qualquer chamada a modelo.
4. **Contexto de PR:** diff relevante de código, catálogo de riscos e resultados de testes Playwright.

## Correlação determinística antes da IA

[LAB] A LLM não realiza cálculos matemáticos ou agregações que possam ser resolvidos deterministicamente. O carregador (`tools/ai/telemetry-evidence-loader.ts`) calcula:
- contagem de traces e cenários de observabilidade e resiliência;
- catálogo unificado de spans observados no ciclo assíncrono (`http.request`, `db.transaction.create_instance`, `outbox.create_event`, `nats.publish`, `nats.consume`, `db.transaction.update_state`);
- identificação precisa de quebras de fluxo (cenários onde spans esperados estão ausentes);
- identificação de spans com status `ERROR`;
- agregação determinística dos contadores de métricas (`http_requests_total`, `http_errors_total`, `outbox_pending_count`, `outbox_publish_failures_total`, `messages_processed_total`, `consumer_failures_total`, `message_redeliveries_total`);
- união de riscos e controles exercitados;
- estatísticas do tempo de recuperação (`min`, `max`, `avg`).

## Regra estrita anti-alucinação: OBSERVED vs. INFERRED vs. GAP

Para eliminar alucinações e assegurar rigor investigativo, todo item diagnosticado (`finding`) é obrigatoriamente classificado:

- **`[OBSERVED]`**: Fato concreto diretamente comprovável nos artefatos.  
  *Exemplo:* O span `nats.publish` apresentou status `ERROR` e o contador `outbox_publish_failures_total` incrementou em 1.
- **`[INFERRED]`**: Hipótese provável fundamentada na correlação de múltiplos sinais observados.  
  *Exemplo:* A degradação provavelmente ocorreu na fronteira de comunicação entre o Outbox Publisher e o broker NATS JetStream.
- **`[GAP]`**: Ausência de evidência, métrica ou rastreabilidade necessária para diagnóstico conclusivo.  
  *Exemplo:* Ausência de métrica intermediária de latência antes da desconexão abrupta da rede.

## Vedação de causa raiz definitiva

[LAB] A IA está proibida de declarar que qualquer serviço ou componente é a "causa raiz definitiva" sem prova matemática ou determinística cabal. Declarações hipotéticas devem ser explicitamente sinalizadas como `[INFERRED]`.

## Gaps de instrumentação identificados

A camada auxilia o QE a identificar:
- novas rotas HTTP ou operações de banco sem span associado;
- quebras na propagação de `correlationId` em fronteiras de mensageria;
- ausência de spans esperados durante falhas parciais;
- contadores de métricas que divergiram dos eventos funcionais observados.

## Exemplo de advisory formatado

```markdown
### Correlação determinística observada
- Traces analisados: 7 (Cenários de observabilidade: 7, Resiliência: 6)
- Spans observados na cadeia: `db.transaction.create_instance`, `db.transaction.update_state`, `http.request`, `nats.consume`, `nats.publish`, `outbox.create_event`
- Traces com status ERROR: 2 (`nats.publish` em scenario-4, `nats.consume` em scenario-5)
- Quebras de fluxo (spans esperados ausentes): 2 cenários
- Métricas agregadas: HTTP reqs: 15 | HTTP errs: 1 | Outbox pending: 1 | Publish fails: 1 | Processed: 12 | Consumer fails: 1 | Redeliveries: 2
- Recuperação observada: mín 54ms / máx 464ms / média 155ms

### Pontos prováveis de degradação
- `[OBSERVED]` **Fronteira Publisher -> NATS:** span nats.publish retornou status ERROR sob corte simulado. Evidência: d5289be0b39c6e94.
- `[INFERRED]` **Retenção temporária no Outbox:** mensagens permaneceram PENDING sem perda transacional. Evidência: outbox_pending_count: 1.

### Gaps de instrumentação e observabilidade
- `[GAP]` **Ausência de medição de jitter na conexão:** não há medição de handshake antes do corte. Evidência: docs/07-observability-telemetry.md.
```

## Governança e fallback

Em qualquer cenário de timeout, chave ausente ou resposta inválida, o sistema emite `AI_TELEMETRY_ADVISORY_UNAVAILABLE`, garantindo que o Quality Gate permaneça estritamente determinístico e objetivo.
