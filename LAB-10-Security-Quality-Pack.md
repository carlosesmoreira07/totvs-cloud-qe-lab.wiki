> [LAB] Pacote pessoal, público e não oficial de controles básicos de segurança para o Cloud Control Plane fictício. Não representa arquitetura, ferramentas ou postura de segurança da TOTVS.

## Objetivo

Transformar riscos de segurança observáveis neste repositório em controles pequenos, reproduzíveis e diagnosticáveis:

**Risco -> Controle -> Evidência -> Decisão humana**

## Entrega

| Superfície | Controle | Evidência |
|---|---|---|
| Secrets | TruffleHog no working tree e histórico Git | `evidence/security/secret-scan.json` |
| Dependências | `npm audit` sobre o lockfile | `evidence/security/dependency-scan.json` |
| Código | Semgrep com regras locais versionadas | `evidence/security/sast.json` |
| API local | OWASP ZAP Baseline passivo | `evidence/security/dast.json` |
| Comportamento HTTP | 7 controles Playwright de entrada, erros, limites, headers e IDs | resultado da suíte `tests/security/` |

Os formatos dos scanners são normalizados em `findings.json`. `summary.json` aplica regras determinísticas e alimenta a dimensão `SECURITY` do scorecard executivo.

## Resultado do checkpoint

- Security Status: `YELLOW`.
- Quatro scanners executados e quatro controles críticos aprovados.
- Zero findings abertos `HIGH` ou `CRITICAL`.
- Um finding `MEDIUM` do ZAP está `ACCEPTED_LAB`: o alerta é normalizado por regra/origem, e `Cache-Control: no-store` é deliberado nas respostas operacionais.
- `SECURITY_GAP_IAM_NOT_IMPLEMENTED` permanece explícito e impede status verde.

## Executar

```bash
npm run test:security
npm run security:scan
npm run scorecard
```

## Limites

[LAB] Não há IAM, pentest, DAST ativo, fuzzing, SBOM, assinatura de artefatos ou ambientes reais. Ausência de finding não prova segurança; exceções e decisão final continuam humanas.

Detalhes técnicos: [`docs/11-security-quality-pack.md`](https://github.com/carlosesmoreira07/totvs-cloud-qe-lab/blob/master/docs/11-security-quality-pack.md).
