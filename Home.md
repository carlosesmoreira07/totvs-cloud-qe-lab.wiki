> **[LAB] Laboratório Avançado de Quality Engineering para Plataformas Cloud**  
> *Projeto pessoal, público, experimental e **não oficial**. Não representa arquitetura, processos, dados ou decisões da TOTVS.*

---

## 1. O Problema

Em plataformas de computação em nuvem, a qualidade não pode ser resumida a testar telas ou validar cenários felizes de CRUDs. Os incidentes mais severos e onerosos em ambientes distribuídos acontecem em camadas invisíveis:

- **Retries descontrolados de rede** gerando instâncias duplicadas e faturamento indevido;
- **Quedas transitórias de message brokers** causando perda de eventos de inventário;
- **Concorrência assíncrona desordenada** corrompendo o ciclo de vida dos recursos;
- **Falta de rastreabilidade ponta a ponta** transformando diagnósticos em horas de investigação às cegas;
- **Decisões de release tomadas por intuição** ou sob falsas promessas de automações opacas.

---

## 2. O Princípio

Para superar essas armadilhas, todo o laboratório opera sobre um único princípio norteador:

$$\text{Risco de Negócio} \longrightarrow \text{Controle Técnico} \longrightarrow \text{Evidência Auditável} \longrightarrow \text{Decisão Humana}$$

1. **Risco:** Nenhum teste existe por vaidade de cobertura de código. Cada controle mitiga um risco catalogado de negócio ou arquitetura.
2. **Controle:** Implementações leves, reproduzíveis e determinísticas com asserções estritas.
3. **Evidência:** Cada execução gera dados estruturados em JSON (em `evidence/`), sem depender de interpretação subjetiva de logs.
4. **Decisão Humana:** O Quality Gate fornece sinais objetivos, mas a autoridade de homologação e publicação permanece **100% de profissionais de engenharia**.

---

## 3. O Sistema Fictício

O alvo dos testes é um **Cloud Control Plane** simplificado, construído em TypeScript estrito:

```text
Cliente HTTP ──> API (node:http) ──> PostgreSQL ──> Outbox Publisher ──> NATS JetStream ──> Consumer Idempotente
```

- **API HTTP:** Endpoints de instâncias (`/v1/instances`) com especificação OpenAPI 3.1 e cabeçalhos `Idempotency-Key`, `x-correlation-id` e W3C `traceparent`.
- **Persistência Relacional:** Transações ACID que gravam a instância e o evento de outbox atomicamente na mesma operação.
- **Transactional Outbox Worker:** Leitura segura (`SKIP LOCKED`) e publicação at-least-once com deduplicação no broker.
- **NATS JetStream:** Mensageria durável com armazenamento baseado em stream e reentregas garantidas.
- **Consumer Assíncrono:** Processamento idempotente com tabela de deduplicação relacional (`processed_events`).

---

## 4. Como a Maturidade Evoluiu

O laboratório foi construído de forma incremental, demonstrando como a maturidade de QE se consolida em etapas orgânicas:

1. **Fundação e Contratos (LAB-01 a LAB-04):** Governança documental, schemas OpenAPI estritos, mock determinístico e testes de propriedades (PBT).
2. **Sistemas Distribuídos e Resiliência (LAB-05 e LAB-06):** Atomicidade com Transactional Outbox, NATS JetStream e injeção de caos em rede com Toxiproxy.
3. **Observabilidade e Jornadas (LAB-07 e LAB-08):** Instrumentação OpenTelemetry em 6 spans, correlação W3C e 4 jornadas sintéticas completas sob SLAs didáticos.
4. **Performance e Segurança (LAB-09 e LAB-10):** Baselines contínuos com k6 (<20% regressão) e 4 scanners Shift-Left (TruffleHog, npm audit, Semgrep e OWASP ZAP).
5. **Histórico e Tendências (LAB-11):** Série histórica determinística baseada em snapshots versionados para distinguir variações pontuais de tendências crônicas.
6. **Pacote Executivo e Portfólio (LAB-12):** Scorecard executivo diagramado em 2 páginas A4 landscape, playbook de onboarding corporativo e roteiro de demonstração.

---

## 5. O que Existe Hoje

- **176 Testes Automatizados:** 130 testes unitários e baseados em propriedades (`node:test`, `fast-check`) e 46 testes Playwright ponta a ponta.
- **0 Flaky Tests:** 100% de estabilidade e determinismo sem dependências de sono fixo (`sleep`) ou estados compartilhados.
- **41 Riscos Conhecidos:** 26 riscos exercitados com controle ativo na execução atual (63.4% de cobertura) e 15 riscos sem evidência/gaps catalogados.
- **Evidências Auditáveis:** Relatórios normalizados em JSON em `evidence/` cobrindo contrato, API, segurança, performance, resiliência e telemetria.

---

## 6. Como a IA Entra no Laboratório

A **QE Intelligence Layer** (módulos AI-01 a AI-07) fornece inteligência consultiva para apoiar a decisão humana:

- **Papel Consultivo Exclusivo (Advisory):** A IA sugere prioridades, identifica riscos impactados e recomenda investigações, mas **nunca aprova release nem altera o gate**.
- **Validação Estruturada com Zod:** Todas as entradas e saídas passam por schemas rigorosos; qualquer inconformidade ativa fallbacks seguros (`AI_*_UNAVAILABLE`).
- **Classificação Rígida de Fatos:** Toda afirmação é categorizada compulsoriamente como `[OBSERVED]` (fato nos dados), `[INFERRED]` (hipótese técnica) ou `[GAP]` (lacuna de informação).

---

## 7. O que o Scorecard Executivo Mostra

O **Executive Quality Scorecard** traduz os 176 testes e dezenas de evidências em uma apresentação executiva de **2 páginas A4 landscape**:

- **Página 1 (Decisão):** Responde em 30 segundos como está a qualidade, o que está sob controle, quais são os pontos de atenção e a próxima ação recomendada.
- **Página 2 (Evidência):** Apresenta 8 cards dimensionais com status, métrica principal, métrica secundária e frase de interpretação.

---

## 8. Como Adaptar após Onboarding Real

Este laboratório foi arquitetado como uma referência portável. Em um contexto corporativo real, ele pode ser adaptado gradualmente:
- Substituição do mock pelo serviço real de nuvem;
- Apontamento do OTel Collector para a stack gerenciada da empresa (Datadog, Dynatrace, New Relic);
- Conexão do gate determinístico aos pipelines do GitHub Actions ou GitLab CI corporativos;
- Calibração dos limiares de baseline contra o tráfego real de produção.

---

## 9. Status: LAB SCOPE COMPLETE

> **Declaração Formal de Fechamento de Escopo [LAB]**  
>  
> Os 12 ciclos de Engenharia de Qualidade (**LAB-01 a LAB-12**) e os 7 módulos de Inteligência Assistiva (**AI-01 a AI-07**) estão formalmente **CONCLUÍDOS E CONGELADOS** (`LAB SCOPE COMPLETE`).
>  
> Commit canônico no repositório principal: [`577a55c`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/commit/577a55ce52936e066f8642fab21e295966f37435).
