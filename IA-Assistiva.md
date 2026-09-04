# IA Assistiva

## Papel

[LAB] IA pode futuramente sugerir riscos impactados, testes afetados, gaps e perguntas. Ela não aprova ou reprova releases.

## Estado atual

O protótipo `npm run impact:context` coleta o diff e produz contexto determinístico. Nenhum modelo externo ou segredo é necessário neste checkpoint.

## Guardrails

- a saída é advisory e passa por revisão humana;
- indisponibilidade do modelo nunca bloqueia o gate;
- credenciais vêm do ambiente ou de secret manager e não são versionadas;
- o provedor deve ficar atrás de um adaptador substituível;
- inferências devem ser diferenciadas das evidências usadas.

Fonte versionada: [arquitetura de IA assistiva](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/ai-assisted-impact-analysis.md).

