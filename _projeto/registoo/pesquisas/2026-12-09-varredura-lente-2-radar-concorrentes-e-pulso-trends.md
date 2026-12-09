---
date: 2026-12-09
projeto: registoo
type: research
status: done
tags: [registoo, pesquisa, 4-lentes, lente-2, radar-concorrentes, voz-real-do-cliente, aba, home-care, preco, privacidade, trends]
---

# Varredura Semanal (4 Lentes) — Lente 2: Radar de Concorrentes + Voz Real do Cliente + Pulso de Trends

- **Data:** 2026-12-09 (quarta-feira — 2ª varredura semanal oficial da EDITH)
- **Lente em profundidade:** **Lente 2 — Radar de Concorrentes** (6 plataformas ABA/clínicas + 5 plataformas de Home Care) + **Voz Real do Cliente** (atualização de reviews públicos 1–3★ na Apple App Store BR e Google Play Store BR, incluindo relatos de dez/2026 e os novos alvos `Hausecare` e `LonVi`)
- **3 lentes focais extras (escopo aprovado pelo Gabriel / Fury em 2026-12-05):**
  1. **Atrito comercial:** preço aberto vs. "agendar demo", duração de trial e cartão/fidelidade.
  2. **Prova real domiciliar** (GPS indoor, offline, QR Code físico) vs. prontuário puro.
  3. **Privacidade / LGPD / risco trabalhista** (rastreamento contínuo, áudio/IA invasiva, vocabulário de ponto), lentidão em dados móveis e suporte humano vs. robô.
- **Pulso rápido:** checagem de comentários nos canais próprios do Registoo (Zernio + Buffer) + tendências/formatos de dezembro/2026 para saúde B2B.
- **Próxima lente sugerida (2026-12-16):** Lente 3 — Radar de Trends & Formatos (estruturas de gancho 0–3s, POV, carrossel vs. vídeo curto e retenção B2B saúde).

> **Travas editoriais obrigatórias:**
> - **Nunca citar concorrentes pelo nome** em peça pública sem aprovação explícita do Gabriel (`.agents/product-marketing.md`).
> - **Vocabulário 100% assistencial** pelo sentido (`.agents/rules/01-identity-and-vocabulary.md`): o Registoo registra a sessão do paciente, nunca controla ponto, jornada ou horário de profissional.
> - **Zero número inventado:** todo preço, prazo ou citação leva fonte primária verificada (`[FONTE VERIFICADA]`); itens sem página primária ativa vão marcados como `[SEM FONTE — REVISAR ANTES DE CITAR]`.
> - **Aprendizado ativo de perfil pequeno (2026-12-05):** no orgânico para audiência fria, trabalhar a **dor** do atrito comercial sem jogar tabela de preços na cara; reservar ângulos explícitos de preço/condições para **fundo de funil e futuros Ads**.
> - **Oportunidades de produto são backlog**, nunca funções existentes.

---

## 1. Resumo Executivo

O cruzamento direto das páginas oficiais, políticas de privacidade e avaliações públicas nas lojas brasileiras de **11 concorrentes** (6 de clínicas ABA/multidisciplinares e 5 de Home Care), contrastado com o produto atual do Registoo (`apps/landing/src/config/plans.ts`, `marketing/contexto-do-produto.md`), revelou **6 brechas competitivas verificadas** que deixam o espaço do Registoo aberto e bem defendido `[FONTE VERIFICADA]`:

1. **Quase todo o mercado esconde o preço e trava o teste numa reunião comercial — ou cobra caro por paciente/fidelidade:**
   - **8 de 11 concorrentes** não publicam tabela de preços aberta (`ABA+`, `ODAPP`, `NeoAba`, `bHave`, `Átrio`, `SpinCare`, `IW Software`, `Hausecare`).
   - A `Hausecare` exibe o botão *"Teste grátis"* no site, mas **todos os 3 links do botão levam para o WhatsApp comercial**, sem cadastro self-serve `[FONTE VERIFICADA]`.
   - O `NeoAba` oferece só **3 dias de teste**, não aceita profissional autônomo (exige CNPJ), impõe **fidelidade de 12 meses com multa de 50% das parcelas remanescentes**, renova a fidelidade no upgrade com nova taxa de adesão e cobra excedente por mensagem de WhatsApp, pacientes ABA, armazenamento e IA `[FONTE VERIFICADA]`.
   - O único concorrente ABA com preço aberto e self-serve real (`ABAPlay`, **R$ 35/paciente/mês**, 7 dias grátis sem cartão) custa **R$ 350/mês** para 10 pacientes, **R$ 700/mês** para 20 e **R$ 1.750/mês** para 50 — contra **R$ 89 / R$ 159 / R$ 249** do Registoo (com **30 dias grátis sem cartão e sem fidelidade**) `[FONTE VERIFICADA]`. No Home Care, o piso aberto mais baixo é **R$ 370/mês** (`+Vidas` Plano Start, sem self-serve) e **R$ 499,90/mês** (`LonVi`, teto de R$ 60/paciente) `[FONTE VERIFICADA]`.
2. **Nenhuma plataforma ABA comprova presença física no domicílio — e o "QR Code" do ABAPlay não é o que parece:**
   - O `ABAPlay` anuncia *"QR Code Convênios"*, mas trata-se de um **QR Code impresso no PDF do relatório** (`abaplay.app.br/verificar`) para validar a autenticidade do documento e a hora do servidor — **não há QR Code físico com a família nem localização da visita** `[FONTE VERIFICADA]`.
   - O `Átrio` menciona check-in por QR Code/NFC/localização na política de privacidade, mas **restrito à clínica física** (*"para confirmar que foram feitos na clínica"*) `[FONTE VERIFICADA]`.
   - Ou seja: no bloco ABA, **nenhum player une âncora física na casa do paciente + leitura pontual do local + evolução da sessão**.
3. **No Home Care, a prova existe, mas vem grudada a vocabulário de "ponto" e falha crônica de GPS indoor / app nativo:**
   - O `+Vidas` (Hope Solution) chama o módulo abertamente de **`"Conferência de Ponto"`** na página oficial e inclui alertas de atraso/recusa e rota via Waze `[FONTE VERIFICADA]`. A `Hausecare` anuncia *"Gestão de funcionários e profissionais"*, *"alertas automáticos para atrasos"* e *"relatórios de produtividade"* `[FONTE VERIFICADA]`. Para clínicas com terapeutas PJ, essa modelagem flerta diretamente com o risco de caracterização de vínculo (arts. 3º e 6º, § único, CLT).
   - Em campo, reviews literais (inclusive de **03/12 e 07/12/2026**) mostram que apps nativos pesados (`IW-Mobile` 1,86★ iOS, `SpinCare`, `+Vidas Care`) continuam travando após atualizações, bloqueando o início por erro de GPS dentro da casa, escondendo o botão "salvar" atrás do teclado do celular ou apagando a evolução digitada `[FONTE VERIFICADA]`.
4. **A corrida de IA por áudio nos concorrentes ABA abriu um nervo exposto de privacidade:**
   - `ABA+` (`LIA`), `Átrio` (`Átrio Intelligence`, transcrição de sessões via OpenAI/Anthropic nos EUA) e `ABAPlay` (ditado por voz) disputam produtividade por IA. O `ABAPlay` já precisou colocar na home o aviso defensivo *"O áudio não fica guardado"* `[FONTE VERIFICADA]` — sinal claro da ansiedade gerada após relatos como o de jun/2026 no `ABA+` (IA gravando conversas pessoais fora da sessão) `[FONTE VERIFICADA]`.
5. **App para a família continua gerando atrito quando exige login/cadastro:**
   - No `Odapp`, além dos travamentos relatados na Lente 1, surgiu review de mãe reclamando de precisar cadastrar **um e-mail diferente para cada filho** e outro de usuária sem conseguir **excluir a conta e apagar os dados** (LGPD) `[FONTE VERIFICADA]`. Reforça a filosofia Zen Tech do Registoo: a família não instala nada nem cria senha — só guarda o QR Code.
6. **Pulso próprio ainda em fase de distribuição fria (0 comentários):**
   - Verificado via Zernio e Buffer em `2026-12-09`: o Registoo já soma **13 posts publicados** no Instagram/TikTok e **6 vídeos** no YouTube, mas ainda com **0 comentários** `[FONTE VERIFICADA]`. O foco imediato das peças segue sendo **retenção 0–3s e compartilhamento por identificação** para gerar tração e comentários orgânicos.

---

## 2. Lente 2 — Radar de Concorrentes (Matriz das 3 Lentes Focais)

### 2.1 Referência Base — Registoo (conferido em `apps/landing/src/config/plans.ts` em 2026-12-09) `[FONTE VERIFICADA]`

- **Planos abertos:** Basic **R$ 89/mês** (até 5 prof. / 10 pacientes) · Plus **R$ 159/mês** (até 10 prof. / 20 pacientes / 100 evoluções) · Pro **R$ 249/mês** (até 25 prof. / 50 pacientes / 500 evoluções) · Enterprise sob consulta.
- **Trial e entrada:** **30 dias grátis** (escopo Basic, até 2 prof. / 10 pac.), **sem cartão**, **sem fidelidade**, cadastro self-serve imediato no navegador (PWA).
- **Prova domiciliar:** QR Code físico permanente com o paciente/família + captura de localização **pontual apenas na leitura** (comparada ao Perímetro de Atendimento) + evolução clínica na hora + trilha de auditoria (justificativa e homologação).
- **Privacidade / Vínculo / Suporte:** vocabulário 100% assistencial (registro da sessão do paciente, nunca controle de ponto), zero gravação de áudio, zero rastreamento contínuo, exclusão/exportação LGPD, PWA leve sem loja de apps, suporte direto com o fundador.

---

### 2.2 Lente Focal 1 — Atrito Comercial (Preço Aberto × Demo, Trial, Cartão e Fidelidade)

| Concorrente | Bloco | Preço público no site? | Modelo / Valores verificados | Trial grátis? | Cartão / Fidelidade / Pegadinha | Fonte |
|---|---|---|---|---|---|---|
| **Registoo** *(referência)* | Registro Assistencial | **Sim (aberto)** | R$ 89 (10 pac.) · R$ 159 (20 pac.) · R$ 249 (50 pac.) | **30 dias** (self-serve imediato) | Sem cartão, sem fidelidade | `[FONTE VERIFICADA]` (`plans.ts`) |
| **ABA+** (`abamais.com`) | ABA | **Não** na página do software | Página oficial só traz *"Solicite uma demonstração"*. *(Busca web citou R$ 49,90–89,90/pac. c/ mín. 5 pac., mas `/planos` deu 404 — `[SEM FONTE — REVISAR ANTES DE CITAR]`)* | Não há self-serve (reclamação recorrente 1★ nas lojas) | Exige reunião/demo; app não tem botão de cadastro | `[FONTE VERIFICADA]` ([Sobre](https://abamais.com/sobre-o-software-aba/)) |
| **ODAPP** (`odapp.app.br`) | ABA | **Não** | Sob consulta (*"Agendar Demonstração"* / assinatura mensal) | Não anunciado aberto para clínicas | Entrada comercial consultiva | `[FONTE VERIFICADA]` ([Clínicas](https://odapp.app.br/clinicas/)) |
| **NeoAba** (`neoaba.com.br`) | ABA | **Não** | 3 faixas (20, 40, 100 pac. ABA) + Personalizado; valores ocultos (*"Fale com a gente"*) | **3 dias** grátis (sem cartão) | **Fidelidade 12 meses + multa de 50%** das parcelas restantes; upgrade renova 12 meses e cobra nova taxa de adesão; exige CNPJ (barra autônomo); WhatsApp, storage e IA excedentes cobrados à parte | `[FONTE VERIFICADA]` ([Site/FAQ](https://www.neoaba.com.br/)) |
| **bHave** (`bhave.life`) | ABA | **Não** | Sob consulta, por nº de estudantes ativos | **15 dias grátis**, mas **travado por demo** | FAQ confirma: *"Para ter seu próprio Grupo de trabalho, agende uma demonstração"* (Calendly). Cancelamento sem multa via suporte | `[FONTE VERIFICADA]` ([Site/FAQ](https://bhave.life/)) |
| **Átrio** (`atriosoftwares.com.br`) | Multidisciplinar | **Não** | Sob consulta (*"Agendar Demonstração"*) | Não anunciado | Contratação consultiva por segmento (`Agende`, `Med`, `Multi`) | `[FONTE VERIFICADA]` ([Átrio Multi](https://www.atriosoftwares.com.br/segmentos/atrio-multi)) |
| **ABAPlay** (`abaplay.app.br`) | ABA / Multi | **Sim (aberto)** | **R$ 35/paciente/mês** (plano único, a partir de 1 pac.: 10 pac. = R$ 350; 20 = R$ 700; 50 = R$ 1.750) | **7 dias grátis** (self-serve) + demo sem cadastro | Sem cartão, sem fidelidade, sem taxa de implantação, equipe ilimitada | `[FONTE VERIFICADA]` ([Preços](https://www.abaplay.app.br/precos)) |
| **IW Software** (`iwsoftware.com.br`) | Home Care | **Não** | Sob consulta (*"Falar com um especialista"*) | Não anunciado | ERP corporativo de implantação complexa | `[FONTE VERIFICADA]` ([IW Care](https://iwsoftware.com.br/care/)) |
| **SpinCare** (`spincare.com.br`) | Home Care (MV) | **Não** | 4 planos (`Basic`, `Plus`, `Premium`, `Enterprise`), todos com *"Agende uma demonstração"* | Não anunciado | Modelo consultivo corporativo | `[FONTE VERIFICADA]` ([Planos](https://spincare.com.br/planos/)) |
| **+Vidas / Hope Solution** (`hopesolution.com.br`) | Home Care | **Parcial** (plano inicial) | **Plano Start R$ 370/mês fixo** (pac. e prof. ilimitados; demais portes sob consulta) | Não anunciado (exige *"Agendar demonstração"*) | Implantação guiada com analista; sem trial self-serve | `[FONTE VERIFICADA]` ([Sistema](https://www.hopesolution.com.br/sistema-para-home-care/)) |
| **Hausecare** (`hausecare.com.br`) | Home Care | **Não** (FAQ confirma: *"Não"*) | Proposta consultiva por nº de usuários, volume e módulos | **Pegadinha:** botão *"Teste grátis"* redireciona para **WhatsApp comercial** | Zero self-serve real; exige conversa comercial antes de ver preço ou testar | `[FONTE VERIFICADA]` ([Home](https://hausecare.com.br/) · [Planos](https://hausecare.com.br/planos/)) |
| **LonVi** (`lonvi.com.br`) | Home Care | **Sim (calculadora)** | **Mínimo R$ 499,90/mês** + R$ 1,20 a R$ 0,68 por atendimento excedente; **teto de R$ 60/pac./mês** | Não há self-serve (demo ou diagnóstico gratuito; retorno em 1 dia útil) | Ticket mínimo alto (5,6× o Registoo Basic) para clínicas pequenas | `[FONTE VERIFICADA]` ([Home Care](https://www.lonvi.com.br/home-care)) |

---

### 2.3 Lente Focal 2 — Prova Real Domiciliar vs. Prontuário Puro

| Concorrente | É prontuário / ERP? | Prova de presença no domicílio? | Mecanismo anunciado | Offline no campo? | Família precisa de app / login? | Brecha vs. Registoo |
|---|---|---|---|---|---|---|
| **ABA+** | Sim (prontuário ABA + agenda) | **Não** | Coleta de tentativas/evolução; sem GPS/QR domiciliar | **Sim** (anuncia registro offline no app) | **Sim** (app para família registrar rotinas/ABC) | Prontuário puro; não prova que a sessão ocorreu no domicílio |
| **ODAPP** | Sim (gestão ABA + TISS) | **Não anunciado** como prova domiciliar *(app pede permissão de GPS)* | Evolução diária, PEI, portal família/escola/operadora | Não destacado | **Sim** (app `Odapp`; reviews relatam travas e 1 e-mail por filho) | Família sobrecarregada; foco em prontuário, sem âncora física |
| **NeoAba** | Sim (prontuário ABA + TISS + ICP-Brasil) | **Não** | Trilha de auditoria digital (quem/quando) + assinatura ICP-Brasil no PEI | Não anunciado | **Sim** (Portal da Família no plano Essencial+) | Foco 100% em clínica física (unidades/salas); sem prova domiciliar |
| **bHave** | Sim (coleta ABA + gráficos) | **Não** | Coleta de dados de ensino e relatórios Word/Excel | Não anunciado | Não destacado | Coleta clínica pura; zero prova de presença física |
| **Átrio** | Sim (gestão multidisciplinar) | **Só na clínica física** | Política de privacidade cita check-in por QR/NFC/localização *"para confirmar que foram feitos na clínica"* | Não anunciado | **Sim** (app `Agende` / convite da clínica) | Desenhado para consultório/sede, não para visita domiciliar |
| **ABAPlay** | Sim (prontuário ABA + multi) | **Não (atenção ao QR Code!)** | **QR Code no PDF do relatório** (`abaplay.app.br/verificar`) com hora do servidor; sem GPS/QR físico | Não anunciado | **Sim** (Portal dos Pais + anamnese online) | Prova autenticidade do **documento**, não que a terapeuta esteve na casa |
| **IW-Mobile / IW Care** | Sim (ERP Home Care completo) | **Sim** | *"Entrada e saída no domicílio registradas com GPS, QR Code ou aproximação"* | Instável nos reviews (não entra nem com internet) | Não destacado no app principal | ERP pesado; app com **1,86★ na App Store** e travamento crônico |
| **SpinCare** | Sim (ERP Home Care + farmácia + TISS) | **Sim** | Check-in/check-out via GPS + dupla checagem + assinatura do paciente/familiar + certificado digital | **Sim** (anuncia online e offline) | **Sim** (app família/paciente) | Complexo/corporativo; atualizações quebram login e salvamento (dez/2026) |
| **+Vidas (Hope Solution)** | Sim (ERP Home Care + TISS + ICP-Brasil) | **Sim (só GPS)** | Check-in/check-out por GPS com tolerância em metros + Waze | **Sim** (anuncia preenchimento offline) | **Sim** (app `+Vidas Eyes`) | Sem QR Code físico: reviews relatam GPS recusando registro **dentro da casa** |
| **Hausecare** | Sim (gestão Home Care) | **Não detalha mecanismo físico** | Site fala em status em tempo real, prontuário e rastreabilidade; não cita QR Code nem offline | Não anunciado | Não destacado | App recente (`Hausecare Pro`) sem prova física com a família |
| **LonVi** | Sim (ERP Home Care + TISS) | **Sim (GPS)** | Check-in geolocalizado + checklist estruturado | Não destacado na página | Portal web (captação/transparência) | Foco em grandes home cares/operadoras; ticket mínimo R$ 499,90 |

---

### 2.4 Lente Focal 3 — Privacidade / LGPD / Risco Trabalhista, 4G/Mobile e Suporte

| Concorrente | Sinal de risco trabalhista (linguagem pública) | Áudio / IA invasiva ou sensível | Estabilidade mobile / 4G (Voz Real) | Suporte anunciado × percebido |
|---|---|---|---|---|
| **ABA+** | Baixo (foco clínico) | **Alto alerta:** oferece transcrição de áudio e IA `LIA`; review `2026-06-15` (1★) relatou **IA gravando conversas pessoais fora da sessão** `[FONTE VERIFICADA]` | Play 3,7★ / iOS 4,14★; principal reclamação é barreira de cadastro | Comercial consultivo; reviews citam falta de acesso fácil |
| **ODAPP** | Baixo (foco clínico) | Não destaca gravação de áudio | **Crítico:** iOS 2,95★; consumo de 47% de bateria, tela branca após atualização obrigatória, app não sai da senha (`2025-10`) `[FONTE VERIFICADA]` | WhatsApp/telefone; review `2023-08` relata dificuldade para **excluir conta/dados (LGPD)** |
| **NeoAba** | Baixo ("Controle de Honorários" por sessão) | IA para gerar PEI e importar protocolos PDF (não grava áudio de sessão) | Poucos reviews (Play 4,17★, 6 aval.); relato de e-mail da família não reconhecido (`2026-02`) | Chat + treinamento (horário comercial 8h30–17h30; escalonado pelo faturamento) |
| **bHave** | Baixo (foco clínico) | Sem áudio/IA invasiva | Sem reviews escritos nas lojas | WhatsApp em dias úteis 8h–18h |
| **Átrio** | Moderado na sede ("controle de frequência", "lista de presença") | **Atenção:** `Átrio Intelligence` grava sessões para transcrição e envia dados a **OpenAI/Anthropic nos EUA** (opcional, com página de transparência em IA) `[FONTE VERIFICADA]` | Play 3,67★; login falha no app enquanto navegador funciona (`2025-06`) | Especialistas na implantação |
| **ABAPlay** | Baixo (foco em auditoria documental de convênio) | **Sinal de mercado:** lançou ditado por voz, mas avisa explicitamente na home: *"O áudio não fica guardado"* `[FONTE VERIFICADA]` | Web/mobile sem app nativo listado nas lojas BR | Destaca *"suporte humano no WhatsApp, sem robô"* `[FONTE VERIFICADA]` |
| **IW-Mobile** | Moderado/Alto (controle de entrada/saída de equipe) | Não destaca IA por áudio | **Crítico:** iOS **1,86★** (novo 1★ em `2026-12-07`), Play 3,34★; lentidão extrema, trava no 4G/Wi-Fi, apaga evolução `[FONTE VERIFICADA]` | Review `2024-01` reclama que *"suporte não dá respaldo necessário"* |
| **SpinCare** | Moderado/Alto (check-in/out de escala + agentes de IA) | Transcrição de voz + *"diversos agentes de IA"* sobre dados da operação | **Alto atrito recente:** iOS `2026-12-07` (teclado trava e impede salvar evolução), `2026-12-03` (update trava login), Play `2026-11-26` (metade da equipe bloqueada) `[FONTE VERIFICADA]` | Reviews citam demora no suporte e falta de e-mail/canal ágil para destravar equipe |
| **+Vidas (Hope Solution)** | **Alto (explícito!):** chama o módulo de **`"Conferência de Ponto"`**, tem alertas de atraso/recusa e rota via Waze `[FONTE VERIFICADA]` | Não destaca IA invasiva | **Crítico:** Play 3,43★ / iOS 3,60★; GPS errado bloqueando check-in/out, alto consumo de dados móveis, check-in que some (`2025-01` a `2026-07`) `[FONTE VERIFICADA]` | **Ponto forte real:** analista dedicado; muito elogiado nos reviews 5★ `[FONTE VERIFICADA]` |
| **Hausecare** | **Alto:** anuncia *"Gestão de funcionários e profissionais"*, *"alertas automáticos para atrasos"* e *"relatórios de produtividade"* `[FONTE VERIFICADA]` | Não destaca IA por áudio | App `Hausecare Pro` com apenas 3 reviews no Play e 0 no iOS | Consultivo por WhatsApp |
| **LonVi** | Moderado (check-in geolocalizado + validação de horário/escala) | Não destaca gravação de áudio | iOS 4,08★ (13 aval.); relato 1★ de travamento e perda de dados (`2024-06`) `[FONTE VERIFICADA]` | Retorno consultivo em até 1 dia útil |

---

## 3. Voz Real do Cliente — Novas Evidências Primárias (Coletadas em 2026-12-09)

Abaixo estão **apenas evidências novas** que não constavam na Lente 1 (incluindo reviews publicados nesta semana de dezembro/2026 e os novos apps auditados no iOS e Play Store BR) `[FONTE VERIFICADA]`:

### 3.1 Atualização que trava o botão de salvar ou tranca o login (fresquíssimo — Dez/2026)
- *"Depois da atualização o teclado não desaparece e não consigo clicar em salvar para manter as evoluções."* — Carolina da Silva Rocha (1★, **2026-12-07**, [SpinCare App — App Store BR](https://apps.apple.com/br/app/spincare-app/id1579096479)) `[FONTE VERIFICADA]`
- *"Depois da atualização não consigo entra no aplicativo."* — Avaliação dia (3★, **2026-12-03**, [SpinCare App — App Store BR](https://apps.apple.com/br/app/spincare-app/id1579096479)) `[FONTE VERIFICADA]`
- *"App péssimo, já estou com senha e login, a metade da equipe ja conseguiu e eu e outra colega apresenta que esta incorretos, deveria ter um e-mail para entrarmos em contato para solucionar o problema."* — Bruna Araujo (1★, **2026-11-26**, [SpinCare — Google Play](https://play.google.com/store/apps/details?id=com.spintec.spincare_app&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`

### 3.2 GPS errado + alto consumo de dados + registro que some na hora de finalizar
- *"App muito ruim localização errada não faz checkout consome muito dados não registra as medicações tem que está reiniciando o aparelho para volta a funcionar."* — Mago voado (1★, **2025-01-20**, [+Vidas Care — App Store BR](https://apps.apple.com/br/app/vidas-care/id6468519472)) `[FONTE VERIFICADA]`
- *"péssimo as vezes não consigo entrar, e a localização do aplicativo esta com erro, da muito bug, não consigo postar as anotações de enfermagem."* — Kelita Ferreira (1★, **2026-07-14**, [Mais Vidas Care — Google Play](https://play.google.com/store/apps/details?id=br.com.hopesolution.MaisVidas&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"O maior problema é a instabilidade das checagens (ou entradas): o usuário realiza a ação, mas o app falha em salvar o progresso..."* — Mariane Victoria Alves (1★, **2025-11-21**, [Mais Vidas Care — Google Play](https://play.google.com/store/apps/details?id=br.com.hopesolution.MaisVidas&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"Depois que posto, não consigo editar mesmo que seja imediato. As vezes faço o check-in e quando vou fazer o check-out aparece não realizado 😱."* — Viviane Paixão (2★, **2025-07-24**, [Mais Vidas Care — Google Play](https://play.google.com/store/apps/details?id=br.com.hopesolution.MaisVidas&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"Aplicativo trava bastante e não salva as informações."* — Edwirges-12 (1★, **2024-06-30**, [LonVi Care — App Store BR](https://apps.apple.com/br/app/lonvi-care/id6477798118)) `[FONTE VERIFICADA]`

### 3.3 Formulário inchado + app que não entra nem no Wi-Fi nem no 4G (desmotivação do profissional)
- *"não é prático. vc seleciona lá as visitas planejadas, ele não coloca. aquela parte de ajustes, mil coisas p preencher e fica dando erro o tempo td, mas não explica onde está o erro. desmotiva qualquer profissional. muito lento."* — Dr Leonardo Magalhaes (1★, **2025-11-03**, [IW-Mobile — Google Play](https://play.google.com/store/apps/details?id=com.iw.mobile&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"Preciso lançar minhas evoluções e o app não entra nem no wi-fi, nem nos dados moveis."* — Pedro Claverie (1★, **2024-08-01**, [IW-Mobile — Google Play](https://play.google.com/store/apps/details?id=com.iw.mobile&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"aplicativo muito confuso, ficha de evolucao de nutricionista engloba muitas informacoes que nao sao pertinentes a area e informacoes repetidas. Suporte nao da respaldo necessario quando solicitada ajuda."* — Larissa Costa (1★, **2024-01-19**, [IW-Mobile — Google Play](https://play.google.com/store/apps/details?id=com.iw.mobile&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"o app não entra, eu tenho que fazer as evoluções e simplesmente não sai da parte da senha."* — Reginaldo Cruz (1★, **2025-10-14**, [Odapp — Google Play](https://play.google.com/store/apps/details?id=com.odapp.mobile&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`

### 3.4 Família com dois filhos travada em portal + dificuldade para excluir dados (LGPD)
- *"Aplicativo ruim, visto que na clínica que meus filhos tratam tenho que cadastrar um e-mail diferente para cada paciente. Ora, porque não poderia apenas alternar o perfil de um para o outro?!"* — Patrícia Robert Campos (1★, **2024-01-17**, [Odapp — Google Play](https://play.google.com/store/apps/details?id=com.odapp.mobile&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`
- *"Muito difícil de usar. Não consegui excluir a conta e apagar meus dados. Preciso que o desenvolvedor me fale como fazer isso, antes de desinstalar."* — Cláudia (1★, **2023-08-14**, [Odapp — Google Play](https://play.google.com/store/apps/details?id=com.odapp.mobile&hl=pt_BR&gl=BR)) `[FONTE VERIFICADA]`

---

## 4. Pulso Rápido — Comentários Próprios & Trends/Formatos (Dezembro 2026)

### 4.1 Auditoria dos canais próprios do Registoo (verificado em 2026-12-09) `[FONTE VERIFICADA]`
- **Zernio (Instagram + TikTok `@registoo.app`):** **13 posts publicados** entre `2026-11-20` e `2026-12-08` (incluindo o novo Reel de `2026-12-08` sobre *"marcar reunião só pra saber o preço"* e *"Sexta, 21h"* de `2026-12-04`) e **3 posts agendados** (W50/W51). Total de comentários no inbox até `2026-12-09 09:32 BRT`: **`0` comentários** (2 curtidas no Instagram).
- **Buffer (YouTube `Registoo`):** **6 vídeos publicados** entre `2026-12-03` e `2026-12-08` (Manifesto longo + tutoriais + Shorts) e **4 vídeos agendados** até `2026-12-15` (incluindo *"Como comprovar atendimento domiciliar sem app para a família"*).
- **Leitura:** o volume de distribuição ainda está na fase de descoberta fria (sem comentários próprios para minerar). Por isso, os reviews literais de campo continuam sendo nossa principal mina de linguagem real.

### 4.2 Pulso de Trends & Formatos — Meados de Dezembro 2026 (Saúde / Clínicas / B2B)
- **Decisor híbrido no feed de dezembro** `[SEM FONTE — REVISAR ANTES DE CITAR]` *(síntese editorial de artigos B2B saúde BR, sem métrica auditada)*: conteúdos com cara de comunicado corporativo morrem nos primeiros 2 segundos; o que segura atenção de gestores e terapeutas no fim de ano são **cenas concretas de erro operacional**, **bastidores reais de fluxo** e **mitos vs. verdade** com legenda dinâmica legível no mudo.
- **Janela sazonal de 10 a 22 de dezembro** `[HIPÓTESE DE CAMPO]`:
  - **Mutirão de fechamento do ano + planejamento de janeiro:** gestores já decidindo agora o que não querem levar para 2027 (planilha de repasse, contrato amarrado de 12 meses, equipe reclamando de app travado).
  - **Troca de ferramenta no recesso:** quem está insatisfeito com fidelidade/travamento aproveita a última quinzena de dezembro ou a primeira de janeiro para testar ferramenta nova — **30 dias grátis sem cartão** permite testar o mês inteiro da virada sem pressão comercial.
- **Ponte Orgânico → Futuros Ads (Dark Posts)** `[SEM FONTE — REVISAR ANTES DE CITAR]`: validar retenção 0–3s e compartilhamento no orgânico primeiro; os ângulos que seguram 3 segundos sem mostrar preço podem ganhar uma **variante de fundo de funil / anúncio** explicitando preço aberto, 30 dias grátis e zero fidelidade.

---

## 5. Munição de Marketing (Orgânico × Futuros Ads — para `Fury` e `Hill`)

> **Filtro Zen Tech aplicado (`marketing/zen-tech-para-conteudo.md`):** acolhe sem alarmismo, mostra o concreto do produto ligado a uma sensação de leveza, respeita os 3 leitores (gestor decide sem susto, terapeuta se sente protegido, família é cuidada sem trabalho extra) e **nunca cita concorrente pelo nome**.

| # | Dor / Brecha Competitiva | Sub-dor (cena 0–3s) | Uso no **Orgânico** (perfil frio — sem preço na cara) | Uso em **Futuros Ads / Fundo de Funil** | Teste dos 3 Leitores (Zen Tech) |
|---|---|---|---|---|---|
| **1** | **Fidelidade de 12 meses + multa de 50% + teste de 3 dias** (`NeoAba` / mercado) | *"Testar em 3 dias um sistema pra clínica inteira — e depois ficar preso 12 meses com multa se a equipe não usar."* `[FONTE VERIFICADA — NeoAba FAQ]` | **TikTok/Reels (*Crença Quebrada*):** *"Três dias não dá nem pra fechar uma semana de atendimento."* Mostrar que testar sem pressa e sem amarras protege o gestor de contratar no escuro. *(Sem tabela de preço na tela.)* | **Ad de Conversão / Retargeting:** *"30 dias grátis de verdade. Sem cartão, sem fidelidade de 12 meses, sem cobrança por paciente extra. Planos a partir de R$ 89/mês."* | Gestor: alívio e autonomia. Terapeuta: tempo real pra se adaptar. Família: zero impacto. |
| **2** | **"Botão de teste grátis que abre o WhatsApp comercial"** (`Hausecare`, `bHave`, `ABA+`) | *"Clicar em 'teste grátis' às 21h e cair num robô de WhatsApp perguntando o faturamento da clínica."* `[FONTE VERIFICADA — Hausecare / ABA+ / NeoAba]` | **Carrossel IG / TikTok POV:** cena leve de quem só queria abrir a tela e testar sozinho à noite — sem formulário de faturamento nem fila de agenda comercial. *(Complementa o Reel de 08/12 sem repetir texto.)* | **Ad de Busca / Fundo de Funil (Google/Meta):** *"Quer testar agora, sem reunião comercial? Crie a conta no navegador e teste 30 dias grátis."* | Gestor: respeito ao tempo dele. Terapeuta: pode testar sozinho (autônomo PJ aceito, sem exigir CNPJ). |
| **3** | **App de "Conferência de Ponto" para profissional PJ** (`+Vidas`, `Hausecare`) | *"O sistema que a clínica contratou pra provar visita domiciliar chama a tela principal de 'Conferência de Ponto' e dispara alerta de atraso."* `[FONTE VERIFICADA — Hope Solution / Hausecare]` | **TikTok/Reels (Ângulo Risco + Cuidado) & Carrossel IG:** contraste calmo entre ferramentas desenhadas para vigiar funcionário vs. registro assistencial focado na sessão do paciente (local só na leitura do QR, nunca contínuo). | **Ad Educativo → Isca/Landing:** *"Comprove cada sessão domiciliar sem transformar seu sistema em prova de vínculo."* | Gestor: proteção jurídica sem terrorismo. Terapeuta: **se sente respeitado, não vigiado**. |
| **4** | **Atualização que quebra o app na casa do paciente (teclado trava / GPS recusa)** (`SpinCare 07/12`, `IW-Mobile`, `+Vidas`) | *"Terminou a sessão, escreveu a evolução inteira no celular e o teclado travou em cima do botão salvar — ou o GPS disse que você não está no local."* `[FONTE VERIFICADA — SpinCare 2026-12-07 / +Vidas]` | **TikTok/Reels (foco Terapeuta — vetor de indicação):** rotina leve no celular sem baixar atualização pesada na rua; QR Code na mão da família destrava o início e o término. | **Ad para Gestores de Home Care / ABA:** *"Sua equipe trava no app na casa do paciente? O Registoo roda direto no navegador, leve no 4G, com QR Code físico."* | Terapeuta: identificação instantânea (compartilha no grupo!). Gestor: menos equipe travada. |
| **5** | **QR Code no papel do PDF × QR Code físico na casa do paciente** (`ABAPlay` vs. Registoo) | *"Validar um PDF no fim do mês prova que o arquivo não foi alterado. Mas prova que a sessão aconteceu na casa do paciente?"* `[FONTE VERIFICADA — ABAPlay]` | **Carrossel Didático IG / YouTube Curto:** explicar sem atacar ninguém as duas camadas da prova — o registro **na hora e no local** (QR Code com a família + evolução imediata) + o histórico auditável para o convênio. | **Ad de Diferenciação (Home Care / ABA Domiciliar):** *"Prontuário organiza a pasta. O Registoo comprova que a sessão domiciliar aconteceu — encaixe direto, sem migração."* | Gestor: entende o encaixe complementar sem medo de migrar prontuário. |
| **6** | **IA gravando áudio de conversa pessoal × Privacidade enxuta** (`ABA+`, `Átrio` vs. Registoo) | *"Nenhuma terapeuta quer descobrir que o app deixou o microfone gravando conversa fora da sessão."* `[FONTE VERIFICADA — ABA+ 2026-06-15]` | **Carrossel IG / Reels (*Transparência Zen Tech*):** explicar no mesmo fôlego **o que o Registoo coleta e o que nunca coleta** — local só no instante do QR Code, zero rastreamento contínuo, zero gravação de áudio, exclusão fácil LGPD. | **Ad para Profissionais PJ / Clínicas:** *"Privacidade de verdade: sem rastreio o dia todo, sem gravação de áudio, só o registro da sessão."* | Terapeuta: confiança radical. Família: sigilo clínico preservado na própria casa. |
| **7** | **Família com 2 filhos obrigada a criar 2 e-mails no portal** (`Odapp`) | *"Mãe atípica tendo que administrar duas contas de e-mail diferentes no app da clínica só pra acompanhar os filhos."* `[FONTE VERIFICADA — Odapp 2024-01-17]` | **Stories / Carrossel complementar à peça de 15/12:** *"E quando a família tem dois filhos em atendimento? Dois QR Codes na pasta ou na geladeira. Zero e-mail, zero senha, zero app."* | **Ad para Clínicas TEA/ABA:** *"Transparência para a família sem dar mais uma senha para ela lembrar."* | Família: genuinamente cuidada. Gestor: zero suporte para ensinar pais a usar app. |

---

## 6. Oportunidades de Produto (Backlog — para avaliação do Gabriel)

> **Conferido contra `marketing/contexto-do-produto.md` e `.agents/MUDANCAS.md` (até 2026-12-08):** o Registoo já tem Painel Assistencial focado em sessões com **"Emitir relatório"** (Fechamento do mês / Sessões do paciente) e **"Baixar planilha"** (plan-053), exclusão/exportação LGPD, QR Code permanente, captura pontual no Perímetro e trilha de auditoria. As 4 oportunidades abaixo são **ideias novas de backlog**, não funções existentes:

1. **QR Code verificável no rodapé dos relatórios emitidos (plan-053 + validação pública sem login):**
   - *Evidência de mercado:* o `ABAPlay` transformou *"Comprovação de Atendimentos em PDF com horário do servidor e QR Code verificável (`.../verificar`)"* em argumento central contra glosa — o auditor do convênio confere a autenticidade do relatório sozinho, sem cadastro e sem expor a evolução clínica `[FONTE VERIFICADA]`.
   - *Por que faz sentido no Registoo:* o Registoo já tem a peça que o `ABAPlay` **não tem** (a âncora física na casa do paciente + localização no instante do atendimento). Somar um código/QR de verificação pública nos PDFs emitidos pelo Painel Assistencial fecharia o ciclo **do domicílio até o auditor do convênio** sem inchar o produto.
2. **Hardening mobile da tela de Evolução (botão "Salvar" sempre acessível com teclado virtual aberto + rascunho local automático):**
   - *Evidência de mercado:* review fresquíssimo do `SpinCare` iOS (`2026-12-07`) mostra que um simples bug de teclado virtual cobrindo o botão "Salvar" gera avaliação 1★ e perda da evolução `[FONTE VERIFICADA]`. Reforça a prioridade do quick win de rascunho automático local (`localStorage`/IndexedDB) já discutido na Mesa W49, agora somado a teste explícito de *viewport* com teclado aberto no iOS Safari e Android Chrome (PWA).
3. **Ditado por voz nativo/efêmero na evolução — com compromisso explícito "o áudio nunca é gravado nem enviado para IA":**
   - *Evidência de mercado:* profissionais de home care (`IW-Mobile`, `2026-05-23`) reclamam de digitar evolução longa no celular entre visitas, e o `ABAPlay` acertou no ponto de privacidade ao destacar *"Você sempre revisa antes de salvar. O áudio não fica guardado"* — contrastando com a crise de gravação indevida da IA do `ABA+` `[FONTE VERIFICADA]`.
   - *Cuidado Zen Tech:* se avaliado no futuro, só como ditado sob demanda do próprio navegador/dispositivo (sem gravação em segundo plano, sem envio de áudio bruto para servidor), preservando o diferencial de privacidade.
4. **Calculadora transparente na landing (Comparativo por porte sem citar concorrentes):**
   - *Evidência de mercado:* `ABAPlay` (R$ 35/pac.) e `LonVi` (teto R$ 60/pac., mínimo R$ 499,90) usam calculadoras interativas na landing para dar controle ao gestor `[FONTE VERIFICADA]`.
   - *Por que faz sentido no Registoo:* como o Registoo cobra por faixa fixa de porte (R$ 89 / R$ 159 / R$ 249), uma mini-simulação simples ("Quantos pacientes e profissionais você atende? Veja o plano certo e o custo por paciente — sem surpresa") reforça o Pilar 5 do Zen Tech (*zero custo camuflado*) e conversa direto com quem compara com cobranças por paciente ativo. *(Regra: só aritmética declarada do próprio plano, sem inventar % de glosa!)*

---

## 7. Meta-aprendizado da Busca

- **O que trouxe ouro:**
  1. **Leitura direta do HTML oficial das páginas de planos, FAQs e Políticas de Privacidade** dos 11 concorrentes (em vez de confiar só em resumos de busca): foi o que revelou as 5 bombas primárias que nenhum resumo de busca mostrou — (a) **NeoAba** com fidelidade de 12 meses + multa de 50% + renovação no upgrade + 3 dias de trial; (b) **Hausecare** com botão *"Teste grátis"* redirecionando para WhatsApp; (c) **ABAPlay** com *"QR Code Convênios"* sendo validação de PDF, não presença física; (d) **+Vidas (Hope Solution)** chamando o módulo abertamente de **"Conferência de Ponto"**; (e) **Átrio** detalhando na política de privacidade que o check-in é só na clínica e que a IA envia transcrições para OpenAI/Anthropic.
  2. **Apple App Store RSS JSON + Play Store HTML dos novos apps Home Care (`SpinCare iOS`, `+Vidas Care iOS`, `LonVi Care iOS`):** capturou reviews de **2 dias atrás (`2026-12-07`)** no `SpinCare` e no `IW-Mobile`, provando que as falhas de atualização e teclado/salvamento estão ativas agora em dezembro/2026.
- **O que trouxe ruído / quase induziu erro (cortar ou sempre cruzar):**
  1. **Resumos de busca web misturando produtos parecidos:** a busca por `"LonVi preços"` puxou valores de outro site (`cuidorahub.com`, R$ 97/197/397), enquanto a página oficial `lonvi.com.br/home-care` mostra **mínimo de R$ 499,90/mês e teto de R$ 60/paciente**. E a busca por `ABA+` citou preços antigos (`R$ 49,90 / R$ 89,90`) cuja página oficial não existe mais no sitemap (`404`). **Lição definitiva:** preço de concorrente **só vira `[FONTE VERIFICADA]` após leitura direta do domínio oficial**.
  2. **Busca genérica de tendências B2B saúde no Brasil:** devolve artigos opinativos de agências sem estatística primária — útil só como sinal editorial (`[SEM FONTE]`), nunca como número citável.
- **Ajuste recomendado para a próxima varredura (`2026-12-16` — Lente 3: Trends & Formatos):**
  - Checar primeiro **Zernio + Buffer** para ver se os posts de W50/W51 (especialmente *"preço aberto"* de 08/12, *"sexta 21h"* de 11/12 e *"família sem senha"* de 15/12) geraram os primeiros comentários reais ou sinais de retenção/compartilhamento.
  - Em vez de artigos genéricos de tendências, pesquisar **formatos concretos de criadores e SaaS B2B / clínicas no YouTube Shorts, TikTok e Reels** que explicam rotina operacional em 20–35s (aberturas de 0–3s, uso de tela real vs. cena narrativa, carrossel em modo foto) para alimentar o review de retenção do `Fury` e os roteiros da `Hill`.
