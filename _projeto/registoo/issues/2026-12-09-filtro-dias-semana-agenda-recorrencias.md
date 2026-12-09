---
date: 2026-12-09
projeto: registoo
type: issue
status: open
priority: medium
tags: [agenda, recorrencias, filtro, ux, frontend]
---

# Filtro por dias da semana na tela Agenda - Recorrências

## Contexto

Na tela **Agenda - Recorrências** (`/dashboard/appointments`, aba **Recorrências**), hoje só é possível filtrar as recorrências por **nome do paciente** e por **status (ativo/inativo)**.

Quando o usuário precisa revisar ou gerenciar recorrências de um dia específico (por exemplo, todas as recorrências que caem às segundas e quartas), precisa percorrer a lista manualmente.

## O que precisa ser feito

Adicionar um novo filtro por **dias da semana** na aba **Recorrências** de `/dashboard/appointments`, permitindo filtrar as recorrências pelos dias em que acontecem (em conjunto com os filtros existentes de paciente e ativo/inativo).

## Critérios de aceite (sugeridos para o Claude local)

- [ ] Exibir filtro de dias da semana (Seg, Ter, Qua, Qui, Sex, Sáb, Dom) na barra de filtros da aba **Recorrências** em `/dashboard/appointments`.
- [ ] Permitir selecionar um ou mais dias da semana (ou limpar a seleção para exibir todos).
- [ ] Combinar o filtro de dias da semana com os filtros já existentes (nome do paciente e status ativo/inativo).
- [ ] Garantir responsividade no mobile/PWA e manter o padrão visual do sistema (DNA Zen Tech: clareza e fricção zero).
- [ ] Manter compatibilidade com a consulta/paginação atual (client-side ou query/API, conforme a arquitetura existente da aba).

## Origem

Solicitado pelo Gabriel em 2026-12-09 para implementação pelo Claude Code local.

## Issue no GitHub

- [gabrielbriks/registoo-check#510](https://github.com/gabrielbriks/registoo-check/issues/510) (labels: `evolution`, `enhancement`, `user-story`)
