---
date: 2026-12-11
projeto: registoo
type: decision
status: in-progress
priority: high
tags: [stitch, ux, programas, onboarding, auditoria-ux, laboratorio]
---

# Stitch como laboratório de UX: auditoria, onboarding e Programas

## Decisão

O Stitch (Google) entra no Registoo como **laboratório visual de UX**. Serve para explorar telas e fluxos sem codar, e o
código só começa depois de um Plan. O que sai do Stitch é rascunho: a decisão vale quando vira Plan, ADR ou issue.

Ele é a superfície em que **o Gabriel, a sócia (domínio clínico) e o Claude enxergam a mesma coisa**. Os três precisam
estar sempre equalizados.

## Quem faz o quê

| Quem | Papel |
|---|---|
| Gabriel | Conduz a visão de produto e a jornada |
| Sócia | Domínio clínico: valida se o fluxo faz sentido no dia a dia. Olha o canvas e pode pedir telas e ajustes direto no Stitch durante as calls de alinhamento; também recebe resumos do Gabriel |
| Claude | UI, UX e código: traduz a ideia para dentro do Registoo respeitando o Zen Tech |
| Stitch | Superfície compartilhada em que os três enxergam a mesma coisa |

## Três frentes, um projeto do Stitch por frente

Nomes sugeridos para os projetos: `[A] Auditoria UX`, `[B] Onboarding`, `[C] Programas`.

| Frente | Objetivo | Prioridade |
|---|---|---|
| **C. Programas** | Fluxo ponta a ponta do novo módulo, validado com a sócia, que vira Plan nas próximas semanas | 1ª (tem prazo) |
| **B. Onboarding** | Usuário novo entende e usa a plataforma sem treinamento. Diferencial para o tráfego pago | 2ª (depende do fluxo de Programas) |
| **A. Auditoria de UX** | Prints das telas reais (web e mobile): achar quebra de UI, desalinhamento e atrito, explorar variações | Contínua, em paralelo |

Ordem proposta: C, depois B, com A rodando em paralelo.

### Projetos criados no Stitch (2026-12-11)

Acesso pelo MCP `stitch` (escopo de usuário) ou em stitch.withgoogle.com. Os três usam o design system **Emerald
Premium**, gerado do `DESIGN.md` com os tokens reais do `apps/web` (`index.css`, `tailwind.config.js`). Limite conhecido:
o Stitch trocou a fonte dos títulos por Inter (o app usa Instrument Sans) e fixou o raio em 8px no tema.

| Frente | Projeto no Stitch | ID do projeto | Design system |
|---|---|---|---|
| A | `[A] Auditoria UX — telas atuais do Registoo` | `6685628871443673999` | `assets/6000993551d5495583835efe9f4fbdb4` |
| B | `[B] Onboarding — até o primeiro valor` | `8367931122370423724` | `assets/b2dedaf5f60e4dc89a322bf075f49ae1` |
| C | `[C] Programas — fluxo ponta a ponta` (principal, aceita escrita) | `11208622491707740422` | `assets/17556481183185620449`, o design system do projeto antigo, extraído e recriado aqui. **Passar sempre `designSystem` ao gerar tela** (o tema do projeto ainda é o primeiro, com títulos em Inter) |
| C-hist | `[C-hist] Programas — laboratório com a sócia (histórico, só leitura)`, antes `Interface Replication Screen`, 20 telas | `18248463629679932468` | `Registoo — Design System (Emerald Premium)`, aplicado pelo Gabriel pelo site (`assets/canvas_node_node_12355426637583779269`), com Instrument Sans nos títulos. Substituiu o antigo Clínica PEI |

A e B nascem vazios, só com o design system.

**Decisão (2026-12-11):** o projeto principal de Programas é o `[C]` (id `11208622491707740422`), criado por MCP. O
laboratório original virou `[C-hist]`, **só leitura**: guarda o histórico da conversa do Gabriel com a sócia e as ideias
que ainda vão ser aproveitadas. Motivo: o `[C-hist]` foi criado pelo site (`DESIGN_V2`) e o MCP só lê esse tipo de
projeto. Gerar tela e criar ou editar design system falham lá (`Precondition check failed` e `invalid argument`). Ler
(listar telas, baixar HTML) e renomear funcionam. `edit_screens` e `generate_variants` não foram testados no `[C-hist]`
(mexem no canvas do histórico). O `[C]` aceita tudo o que foi testado.

Não é possível copiar telas entre projetos pelo MCP: ao apontar uma tela de outro projeto, o servidor troca o projeto de
origem e a instância quebra. Para levar uma ideia do `[C-hist]` ao `[C]`, o Gabriel indica qual tela, o Claude lê o HTML e
recria no `[C]` na identidade Emerald.

Teste técnico (2026-12-11): a tela "Banco de programas" gerada no `[C]` com `designSystem: assets/17556481183185620449`
saiu com título em Instrument Sans, corpo em Inter, Emerald como única cor, linhas inteiras tocáveis e barra inferior clara.
Pontos a corrigir em prompts futuros: o ícone da primeira linha vem destacado em verde e os demais em cinza, o que sugere
um estado selecionado que não existe; rótulo "ÁREAS CLÍNICAS" em caixa alta (o design system manda sentence case); o
HTML usa a escala `slate` do Tailwind e fundo `#f5f8f7`, não os tokens exatos (`#FBFCFB`).

**Risco: migração para `DESIGN_V2` (2026-12-11).** Apareceu o projeto `MIGRATED COPY of [C] Programas — fluxo ponta a ponta`
(`6405076264593308251`, origem `REMIX`, tipo `DESIGN_V2`), criado a partir do `[C]` (não sei se pelo Stitch ou pelo Gabriel). Testei
`generate_screen_from_text` nele e falhou com `Precondition check failed`: o MCP **não escreve** em nenhum projeto
`DESIGN_V2`, mesmo sendo cópia de um projeto criado por MCP. Inferência, não confirmada: se o Stitch migrar os projetos
`PROJECT_DESIGN` para o formato novo de forma obrigatória, o MCP perde a escrita em A, B e C. Plano B se isso acontecer:
o Claude gera os prompts e lê o HTML, e o Gabriel aplica pelo site. A cópia migrada não recebe telas pelo MCP; serve de
backup do canvas no formato novo.

**As 20 telas do `[C-hist]` são histórico e base de exploração**, não o desenho final: nasceram na identidade antiga
(verde-floresta, pastas coloridas) e não foram refeitas. As telas reais de Programas saem novas, no `[C]`, na identidade
Emerald. O `[C]` também guarda as 3 telas do primeiro experimento (detalhes do programa, gaveta de atribuição e aba
Programas do paciente), geradas com o design system anterior (`assets/287b0d0170c74da788a1bb7861ad18d5`), e uma
`image.png` enviada pelo Gabriel.

Como uma sessão ou agente retoma: ler esta nota, abrir o projeto da frente pelo ID, listar as telas e seguir a
lista de pendências abaixo. Gerar tela nova com `generate_screen_from_text` passando o `designSystem` da frente (A e B).
No C, passar `designSystem: assets/17556481183185620449`.

## Retomada (2026-12-12): onde paramos

**Projeto de trabalho atual do fluxo de Programas: `MIGRATED [C] Programas — fluxo ponta a ponta`**
(`projects/6760456940517063261`, origem `REMIX`, tipo `DESIGN_V2`). É uma cópia migrada do `[C]` (`11208622491707740422`,
`PROJECT_DESIGN`). O Gabriel conduz as telas **pelo site do Stitch** e já avançou até a **W7**. O MCP só **lê** esse projeto
(listar telas, baixar print e HTML); gerar ou editar pelo MCP falha (`Precondition check failed`), então o Claude não
escreve nele.

**Fluxo de trabalho combinado:** o Gabriel cola o prompt no Stitch e itera lá; chama o Claude com "pronto: W3" (ou o número da tela); o Claude
abre o **print** da tela (mais barato que o HTML), compara com as regras e devolve um prompt de ajuste para colar. Nome
de cada tela no padrão `W<número> · título`. O HTML do Stitch não vira código: o código usa os componentes reais do
`apps/web`.

**Telas já desenhadas e revisadas (no `[C]` original, mesma linha do projeto migrado):**
- W1 Banco de programas, versão A (telas separadas), escolhida. Existe uma duplicata antiga da A (`c213f…`) para apagar.
- W2 Subáreas de Linguagem e comunicação: aprovada, com dois ajustes opcionais (tirar o "Voltar para áreas" que repete o
  breadcrumb e uniformizar a altura dos cartões).
- W3 Programas de CAA: prompt entregue, com a linha "Em uso por N pacientes" como teste da decisão 3. O Gabriel avançou
  até a W7 por conta própria; **W3 a W7 ainda não foram revisadas pelo Claude.**

**Regras de revisão (checklist):** sidebar com os itens reais e "Programas" ativo; só a palavra "Registoo" no topo, usuário
genérico no rodapé (sem foto nem nome inventado); só Emerald como destaque; sem cores por categoria nem pastas
coloridas; sem "+" por linha; um único botão primário; sentence case, sem caixa alta; nomes completos sem truncar;
vocabulário sem "ponto" ou "jornada"; consistência com a W1 A.

**Próximo passo da sessão nova:** revisar as telas W3 a W7 do projeto migrado (por print) e, com o Gabriel, readequá-las à
realidade do Registoo (navegação real em `apps/web/src/components/layout/sidebar.tsx`, vocabulário e papéis de ADMIN,
MANAGER e dono). Depois: glossário v1 com as respostas da sócia e o Plan de Programas (T2).

### Revisão de W3 a W7 (2026-12-12/13)

O Claude leu as 8 telas (W3, W3.1, W4, W4.1, W5, W6, W7 A e B) e comparou com o app real. O MCP devolve o print
vazio nesse projeto, então a primeira leitura foi pelo HTML (~10 mil tokens por tela). **Daqui em diante, a
conferência de ajuste é por print que o Gabriel cola no chat**, mais barato.

Decisões desta revisão (o Gabriel concordou com o diagnóstico inteiro):

- **A coleta acontece dentro do atendimento iniciado, no celular (PWA)**, feita pelo profissional. Não sai de um botão
  "Registrar sessão" no perfil do paciente. A W7 é redesenhada mobile first, com a lista dos programas daquele
  atendimento, e precisa funcionar sem internet. Há gaps a alinhar depois.
- **"Plano clínico" não é usado pela clínica** nesse contexto (confirmado pelo Gabriel): o termo sai das telas; usar
  "programas do paciente".
- **Programa pré-definido não se edita**: "Editar" vira "Duplicar para a clínica e editar". "Origem" nunca é campo
  editável.
- **W4.1 (editar) vira a W3.1 em modo edição**, sem abas; a lista de pacientes do programa vai para a W4.
- **W5 perde "Frequência de aplicação"**: a frequência vem dos agendamentos e recorrências (ADR-017).
- **W6 perde o rótulo "Em atendimento"** (o status real do paciente é ativo/inativo) e o "Registrar sessão" por card.
- **W7 A e B viram uma tela só**, com seletor "Por tentativa / Totais"; cabeçalho, resumo, cola do protocolo e
  conclusão iguais. "Finalizar sessão" vira "Salvar registro do programa" (não confundir com encerrar o atendimento).
- **Exemplos do programa têm dois níveis** (como no `[C-hist]`, Etapa 4): categoria ("Tato de objetos") e itens de
  exemplo ("bola, carro, livro"). Hipótese: servem de sugestão, e os **alvos de cada paciente** são escolhidos na
  atribuição (W5) a partir deles, com a coleta (W7) trabalhando sobre esses alvos.
  **Na v0, os exemplos são texto livre** ("Tato de objetos: bola, carro, livro", uma categoria por linha), não
  etiquetas: o Gabriel achou as etiquetas pouco claras, e elas amarrariam "alvo" como entidade antes da resposta da
  pergunta 3. Se os alvos do paciente saírem dos exemplos, aí os exemplos viram estrutura.
- **W4 tem abas "Protocolo" e "Pacientes (N)"**: numa clínica média, 10 a 30 pacientes por programa não cabem num
  cartão no rodapé. A aba Pacientes terá busca por nome, filtro por fase e paginação no padrão da lista de Pacientes.
  Abas aqui são só leitura (o problema da W4.1 era ter dois formulários com dois "Salvar").
- **Editar programa em uso** (proposta, ver pergunta 7): mudanças no protocolo valem para todos os pacientes a partir
  do próximo atendimento; critério de domínio e hierarquia de dicas são padrão de atribuição e não mexem em quem já
  está no programa. "Duplicar e editar" não tem tela própria: é a W3.1 preenchida com o pré-definido e "(cópia)".
- **Alvos do paciente não entram na W5**: a atribuição aceita vários pacientes de uma vez, e alvo é de cada paciente.
  A W5 fica com quem, critério (padrão do programa ou personalizado), fase inicial e observações. Os alvos ficam na
  tela do programa dentro do paciente (perto da W6), no formato que a pergunta 3 decidir.
- **Fase inicial na atribuição**, padrão "Linha de base" (ver pergunta 8). Na W4.2, a coluna mostra o resultado da
  última sessão; mostrar "sessões consecutivas na meta (2 de 3)" fica para o Plan.
- **Fluxo da coleta, ancorado no app real** (a tela de check-in tem "Iniciar Atendimento" e "Finalizar Atendimento",
  e depois vem a evolução, que pode ser dispensada): Iniciar Atendimento → W7 (programas deste atendimento) → W7.1
  (registro de um programa, volta à lista) → Finalizar Atendimento → evolução. Sem cronômetro na tela do
  profissional (lembraria controle de jornada): só "iniciado às 14:02".
- **W7.1 mobile**: seletor "Por tentativa / Totais"; na tentativa, só o resultado é obrigatório (alvo opcional, em
  texto, até a pergunta 3); quatro botões grandes 2×2 (toque registra e avança); "Erro" neutro, sem vermelho;
  "Desfazer última" sempre visível; protocolo recolhido em "Ver protocolo". O modo Totais (contadores da antiga B)
  sai como W7.2.
- **Tela "programa dentro do paciente"** (destino do clique no cartão da W6: histórico, fase, critério, alvos) fica
  para depois da conversa com a sócia, porque depende das perguntas 2, 3 e 8.
- **W3.1 sem "Status inicial"** (o programa nasce ativo; "Rascunho" só volta se a sócia vir uso), "Operante verbal"
  só em Linguagem e comunicação, hierarquia de dicas editável com "Independente" fixo no fim.

Andamento tela a tela (prompt de ajuste → Gabriel aplica no Stitch → conferência):

- [x] W3 aprovada (filtro sem verde sólido, "Ainda sem pacientes", barra lateral real: seletor de clínica, Central
  de Ajuda e Enviar feedback, sem cartão de usuário). Essa barra é o padrão das próximas telas.
- [x] W3.1 aprovada (sem status, operante só em Linguagem, exemplos em texto, hierarquia editável)
- [x] W4 aprovada (pré-definido com "Duplicar e editar" e faixa de aviso, abas Protocolo e Pacientes, exemplos em
  texto)
- [x] W4.1 aprovada (W3.1 em modo edição, programa da clínica, aviso de programa em uso)
- [x] W4.2 aprovada (aba Pacientes: busca, filtro por fase, coluna Profissional, paginação)
- [x] W5 aprovada (sem frequência, sem "plano clínico", critério padrão ou personalizado, fase inicial). No código:
  lista de pacientes com rolagem e busca fixa, para dezenas de pacientes.
- [x] W6 aprovada (visão do gestor: abas com nomes reais, cartão inteiro clicável, sem "Registrar sessão", fases em
  cinza, "Nível de dica atual")
- [x] W7 aprovada (celular: programas do atendimento, "1 de 3 registrados", faixa sem conexão, "Finalizar atendimento")
- [x] W7.1 aprovada (modo Por tentativa). No código: o teclado do campo "Alvo" cobre os botões, então o último alvo
  fica guardado e os recentes viram atalhos; os botões seguem a hierarquia de dicas do programa (não são fixos).
- [x] W7.2 aprovada (modo Totais: contadores verticais com − e +, "Alvos trabalhados (opcional)"). No código: "−"
  desabilitado quando o valor é zero.
- [ ] Programa dentro do paciente (depois da sócia)

**Rodada W3 a W7 encerrada (2026-12-15):** 12 telas readequadas e aprovadas no projeto migrado (W3, W3.1, W4, W4.1, W4.2,
W5, W6, W7, W7.1, W7.2; as W7 A e B antigas viraram W7.1 e W7.2). Próximo passo: levar as 10 perguntas abaixo para a
sócia; com as respostas, desenhar "programa dentro do paciente", escrever o glossário v1 e partir para o Plan de
Programas (T2). As telas antigas W7 A e B (desktop) e a duplicata da W1 (`c213f…`) podem ser apagadas do canvas.

### Perguntas para a sócia

Lista viva: cada pergunta nasce aqui e, respondida, vira entrada do glossário v1 ou decisão acima.

1. [ ] Como a coleta é anotada hoje, no papel: tentativa a tentativa, por totais, ou depende da fase (aquisição,
   manutenção)?
2. [ ] Acerto com dica conta no percentual do critério de domínio, ou só o independente?
3. [ ] Os exemplos do programa são só ilustração, ou funcionam como o banco de onde saem os alvos de cada paciente?
   Quem define os alvos do paciente, e quando? Os alvos mudam ao longo do tempo (alvo dominado sai, entra outro)?
4. [ ] Quantos programas, em média, são trabalhados num mesmo atendimento?
5. [x] "Plano clínico" é um termo usado? **Não** nesse contexto (resposta do Gabriel, 2026-12-13).
6. [ ] Faz sentido um programa da clínica ficar em "Rascunho" antes de ser usado?
7. [ ] Ao editar um programa que já está em uso, as mudanças no protocolo devem valer para todos os pacientes que
   usam o programa (a partir do próximo atendimento)? E o critério de domínio fica como estava para quem já está no
   programa?
8. [ ] Ao atribuir um programa, ele começa sempre em linha de base? Quem decide a mudança de fase (linha de base →
   aquisição → manutenção): o sistema pelo critério, o profissional ou o gestor?
9. [ ] Dá para finalizar o atendimento sem registrar todos os programas dele? (Proposta: sim, e os sem registro ficam
   como "não trabalhados neste atendimento".)
10. [ ] O modo de registro (por tentativa ou por totais) deveria seguir a fase do programa (ex.: tentativa na
    aquisição, totais na manutenção)? (Proposta: o modo vale por registro, e trocar com dados já anotados pede
    confirmação, porque de totais para tentativas perde o detalhe.) Ligada à pergunta 1.

**Fora do Brain:** a issue 150 (onboarding) já está no `develop` (PR #518). O `HANDOFF.md` do repositório não foi
atualizado nesta sessão; esta frente é só documentação e design.

## Frente C: Programas (domínio já estabelecido)

- **Quem usa:** o profissional que está atendendo registra as coletas durante a sessão. Ele executa o programa.
- **Família:** não vê nada. Não há login nem acesso para a família. O foco é só clínico (pode mudar no futuro).
- **Quem cria o programa:** gestor/admin, ou seja, a clínica. Haverá **programas pré-definidos** para ajudar clínicas,
  profissionais e gestores.
- **Vocabulário:** no contexto de Programas, "sessão" é válido ("Registrar sessão"), porque as coletas acontecem dentro
  de uma sessão iniciada. O resto do produto continua com "atendimento". Detalhar na implementação.
- **Laboratório:** o projeto *Interface Replication Screen* (`projects/18248463629679932468`) nasceu da reunião do
  Gabriel com a sócia. Tem 20 telas, web e mobile. Ele não conhece a UI real, então paleta, fontes, sidebar e pastas
  coloridas por área foram **descartadas**. O que se aproveita é a estrutura.
- **Segundo experimento:** *Registoo — Programas (Emerald Premium)* (`projects/11208622491707740422`), com o design
  system Emerald Premium (`assets/287b0d0170c74da788a1bb7861ad18d5`) criado a partir do `DESIGN.md` com os tokens reais.
- **Próximo passo:** começar o **glossário de domínio** de Programas, abstraído do laboratório, antes do Plan.

### Decisões de UX já tomadas

- Sem botão "+" por linha de programa: a linha inteira é tocável e abre os detalhes.
- Sem pastas coloridas por área: um único acento Emerald, diferenciação por ícone e rótulo.
- Siglas (DG, DVM) sempre com legenda ou texto por extenso, em linha com a clareza do Zen Tech.
- Barra de progresso com marcador da meta no card de programa (aprovado).
- Navegação em etapas 2 e 3 (subáreas e programas): **não fundir numa tela só** sem avaliar com calma; no PWA a
  experiência precisa ser leve e fluida, mas completa.
- Ações "Editar programa" e "Duplicar" lado a lado: **em aberto**. Ações de uso corriqueiro devem ficar visíveis, o que
  pode justificar as duas lado a lado.
- Rodapé fixo com 3 ações: **fora do PWA por enquanto** (não existe hoje). Pode voltar no contexto do atendimento
  iniciado, a pensar depois.
- Gaveta de atribuição: a da *Opção C* do laboratório é mais clara que a gerada no segundo experimento. Comparar as
  duas e incorporar o que a torna mais clara.
- Perfil do paciente: **tela dedicada**, não gaveta, pela relevância e para uma UX mais leve e respirável.
- **Web do gestor, ponto de partida (2026-12-11):** o gestor/admin configura os programas e os vincula aos pacientes na web; o
  profissional executa no dia a dia. A navegação real ganha um item "Programas" (só ADMIN, MANAGER e dono).
- **W1 do banco de programas: seguir com a versão A (telas separadas)**, em vez da B (colunas), por ser o desenho natural do
  PWA e manter web e celular consistentes. Compensa os cliques com busca global por nome ou operante verbal, breadcrumb e
  contagens por nível. Da B vale levar a marca "Pré-definido" ou "Da clínica" nas linhas e, como opção a testar, o painel de
  detalhes como pré-visualização na lista de programas.
- **Atribuição do programa nos dois sentidos:** pelo programa (gestor escolhe pacientes) e pelo paciente (aba Programas do
  perfil). Decisão 3, se o gestor vê o programa só como catálogo ou sempre ligado a pacientes, **em aberto**.

## Frente B: Onboarding

Ver a issue [[2026-12-11-onboarding-do-primeiro-valor]]. Tem uma issue gêmea no repositório do Registoo.

## Frente A: Auditoria de UX

Critério de entrada: telas que o profissional usa muito **ou** o gestor/admin usa muito. Candidatas, a ordenar por
prioridade:

1. Iniciar atendimento
2. Lista de pacientes
3. Cadastro de paciente
4. Cadastro de atendimento (avulso e recorrências)
5. Painel assistencial completo, ponta a ponta

Limite técnico: as ferramentas do Stitch via MCP geram telas **a partir de texto**; não encontrei ferramenta que receba
imagem. Se não der para enviar os prints pelo MCP, o Claude junta os prints numa pasta e o Gabriel os sobe pelo site do
Stitch.

## Regras de convivência

- O Stitch gera rascunho. A fonte da verdade é o Plan, a ADR ou a issue.
- O conhecimento clínico da sócia precisa virar **texto** (glossário e regras), para o Plan não depender de uma tela.
- O projeto-laboratório antigo fica como referência e não recebe telas novas.
- Os agentes do OpenBot devem saber que isso está acontecendo, para pesquisarem em linha com a frente certa.

## Pendências

- [ ] Glossário de domínio de Programas (alimentado pelas "Perguntas para a sócia", na Retomada)
- [ ] Testar o envio de prints para o Stitch (frente A)
- [ ] Ordenar as telas da auditoria
- [x] Criar os projetos `[A]`, `[B]`, `[C]` no Stitch (2026-12-11, IDs na tabela acima)
- [x] Levar a identidade Emerald para dentro do C (feito pelo Gabriel pelo site, 2026-12-11)
- [x] Testar `generate_screen_from_text` no `[C]` com o design system extraído (funcionou, ver teste técnico)
- [ ] Gabriel indica quais telas do `[C-hist]` vão ser recriadas no `[C]`, etapa por etapa
- [ ] Acompanhar se o `[C]` (`PROJECT_DESIGN`) continua aceitando escrita pelo MCP; se parar, adotar o plano B acima
- [ ] Comparar a gaveta da Opção C com a do segundo experimento
- [ ] Definir o "primeiro valor" do onboarding e como medir (ver a issue)
