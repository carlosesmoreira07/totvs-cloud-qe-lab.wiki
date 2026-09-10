> [LAB] Camada consultiva de inteligência para análise de impacto de PR, riscos e gaps sem autoridade de Quality Gate.

## Objetivo

[LAB] Usar uma LLM real para ampliar a análise de impacto de Pull Requests sem transformar uma conclusão probabilística em Quality Gate.

## Fluxo

```text
diff + riscos/controles + resumo dos testes + OpenAPI
                         |
                         v
            contexto determinístico limitado
                         |
                         v
                 interface AiProvider
                         |
                         v
              OpenAI + JSON estruturado
                         |
                         v
               validação local do schema
                         |
                         v
            summary consultivo -> humano
```

## Decisões principais

- [LAB] `AiProvider` desacopla domínio e SDK.
- [LAB] `gpt-5.4-mini` é o default, substituível por `QE_AI_MODEL`.
- [LAB] `OPENAI_API_KEY` é a única origem aceita para a chave.
- [LAB] O diff é filtrado, redigido e limitado; lockfiles e logs completos não são enviados.
- [LAB] O analyzer que recebe a chave vem da base confiável do PR; o código alterado é testado em job separado, sem o secret.
- [LAB] Falha, timeout, chave ausente ou resposta inválida produz `AI_ADVISORY_UNAVAILABLE`.

## Risco, controle, evidência e decisão

| Risco | Controle | Evidência | Decisão |
|---|---|---|---|
| LLM produzir formato imprevisível | Structured Outputs e validação Zod local | oito testes unitários do adapter, schema e fallback | somente JSON válido é publicado |
| análise expor contexto excessivo | limites por arquivo/total, redaction e resumo dos testes | contexto determinístico inspecionável | revisão humana do advisory |
| indisponibilidade bloquear entrega | jobs consultivos com `continue-on-error` | fallback explícito no summary | gate determinístico não afetado |
| código do PR acessar a chave | coleta de testes isolada e analyzer carregado da base | jobs separados no workflow | secret não participa da execução do código alterado |

## Entregas

- [Camada desacoplada](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master/tools/ai)
- [Arquitetura versionada](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/ai-assisted-impact-analysis.md)
- [Testes unitários](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/tests/unit/ai-advisory.test.ts)
- [Pipeline](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/.github/workflows/quality-gate.yml)

## Limites conscientes

[LAB] A camada não altera código, não cria testes, não altera riscos, não executa comandos e não decide release. Histórico de flakiness, embeddings, RAG, observabilidade e dashboards continuam fora do escopo.

Veja o [checkpoint do AI-01](Historico-de-Evolucao).
