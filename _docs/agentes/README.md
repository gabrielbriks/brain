---
date: 2026-11-30
tipo: documentation
status: active
tags: [system, agentes, openbot, ecossistema, mapa, protocolo]
---

# Mapa do ecossistema de agentes

**Porta de entrada única** para qualquer pessoa ou agente (Claude Code, Antigravity, os próprios agentes do OpenBot ou
um agente que ainda não existe) que precise entender, analisar, mudar ou criar um agente. Leia isto antes de mexer em
qualquer agente: é o que garante que todo mundo trabalhe nas mesmas páginas, sem ponto cego.

Origem do desenho: [[2026-11-23-arquitetura-inicial-equipe-agentes-openbot]] (Decisão A: primeiro o sistema, depois as
instruções). Esta estrutura em três camadas foi decidida em 2026-11-30 (plan-050 do `registoo-check`).

---

## 1. As três camadas (cada coisa num lugar só)

| Camada | O que é | Onde mora | Quem muda e quando |
|---|---|---|---|
| **1. Alma (identidade)** | Quem o agente é em qualquer projeto: essência/DNA, tom, postura, papel no time, fronteiras com os outros, limites universais, onde atua e o núcleo colado no OpenBot | **Aqui**: `_docs/agentes/<nome>.md` | Raramente; quando o Gabriel lapida a alma ou o papel |
| **2. Manual de operação** | Como o agente trabalha **num projeto**: o que ler, onde entregar, rotinas, travas e skills daquele projeto | No repositório do projeto: `.agents/agentes/<nome>.md` (ex.: `registoo-check`). A Gabs opera no próprio Brain (o manual dela é o `AGENTS.md` do Brain + a alma) | Junto com o fluxo do projeto, por PR |
| **3. Registro de mudanças** | Uma entrada datada por mudança que os agentes precisam aplicar | Alma: `_docs/agentes/MUDANCAS.md`. Operação: `.agents/MUDANCAS.md` de cada projeto | Por quem fez a mudança, **no mesmo commit** |

Analogia: a alma é quem a pessoa é; o manual é o jeito de trabalhar de cada cliente. O Fury é o mesmo no Registoo ou
no Pictae; o manual muda.

**No app do OpenBot, por agente, só dois textos vindos da alma:** o **Título e a Descrição** (curtos: é o que os
outros agentes leem para decidir a quem delegar) e o **Núcleo**, colado no campo **Instruções**. Os dois ficam em
seções próprias de cada alma.

**Fora do git (configurado no app do OpenBot):** modelo, nível de esforço, rotinas agendadas, MCPs e credenciais. O
registro do que está configurado fica no runbook [[2026-11-27-runbook-setup-vps-openbot]] (seção 6); a escolha de modelo
por papel, na [[2026-11-23-matriz-de-modelos-equipe-agentes-openbot]].

**Histórico (o "como chegamos aqui"):** os blueprints datados em `_docs/2026-11-2*-blueprint-*.md`. Não são mais a
definição viva; cada um aponta para a alma correspondente.

---

## 2. Os esquadrões

### Startup (Brain + projetos da startup; hoje 100% Registoo)

| Agente | Papel | Alma | Repositórios | Manual de operação |
|---|---|---|---|---|
| **Gabs** | Secretária do Brain e chefe de gabinete; triagem do que chega | [gabs.md](gabs.md) | `brain` | `AGENTS.md` do Brain |
| **Fury** | Estrategista de marketing e growth; agenda e publica com aprovação | [fury.md](fury.md) | `registoo-check`, `brain` | `registoo-check/.agents/agentes/fury.md` |
| **Hill** | Roteirista e criadora de conteúdo | [hill.md](hill.md) | `registoo-check`, `brain` | `registoo-check/.agents/agentes/hill.md` |
| **EDITH** | Pesquisadora de mercado, concorrentes, regulatório e dores | [edith.md](edith.md) | `registoo-check`, `brain` | `registoo-check/.agents/agentes/edith.md` |
| **Zoe** | Produtora de vídeo, motion e peças visuais | [zoe.md](zoe.md) | `registoo-check`, `brain` | `registoo-check/.agents/agentes/zoe.md` |

Linha de montagem:

```text
[Gabriel] ──ideias──▶ [Gabs: captura e triagem] ──sugere encaminhamento (Gabriel confirma)──┐
                                                                                            ▼
[EDITH] ──dossiê, dores, trends──▶ [Fury] ──briefing e pauta──▶ [Hill] ──roteiro aprovado──▶ [Zoe]
                                     ▲  │                                                     │
                       métricas ─────┘  └──agenda/publica (só aprovado)◀── [Gabriel aprova] ◀─┘
```

### Casa / família (isolado da startup)

| Agente | Papel | Alma | Repositórios | Manual de operação |
|---|---|---|---|---|
| **Remy** | Gestora da casa, despensa e compras (`xtoque`), com o Gabriel e a Luana | [remy.md](remy.md) | `xtoque` (somente leitura no git) | `xtoque/.agents/agentes/remy.md` |

A Remy não conversa com o esquadrão da startup nem trabalha em projeto dele. A alma dela mora aqui porque é aqui que
o Gabriel mantém o ecossistema inteiro; ela só **lê** a própria alma (ver "Isolamento" em [remy.md](remy.md)).

---

## 3. Protocolo para mudar, refinar ou criar um agente (vale para qualquer origem)

1. **Leia este mapa e a alma do agente.** Se a mudança envolve um projeto, leia também o manual dele no repositório.
2. **Classifique a mudança:**
   - muda quem ele é, como pensa, como fala, o papel no time ou um limite universal → **alma** (aqui);
   - muda como ele trabalha num projeto (arquivos, rotinas, travas, entregas) → **manual** (no repositório);
   - muda modelo, esforço, rotina agendada ou MCP → **app do OpenBot** + registro no runbook (seção 6).
3. **Edite só o arquivo certo.** Não copie regra de um arquivo para outro: aponte.
4. **Registre** a mudança no `MUDANCAS.md` da camada (alma aqui; operação no projeto), no mesmo commit.
5. **Mudou a Descrição ou o Núcleo** (seções "Descrição no OpenBot" e "Núcleo para o OpenBot" da alma)? Avise o
   Gabriel para colar de novo no app. É o único caso que exige ação manual dele.
6. **Agente novo:** escreva a alma aqui (use uma existente como modelo e a
   [[2026-11-23-arquitetura-inicial-equipe-agentes-openbot]] para as fronteiras), acrescente-o nas tabelas da seção 2,
   crie o manual em cada projeto onde ele atua e registre nos dois `MUDANCAS.md`. Se ele muda a fronteira de outro
   agente, atualize a alma do outro também.
7. **Commit e push** seguindo o `AGENTS.md` do Brain (e PR no projeto).

Quem muda um agente sem passar por aqui cria um ponto cego. Se você é um agente e encontrou uma melhoria para outro
agente (ou para você), proponha ao Gabriel seguindo este protocolo; não aplique em alma alheia sem aprovação.

---

## 4. Os campos do agente no OpenBot

Conferido no código do OpenBot (`nightly-labs/openbot`, 2026-12-01):

| Campo | Limite | O que é | O que vai nele |
|---|---|---|---|
| **Título + Descrição** | título 120, descrição 2.000 caracteres | O "remit" (escopo fixo) do agente: entra no prompt dele e é o que os outros comparam para decidir a quem delegar | A seção "Descrição no OpenBot" da alma |
| **Instruções** | 32.000 caracteres | O arquivo `/var/lib/openbot/OpenBot/Agents/agent-<uuid>/AGENTS.md`, na pasta própria do agente (não é o `AGENTS.md` dos repositórios), carregado em todo turno; define persona, idioma, formato e delegação. Confirmado em 2026-12-01: o Fury é o `agent-3676f684-…` | O Núcleo da alma: quem ele é e o ritual de início (atualizar os repositórios, ler alma, manual e mudanças novas) |

**Como o OpenBot usa os campos** (código-fonte, 2026-12-01; pesquisa completa em
[[2026-12-01-openbot-campos-de-agente-e-branches-multiagente]]):
- A delegação casa o trabalho com **título e descrição, não com o nome** (o nome já vai à parte). A lista de agentes
  (`list_agents`) mostra só os **300 primeiros caracteres** da descrição; o texto inteiro, só com `read_agent`.
- Por isso a Descrição é escrita em **terceira pessoa, sem o nome**, com o essencial e o **"não faz"** (quem faz o
  trabalho vizinho) nos 300 primeiros caracteres. Tom de instrução ("Você é...") é das Instruções.
- **Um agente não vê o chat nem a memória do outro:** a mensagem de delegação ou de passagem tem que se bastar
  sozinha (objetivo, contexto, o que conta como entregue). A memória de cada agente é pequena (500 caracteres por
  item) e privada.
- Em threads paralelas do mesmo agente, o OpenBot orienta não rodar `switch`, `commit` ou `rebase` sem o usuário
  pedir (dividem a pasta). Se um agente hesitar no ritual do Núcleo por isso, deixar explícito no Núcleo que o ritual
  é pedido do Gabriel.
- O OpenBot põe rodapé de co-autor nos commits por padrão (mostra qual agente commitou); não remover.

O resto o agente lê do git. Assim nada da definição existe só dentro de um servidor (lição do Hermes,
[[2026-11-20-agente-secretario-do-brain]]), e a troca de servidor não perde nada.

**Cuidados que vêm do próprio OpenBot:**
- Até 2026-12-01 a definição de cada agente estava colada na **Descrição** (o limite de 2.000 caracteres anotado no
  runbook era o dela). A Descrição volta a ser curta e a definição vai para as Instruções.
- O OpenBot orienta o agente a gravar toda regra duradoura ("sempre", "nunca") nas próprias Instruções. Para a regra
  não ficar escondida fora do git, cada Núcleo manda o agente propor a mudança na alma ou no manual.
- **Link simbólico das Instruções para o Brain: avaliado e arquivado (2026-12-01).** Seria possível apontar o
  `AGENTS.md` da pasta do agente para o Brain, mas o Núcleo é uma seção da alma (não um arquivo) e o botão Editar, ou
  o próprio agente gravando uma regra, escreveria direto no clone do Brain, sem PR. O Núcleo quase não muda; colar à
  mão (passo 5 do protocolo) é mais seguro.
- O OpenBot tem controle de acesso por pasta (pastas anexadas, excluídas e modo de acesso imposto), um caminho
  possível para endurecer o isolamento da Remy no futuro.

---

## 5. Levar para outros projetos (e, quem sabe, para fora)

- A alma não muda de projeto. Um projeto novo ganha `.agents/agentes/<nome>.md` e `.agents/MUDANCAS.md`, usando os do
  `registoo-check` como modelo (o modelo genérico vai para o `zen-ai-workflow`).
- O agente ganha o clone do repositório novo na VPS e uma linha no ritual do núcleo.

---

## 6. Pendências conhecidas (anotadas, para não virarem ponto cego)

- **Isolamento da Remy é por instrução, não por sistema:** todos os agentes rodam como o mesmo usuário `openbot` na VPS,
  então a separação de workspaces depende das regras. Endurecer (usuário de sistema separado para o esquadrão Casa) fica
  para quando o esquadrão crescer.
- **Benchmark da Zoe** (Opus 5.5 vs. Gemini 4 Carbon/Neon, Frente B): [[2026-11-25-benchmark-zoe-opus-vs-gemini]], sem
  resultado ainda.
- **Autoria dos commits dos agentes (explorar depois):** todos rodam como o usuário `openbot`, e o `.gitconfig` global
  dele assina como "Gabs (OpenBot)". No Brain, o commit da EDITH de 2026-12-02 (`a9f04d7`) saiu como da Gabs; no clone
  do `registoo-check` a assinatura é "OpenBot Team". Não quebra nada, mas o histórico não diz quem fez o quê. Pistas
  para avaliar: o rodapé de co-autor que o OpenBot já põe nos commits; `git -c user.name=... commit` (ou
  `GIT_AUTHOR_NAME`) no ritual de cada Núcleo; variável de ambiente por agente, se o OpenBot permitir. E as PRs saem
  todas como do Gabriel (o token é dele; runbook, seção 5.2.1).
- ~~Recorte do clone do `registoo-check` na VPS com `docs/learnings` e `docs/plans`~~ (feito em 2026-12-01, plan-050
  F5; o clone está no `develop`).
