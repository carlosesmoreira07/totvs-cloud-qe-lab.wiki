> **[LAB] Roteiro de Demonstração e Resumo para Portfólio**  
> *Apresentação executiva do raciocínio e das entregas de Quality Engineering.*

---

## Narrativa de Demonstração em 10 Minutos

1. **Problema:** Comece apresentando o risco real em nuvem: chamadas duplicadas, partições de broker e falta de correlação.
2. **Contrato:** Execute `npm run test:contract` e mostre a conformidade estrita do contrato OpenAPI.
3. **PBT & Idempotência:** Execute `npm run test:unit` (130 testes) e `npm run test:api` (8 testes) mostrando como retries preservam o estado relacional.
4. **Resiliência a Caos:** Mostre a recuperação automática sob corte de rede do NATS via Toxiproxy.
5. **Observabilidade:** Abra o trace no Jaeger e mostre a árvore contínua de 6 spans com propagação W3C.
6. **Segurança:** Execute `npm run test:security` e exiba o sumário normalizado dos 4 scanners em `evidence/security/`.
7. **Scorecard Executivo:** Abra `evidence/scorecard/executive-scorecard.html` no navegador em 2 páginas A4 landscape. Mostre como a liderança toma decisão em 30 segundos.
8. **Histórico:** Mostre a série temporal em `evidence/history/trends.json` diferenciando comparação pontual de tendência real.
9. **IA Consultiva:** Mostre a saída consultiva da QE Intelligence Layer sob governança ética com Zod, garantindo autoridade 100% humana.
