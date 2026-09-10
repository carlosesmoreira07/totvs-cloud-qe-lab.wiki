> **[LAB] Performance Contínua com Baselines e Segurança Shift-Left & DAST**  
> *Consolida os conceitos e entregas dos ciclos LAB-09 e LAB-10.*

---

## O que é?

A combinação da medição contínua de capacidade temporal e latência sob concorrência (k6) com uma malha de 4 scanners locais de segurança e testes comportamentais defensivos de API.

## Por que existe?

Gargalos de concorrência e falhas de segurança raramente aparecem em testes funcionais simples. Antecipar essas verificações no próprio Pull Request protege os ambientes de homologação e produção contra regressões silenciosas.

## Qual risco resolve?

- `RISK-PERF-001`: Degradação de latência p95 sob concorrência moderada.
- `RISK-PERF-005`: Regressão silenciosa de desempenho não detectada entre commits.
- `RISK-SEC-001`: Vazamento de chaves ou credenciais no histórico ou código do repositório.
- `RISK-SEC-002`: Dependências de terceiros com vulnerabilidades conhecidas (CVEs).
- `RISK-SEC-003`: Padrões estáticos inseguros no código TypeScript.
- `RISK-SEC-004`: Cabeçalhos HTTP ausentes ou divulgação de tecnologias em erros da API.
- `RISK-SEC-007`: GAP explícito de IAM documentado com total transparência auditável.

---

## Performance Contínua & Baselines

- **Mecanismo:** Execuções de carga sintética com k6 e autocannon sob concorrência controlada.
- **Comparador Determinístico:** Compara a execução atual contra a linha de base versionada em `evidence/performance/baseline.json`.
- **Regra de Tolerância:** Regressões superiores a 20% em latência p95 ou taxa de erros classificam a execução como `REGRESSED` e ativam sinal amarelo/vermelho no gate.

---

## 4 Camadas de Segurança Shift-Left

1. **Secret Scan (TruffleHog):** Varredura estática de credenciais em containers e working tree sem verificação externa, descartando valores brutos nos relatórios.
2. **Análise de Dependências (npm audit):** Inspeção rigorosa do `package-lock.json` mapeando advisories em formato comum normalizado.
3. **SAST (Semgrep):** Análise estática com regras locais leves para identificar injeções, execuções dinâmicas (`eval`) e variáveis sensíveis.
4. **DAST Passivo (OWASP ZAP Baseline):** Execução contra o mock local na porta `127.0.0.1`, inspecionando cabeçalhos ausentes (HSTS, CSP, X-Frame-Options) sem ataques destrutivos.
