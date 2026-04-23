---
title: "TRAE Rules — Design (UI/UX) (Votação de Ideias)"
scope: "React + RadixUI | tons de azul | UI clínica"
last_updated: "2026-04-22"
---

# Objetivo (token-min)
UI clínica consistente, rápida e acessível (Radix), com foco em **clareza** e **redução de erros**.

# MUST
## Cores (tons de azul)
- Base: Roxo (primary).
- Tokens mínimos: `primary`, `bg`, `surface`, `text`, `muted`, `border`, `danger`, `success`, `warning`, `info`.
- Contraste WCAG AA.

## Layout
- Responsivo (mobile/desktop).
- Espaçamento em escala fixa (4/8/12/16/24/32).
- Header: título do sistema, menu, usuário logado.

## Formulários (padrão do projeto)
- Botões em formulários:
  - Sempre agrupados à esquerda no rodapé do formulário.
    - Cancelar = secundário à esquerda
    - Salvar = primário à direita
  - Excluir = danger outlined no rodapé (à esquerda)
- Responsivo (mobile + desktop).
- Validar campos obrigatórios; desabilitar salvar quando inválido.
- Mensagens curtas, acionáveis.

## Componentes (RadixUI)
- Preferir: Dialog, Dropdown, Tooltip, Tabs, Popover, Toast, Select.
- Nunca quebrar foco/keyboard/ARIA.

## Navegação
- Menu: Início (Agenda), Pacientes, Sessões, Pagamentos, Relatórios.
- Sempre indicar contexto do paciente selecionado (evitar edição no paciente errado).

## Microcopy
- Tom: profissional, empático, direto.
- Erro: o que aconteceu + como resolver + retry quando possível.

## Estados obrigatórios
- loading / empty / error(+retry) / success.

# i18n (se existir no projeto)
- Proibir texto hardcoded: usar `t(key)`.
- Manter `pt-br` e `en-US` (se já estiver ativo).

# Anti-padrões
- Cor como único indicador de estado.
- Componentes duplicados “quase iguais”.
- Animações pesadas; respeitar `prefers-reduced-motion`.
