> [LAB] Princípios, limites e governança para uso de modelos de linguagem em Quality Engineering.

## Papel

[LAB] A IA sugere riscos impactados, controles afetados, gaps, testes suspeitos, preocupações de segurança, checks e perguntas. Ela nunca aprova ou reprova mudanças.

## Estado atual

[LAB] O [AI-01](AI-01-QE-Intelligence-Layer) conecta a QE Intelligence Layer à OpenAI API por uma interface substituível, exige saída estruturada e publica apenas um advisory no summary do Pull Request.

O Quality Gate permanece independente, objetivo e determinístico.

## Guardrails

- decisão final sempre humana;
- contexto limitado ao diff relevante, riscos/controles conhecidos, OpenAPI e resumo dos testes;
- código do PR testado sem acesso à chave da OpenAI;
- chave lida somente de `OPENAI_API_KEY`;
- resposta validada localmente antes da publicação;
- falha ou ausência de chave resulta em `AI_ADVISORY_UNAVAILABLE` sem afetar o gate.

Fonte versionada: [arquitetura da QE Intelligence Layer](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/ai-assisted-impact-analysis.md).
