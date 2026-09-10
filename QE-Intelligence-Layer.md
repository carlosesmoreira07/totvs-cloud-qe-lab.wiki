> **[LAB] Camada de Inteligência Assistiva e Governança Ética de IA**  
> *Princípios de arquitetura, guardrails e limites dos módulos consultivos AI-01 a AI-07.*

---

## O que é?

Um conjunto de automações de inteligência artificial assistiva projetado para apoiar engenheiros humanos na interpretação de mudanças de código, telemetria, falhas distribuídas, segurança e histórico de qualidade.

## Por que existe?

Para reduzir a sobrecarga cognitiva de revisar dezenas de arquivos JSON, árvores de spans complexas e diffs extensos de Pull Request, trazendo resumos consultivos e perguntas diagnósticas imediatamente.

## Qual risco resolve?

Resolve o risco de **fadiga de revisão e perda de foco em pontos críticos**, sem transferir o poder de decisão para modelos probabilísticos.

---

## Rígidos Princípios de Governança

1. **Zero Autoridade de Release:** A IA **nunca** aprova, reprova, altera o Quality Gate ou efetua ações autônomas em ambientes de nuvem.
2. **Validação Estrita de Entrada e Saída:** Toda chamada passa por schemas de validação Zod. Respostas malformadas ativam o fallback determinístico `AI_*_UNAVAILABLE`.
3. **Classificação Obrigatória de Evidências:**
   - `[OBSERVED]`: Fato diretamente presente nas evidências e dados determinísticos;
   - `[INFERRED]`: Hipótese técnica ou correlação sustentada pelos sinais;
   - `[GAP]`: Informação ausente ou evidência pendente de coleta.
4. **Isolamento e Segurança:** Nenhuma chave de API, segredo de cliente ou código completo do repositório é enviado para o modelo.
5. **Provedor Substituível:** Interface desacoplada (`AiProvider`) com adapter OpenAI e suporte a testes com mocks herméticos sem consumo de tokens reais.
