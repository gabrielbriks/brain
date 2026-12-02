---
date: 2026-12-02
projeto: registoo
type: research
status: done
tags: [registoo, pesquisa, 4-lentes, lente-1, voz-real-do-cliente, reviews, concorrentes, home-care, aba, trends]
---

# Varredura Semanal (4 Lentes) — Lente 1: Voz Real do Cliente + Pulso de Trends & Comentários

- **Data:** 2026-12-02 (quarta-feira — 1ª varredura semanal oficial da EDITH)
- **Lente em profundidade:** **Lente 1 — Voz Real do Cliente** (reviews públicos 1–3★ na Google Play Store e Apple App Store BR de concorrentes ABA do radar + apps brasileiros de atendimento domiciliar/home care e gestão clínica)
- **Pulso rápido:** Trends e formatos de Dezembro/2026 para TikTok/Reels (saúde/clínicas/B2B) + checagem de comentários nos canais conectados do Registoo (Zernio/Buffer)
- **Próxima lente sugerida (2026-12-09):** Lente 2 — Radar de Concorrentes (preços, promessas, brechas competitivas e comparação de fluxo)

> **Trava editorial obrigatória:** nenhuma peça pública deve citar concorrentes pelo nome sem aprovação explícita do Gabriel (`.agents/product-marketing.md`). Todo achado de produto listado como oportunidade é **ideia de backlog**, não funcionalidade pronta.

---

## 1. Resumo Executivo

A mineração direta de reviews públicos (Google Play Store Brasil e Apple App Store Brasil) em **6 plataformas ABA do radar** (`Odapp`, `ABA+`, `Neo Aba`, `Átrio`, `bHave 2`, `ABAPlay`) e **5 apps adjacentes de home care/clínica** (`IW-Mobile`, `IW-Mobile Pro`, `SpinCare`, `Mais Vidas Home Care`, `HD Profissionais` e `PsicoManager`) revelou **6 padrões literais de dor** repetidos entre 2024 e novembro de 2026 `[FONTE VERIFICADA]`:

1. **Bloqueio por GPS dentro da casa do paciente:** profissionais relatam estar dentro do domicílio e o app recusar o registro dizendo que não estão no local (`Mais Vidas Home Care`). Valida diretamente a arquitetura de **QR Code físico com a família + leitura pontual do local + justificativa/homologação** do Registoo.
2. **App nativo pesado que trava no 4G, exige atualização semanal e apaga a evolução digitada:** relatos recorrentes em `Odapp`, `IW-Mobile`, `SpinCare` e `HD Profissionais`, forçando o terapeuta a evoluir **depois do expediente no computador**. Valida o posicionamento de **PWA leve, sem loja de apps e sem atualização semanal na rua**.
3. **Atrito comercial ("entrevista de 30 minutos só para ver preço e testar"):** usuários de `ABA+` dão 1★ por não conseguirem ver preço nem criar conta sem passar por demonstração comercial. Contraste direto com o **preço público e teste de 30 dias sem cartão** do Registoo.
4. **Sobrecarga de app para a família:** pais de crianças autistas relatam estresse e falha de login/acesso nos apps de acompanhamento (`Odapp`, `Neo Aba`). Reforça o diferencial **"a família só guarda o QR Code — transparência sem instalar sistema"**.
5. **Desconfiança de privacidade (IA gravando áudio pessoal fora da sessão) e suporte-robô:** relato grave de 2026-06 no `ABA+` sobre IA gravando conversas pessoais fora de sessão, somado a frustração com suporte automatizado no WhatsApp (`PsicoManager`) e falta de canal humano (`SpinCare`). Reforça **LGPD enxuta (local só na leitura do QR)** e **"quem constrói responde"**.
6. **Novela de login e adoção quebrada da equipe:** múltiplos relatos em `Átrio`, `SpinCare`, `IW-Mobile` e `Odapp` de metade da equipe travada na senha ou app que não entra enquanto o navegador entra.

---

## 2. Lente 1 — Voz Real do Cliente (Evidências Primárias por Plataforma)

### 2.1 Radar ABA & Clínicas Multidisciplinares

| App / Plataforma | Loja & Nota (verificado em 2026-12-02) | Achado Principal (Voz Real) | Status da Fonte |
|---|---|---|---|
| **Odapp** | Google Play: **3,80★ (74 aval., 10 mil+)** · App Store BR: **2,95★ (22 aval.)** | Travamentos no meio da evolução causando retrabalho semanal; consumo extremo de bateria (47%) e aquecimento após update; frustração de famílias com app travado e sem exportação de relatório. | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=com.odapp.mobile&hl=pt_BR&gl=BR) · [App Store](https://apps.apple.com/br/app/odapp/id1537253570)) |
| **ABA+ Coleta de Dados** (`abamais.com`) | Google Play: **3,74★ (47 aval., 10 mil+)** · App Store BR: **4,14★ (29 aval.)** | Forte rejeição a precisar de "entrevista de 30 min" / demonstração só para ver preço e testar; múltiplos usuários travados sem opção de cadastro; relato grave (jun/2026) de IA gravando conversas pessoais sem ser ativada. | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=br.abamais.coleta&hl=pt_BR&gl=BR) · [App Store](https://apps.apple.com/br/app/aba-coleta-de-dados/id1619840751)) |
| **Neo Aba** (`neoaba.com.br`) | Google Play: **4,17★ (6 aval., 1 mil+)** · App Store BR: **5,0★ (3 aval.)** | Volume ainda baixo de reviews públicos; relato de família (fev/2026) cujo e-mail cadastrado pela psicóloga não é reconhecido pelo app. | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=br.com.neoaba&hl=pt_BR&gl=BR) · [App Store](https://apps.apple.com/br/app/neo-aba/id6749168374)) |
| **Átrio** (`atriosoftwares.com.br`) | Google Play: **3,67★ (12 aval., 5 mil+)** · App Store BR: **5,0★ (6 aval.)** | Usuários reclamam de login/senha recusados no app nativo enquanto o acesso pelo navegador funciona normalmente (jun/2025). No app `Agende` (da mesma empresa), paciente critica excesso de etapas e mensagens automáticas no WhatsApp. | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=br.com.agendeapp.agendemedico&hl=pt_BR&gl=BR) · [App Store](https://apps.apple.com/br/app/%C3%A1trio/id1496528078) · [Agende](https://apps.apple.com/br/app/agende/id1465939966)) |
| **bHave 2** (`bhave.life`) | Google Play: **sem nota exibida (1 mil+)** · App Store BR: **5,0★ (2 aval.)** | Sem reviews escritos públicos disponíveis nas duas lojas em 2026-12-02. | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=life.bhave.aplicatudo&hl=pt_BR&gl=BR) · [App Store](https://apps.apple.com/br/app/bhave-2/id6444798927)) |
| **ABAPlay** (`abaplay.app.br`) | Plataforma web (sem app nativo vinculado no Brasil) | Site confirmado como software web para clínicas ABA; não possui app próprio listado nas lojas BR (os apps "Abba Play" / "ABA Play" nas lojas são de outros desenvolvedores). | `[FONTE VERIFICADA]` ([Site oficial](https://abaplay.app.br/)) |

### 2.2 Apps Adjacentes de Home Care & Clínicas (Onde a dor do registro em campo explode)

| App / Plataforma | Loja & Nota (verificado em 2026-12-02) | Achado Principal (Voz Real) | Status da Fonte |
|---|---|---|---|
| **IW-Mobile / IW-Mobile Pro** (Home Care) | Play Store: **3,34★ (127 aval., 10 mil+)** · App Store: **1,89★ (28 aval.)** / Pro **2,53★ (17 aval.)** | Queixa massiva e recente (nov/2026) de app lento/travando na casa do paciente, perda de texto da evolução ao fechar sozinho, obrigando o profissional a evoluir no computador fora do horário. | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=com.iw.mobile&hl=pt_BR&gl=BR) · [App Store](https://apps.apple.com/br/app/id1143120911) · [App Store Pro](https://apps.apple.com/br/app/id1551976715)) |
| **SpinCare** (Home Care) | Play Store: **3,80★ (153 aval.)** | Review de gestor de home care (jan/2026) relatando travamento diário que impede profissionais de registrar; perda da evolução ao rolar a tela para revisar; login quebrado deixando parte da equipe de fora (nov/2026). | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=com.spintec.spincare_app&hl=pt_BR&gl=BR)) |
| **Mais Vidas Home Care** | Play Store: **3,43★ (69 aval.)** | **Dor de ouro:** profissional dentro da casa do paciente e o app bloqueia dizendo que "não está no local"; registro de início some na hora de finalizar ("aparece não realizado"). | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=br.com.hopesolution.MaisVidas&hl=pt_BR&gl=BR)) |
| **HD Profissionais** (Home Doctor) | Play Store: **3,59★ (34 aval., 5 mil+)** | Atualizações semanais obrigatórias na Play Store prejudicando quem está na rua com 4G lento e celular com pouca memória; app trava na hora de iniciar/finalizar atendimento (jun–set/2026). | `[FONTE VERIFICADA]` ([Play Store](https://play.google.com/store/apps/details?id=com.homedoctor.hdprofissional&hl=pt_BR&gl=BR)) |
| **PsicoManager Profissionais** | App Store BR: **3,81★ (108 aval.)** | Suporte demorado dependente de respostas automatizadas no WhatsApp (set/2026); app móvel instável que não sincroniza frequência/horários com o desktop (mar/2026). | `[FONTE VERIFICADA]` ([App Store](https://apps.apple.com/br/app/id6496357153)) |

### 2.3 Citações Literais Selecionadas (Voz Real Verificada)

- **Sobre GPS travando registro dentro da casa do paciente `[FONTE VERIFICADA]`:**
  - *"Agente dentro da casa do pct e fala q n estamos no local, mais complicado de mexer, não funcional."* — Sarinha Sarinha (1★, 2023-11-22, [Mais Vidas Home Care — Google Play](https://play.google.com/store/apps/details?id=br.com.hopesolution.MaisVidas&hl=pt_BR&gl=BR))
  - *"Não funciona, não deixa fazer o Chek-in, mostra que não estou no lugar."* — zorangiet Mata (1★, 2024-05-06, [Mais Vidas Home Care — Google Play](https://play.google.com/store/apps/details?id=br.com.hopesolution.MaisVidas&hl=pt_BR&gl=BR))
- **Sobre evoluir no celular falhar e virar trabalho fora do horário `[FONTE VERIFICADA]`:**
  - *"O app trava e não tem como evoluir pelo Celular. Isso é horrível pois gera trabalho depois do horário finalizado os atendimentos."* — Samu160696 (1★, 2024-08-14, [IW-Mobile — App Store](https://apps.apple.com/br/app/id1143120911))
  - *"Ultimamente tá difícil registrar os atendimentos, pois o sistema tá demorando muito pra abrir e quando abre trava a tela, tendo que sair e repetir tudo. Depois de 3 a 4 tentativas é que consigo evoluir 1 paciente."* — josé Wilson (2★, 2026-11-23, [IW-Mobile — Google Play](https://play.google.com/store/apps/details?id=com.iw.mobile&hl=pt_BR&gl=BR))
  - *"Você está evoluindo o prontuário e do nada ele encerra e fecha. Tudo que foi digitado é perdido!"* — leozitu (1★, 2021-11-04, [IW-Mobile — App Store](https://apps.apple.com/br/app/id1143120911))
  - *"No meio do processo de registro ou evolução o sistema 'cai'... Toda semana as falhas de funcionamento geram um retrabalho gigantesco."* — Ariel Ribeiro (1★, 2022-09-20, [Odapp — Google Play](https://play.google.com/store/apps/details?id=com.odapp.mobile&hl=pt_BR&gl=BR))
- **Sobre app nativo pesado e atualizações na rua com 4G lento `[FONTE VERIFICADA]`:**
  - *"sempre tem uma atualização que prejudica nos atendimentos. Pois estamos na rua e dados móveis e lento. fora que nem sempre tem disponibilidade, e as atualizações não serve de nada"* — Adriana Ferreira (1★, 2026-06-02, [HD Profissionais — Google Play](https://play.google.com/store/apps/details?id=com.homedoctor.hdprofissional&hl=pt_BR&gl=BR))
  - *"home care não da para perder tempo, chegou, verificou sinais vitais, observar com o paciente ou responsável alguma observação e iniciar o atendimento. O sistema é lento e preencher escrevendo no smart, só mesmo o básico."* — Armando Azevedo Jr. (3★, 2026-05-23, [IW-Mobile — Google Play](https://play.google.com/store/apps/details?id=com.iw.mobile&hl=pt_BR&gl=BR))
- **Sobre transparência de preço e teste sem reunião comercial `[FONTE VERIFICADA]`:**
  - *"Parece ser bom mas não tem como usar. Só quero saber valores e usar o aplicativo, não fazer uma entrevista de 30 minutos com alguém pra usar."* — Ydurc (1★, 2026-07-05, [ABA+ — App Store](https://apps.apple.com/br/app/aba-coleta-de-dados/id1619840751))
  - *"Colocar opção de 'solicitar demonstração' só pelo site tentou forçar uma exclusividade e agregar valor sem transparência para planos e acesso facilitado pro usuário no app."* — Leonardo Zampieri Tavares (1★, 2026-08-02, [ABA+ — Google Play](https://play.google.com/store/apps/details?id=br.abamais.coleta&hl=pt_BR&gl=BR))
- **Sobre família sobrecarregada por app que falha `[FONTE VERIFICADA]`:**
  - *"Travamentos, atualizações e demora na conversa dos dados com o app geram um des serviço a família, geram stress e trabalho extra para famílias que ja tem que lidar com as dificuldades sociais, clinicas e financeiras que o autismo gera."* — NFC3SPECTRO (2★, 2024-09-06, [Odapp — App Store](https://apps.apple.com/br/app/odapp/id1537253570))
  - *"A psicóloga do meu filho cadastrou meu e-mail, mas o app não me reconhe. Acaba não entregando o que propõe em relação ao acompanhamento pela família."* — Luciana Adria (1★, 2026-02-18, [Neo Aba — Google Play](https://play.google.com/store/apps/details?id=br.com.neoaba&hl=pt_BR&gl=BR))
- **Sobre privacidade / IA invasiva e suporte humano `[FONTE VERIFICADA]`:**
  - *"A IA gravou conversas pessoais minhas e de pessoas perto de mim, sem ter sido ativada, e colocou isso numa sessão que foi aberta HORAS depois. PESSIMO!!"* — Sincera.com (1★, 2026-06-15, [ABA+ — App Store](https://apps.apple.com/br/app/aba-coleta-de-dados/id1619840751))
  - *"Estou 2 dias tentando sanar dúvidas e erro na emissão de nota fiscal, porém não existem pessoas o suficiente para dar conta do suporte ao cliente. Não adianta respostas automatizadas de WhatsApp."* — Ana44568 (1★, 2026-09-18, [PsicoManager — App Store](https://apps.apple.com/br/app/id6496357153))
- **Sobre dor do gestor vendo a equipe travada no registro `[FONTE VERIFICADA]`:**
  - *"Seria ótimo de funcionasse como o prometido, mas todos dos dias tranca em alguma coisa diferente e os profissionais não conseguem registrar."* — HOSPITAL LAR HOME CARE (1★, 2026-01-16, [SpinCare — Google Play](https://play.google.com/store/apps/details?id=com.spintec.spincare_app&hl=pt_BR&gl=BR))
  - *"Quase nunca consigo acessá-lo na casa do paciente para fazer o check-in. Vive dando erro para acessar, além de ser lento."* — Jessica Sinara (1★, 2024-11-09, [IW-Mobile Pro — App Store](https://apps.apple.com/br/app/id1551976715))

---

## 3. Pulso Rápido — Trends, Formatos & Comentários (Dezembro 2026)

### 3.1 Comentários nas contas próprias do Registoo
- **Verificado via MCP Zernio e Buffer (2026-12-02):** contas `registoo.app` no TikTok e no Instagram conectadas no Zernio, e conta Buffer ativa; **nenhum post publicado ainda via Zernio** (`0` comentários próprios para minerar nesta semana) `[FONTE VERIFICADA]`.

### 3.2 Pulso de Trends & Formatos (Nov–Dez 2026 — Saúde / Clínicas / B2B)
- **Sazonalidade imediata de Dezembro em clínicas e home care** `[SEM FONTE — REVISAR ANTES DE CITAR]` *(sinais editoriais de agências/blogs do setor, sem estatística primária)*:
  - **Mutirão pré-recesso:** clínicas pressionadas para zerar evoluções atrasadas do semestre, organizar faltas/reposições de dezembro e fechar o repasse antes do recesso de Natal/Ano Novo.
  - **Gancho sazonal natural para o `Fury` avaliar (sem citar glosa no conflito geral):** *"Dezembro chegando e a clínica tentando fechar todas as evoluções e repasses do ano antes do recesso — no meio de áudio de WhatsApp e planilha."*
- **Formatos em alta no TikTok/Reels no final de 2026** `[SEM FONTE — REVISAR ANTES DE CITAR]` *(síntese de guias de social media como New Engen / Later / TikTok trends, sem métrica auditada para o nosso nicho)*:
  - **Stick-figure / desenho esquemático + POV contextualizado:** continua com forte apelo para explicar rotinas e conflitos operacionais B2B/saúde em 15–30s sem cara de anúncio (encaixa diretamente no formato híbrido já validado pela Zoe/Hill).
  - **Busca social por dor literal:** legendas e textos em tela usando exatamente a frase que o terapeuta/gestor digita (ex.: *"como provar atendimento domiciliar"*, *"evolução atrasada fim de semana"*) ganham distribuição orgânica de descoberta.
  - **"Chá de realidade" de bastidor (tom de conversa, não corporativo):** contrastar expectativa vs. realidade do dia a dia da clínica sem tom de RH ou comunicado institucional.

---

## 4. Munição de Marketing (para mesa de ideias do `Fury` e roteiros da `Hill`)

> **Lembrete:** nunca citar concorrente pelo nome em peça pública; manter tom leve de conversa nas redes e vocabulário 100% assistencial (nunca ponto/controle de jornada).

1. **Ângulo "Dentro da casa do paciente e o app diz que você não está lá" (Profissional + Gestor):**
   - **Cena (0–3s):** terapeuta já na sala do paciente olhando o celular que insiste *"você está fora do endereço"* — porque o GPS dentro de apartamento/casa deriva.
   - **Contraste Registoo:** o QR Code físico fica com a família; a leitura prova que a sessão começou ali, sem o GPS virar trava nem desculpa.
2. **Ângulo "Na rua com 4G fraco e o app manda atualizar na loja" (Profissional — vetor de indicação):**
   - **Cena (0–3s):** 2 minutos antes da sessão, o app exige atualização obrigatória no 4G lento ou trava e apaga a evolução que você acabou de digitar — e lá vai você terminar no computador à noite.
   - **Contraste Registoo:** PWA leve, abre direto no celular, sem loja de apps e sem atualização toda semana.
3. **Ângulo "Só queria ver o preço e testar — não fazer entrevista de 30 minutos" (Gestor — fundo/meio de funil):**
   - **Cena (0–3s):** gestor tentando testar um sistema à noite e travando no botão *"agende uma demonstração"* sem ver preço em lugar nenhum.
   - **Contraste Registoo:** preço aberto na página, 30 dias grátis sem cartão, e se precisar de ajuda, quem constrói responde.
4. **Ângulo "A família já tem coisa demais pra lidar — não precisa de mais um app" (Gestor + Família):**
   - **Cena (0–3s):** mãe tentando lembrar mais uma senha de app de clínica que não reconhece o e-mail só pra acompanhar as sessões.
   - **Contraste Registoo:** a família só guarda o QR Code — transparência sem cadastro, sem senha e sem dor de cabeça.
5. **Ângulo Sazonal de Dezembro — "Fechar o ano sem virar a noite cobrando evolução" (Gestor + Profissional):**
   - **Cena (0–3s):** última semana antes do recesso, grupo da clínica pegando fogo com cobrança de evolução e conferência de repasse.

---

## 5. Oportunidades de Produto (Backlog — para avaliação do Gabriel)

> **Atenção:** ideias para avaliação futura, **não são funções existentes**.

1. **Rascunho automático local da evolução (`localStorage`/IndexedDB) + tolerância a 4G instável:** uma das queixas mais viscerais nos concorrentes (`IW-Mobile`, `SpinCare`, `Odapp`) é perder o texto da evolução quando o app fecha, a tela rola ou o 4G oscila na casa do paciente. Garantir salvamento local automático enquanto o profissional digita vira blindagem real de retenção.
2. **Edição rápida / janela curta de retificação com trilha de auditoria na evolução:** vários profissionais (`SpinCare`, `Mais Vidas`) reclamam de não conseguir corrigir um erro de digitação imediato após enviar a evolução. Se o produto permitir retificação controlada (mantendo histórico de auditoria), elimina atrito sem perder rastreabilidade.
3. **Exportação limpa de histórico/relatório de sessões (PDF/CSV) fora do app:** reforçado por review real do `Odapp` (família/gestor querendo imprimir ou compartilhar fora do app) — já citado no roadmap em `.agents/product-marketing.md`, aqui com evidência adicional de campo.
4. **Reforço visual explícito de privacidade (sem áudio/sem GPS contínuo):** após o incidente real de IA gravando áudio sem permissão em concorrente ABA (jun/2026), manter visível e simples a mensagem *"nenhum áudio é gravado; a localização é lida apenas no instante do QR Code"* reforça confiança do profissional.

---

## 6. Meta-aprendizado da Busca

- **O que trouxe ouro:**
  1. **API RSS pública da Apple App Store BR** (`itunes.apple.com/br/rss/customerreviews/page=1/id=<ID>/sortby=mostrecent/json`) + **extração direta das páginas públicas da Google Play Store BR** após descobrir os *package IDs* reais via busca da própria loja (`play.google.com/store/search`). Entregou dezenas de reviews literais, datados (inclusive nov/2026) e com nome/nota exatos.
  2. **Expandir a Lente 1 dos 6 apps ABA para apps brasileiros de Home Care com registro de visita** (`IW-Mobile`, `SpinCare`, `Mais Vidas Home Care`, `HD Profissionais`): os apps ABA puros têm volume pequeno de reviews públicos, enquanto os apps de Home Care têm **100+ avaliações literais** descrevendo exatamente a dor do registro na casa do paciente, GPS, 4G lento e evolução no celular.
- **O que trouxe ruído / bloqueio (cortar ou adaptar):**
  1. **Reclame Aqui** para SaaS ABA B2B (`Odapp`, `ABA+`, `NeoAba`, `bHave`, `Átrio`, `ABAPlay`): retornou zero registros indexados (mercado B2B resolve suporte fora do Reclame Aqui).
  2. **Busca web com `site:tiktok.com` / `site:instagram.com`:** gera resumos genéricos sem citações literais de comentários.
  3. **Reddit JSON API via servidor:** retornou `HTTP 403 Blocked` do IP da VPS.
  4. **Package IDs inferidos por resumo de busca web:** deram 404 na Google Play; sempre validar o ID direto na busca oficial da loja ou no site do concorrente.
- **Ajuste para a próxima varredura (2026-12-09 — Lente 2: Radar de Concorrentes):**
  - Manter na tabela fixa os *package IDs* validados hoje e incluir o bloco **"Home Care / Comprovação de Visita"** (`IW-Mobile`, `SpinCare`, `Mais Vidas`, `Hausecare`, `LonVi`) ao lado dos 6 ABA do radar para comparar preços públicos, promessas de check-in/geolocalização, modelo de onboarding (self-serve vs. demo) e lacunas de vínculo trabalhista.
  - Quando o Registoo tiver os primeiros vídeos publicados no Zernio/Buffer, puxar comentários reais da própria audiência no pulso rápido.
