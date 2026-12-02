---
date: 2026-12-01
projeto: zen-ai-workflow
type: research
status: done
tags: [openbot, agentes, multiagente, git, branches, delegacao, curso]
---

# OpenBot: campos de agente, delegação e branches com vários agentes de IA

Pesquisa feita em 2026-12-01 (agente Sonnet, a pedido do Gabriel, revisada no Claude Code/Opus) para decidir como
os agentes do OpenBot do Registoo trabalham no git e como escrever a Descrição de cada um. Aplicada em: mapa
`_docs/agentes/README.md` (seção 4), almas em `_docs/agentes/` e `registoo-check/marketing/README.md` ("Branches e
passagem entre agentes", PR #431).

**Por que guardar:** é conhecimento raro e prático (o OpenBot quase não tem comunidade nem documentação sobre isso).
Base possível para um **curso ou conteúdo pago** sobre operar um time de agentes de IA de verdade: definição no git,
três camadas (alma, manual, mudanças), delegação e git entre agentes.

## 1. OpenBot (evidência: código-fonte do `nightly-labs/openbot`, branch `main`)

Arquivos lidos:
[`src/backend/agent/developer-instructions.ts`](https://github.com/nightly-labs/openbot/blob/main/src/backend/agent/developer-instructions.ts)
(o prompt de cada agente),
[`src/backend/openbot-tools.ts`](https://github.com/nightly-labs/openbot/blob/main/src/backend/openbot-tools.ts)
(`list_agents`, `read_agent`),
[`packages/contracts/src/input-limits.ts`](https://github.com/nightly-labs/openbot/blob/main/packages/contracts/src/input-limits.ts)
(limites).

### Nome, Título e Descrição

- **Limites:** nome 80, título 120, descrição 2.000, Instruções 32.000, memória 500 por item (contexto de memória
  até 8.192 bytes,
  [`agent-memory-context.ts`](https://github.com/nightly-labs/openbot/blob/main/packages/contracts/src/agent-memory-context.ts)).
- O prompt de cada agente leva o próprio perfil (`id`, `name`, `title`, `description`): "Your profile title and
  description are your standing remit; a more specific current request comes first".
- Colegas da mesma seção da barra lateral aparecem no prompt como `{id, name, title}`, sem a descrição.
- `list_agents` devolve nome, título e descrição **cortada em 300 caracteres** ("read_agent has all").
- Regra de delegação: "match the work to titles and descriptions, not names; … Choose the more specific fit".
- **Conclusão:** não pôr o nome na Descrição (já vai à parte e não pesa na delegação); terceira pessoa; o essencial e o
  "não faz" nos 300 primeiros caracteres.
- A skill de marketplace
  [`agent-designer`](https://github.com/nightly-labs/openbot/blob/main/marketplace/production-catalog/skills/agent-designer/SKILL.md)
  orienta: um trabalho só, "anti-jobs" (o que nunca faz, porque o vizinho faz), voz em poucas palavras, quando
  acorda, o "como" concreto, nome curto. Incoerência: ela chama a descrição de "persona inteira", enquanto o prompt
  do app a trata como escopo e manda regras para as Instruções.

### Descrição x Instruções x Memória

- **Instruções:** arquivo `AGENTS.md` (ou `CLAUDE.md`) na pasta própria do agente
  (`~/OpenBot/Agents/agent-<uuid>/`; na VPS, `/var/lib/openbot/OpenBot/Agents/...`). O prompt manda gravar ali toda
  regra durável do usuário ("always, never"), em bullets curtos, sem duplicar, e **não na memória**. Valem acima das
  orientações padrão, mas não mudam segurança, aprovações e formato de mensagem entre agentes.
- `AGENTS.md` de outras pastas (ex.: o do repositório) entra como "project context", abaixo das Instruções.
- **Delegação:** "A teammate cannot see your chat or memory. Write one message that stands alone" (objetivo, contexto
  e o que conta como resultado).

### Vários agentes no mesmo repositório

- **Não há** doc, exemplo nem issue sobre isso. O OpenBot não coordena git entre agentes: a convenção é sua.
- Único trecho sobre git: em threads laterais do mesmo agente, não rodar `checkout`, `switch`, `reset`, `stash`,
  `rebase` nem `commit` sem o usuário pedir (as threads dividem a pasta).
- Rodapé de co-autor nos commits por padrão (desliga com `openbot.set_commit_co_author`).
- Comunidade (Discord, Reddit, vídeos): praticamente nada além de marketing (Product Hunt) e posts de fornecedor
  ([Hindsight, memória](https://hindsight.vectorize.io/blog/2026/10/29/openbot-persistent-memory)). Busca geral, não a
  fundo.

## 2. Prática geral com agentes de IA no mesmo repositório

**Docs oficiais:**
- Claude Code: [worktrees](https://code.claude.com/docs/en/common-workflows) para sessões paralelas, uma branch por
  worktree.
- GitHub Copilot coding agent: [uma branch e uma PR por tarefa](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent),
  limitado por rulesets e proteção de branch.
- Cursor e Devin: não lidos (link redirecionou / não consultado).

**Comunidade (blogs, não padrão):**
- "Um agente, uma tarefa, uma branch, uma worktree"
  ([KDnuggets](https://www.kdnuggets.com/git-worktrees-for-ai-development),
  [Upsun](https://developer.upsun.com/posts/ai/git-worktrees-for-parallel-ai-coding-agents)).
- PR como portão, com revisão e CI como PR de pessoa.
- **Merge em série:** "parallel building is okay, parallel merging is not"; começar com poucos agentes e crescer
  com a capacidade de revisar.
- Arquivo compartilhado (calendário, índice): fragmentos por agente consolidados num passo só, entradas só de
  acréscimo, ou reivindicar o arquivo antes
  ([many workers one repo](https://kody-w.github.io/2026/04/17/many-workers-one-repo/),
  [travas por arquivo](https://dev.to/authora/stop-your-ai-coding-agents-from-fighting-file-level-locking-for-shared-codebases-3pej));
  fontes pouco rigorosas.
- **Passagem em série na mesma branch:** nenhuma fonte encontrada; as fontes tratam de agentes em paralelo.

## 3. O que decidimos com isso (Registoo, 2026-12-01)

- **Uma branch por peça**, que passa de agente em agente, **um dono por vez** (commit e push antes de passar, pull
  antes de mexer). É a parte sem respaldo de fonte, por isso a regra explícita.
- **Pauta da semana numa branch própria**, mergeada antes das peças (o calendário é o arquivo compartilhado).
- **Mensagem de passagem autossuficiente** (branch, pasta, pronto, falta).
- **PR por peça, merge uma de cada vez.**
- Descrição sem o nome, em terceira pessoa, com "não faz", dentro de 300 caracteres; Núcleo nas Instruções.
- **Ideia para depois:** gerar o calendário da semana a partir do bloco de status de cada peça, em vez de editá-lo à
  mão (inferência a partir das fontes de fragmentos; não é prática documentada).

## 4. Ganchos para um curso (rascunho)

- Por que a definição do agente não pode morar só no servidor (lição do Hermes) e as três camadas.
- Como o OpenBot monta o prompt e decide delegação (o que conta: título, descrição, os 300 caracteres).
- Git para times de agentes: branch por tarefa, um dono por vez, mensagem autossuficiente, merge em série, o arquivo
  compartilhado como gargalo.
- O registro de mudanças (`MUDANCAS.md`) como "canal de comunicação" com agentes sem editar cada um à mão.
