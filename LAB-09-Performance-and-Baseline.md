> [LAB] Camada determinística de testes de performance, capacidade e detecção de regressão contra linha de base versionada para o Cloud Control Plane.

## Objetivo

[LAB] Estabelecer uma camada didática, determinística e reproduzível de **Performance Testing e Baseline Quality** aplicada ao fluxo assíncrono do laboratório:

```text
Client / k6 -> Control Plane API (node:http) -> PostgreSQL (Outbox) -> NATS JetStream -> Async Consumer
```

O foco principal do LAB-09 é responder:
- Como a API síncrona se comporta sob concorrência moderada?
- Qual o throughput e latência nominal p50, p95 e p99 no cenário LAB?
- A integridade e semântica de idempotência permanecem seguras sob chamadas concorrentes massivas com a mesma chave?
- A jornada assíncrona E2E (`e2e_duration`) degrada de forma aceitável sob concorrência?
- Ocorreu alguma regressão relevante (> 20%) em relação à linha de base histórica versionada?

---

## Diferenciação Conceitual: Baseline vs. Stress vs. Soak

Em Quality Engineering, classificar adequadamente a modalidade de teste de carga é crucial para garantir valor diagnósticos e ciclos rápidos de CI:

| Modalidade | Objetivo Primário | Duração / Carga | Foco no LAB-09 |
|---|---|---|---|
| **Baseline / Capacidade** | Estabelecer referências nominais de latência e throughput; detectar regressões no Quality Gate. | Curta (2s a 10s) / Concorrência moderada (3 a 10 VUs) | **Sim (Escopo Principal)** `[LAB]` |
| **Stress Testing** | Encontrar o ponto de ruptura e limites extremos do sistema sob sobrecarga destrutiva. | Minutos / Rampa exponencial até saturação | Não (reservado para testes de limite/caos) |
| **Soak / Endurance** | Detectar degradação acumulada, vazamentos de memória e exaustão de pool de conexões. | Longa (horas a dias) / Carga sustentada | Não (incompatível com feedback rápido de PR) |

O LAB-09 foca exclusivamente em **Baseline & Capacity Testing**, viabilizando execuções automáticas determinísticas locais e em CI.

---

## Cenários de Performance Implementados

### 1. API Baseline sob Concorrência
- **Escopo:** Endpoints síncronos da API (`GET /health`, `GET /v1/instances`, `POST /v1/instances`).
- **Concorrência:** 3 a 5 VUs em k6.
- **Validação:** Latência p95 $\le 500\text{ms}$, p99 $\le 1000\text{ms}$, taxa de erro HTTP $< 1\%$.

### 2. Idempotência sob Concorrência Paralela
- **Escopo:** Múltiplas requisições paralelas simultâneas submetendo o mesmo `Idempotency-Key` e idêntico payload.
- **Validação:** Nenhuma resposta de erro interno 5xx; cabeçalho `Idempotency-Replayed: true`; verificação relacional direta no PostgreSQL comprovando:
  - `duplicateResources = 0` (zero instâncias duplicadas na tabela `instances`)
  - `duplicateOperations = 0` (zero operações duplicadas na tabela `operations`)

### 3. Jornada E2E sob Carga
- **Escopo:** Jornada completa: `POST /v1/instances` (202 Accepted) $\rightarrow$ Polling via `GET /v1/operations/{id}` até o estado terminal `SUCCEEDED`.
- **Métricas:** Métrica customizada de tendência k6 (`e2e_duration`), avaliando o tempo de ciclo total até processamento completo do evento no NATS JetStream.

---

## Métricas e Limiares (Thresholds) Nominais `[LAB]`

Definidos em `performance/thresholds.js`:

| Métrica | Limiar LAB | Descrição |
|---|---|---|
| **Taxa de Erro HTTP** | $< 1\%$ (`rate < 0.01`) | Proporção de requisições HTTP falhas (4xx não esperado / 5xx) |
| **Latência p95 da API** | $\le 500\text{ms}$ | 95% das requisições síncronas completadas em até 500ms |
| **Latência p99 da API** | $\le 1000\text{ms}$ | 99% das requisições síncronas completadas em até 1000ms |
| **Duração p95 da Jornada E2E** | $\le 5000\text{ms}$ | Ciclo assíncrono completo p95 em até 5 segundos |
| **Duplicidade Relacional** | $= 0$ | Zero duplicatas em instâncias ou operações no banco |
| **Tolerância a Regressão** | $20\%$ (`0.20`) | Desvio percentual máximo aceitável contra a baseline histórica |

---

## Comparador Determinístico de Baseline

O comparador (`performance/baseline-comparator.ts`) opera sem IA para assegurar reprodutibilidade matemática absoluta:

1. **Leitura da Linha de Base:** Lê `evidence/performance/baseline.json`.
2. **Cálculo de Desvios:**
   - **Métricas onde menor é melhor** (latência p95, p99, taxa de erro, duração E2E):
     $$\text{pctChange} = \frac{\text{atual} - \text{baseline}}{\text{baseline}} \times 100$$
     Regressão se $\text{pctChange} > +20\%$. Melhoria se $\text{pctChange} < -10\%$.
   - **Métricas onde maior é melhor** (throughput req/s):
     Regressão se queda for $> 20\%$. Melhoria se aumento for $> +10\%$.
   - **Duplicidade:** Qualquer valor $> 0$ é imediatamente classificado como regressão crítica.
3. **Classificação:**
   - `IMPROVED`: Pelo menos uma métrica melhorou sem nenhuma regressão.
   - `STABLE`: Métricas oscilando dentro da faixa de tolerância ($\pm 20\%$).
   - `REGRESSED`: Qualquer métrica ultrapassou $+20\%$ de piora.
   - `NO_BASELINE`: Primeira execução sem baseline prévia configurada.

---

## Cadeia Risco $\rightarrow$ Controle $\rightarrow$ Evidência $\rightarrow$ Decisão

| Risco de Qualidade | Controle Executável | Evidência JSON | Decisão Humana / Gate |
|---|---|---|---|
| `RISK-PERF-001`<br>Degradação de latência sob concorrência moderada | `CTRL-PERF-LATENCY-001`<br>Execução de k6 api-baseline medindo p50/p95/p99 | `evidence/performance/current.json`<br>(`latency`) | Bloqueante se p95 $> 500\text{ms}$ ou p99 $> 1000\text{ms}$ |
| `RISK-PERF-002`<br>Taxa excessiva de erros sob concorrência | `CTRL-PERF-ERROR-RATE-001`<br>Monitoramento de taxa de falha HTTP em k6 | `evidence/performance/current.json`<br>(`errorRate`) | Bloqueante se errorRate $\ge 0.01$ |
| `RISK-PERF-003`<br>Condição de corrida na concorrência idempotente | `CTRL-PERF-IDEMPOTENCY-CONCURRENCY-001`<br>Verificação relacional SQL de integridade pós-carga | `evidence/performance/current.json`<br>(`duplicates`) | Bloqueante se duplicateResources $> 0$ ou duplicateOperations $> 0$ |
| `RISK-PERF-004`<br>Degradação de throughput e duração da jornada E2E | `CTRL-PERF-E2E-THROUGHPUT-001`<br>Trend k6 `e2e_duration` em jornadas completas | `evidence/performance/current.json`<br>(`e2eLatency`) | Bloqueante se e2e p95 $> 5000\text{ms}$ |
| `RISK-PERF-005`<br>Regressão silenciosa contra linha de base | `CTRL-PERF-BASELINE-REGRESSION-001`<br>Comparação determinística com tolerância de 20% | `evidence/performance/current.json`<br>(`baselineComparison`) | Alerta/Falha se status for `REGRESSED` |

---

## Como Executar

```bash
# Execução completa da suite de performance (k6 + relacional + comparador)
npm run test:performance

# Execução rápida (modo smoke - 2s por cenário)
npm run test:performance:smoke

# Execução da suite Playwright de performance (5 controles com annotations)
npx playwright test tests/performance

# Validação global do laboratório (97 testes: 58 unitários + 39 Playwright)
npm run verify
```
