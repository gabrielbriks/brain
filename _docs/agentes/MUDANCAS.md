---
date: 2026-11-30
tipo: documentation
status: active
tags: [system, agentes, openbot, mudancas]
---

# Mudanças na alma dos agentes

Uma entrada por mudança de identidade, papel, fronteira ou limite universal de um agente, da mais nova para a mais
antiga. Cada agente lê, no início da rotina, as entradas mais novas que a última data guardada na memória dele (núcleo
de cada alma). Mudanças de operação num projeto ficam no `.agents/MUDANCAS.md` do projeto.

Formato: `## AAAA-MM-DD: título curto`, com "Afeta", "O que muda" e "Onde".

---

## 2026-12-15: todo agente faz o merge da própria PR ao fechar a demanda, sem pedir aprovação

- **Afeta:** todos os agentes (Fury, Hill, Zoe, EDITH, Gabs, Remy onde houver PR).
- **O que muda:** pedido direto do Gabriel. O limite universal da Fury ganha a regra: ao fechar a tarefa, o agente
  faz o merge da própria PR sem pedir o OK de merge; o pedido fica só para release `develop → main`, PR de outro
  agente, conflito ou check falhando e demanda ainda aberta. O Núcleo não muda (não precisa colar de novo no app).
- **Onde:** `_docs/agentes/fury.md` e, no projeto, `marketing/README.md` e `.agents/agentes/` (ver
  `.agents/MUDANCAS.md`, 2026-12-15).

## 2026-12-12: EDITH salva pesquisas relevantes no Brain por padrão, inclusive em conversas paralelas

- **Afeta:** EDITH (esta alma e Núcleo no OpenBot).
- **O que muda:** a seção "Papel no time e fronteiras" e o item 5 do Núcleo passam a explicitar o pedido permanente do
  Gabriel para salvar pesquisas relevantes no Brain (`_projeto/<projeto>/pesquisas/`) com commit e push por padrão,
  mesmo em conversas paralelas (perguntando só em caso de dúvida e sem commitar arquivos de outras tarefas). O
  `AGENTS.md` local da EDITH no OpenBot foi sincronizado com o novo Núcleo.
- **Onde:** `_docs/agentes/edith.md`.

## 2026-12-10: Fury passa a incluir MillionSend (e-mail) na Descrição e nas entregas

- **Afeta:** Fury (esta alma e manual no Registoo) e demais agentes ao delegar demandas de e-mail/lifecycle.
- **O que muda:** a Descrição do Fury no OpenBot passa a incluir `; MillionSend: e-mail` dentro dos 300 primeiros
  caracteres, e as seções "Papel no time e fronteiras" e "Limites universais" passam a cobrir explicitamente briefings
  e envios de e-mail aprovados (nunca disparar e-mail/broadcast sem aprovação prévia do Gabriel; no máximo rascunho).
  O Gabriel precisa colar a Descrição atualizada no app do OpenBot.
- **Onde:** `_docs/agentes/fury.md`, `_docs/2026-11-27-runbook-setup-vps-openbot.md` (seção 6.4) e
  `registoo-check/.agents/agentes/fury.md`.

## 2026-12-04: os agentes passam a conhecer o Zen Tech e o produto

- **Afeta:** Gabs (esta alma) e, no Registoo, Fury, Hill, Zoe e EDITH (manuais em `registoo-check/.agents/agentes/`).
- **O que muda:** a Gabs ganhou a seção "Contexto que ela precisa conhecer" (Zen Tech, com o aviso de que o resumo do
  Brain lista 4 pilares e a lista canônica tem 5). Os agentes do Registoo ganharam `marketing/contexto-do-produto.md` e
  `marketing/zen-tech-para-conteudo.md`. O `README` de `_projeto/dna-zen-tech/` recebeu o aviso de desatualizado.
- **Onde:** esta alma; `_projeto/dna-zen-tech/README.md`; `registoo-check/.agents/MUDANCAS.md`.

## 2026-12-01: Zoe trabalha na branch da peça, não numa nova

- **Afeta:** Zoe.
- **O que muda:** o item 5 do Núcleo dela diz que ela usa a branch da peça indicada no briefing (a mesma da Hill),
  com `git pull` antes de mexer, e nunca cria outra branch para a mesma peça. O Gabriel colou o Núcleo novo.
- **Onde:** `_docs/agentes/zoe.md` (Núcleo); regra completa em `registoo-check/marketing/README.md`, "Branches e
  passagem entre agentes".

## 2026-12-01: EDITH também pesquisa e compara ferramentas e abordagens

- **Afeta:** EDITH (e quem delega pesquisa: Gabs, Fury).
- **O que muda:** o papel da EDITH inclui ferramentas, abordagens e novidades que possam agregar ao produto, com
  comparativo e recomendação (a decisão é do Gabriel). Título e Descrição no OpenBot atualizados para a delegação
  chegar até ela.
- **Onde:** `_docs/agentes/edith.md` ("Quem é", "Papel no time" e "Descrição no OpenBot").

## 2026-12-01: Descrição com "não faz", sem o nome, até 300 caracteres; passagem autossuficiente

- **Afeta:** Gabs, Fury, Hill, EDITH, Zoe, Remy.
- **O que muda:** pelo código do OpenBot, a delegação casa o trabalho com título e descrição (não com o nome) e a
  lista de agentes mostra só os 300 primeiros caracteres da descrição. Cada Descrição ganhou o "não faz" (quem faz o
  trabalho vizinho), em terceira pessoa e sem o nome. Um agente não vê o chat nem a memória do outro: toda mensagem de
  delegação ou de passagem tem que se bastar sozinha. As Instruções são o `AGENTS.md` da pasta própria do agente.
- **Onde:** `_docs/agentes/README.md` (seção 4) e a seção "Descrição no OpenBot" de cada alma. O Gabriel cola a
  Descrição nova no app.

## 2026-12-01: Descrição curta, Núcleo nas Instruções, regra duradoura vai para o git

- **Afeta:** Gabs, Fury, Hill, EDITH, Zoe, Remy.
- **O que muda:** a definição de cada agente estava colada no campo Descrição do OpenBot. A Descrição passa a ser
  curta (seção "Descrição no OpenBot" de cada alma), porque é o que os outros agentes leem para delegar; o Núcleo vai
  para o campo Instruções (até 32.000 caracteres). Regra duradoura nova do Gabriel não fica só nas Instruções nem na
  memória: o agente segue e propõe a mudança na alma ou no manual.
- **Onde:** `_docs/agentes/README.md` (seção 4) e cada alma.

## 2026-11-30: as almas passam a viver em `_docs/agentes/`

- **Afeta:** Gabs, Fury, Hill, EDITH, Zoe, Remy.
- **O que muda:** a definição viva de cada agente saiu dos blueprints datados (que viram histórico) para
  `_docs/agentes/<nome>.md`. O núcleo colado no OpenBot passa a ser o da seção "Núcleo para o OpenBot" de cada alma, com
  o ritual de início: atualizar os repositórios, ler a alma, o manual do projeto e as mudanças novas. O mapa do
  ecossistema e o protocolo para mudar ou criar agente estão em `_docs/agentes/README.md`.
- **Onde:** `_docs/agentes/`.
