---
title: "TRAE Rules — Arquitetura (Votação de Ideias)"
scope: "React + RadixUI (front) | Directus (back externo) via SDK"
last_updated: "2026-04-22"
---

# Objetivo (token-min)
Arquitetura simples, testável e compatível com:
- **Directus RBAC (Policies/Permissions)** como autoridade.
- **React + RadixUI** no front.
- **Playwright** como padrão de E2E.

# Regras de arquitetura (MUST)
## Camadas
- UI (React/Radix) **não** acessa Directus diretamente.
- Use-cases (aplicação) orquestram fluxo.
- Domínio (regras) é puro/determinístico.
- Infra (`services/directus`) encapsula SDK e erros.

## RBAC (obrigatório)
- Fonte única: `user.permissions` + `useRBAC.hasPermission(collection, action)`.
- Nunca hardcode permissões/roles.

## Directus SDK
- `services/directus/repositories/*`: CRUD por coleção (ideas, votes).
- Padronizar erros (401/403/404/validation/network).
### Estrutura de dados
Consultar mcp_directus para entender a estrutura de dados.
- Coleção `ideas` (ideas).
- Coleção `votes` (votes).
- Coleção `directus_users` (users).

```
src/
  app/ (providers, router, rbac)
  pages/
  components/
  features/
    ideas/
    votes/
    account/ (usuários/tenants)
  services/directus/
  styles/
  lib/
```
# Docker (somente front)
- Directus roda separado.
- Multi-stage: build -> servir estático (Nginx) salvo necessidade do builder.
- Nunca embutir segredos no build; usar env conforme estratégia do app.

# Anti-padrões
- SDK no componente UI.
- “Service” gigante sem fronteiras.
- Regra de negócio espalhada em páginas.
