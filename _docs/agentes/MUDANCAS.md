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
