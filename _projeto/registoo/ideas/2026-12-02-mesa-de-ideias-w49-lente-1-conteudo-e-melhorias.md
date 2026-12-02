---
date: 2026-12-02
projeto: registoo
type: idea
status: open
priority: high
tags: [registoo, mesa-de-ideias, w49, conteudo, produto, lente-1, edith, fury]
---

# Mesa de Ideias (2026-W49) — Ideias de Conteúdo e Melhorias de Produto (Lente 1)

Pauta consolidada pela **EDITH** a partir da 1ª varredura semanal (**Lente 1 — Voz Real do Cliente + Pulso de Trends**, 2026-12-02) para discussão e filtro na **Mesa de Ideias** desta semana com o **Gabriel** e o **Fury**.

- **Dossiê completo (fontes primárias e links):** [[2026-12-02-varredura-lente-1-voz-real-do-cliente-e-pulso-trends]]
- **Banco de dores atualizado (PR aberto no `registoo-check`):** [PR #439](https://github.com/gabrielbriks/registoo-check/pull/439) (`marketing/dores-lente-1-2026-12-02` → `develop`)
- **Detalhamento técnico das melhorias de produto:** [[2026-12-02-melhorias-produto-dores-lente-1]]

> **Travas obrigatórias para o filtro do Fury e futuros roteiros da Hill (`.agents/product-marketing.md`):**
> 1. **Nunca citar concorrentes pelo nome** em peça pública sem decisão explícita do Gabriel (os nomes abaixo existem só para rastreabilidade de fonte).
> 2. **Vocabulário 100% assistencial pelo sentido:** o Registoo registra a *sessão do paciente* (Iniciar/Finalizar Atendimento, Registro Assistencial, Perímetro de Atendimento, Evolução Clínica, Painel Assistencial) — nunca ponto, batida, jornada ou controle de equipe.
> 3. **Tom leve nas redes** (conversa de café, sem cara de comunicado/RH) e **sem citar "glosa"** nos ganchos de conflito geral de evolução e repasse (para abraçar tanto clínicas particulares quanto convênios).
> 4. **Nunca anunciar melhoria de backlog como função pronta:** só mostrar o que já existe hoje no app.

---

## Bloco 1 — Ideias de Conteúdo (para filtro de pauta do Fury)

### Resumo comparativo para priorização na Mesa

| # | Ideia / Ângulo | Persona | Etapa do Funil | Canal & Formato Sugerido | Evidência / Fonte |
|---|---|---|---|---|---|
| 1 | **Dentro da casa do paciente e o app diz que você não está lá** | Profissional + Gestor | Frio (topo) | TikTok / Reels (`POV` ou `Stick-Figure`, 20–25s) | `[FONTE VERIFICADA]` |
| 2 | **4G fraco na rua, app manda atualizar — ou trava e apaga a evolução** | Profissional *(vetor de indicação)* | Frio → Morno | TikTok / Reels (`POV`, 20–25s) + Carrossel IG | `[FONTE VERIFICADA]` |
| 3 | **Só queria ver o preço e testar — não fazer entrevista de 30 minutos** | Gestor | Morno → Quente (meio/fundo) | Reels (`Crença Quebrada`) + Stories com enquete no IG | `[FONTE VERIFICADA]` |
| 4 | **A família já tem coisa demais pra lidar — não precisa de mais uma senha** | Gestor + Objeção Família | Morno (quebra de objeção) | Carrossel IG (5–6 lâminas) / TikTok modo foto | `[FONTE VERIFICADA]` |
| 5 | **Sem áudio gravado escondido, sem GPS o dia todo e sem suporte-robô** | Profissional + Gestor | Morno (confiança / LGPD) | Carrossel IG / Stories de bastidor | `[FONTE VERIFICADA]` |
| 6 | **Dezembro: fechar o ano sem virar a noite cobrando evolução e conferindo repasse** | Gestor + Profissional | Frio (sazonal W50/W51) | TikTok / Reels (`Stick-Figure` ou `POV`, 20–25s) | `[SEM FONTE — REVISAR ANTES DE CITAR]` *(sazonalidade editorial; dor base verificada)* |

---

### Detalhamento das 6 ideias de conteúdo

#### Ideia 1 — "Você já está na sala do paciente e o app insiste que você não está lá" `[FONTE VERIFICADA]`
- **Dor / sub-dor conectada:** GPS de aplicativo travando o início do atendimento dentro do domicílio por deriva indoor (`marketing/dores-e-subdores.md`, Profissional).
- **Voz real de origem:** *"Agente dentro da casa do pct e fala q n estamos no local"* / *"Não funciona, não deixa fazer o Chek-in, mostra que não estou no lugar"* (reviews 1★ em apps de home care na Google Play).
- **Cena sugerida (0–3s):** terapeuta já dentro da casa/apartamento do paciente, olhando o celular que recusa iniciar a sessão porque o sinal de GPS pulou para a rua de trás.
- **Virada Registoo (só o que já existe):** o **QR Code físico** fica com a família; um toque inicia o atendimento ali, registra a leitura pontual do local e, se algo fugir do Perímetro de Atendimento, a justificativa e a homologação resolvem sem travar a sessão.
- **Potencial estratégico:** conecta diretamente o maior diferencial arquitetural do Registoo (QR Code físico com a família) a uma frustração real e imediata de campo.

#### Ideia 2 — "Faltam 2 minutos pra sessão, 4G lento, e o app exige atualização — ou apaga a evolução" `[FONTE VERIFICADA]`
- **Dor / sub-dor conectada:** app nativo pesado que exige atualização na rua, trava no 4G e apaga a evolução digitada, empurrando o trabalho para a noite no computador (`marketing/dores-e-subdores.md`, Profissional).
- **Voz real de origem:** *"O app trava e não tem como evoluir pelo Celular. Isso é horrível pois gera trabalho depois do horário"* / *"Você está evoluindo o prontuário e do nada ele encerra e fecha. Tudo que foi digitado é perdido!"* / *"sempre tem uma atualização que prejudica nos atendimentos. Pois estamos na rua e dados móveis e lento"* (reviews 1–2★ até nov/2026).
- **Cena sugerida (0–3s):** profissional na porta do paciente com 4G em 1 barrinha vendo a barra de "Atualizando na loja..." — ou terminando um textão de evolução no celular e a tela fechando sozinha.
- **Virada Registoo (só o que já existe):** **PWA leve**, abre direto no navegador e fixa na tela inicial sem loja de apps e sem atualização semanal obrigatória na rua; evolução escrita logo ao terminar a sessão.
- **Potencial estratégico:** peça de alto compartilhamento orgânico entre terapeutas (vetor de indicação para clínicas).

#### Ideia 3 — "Só queria ver o preço e testar — não fazer entrevista de 30 minutos" `[FONTE VERIFICADA]`
- **Dor / sub-dor conectada:** atrito comercial em sistemas do nicho que escondem planos atrás de "agendar demonstração" (`marketing/dores-e-subdores.md`, Gestor — Dor Macro 4).
- **Voz real de origem:** *"Só quero saber valores e usar o aplicativo, não fazer uma entrevista de 30 minutos com alguém pra usar"* / *"solicitar demonstração só pelo site tentou forçar uma exclusividade... sem transparência para planos"* (reviews 1★, jul–ago/2026).
- **Cena sugerida (0–3s):** gestor pesquisando sistema às 22h no celular, clicando em "Planos" e caindo num formulário gigante de *"agende uma reunião comercial"*.
- **Virada Registoo (só o que já existe):** preço aberto na página (planos a partir de R$ 89/mês, conferido em `apps/landing/src/config/plans.ts`), **30 dias grátis sem cartão e sem fidelidade**, começa no mesmo dia — e se quiser conversar, quem constrói responde.
- **Potencial estratégico:** peça de meio/fundo de funil com forte gancho de conversão para `/links` e ótimo formato para Stories com enquete no Instagram (*"Você prefere testar sozinho ou fazer call de 30 min?"*).

#### Ideia 4 — "A família já carrega muita coisa — não precisa de mais um app que dá erro de senha" `[FONTE VERIFICADA]`
- **Dor / sub-dor conectada:** sobrecarga de famílias (especialmente TEA/ABA) com mais um app que não reconhece e-mail ou trava (`marketing/dores-e-subdores.md`, Gestor — Dor Macro 4).
- **Voz real de origem:** *"geram stress e trabalho extra para famílias que ja tem que lidar com as dificuldades sociais, clinicas e financeiras que o autismo gera"* / *"A psicóloga do meu filho cadastrou meu e-mail, mas o app não me reconhe"* (reviews 1–2★).
- **Cena sugerida (0–3s):** mãe/responsável tentando lembrar mais uma senha de aplicativo da clínica no meio da rotina com a criança.
- **Virada Registoo (só o que já existe):** a família **não instala app, não cria conta nem senha** — só guarda o QR Code do paciente. Transparência sem peso extra.
- **Potencial estratégico:** mata preventivamente a objeção clássica do gestor (*"A família vai ter trabalho?"*) com empatia alinhada à voz acolhedora da marca.

#### Ideia 5 — "Privacidade sem susto + suporte de gente de verdade" `[FONTE VERIFICADA]`
- **Dor / sub-dor conectada:** desconfiança com apps intrusivos (relato real de IA gravando conversas pessoais fora de sessão) e frustração com suporte automatizado no WhatsApp (`marketing/dores-e-subdores.md`, Profissional).
- **Voz real de origem:** *"A IA gravou conversas pessoais minhas e de pessoas perto de mim, sem ter sido ativada..."* (jun/2026) e *"Não adianta respostas automatizadas de WhatsApp"* (set/2026).
- **Ângulo editorial:** carrossel direto e calmo de transparência — *"O que o Registoo registra (e o que ele NUNCA faz)"*: registra apenas a sessão do paciente no momento do QR Code; **nunca** grava áudio, **nunca** rastreia localização contínua fora do atendimento, e no suporte **quem constrói responde**.
- **Potencial estratégico:** constrói autoridade ética/LGPD, reduz ansiedade do terapeuta PJ e reforça a diferenciação contra vínculo trabalhista.

#### Ideia 6 (Sazonal — W50/W51) — "Fechar dezembro sem virar a noite cobrando evolução e conferindo repasse" `[SEM FONTE — REVISAR ANTES DE CITAR]`
- **Contexto:** sazonalidade imediata de pré-recesso de fim de ano (clínicas correndo para encerrar evoluções do semestre, ajustar faltas/reposições e fechar repasses antes do Natal/Ano Novo). *Nota: o pulso de sazonalidade é síntese editorial sem estatística primária; a dor base de evoluções atrasadas e fechamento de repasse já está verificada no banco de dores.*
- **Cena sugerida (0–3s):** última semana antes do recesso, grupo da clínica cheio de cobranças de evolução pendente e conferência manual de atendimentos para fechar o repasse antes de viajar.
- **Cuidado editorial:** manter conflito universal (evolução + repasse + combinado vs. realizado), **sem citar "glosa"** no gancho geral.

---

## Bloco 2 — Melhorias de Produto Relevantes (para alinhamento Gabriel + Fury)

> Todas as sugestões abaixo são **ideias de backlog** (ainda não existem no produto) originadas diretamente das queixas mais agudas dos reviews reais da Lente 1. O detalhamento técnico e de LGPD está em [[2026-12-02-melhorias-produto-dores-lente-1]].

| Prioridade sugerida | Melhoria | Dor real que resolve | Valor para Marketing (depois de pronto) |
|---|---|---|---|
| **1. Alta (Quick Win)** | **Selo visual explícito de privacidade na tela de atendimento** (*"Sem áudio · Localização lida apenas no instante do QR Code"*) | Medo real de vigilância/gravação indevida (relato jun/2026 em app ABA) e ansiedade de vínculo | Vira print real fortíssimo para peças de confiança e objeção do profissional |
| **2. Alta (Retenção)** | **Rascunho automático local da evolução (`localStorage`/IndexedDB) + proteção a 4G instável** | Queixa mais visceral de campo: perder todo o texto da evolução quando a tela fecha ou o 4G oscila | Prova concreta de que evoluir no celular em campo é seguro e não gera retrabalho à noite |
| **3. Média-Alta** | **Janela curta de retificação da evolução com trilha de auditoria** | Frustração recorrente em apps de home care por não poder corrigir erro simples após envio | Reforça o discurso de "trilha auditável feita para a vida real de quem atende" |
| **4. Já no roadmap (reforçada)** | **Exportação limpa de histórico/evoluções fora do app (PDF/CSV)** | Evidência adicional de campo (famílias e gestores travados dentro do app concorrente); soma ao alinhamento com a sócia (`2026-11-29`) | Destrava argumento de auditoria/transparência para convênios e famílias |
| **5. Preventiva** | **Observabilidade / saúde de convite e login de profissionais** | Queixa crônica de gestores vendo parte da equipe travada na senha no dia a dia | Sustenta a promessa *"a maioria das equipes opera no mesmo dia"* sem quebrar na escala |

---

## Bloco 3 — Perguntas para Fechar na Mesa de Ideias (Quinta, W49)

1. **Priorização de conteúdo (W50/W51):** das 6 ideias acima, quais **2 ou 3** sobem primeiro para o calendário da próxima semana — e qual delas vale testar no formato **Stick-Figure / POV** (aproveitando o aprendizado do piloto da W49) vs. **Carrossel salvável**?
2. **Alinhamento de funil:** faz sentido encaixar a **Ideia 3 ("sem entrevista de 30 minutos")** como primeira peça explícita de meio/fundo de funil no Instagram (Reels + Stories com enquete) já na W50?
3. **Quick wins de produto → pauta:** o **selo visual de privacidade** e o **rascunho automático local da evolução** entram no backlog imediato do Gabriel (Claude Code) para virarem demonstração real em peças futuras de *"Por dentro do Registoo"*?
4. **Sinal para a Lente 2 (quarta 2026-12-09 — Radar de Concorrentes):** há algum concorrente específico (entre os 6 ABA e os 5 de Home Care) ou critério extra (preço, onboarding, check-in/GPS, vínculo) que Gabriel e Fury querem aprofundar na próxima varredura?
