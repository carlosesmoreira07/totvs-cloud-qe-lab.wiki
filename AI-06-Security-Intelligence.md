> [LAB] Camada consultiva, pública e não oficial. Não representa arquitetura, controles, dados ou decisões da TOTVS.

## Objetivo

Transformar findings determinísticos do Security Quality Pack em prioridades, investigações e perguntas úteis para Quality Engineering e liderança técnica, preservando:

**Risco -> Controle -> Evidência -> Decisão humana**

## Como funciona

| Etapa | Responsabilidade |
|---|---|
| Controles do LAB-10 | Produzir `summary.json` e `findings.json` normalizados |
| TypeScript determinístico | Calcular severidades, sources, status, riscos, controles, scanners, gaps e concentração por componente |
| LLM consultiva | Priorizar e explicar os sinais recebidos sem recalcular métricas |
| Zod e guardrails | Validar a resposta estruturada e rejeitar linguagem incompatível |
| Revisão humana | Investigar, aceitar risco e tomar qualquer decisão |

O contexto contém somente evidências normalizadas, métricas prontas e recortes resumidos de jornadas e scorecard. Logs brutos, repositório completo e secrets não são enviados.

## Saída

O advisory organiza resumo executivo, prioridades, impacto, findings técnicos, jornadas potencialmente afetadas, gaps, investigações, ações e perguntas humanas. Cada item é classificado como `OBSERVED`, `INFERRED` ou `GAP` e deve citar uma origem rastreável.

## Guardrails

- scanners determinísticos continuam sendo a fonte objetiva;
- a LLM não detecta vulnerabilidades, não inventa CVSS e não recalcula métricas;
- correlações com jornadas são candidatas inferidas, não impacto comprovado;
- não há instrução ofensiva, auto-remediação ou execução de comandos;
- o advisory não aprova release e não altera código, scorecard ou Quality Gate;
- chave ausente, timeout, falha do provider ou resposta inválida resultam em `AI_SECURITY_ADVISORY_UNAVAILABLE`.

## Execução

```bash
npm run ai:security-advisory
```

`OPENAI_API_KEY` é lida somente do ambiente. `QE_AI_MODEL` permite trocar o modelo; sem chave, o comando conclui com fallback seguro e informa que o Quality Gate não foi afetado.

## Limites conscientes

[LAB] O AI-06 não implementa histórico, RAG, embeddings, auto-remediação, IAM, Kubernetes security, pentest ofensivo ou DAST ativo. Ausência de findings nos controles executados não significa ausência de vulnerabilidades.

Checkpoint: [AI-06](Historico-de-Evolucao).
