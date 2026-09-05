> [LAB] Registro do checkpoint AI-06 publicado diretamente na branch `master`.

## Código publicado

- Branch: [`master`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/tree/master)
- Commit: [`343843e`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/343843e0cf7e04a4777afe0f1c889bec216871e7)
- SHA completo: `343843e0cf7e04a4777afe0f1c889bec216871e7`
- Mensagem: `feat(ai-06): implementa inteligência consultiva de segurança`
- Execução remota: [Quality Gate CI](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/actions)

## Conteúdo do commit

- `security-intelligence.ts` para contexto mínimo, métricas e correlações determinísticas;
- schema Zod estrito com classificação `OBSERVED`, `INFERRED` e `GAP`;
- reutilização do `AiProvider` e do adapter OpenAI com Structured Outputs;
- guardrails contra conclusão absoluta, exploração, auto-remediação e decisão de release;
- fallback `AI_SECURITY_ADVISORY_UNAVAILABLE`, inclusive sem chave, falha ou timeout;
- job `ai-security-advisory` separado, consultivo e não bloqueante em Pull Requests;
- 13 testes unitários novos sem chamadas externas reais.

## Evidências executadas

| Validação | Resultado |
|---|---|
| `npm run typecheck` | 0 erros |
| `npm run build` | aprovado |
| `npm run test:unit` | 103 de 103 aprovados |
| `npm run test:security` | 7 de 7 aprovados |
| `npm run ai:security-advisory` sem chave | fallback seguro confirmado; exit code 0 |
| `npm run scorecard` | scorecard determinístico `YELLOW` preservado |
| `npm run verify` | OpenAPI 3.1 válida e 149 de 149 testes aprovados |
| `git diff --check` | 0 erros |

## Decisões do checkpoint

- findings e Security Status continuam calculados antes da LLM;
- summary e findings divergentes são rejeitados antes do provider;
- relações source → risco/controle e localização → componente são determinísticas;
- jornadas associadas por componente são marcadas como candidatas `INFERRED`;
- o modelo padrão econômico permanece configurável por `QE_AI_MODEL`;
- IA recomenda; somente uma pessoa decide.

## Impacto no scorecard

Nenhuma regra, status ou layout foi alterado. O Security Status permanece `YELLOW`, com quatro scanners executados, um finding médio `ACCEPTED_LAB`, nenhum finding aberto `HIGH`/`CRITICAL` e o gap IAM explícito. O AI-06 apenas interpreta esse sinal.

## Fora deste checkpoint

[LAB] Histórico, RAG, embeddings, auto-remediação, Kubernetes security, IAM, pentest ofensivo e DAST ativo permanecem fora do escopo.
