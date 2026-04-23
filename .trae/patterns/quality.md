---
title: "TRAE Rules — Qualidade e Testes (Votação de Ideias)"
scope: "React + Directus SDK + Playwright | RBAC"
last_updated: "2026-04-22"
---

# Objetivo (token-min)
Qualidade verificável: **Clean Code + testes (unit + E2E Playwright)**. Sem testes, sem merge.

# DoD (curto)
- [ ] Critérios atendidos.
- [ ] Unit/integration conforme necessário.
- [ ] Playwright para fluxo principal + 1 borda/erro.
- [ ] Lint + typecheck ok.

# Clean Code (MUST)
- Funções pequenas, 1 responsabilidade.
- Nomes claros; sem “genéricos” (`data`, `info`).
- Tipos TS quando melhorar leitura/segurança.

# UI (MUST)
- Estados: loading/empty/error(retry)/success.
- A11y: teclado, foco visível, contraste AA.

# Onde testar
- Domínio (regras de agenda, status de sessão, regras de pagamento): unit.
- Use-cases (CRUD + orquestração): integration (mocks do Directus).
- RBAC + multi-tenant + fluxos principais: E2E (Playwright).

# Playwright (obrigatório)
## Regras
- Seletores: `getByRole/getByLabel/getByText` > `data-testid`.
- Proibido `waitForTimeout`.
- Credenciais de teste **via env/CI secret** (nunca hardcode).

## Casos mínimos (por feature)
- Happy path.
- 401/403 (RBAC).
- “Tenant isolation”: usuário A não vê dados do tenant B.
- Erro de rede + retry.

# CI (mínimo)
- install (lockfile) + lint + typecheck + tests + playwright report.

# PR checklist (curto)
- [ ] Testes cobrindo mudança.
- [ ] RBAC aplicado via `useRBAC`.
- [ ] Sem dados sensíveis em logs.

# Anti-padrões
- E2E frágil (CSS selectors / timeouts).
- Lógica de negócio em componente.
