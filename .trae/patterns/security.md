---
title: "TRAE Rules — Segurança (Votação de Ideias)"
scope: "React (front) + Directus (back externo) via SDK"
last_updated: "2026-04-22"
---

# Objetivo (token-min)
Proteger **dados sensíveis de saúde/PII** (prontuário/anamnese/sessões/pagamentos) e evitar vazamentos entre tenants.

# MUST / NEVER
## Segredos
- NEVER commitar: tokens, credenciais, PATs, comandos `docker login` com token.
- Config via env; **qualquer** valor no bundle do React é público.

## Multi-tenant (crítico)
- MUST garantir **isolamento por tenant**: nenhuma tela/query pode expor dados de outro tenant.
- Segurança real é no Directus (Policies/Permissions). Front só faz *gating de UX*.

## RBAC (fonte única)
- MUST usar permissões do Directus:
  - `user.permissions` + `useRBAC.hasPermission(collection, action)`.
- NEVER hardcode permissões/roles; usar sempre `collection:action` (ex.: `patients:read`).

## Sessão / autenticação
- Tokens: preferir memória; se persistir, justificar (risco XSS).
- NEVER colocar token em URL/querystring.
- Logout: limpar estado + invalidar no servidor quando suportado.

## Conteúdo e XSS
- NEVER `dangerouslySetInnerHTML` (exceto sanitizado + aprovado).
- Renderizar texto como texto; sanitizar entradas/saídas que possam virar HTML.

## API (Directus SDK)
- MUST centralizar SDK em `services/directus/*` e padronizar:
  - timeout, retry (quando fizer sentido), tratamento de erro, tipagem.
- NEVER logar payloads com PII/PHI (anamnese/notas).

## CSRF / CORS / headers
- Usar HTTPS em prod.
- Conferir CORS/headers no servidor; o front deve consumir apenas `DIRECTUS_URL` permitido.

## Dados sensíveis na UI
- Minimizar exposição: mascarar/ocultar por padrão quando fizer sentido (ex.: identificadores).
- Evitar screenshots/exports sem necessidade (produto decide; se existir, auditar).

# Playwright — testes mínimos
- Acesso: rota protegida não abre sem auth.
- RBAC: ação proibida não aparece e não executa.
- Tenant: usuário de tenant A **nunca** vê registros do tenant B (cenário E2E).
- XSS básico: input com `<script>` renderiza como texto.

# PR checklist (curto)
- [ ] Sem segredos no diff.
- [ ] RBAC via `useRBAC` aplicado em UI.
- [ ] Isolamento multi-tenant preservado.
- [ ] Sem logs com dados sensíveis.
- [ ] E2E Playwright cobrindo mudança crítica.
