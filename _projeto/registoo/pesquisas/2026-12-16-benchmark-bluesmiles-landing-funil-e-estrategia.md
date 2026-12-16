---
date: 2026-12-16
projeto: registoo
type: research
status: done
priority: high
tags: [registoo, pesquisa, concorrentes, bluesmiles, landing-page, cro, ebook, isca-digital, seo, estrategico, fury]
---

# Dossiê de Benchmark Competitivo: BlueSmiles (Landing, Funil de E-book, SEO e Visão de Produto)

- **Data da coleta direta:** `2026-12-16`
- **Pesquisadora:** EDITH
- **Motivação:** Pedido do Gabriel após a identificação da BlueSmiles na varredura da Lente 3 (`2026-12-16`). Objetivo: dissecar por que a landing da BlueSmiles se destaca entre os 12 concorrentes monitorados, separar **o que modelar** (para o reajuste atual da landing, futuras iscas digitais e visão de médio/longo prazo) **do que rejeitar** (atritos consultivos e inchaço incompatíveis com o DNA Zen Tech).
- **Fontes internas cruzadas:** `.agents/product-marketing.md`, `marketing/contexto-do-produto.md`, [[2026-12-12-estrategia-de-conversao-da-landing]], [[2026-12-13-voc-real-e-tese-hero-landing]], [[2026-12-09-iscas-digitais-e-regua-email-registoo]] e [[2026-12-16-varredura-lente-3-radar-trends-formatos-e-pulso]].

> **Travas editoriais e jurídicas (obrigatórias para `Fury`, `Hill` e revisão de copy):**
> 1. Zero nome de concorrente (incluindo BlueSmiles) em copy pública sem decisão explícita do Gabriel.
> 2. Vocabulário 100% assistencial: foco na sessão e no paciente; nunca usar termos de controle de jornada/produtividade/ponto ao descrever o Registoo.
> 3. Zero promessa jurídica absoluta ou garantia de glosa (ex.: nunca copiar *"acabar com as glosas"* da capa deles; usar *"ajuda a prevenir glosas"* sempre com evolução + localização).
> 4. Nunca prometer função em backlog/alpha (como Programas/Coletas ou assinatura digital) como pronta hoje.

---

## 1. Resumo Executivo

1. **A intuição do Gabriel está correta:** entre os 12 concorrentes diretos do radar, a [BlueSmiles](https://www.bluesmiles.com.br/) tem, de longe, a **melhor engenharia de landing page, SEO programático e arquitetura de iscas** `[FONTE VERIFICADA]`.
2. **Eles são tão jovens quanto o Registoo:** desenvolvida pela **L&T Solutions** (Florianópolis/SC), a operação pública da BlueSmiles é de 2026 — o app `BlueFamily` estreou na App Store BR em `31/07/2026` (com apenas **1 avaliação**), o e-book foi publicado em `20/10/2026`, o vídeo institucional no YouTube em `08/11/2026` e os Termos de Uso foram atualizados em `04/12/2026` `[FONTE VERIFICADA]`. Isso prova que **não é preciso anos de mercado nem base gigante para ter uma vitrine de altíssima autoridade**.
3. **O contraste estratégico é brutal — e favorece o Registoo:** por trás da embalagem excelente, a BlueSmiles cai em **7 atritos pesados** do modelo consultivo/clínica física: zero preço aberto, falso self-serve em `/cadastro`, Diagnóstico 360º que tranca a nota atrás de reunião comercial, garantia que exige pagar primeiro, **zero prova física domiciliar**, vocabulário de *"produtividade"* com risco trabalhista e um app da família (`BlueFamily`) **cobrado como mensalidade extra dos pais** `[FONTE VERIFICADA]`.
4. **O plano de modelagem em 3 horizontes:**
   - **Agora (reajuste da landing do Registoo):** modelar a seção dedicada de **Segurança e LGPD em linguagem simples** (+ rota `/seguranca-e-lgpd`), a frase-mecanismo de *"1 ação gera o resto sozinho"*, a página **Comparativo por categorias** (sem citar concorrente), a tabela de **conta ilustrativa declarada** e o espaço para **estudo de caso em vídeo com capítulos clicáveis** assim que as 2 clínicas parceiras autorizarem.
   - **Próximo passo de captura (Isca digital):** criar o contraponto focado na nossa prateleira — **Guia Prático de Gestão de Atendimentos Fora do Consultório (Domicílio, Escola e Equipe em Campo)** (12–16 páginas enxutas, com checklist, indicadores e plano de 30 dias alinhado ao trial), além de um futuro **Diagnóstico Rápido** que entrega a nota **na hora na tela** (sem prender resultado em call).
   - **Médio/longo prazo (SEO + Visão ABA ponta a ponta):** 6 páginas verticais por especialidade/perfil + cluster SEO dominando o vácuo de **atendimento domiciliar** (a BlueSmiles tem 78 artigos no blog, mas **apenas 2** falam de atendimento domiciliar/remoto) e observar o escopo ABA deles (protocolos, PEI, folha DTT/NET, gráficos, timeline) como mapa do teto funcional do mercado — crescendo de forma modular e leve, sem virar um monólito consultivo.

---

## 2. Raio-X Factual da BlueSmiles (`[FONTE VERIFICADA]` — coleta direta em `2026-12-16`)

### 2.1 Identidade, maturidade e infraestrutura técnica
- **Empresa / Origem:** L&T Solutions, Florianópolis/SC (WhatsApp comercial `+55 48 98844-9215`; caso-âncora Instituto UP também em Florianópolis/SC) — fonte: [home](https://www.bluesmiles.com.br/) e [sobre](https://www.bluesmiles.com.br/sobre).
- **Sinais objetivos de estágio inicial (2026):**
  - App `BlueFamily` na App Store BR (`id6793134988`): lançado em `2026-07-31`, `5★` com **1 avaliação** (nenhum app `BlueSmiles` listado na iTunes Search BR).
  - E-book publicado em `2026-10-20` (JSON-LD `Book` em `/guia-gestao-clinicas-tea-aba`).
  - Vídeo institucional no YouTube (`L-B7m0bnd74`, 2m32s) publicado em `2026-11-08` (JSON-LD `VideoObject` em `/software-para-terapia-aba`).
  - Termos de Uso atualizados em `2026-12-04`.
- **Arquitetura web / SEO:** site em **Next.js** com SSR completo (~395 KB na home), **97 URLs** no [sitemap.xml](https://www.bluesmiles.com.br/sitemap.xml) (19 páginas institucionais/funil + **78 artigos de blog**), `JSON-LD` estruturado em quase todas as rotas (`SoftwareApplication`, `FAQPage`, `Organization`, `Book`, `VideoObject`, `Article`, `BreadcrumbList`), Google Tag Manager/Analytics (`gtag`) e — ponto curioso — exibição de **Google AdSense no blog** (declarado em `/sobre#publicidade`).

### 2.2 O ecossistema de 4 braços (além do software)
1. **BlueSmiles (`bluesmiles.app`):** prontuário eletrônico, agenda com sala de espera virtual, protocolos (VB-MAPP, ABLLS, Denver, Portage + customizados), gerador de PEI com IA, folha de registro DTT/NET/frequência, gráficos automáticos, timeline com relatório assinado, financeiro e faturamento TISS/XML.
2. **BlueFamily App ([`/bluefamily`](https://www.bluesmiles.com.br/bluefamily)):** app nativo para pais acompanharem agenda, evolução e mensagens. **Detalhe crítico:** vendem o app para a clínica como **fonte de receita extra cobrada das famílias** (*"A clínica cobra mensalidade da família e repassa a parte da BlueSmiles, mantendo margem de lucro"*).
3. **BlueSmiles Games (`bluesmilesgames.com`):** jogos terapêuticos gratuitos para crianças — ativo de topo de funil e diferenciação de marca.
4. **Rede Blue de Supervisão ([`/rede-blue`](https://www.bluesmiles.com.br/rede-blue)):** serviço de supervisão clínica contínua em Psicologia, ABA, Fonoaudiologia, Neuropsicopedagogia e Fisioterapia, com o gancho *"Quem supervisiona também é supervisionado"*. *(Paralelo direto com o antigo Trilho A de mentoria/supervisão da sócia do Registoo para um horizonte futuro.)*

### 2.3 Anatomia exata da Home (`https://www.bluesmiles.com.br/`)

| Ordem | Seção (ID HTML) | O que eles fazem na tela | Por que funciona tão bem |
|---|---|---|---|
| **Nav** | Cabeçalho fixo | Telefone/WhatsApp visível no topo + dropdown `Soluções` (5 especialidades) + `Diagnóstico Gratuito` + `Rede Blue` + `BlueFamily` + `Games` + `Blog` + `Login` + `Cadastre-se grátis`. | Passa percepção imediata de ecossistema grande e especializado (mesmo sendo operação jovem). |
| **1** | **Hero** | H1 direto de categoria: *"Software de gestão para clínicas de Terapia ABA e equipes multidisciplinares"*. Subtítulo com frase-fecho forte: *"Sua equipe registra a sessão uma vez e o resto acontece sozinho."* 3 micro-provas (`Sem compromisso`, `Garantia de 7 dias`, `Migração assistida`). Notificações visuais flutuantes (*"Lote TISS pronto"*, *"Família confirmou a sessão"*) + mini-citação da gestora do Instituto UP + link `Assistir depoimento · 3 min`. | Passa no teste dos 5 segundos, ancora prova social acima da dobra e mostra desfecho concreto em 1 frase. |
| **2** | **Diagnóstico 360º (`#diagnostico`)** | Entra **logo na 2ª dobra**! Promete avaliar 7 áreas em 5 minutos com *"Relatório na hora, direto na tela"*. | Captura quem ainda está curioso/frio antes de perder o visitante no meio do scroll. *(Mas peca na entrega — ver Seção 4.)* |
| **3** | **Por que BlueSmiles (`#por-que`)** | Bloco lado a lado: *Sem um sistema especializado* (6 dores) × *Com o BlueSmiles* (6 entregas), seguido de 1 parágrafo denso de SEO. | Contraste rápido escaneável antes de detalhar funcionalidades. |
| **4** | **Estudo de caso em vídeo (`#depoimentos`)** | *"Veja como o Instituto UP organizou a clínica inteira"*: vídeo de 3 min com legenda + 4 chips do que mudou + **4 capítulos clicáveis por objeção** (`0:00 Quem é`, `0:44 Por que trocou`, `1:46 PEI e equipe`, `3:01 Financeiro`). | **Um único cliente bem gravado e capitulado vale mais que 10 textos genéricos.** Permite ao gestor pular direto para a própria dor. |
| **5** | **Diferenciais** | 6 cards enxutos (Especializado, Dados, Tudo integrado, Mobile, Autônomos e clínicas, BlueFamily). | Reforça posicionamento sem repetir lista técnica. |
| **6** | **Funcionalidades (`#funcionalidades`)** | Agrupadas em **4 macro-pilares** (Prontuário/Evolução · Protocolos/PEI · Agenda/Equipe/Famílias · Financeiro/TISS), evitando uma parede plana de 15 cards. | Organiza complexidade alta em blocos digeríveis. |
| **7** | **Especialidades (`#para-quem`)** | 6 cards clicáveis (`Psicólogos`, `Neuropsicólogos`, `Fono`, `TO`, `ABA`, `Multidisciplinar`), cada um levando para uma **LP dedicada**. | Atende busca específica no Google e faz cada profissional se sentir "em casa". |
| **8** | **E-book na Home (`#ebook`)** | Bloco visual destacando o PDF de **19 páginas** (*7 pilares · 10 indicadores · Autodiagnóstico 100 pontos · Plano 30 dias*) com CTA `Baixar o e-book grátis` → `/guia-gestao-clinicas-tea-aba`. | Segunda rede de captura no meio da página para quem ainda não vai pedir demo. |
| **9** | **Depoimentos (`#avaliacoes`)** | 4 citações curtas de profissionais focadas em simplicidade e **acolhimento humano do atendimento**. | Humaniza o software; reforça suporte próximo. |
| **10** | **Segurança e LGPD (`#seguranca`)** | **6 cards concretos em linguagem acessível** (Backup diário, HTTPS/TLS + bcrypt, 8 perfis de acesso, Histórico de alterações antes/depois, Isolamento por clínica, Link temporário que expira) + link para `/seguranca-e-lgpd`. | **Um dos melhores blocos da página:** traduz segurança de dados infantis para não-técnicos, sem juridiquês vazio. |
| **11** | **Perfis** | 3 colunas: *Profissionais (autônomos)*, *Clínicas*, *Famílias*. | Similar ao que o Registoo já faz, mas com listas paralelas de 6 bullets. |
| **12** | **Garantia (`#garantia`)** | *"7 dias de garantia com 100% do seu dinheiro de volta"*, em 3 passos, cancelamento pelo WhatsApp sem multa. | Tenta compensar a falta de teste grátis real (mas fica muito atrás de 30 dias grátis sem cartão). |
| **13** | **Sobre nós + FAQ (`#sobre`, `#faq`)** | História da L&T Solutions + 14 perguntas com schema `FAQPage`. | Fecha objeções de SEO e conversão. |
| **14** | **Formulário Demo + Newsletter (`#demonstracao`)** | Form de 5 campos (`Nome`, `Clínica`, `Qtd. profissionais`, `WhatsApp`, `E-mail`) + captura de newsletter no rodapé. | Mantém funil de e-mail para quem não pediu demo. |

### 2.4 Anatomia da Página do E-book ([`/guia-gestao-clinicas-tea-aba`](https://www.bluesmiles.com.br/guia-gestao-clinicas-tea-aba))
- **Promessa enxuta e tangível:** *"19 páginas em PDF, com checklist, indicadores e plano de 30 dias."* Não vende um "manual teórico de 80 páginas"; promete **ferramentas para aplicar na segunda-feira**.
- **Formulário em 2 lugares (topo e rodapé da LP):** `Nome`, `E-mail`, `WhatsApp`, `Cargo (opcional)`, checkbox de opt-in explícito LGPD + campo honeypot (`Site`) anti-spam. Download liberado **na hora na tela** após o envio.
- **Ancoragem de mercado na 2ª dobra:** cita 2 estatísticas com fonte explícita — *2,4 mi de pessoas com autismo no Brasil (~1,2%, IBGE Censo 2022)* e *1 em 31 crianças de 8 anos nos EUA (CDC ADDM, 2025)*. *(Nota EDITH: se o Registoo quiser citar esses números em qualquer material próprio, conferir antes nas publicações primárias oficiais do IBGE e CDC — aqui estão registrados apenas como o que a BlueSmiles publica.)*
- **Estrutura de 14 micro-capítulos em 19 páginas (~1,3 pág./capítulo):**
  - Cap. 01–02: Por que gestão é gargalo + Os 7 pilares.
  - Cap. 03–09: 1 capítulo curto para cada pilar (Gestão/supervisão, Protocolos/PEI, Dados/evolução, Equipe/agenda, Financeiro/convênios/glosas, Produtividade, LGPD).
  - Cap. 10: A família como parte do tratamento.
  - Cap. 11–13: **Os 3 artefatos práticos** (10 indicadores com fórmula, Autodiagnóstico de 100 pontos / 20 afirmações, Plano de ação de 30 dias semana a semana).
  - Cap. 14: *Do caos ao sistema* (ponte natural para o software).
- **SEO estruturado:** usa JSON-LD `@type: Book` (`bookFormat: EBook`, `isAccessibleForFree: true`, `numberOfPages: 19`) + `FAQPage` (5 perguntas).

### 2.5 Raio-X da Máquina de Conteúdo (78 artigos no blog)
Classificação direta das 78 URLs de `/blog/` no sitemap em `2026-12-16`:
- **ABA / Protocolos / Clínica:** `34` artigos (ex.: DTT, NET, hierarquia de dicas, VB-MAPP, PEI com IA, seletividade alimentar).
- **Gestão / Financeiro / TISS / Glosas / Repasse:** `29` artigos (ex.: quanto custa sistema TEA, repasse terapeutas, evitar glosas, lote TISS XML, KPIs, migrar planilhas).
- **Especialidades / Local:** `5` artigos (neurologista, fisioterapeuta, psicopedagogo, ONGs, São Paulo).
- **Família / Games:** `3` artigos.
- **Domiciliar / Supervisão remota:** **apenas `2` artigos** (`/blog/atendimento-domiciliar-aba-gerenciar-pacientes-agenda-registros` e `/blog/supervisao-aba-remota-acompanhar-equipe-pacientes-distancia-tecnologia`).
- **Outros:** `5` artigos.

> **Sinal de ouro no blog:** cada artigo tem sidebar/blocos fixos empurrando para 3 rotas (Demo, WhatsApp com mensagem pré-preenchida específica do tema do artigo, e Diagnóstico 360º) + assinatura editorial *"Escrito e revisado pelos terapeutas do time BlueSmiles"*. No artigo `quanto-custa`, eles usam uma **tabela ilustrativa declarada de perdas** (sessões esquecidas + glosas + faltas + horas admin + relatórios manuais) somando ~R$ 5.000/mês fictícios para justificar ROI sem inventar estatística de mercado.

---

## 3. Onde a BlueSmiles É Vulnerável (As 7 Brechas Onde o Registoo Já Vence Hoje) `[FONTE VERIFICADA]`

| Critério | Registoo (Hoje) | BlueSmiles (Verificado `16/12/2026`) | Por que importa para a copy do Registoo |
|---|---|---|---|
| **Preço aberto na página** | ✓ (`R$ 89 / R$ 159 / R$ 249` em `plans.ts`) | — (zero `R$` em toda a home; até o post *"Quanto custa"* esconde o próprio valor) | Maior atrito comprovado na VoC do mercado ABA. |
| **Teste grátis imediato sem cartão e sem reunião** | ✓ (30 dias reais, cadastro e uso na hora) | — (`/cadastro` diz *"Nosso time vai configurar tudo e liberar"*; FAQ chama demo de teste; garantia de 7 dias exige pagar antes) | Nossa reversão de risco é **infinitamente mais forte e honesta**. |
| **Prova física real no domicílio/escola** | ✓ (QR Code físico com a família + localização só na leitura + Perímetro) | — (mesmo no artigo sobre atendimento domiciliar, só oferecem *"site responsivo no celular"* + assinatura na tela) | **Fosso defensável nº 1 do Registoo:** prontuário responsivo não prova que o terapeuta esteve no endereço. |
| **Proteção contra risco trabalhista (PJs)** | ✓ (vocabulário 100% assistencial; registra a sessão, nunca a jornada) | — (anuncia *"controle de produtividade"* e *"KPIs de desempenho por equipe"*) | Contraste direto e legítimo para clínicas com terapeutas PJ. |
| **Família com atrito zero e custo zero** | ✓ (zero app, zero senha, zero cobrança — só guarda o QR Code) | — (`BlueFamily` exige app + cadastro + é vendido como **mensalidade extra cobrada das famílias**!) | Quebra objeção na hora: família já paga caro e está sobrecarregada. |
| **Uso no mesmo dia sem migrar prontuário** | ✓ (PWA leve, encaixe direto sem migração) | — (exige migração assistida de prontuário/agenda/convênios + call de 30 min) | Vantagem enorme em velocidade de adoção. |
| **Diagnóstico/Isca sem pegadinha e blog limpo** | ✓ (Zen Tech: transparência radical, zero AdSense) | — (Diagnóstico exige 12 campos antes da 1ª pergunta e **prende a nota detalhada na reunião de devolutiva**; blog exibe Google AdSense) | Mostra o que **NÃO** copiar: nunca prometer "na hora na tela" e trancar atrás de call. |

---

## 4. Plano de Modelagem para o Registoo (3 Horizontes)

### 4.1 Curto Prazo — O que levar AGORA para o reajuste estratégico da Landing (`Fury` + Gabriel)

Cruzando com [[2026-12-12-estrategia-de-conversao-da-landing]] e [[2026-12-13-voc-real-e-tese-hero-landing]], estes **6 padrões da BlueSmiles** elevam imediatamente a percepção de maturidade e conversão da nova landing do Registoo sem ferir o Zen Tech:

1. **Bloco visual "Segurança, Privacidade e LGPD em linguagem humana" + página dedicada `/seguranca-e-lgpd`:**
   - Hoje nossa LP joga LGPD para 1 item do FAQ e selos genéricos no rodapé.
   - Modelar um bloco limpo na **v1 com 4 cards 100% verificáveis hoje**: *(a) Localização capturada só no instante do QR Code (nunca rastreio contínuo)*, *(b) Zero gravação de áudio ou IA ouvindo sessões*, *(c) Dados isolados por clínica e controle de papéis*, *(d) Trilha de auditoria em exceções e homologações*.
   - **Atenção (regra `2026-12-16` de `.agents/MUDANCAS.md`, revisão do Fury):** **não existe "exportação completa dos dados da clínica"** (existem os relatórios *Fechamento do mês* e *Sessões do paciente*, além da cópia dos dados pessoais do titular a pedido); a retenção após cancelamento/teste expirado é de **"pelo menos 90 dias"** (nunca "12 meses"); e menções a **criptografia HTTPS e backup em nuvem** ficam `[SEM FONTE — REVISAR ANTES DE CITAR]` até confirmação técnica do Gabriel.
2. **Frase-síntese de "1 gesto gera o resto" (Hero / Dobra de Fluxo):**
   - A BlueSmiles acerta em cheio com *"Sua equipe registra a sessão uma vez e o resto acontece sozinho."*
   - Adaptação precisa para o Registoo (conectando Camada 1 → Camada 2, sem prometer evolução automática): *"O profissional lê o QR Code e registra a evolução na hora — o Painel Assistencial e o Fechamento do mês saem prontos do que já foi registrado."*
3. **Estrutura de "Estudo de Caso em Vídeo com Capítulos Clicáveis" pronta para a Fase 2:**
   - A BlueSmiles não tem 50 logos — ela tem **1 única gestora** bem gravada em 3 minutos (Emile Amorin / Instituto UP), capitulada por 4 objeções exatas (`0:00`, `0:44`, `1:46`, `3:01`), e isso ancora a página inteira!
   - **Ação prática:** assim que qualquer uma das **2 clínicas parceiras** do Registoo aceitar gravar 2–3 minutos (Fase 2 de prova social), usar exatamente o formato capitulado: `0:00 Quem é a clínica` · `0:35 Como era no WhatsApp/planilha` · `1:15 A equipe aceitou o QR Code?` · `2:00 Como ficou o fechamento do mês`.
4. **Página dedicada `/comparativo` (por categorias, sem citar concorrentes nacionais):**
   - A página `/comparativo-sistemas-clinica-aba` da BlueSmiles é aula de SEO + meio de funil sem atacar rivais pelo nome: compara *categorias* e inclui a seção honesta **"Quando cada opção faz sentido"**.
   - Versão Registoo (`/comparativo`): **WhatsApp e Planilhas × Apps de Ponto/GPS Contínuo × Prontuário Eletrônico Genérico × Registoo** — fechando com *"Quando cada opção faz sentido"* (ex.: se você precisa só de faturamento TISS de consultório, use um prontuário; se atende fora da sede e precisa provar sessões, evoluir na hora e fechar o mês sem risco de vínculo, use o Registoo junto ao seu prontuário).
5. **Conta ilustrativa declarada de retorno (substituindo `"até R$ 10.000"`):**
   - Modelar a tabela transparente do post `quanto-custa` da BlueSmiles, mas enxuta (3 linhas para a realidade fora do consultório, com aviso explícito *"exemplo ilustrativo — faça com os seus números"*): sessões contestadas/glosadas + horas fechando repasse em planilha + evoluções refeitas fora do horário.
6. **Válvula de escape para visitante frio na Home (sem competir com o CTA do Trial):**
   - O CTA dominante continua sendo **Testar grátis por 30 dias (sem cartão)**, mas incluir 1 bloco discreto no terço inferior da página para **Isca Prática / Guia Gratuito** (quando a isca do Trilho B ficar pronta) evita perder 95% dos visitantes que ainda não estão prontos para criar conta hoje e alimenta o MillionSend.

### 4.2 Isca Digital & Funil de Captura — Modelando o E-book e o Diagnóstico para Fora do Consultório

O e-book da BlueSmiles (*Gestão de clínicas multidisciplinares TEA e ABA — 7 pilares, 19 páginas*) valida que gestores do nicho baixam guias **enxutos e práticos com ferramentas aplicáveis**. Para não competir no mesmo território genérico de "recepção + TISS" e acertar em cheio o público central do Registoo, a modelagem recomendada é:

- **Proposta de Isca Âncora (Versão Registoo — Foco: Operação Fora do Consultório, refinada com o Fury na Seção 7):**
  - **Nome de trabalho:** **`Guia de Campo: provar, evoluir e fechar o mês fora do consultório`** *(a Hill lapida contra o banco de frases)*, ancorado na tese **"Registre a sessão, não a jornada"**.
  - **Tamanho ideal:** **12 a 14 páginas em PDF** (Deck Editorial A4, leitura em ~7 min), com montagem modular para que as páginas-chave funcionem sozinhas antes mesmo do guia inteiro.
  - **Travas de corte aplicadas (revisão conjunta EDITH + Fury):**
    - **Fora:** qualquer pilar de *"supervisão à distância / ponte para Programas"* (risco de prometer feature alpha).
    - **Fora:** termos jurídicos absolutos (*"anti-vínculo"*, *"anti-glosa"*, *"sem risco de vínculo"*) → usar *"Registre a sessão, não a jornada"* e *"o que o registro da sessão precisa ter"*.
    - **Fora:** indicadores por profissional, *"KPI"*, *"produtividade"* ou *"retenção de terapeutas"* → métricas ficam estritamente no nível da **sessão** (sessões comprovadas, evoluções no prazo, previsto × realizado, tempo de fechamento).
- **Sobre o Diagnóstico Interativo (futuro, pós-LP):**
  - Se o Registoo criar um **Diagnóstico de Operação em Campo** (ou Calculadora de Custo do Retrabalho e Glosa), **fazer o oposto da pegadinha da BlueSmiles**: 8 a 10 perguntas em 2 minutos, **sem pedir 12 campos antes da 1ª pergunta**, entregando a **nota e as 3 ações práticas imediatamente na tela** (e-mail só para salvar o PDF ou receber a régua no MillionSend). Isso gera confiança imediata e diferenciação real.

### 4.3 Médio e Longo Prazo — SEO Programático e Visão de Produto (ABA Ponta a Ponta)

1. **Páginas Verticais de Entrada (SEO + Tráfego Pago futuro):**
   - Assim como a BlueSmiles tem `/software-para-terapia-aba`, `/software-para-fonoaudiologos`, etc., o Registoo ganha muito criando (num 2º ciclo pós-home) **5 a 6 LPs curtas** reutilizando os mesmos componentes:
     - `/clinicas-aba-domiciliar`
     - `/home-care-terapeutico`
     - `/fonoaudiologia-e-to-domiciliar`
     - `/fisioterapia-domiciliar`
     - `/autonomos-pj` *(já sugerida pelo Fury em `2026-12-12`!)*
     - `/seguranca-e-lgpd` e `/comparativo`
2. **Território SEO completamente livre:**
   - Enquanto a BlueSmiles publicou 78 artigos focados em consultório físico, protocolos e TISS (e apenas 2 sobre domiciliar), o Registoo pode dominar as buscas de alta intenção ligadas à sua dor central: *comprovação de atendimento domiciliar*, *app sem risco de vínculo PJ*, *controle de repasse por sessão*, *QR Code na casa do paciente*, *auditoria de convênio em terapia domiciliar*, *evolução no celular em 4G*.
3. **Leitura de Produto (Visão ABA Ponta a Ponta):**
   - A BlueSmiles confirma qual é o **conjunto esperado** por uma clínica ABA madura que busca sistema único no longo prazo: **Protocolos de avaliação (VB-MAPP, ABLLS, Denver, Portage) → PEI → Folha de registro (DTT, NET, frequência) → Gráficos automáticos → Relatório/Timeline para convênio e família**.
   - **O que isso valida para o Gabriel:** a decisão de construir o módulo de **Programas e Coletas com gráficos** (hoje em alpha) vai direto no coração do valor retido nas clínicas ABA.
   - **A armadilha a evitar:** tentar igualar de uma vez um ERP com sala de espera de recepção + faturamento TISS/XML + jogos + app pago para pais destruiria a leveza e a velocidade de adoção do Registoo. A vantagem competitiva de longo prazo está em **manter a âncora física domiciliar (que nenhum ERP ABA tem) + experiência PWA ultraleve + transparência self-serve** e acoplar Programas/Coletas e relatórios ricos de forma modular.

---

## 5. Dissecção Interna do E-book PDF (19 páginas) e Proposta 100% Original Registoo `[FONTE VERIFICADA]`

Leitura visual e textual integral das **19 páginas** de `guia-gestao-clinicas-tea-aba-bluesmiles.pdf` (enviado pelo Gabriel em `2026-12-16`).

### 5.1 Anatomia página a página (por que prende o olhar e lê em ~7 minutos)

| Páginas | Bloco | O que aparece na tela (mecânica editorial e visual) |
|---|---|---|
| **p. 1–2** | Capa + Sumário | Capa limpa azul-marinho com **4 números-âncora** (`7 pilares`, `10 indicadores`, `30 dias`, `100 pontos`) e sumário numerado com promessa de leitura rápida. |
| **p. 3–4** | Contexto + Mapa dos 7 pilares | 2 cards grandes de estatística (`2,4 mi` IBGE Censo 2022 divulgado em 2025; `1 em 31` CDC MMWR 2025) + nota citando ANS RNs 539/2022 e 541/2022 + caixa *"A ideia deste guia"*. Na p. 4, os 7 pilares em grid 2×3 + faixa destaque LGPD. |
| **p. 5–7** | Pilares 1–3 (Clínica, PEI, Dados) | **Padrão editorial fixo ("Deck em A4"):** 1 tese curta em título bicolor → 1 parágrafo de 2–3 linhas → 2 a 3 cards brancos com muito respiro → 1 caixa prática (*"Na prática"*, *"Ganhe tempo"*, *"Regra de ouro"*). Na p. 7 há mini-mockup de tentativa DTT (`+ + P + -`) e gráfico com 3 regras de decisão (`Subindo`, `Estável`, `Caindo`). |
| **p. 8** | **Página inteira de respiro/produto** | Anúncio nativo elegante no meio do PDF: *"Sessão registrada em menos de 2 minutos"*, mockup com cronômetro (`⏱ 1:48 min`), 3 chips e botão `Agende uma demonstração gratuita`. |
| **p. 9–12** | Pilares 4–7 (Agenda, Financeiro, Produtividade, LGPD) | p. 9 (agenda/faltas, foco em sala física); p. 10 (5 causas de glosa + tabela semanal/mensal); **p. 11 (planilha em papel "Calcule o seu custo invisível" com espaços em branco `_____` + fórmula `× terapeutas × 22 dias ÷ 60`)**; p. 12 (LGPD arts. 11 e 14 + Lei 13.787/2018 + checklist de 6 itens + aviso informativo). |
| **p. 13** | Família | Contraste visual **"Antes" (4 barras com texto riscado em vermelho suave)** → **"Com um canal próprio" (card azul sólido)** + 3 momentos que fidelizam. |
| **p. 14–16** | Indicadores + Autodiagnóstico (100 pts) | p. 14: tabela limpa de 10 indicadores com fórmula e badge de área. p. 15: **20 checkboxes (5 pts cada)** em 6 grupos. **p. 16: página inteira de resultado com velocímetro (`?/100`)** em 3 faixas (`0–40 Improviso`, `45–75 Em construção`, `80–100 Madura`) + CTA `Fazer meu diagnóstico grátis`. |
| **p. 17–19** | Plano 30 dias + Contraste Final + Capa de CTA | p. 17: 4 semanas × 3 checkboxes. p. 18: *"5 ferramentas. 1 sistema."* (contraste riscado → card azul) + 3 benefícios. p. 19: contracapa cheia de CTA + convite para compartilhar com a coordenação e seguir no Instagram. |

### 5.2 Os 5 mecanismos de design/conversão que funcionam MUITO bem (para modelar no formato)
1. **Formato "Deck Editorial em A4" (zero parede de texto):** 1 tese por página, muito espaço em branco, tipografia limpa e 1 caixa de destaque acionável. Lê fácil tanto no celular quanto impresso — casa perfeitamente com a estética **Zen Tech Emerald Premium** da `Zoe`.
2. **Barrinha de rodapé contextual em TODA página de conteúdo (p. 3–15 e 17):** em vez de vender só no fim, cada página termina com uma faixa discreta ligando exatamente o tema daquela página ao software (ex.: p. 17 *"Faça a semana 3 em um dia"*). No Registoo, esse CTA vira **`Testar grátis por 30 dias (sem cartão) →`** — conversão muito menos agressiva e muito mais clicável!
3. **Intercalação de 2 páginas de respiro visual (p. 8 e p. 16):** quebra a leitura no meio com demonstração visual do produto (p. 8) e gamificação do resultado (p. 16).
4. **Ferramenta "faça a sua conta" no próprio PDF (p. 11):** espaços em branco + aritmética simples (`minutos × terapeutas × 22 ÷ 60`) geram dor concreta sem inventar estatística de mercado.
5. **Contraste visual "Riscado → Sólido" (p. 13 e p. 18):** mostra o antes/depois em 2 segundos de leitura.

### 5.3 As 7 falhas e pontos cegos DENTRO do PDF (onde o Registoo se diferencia 100%)
1. **Invisibilidade total do atendimento fora do consultório:** em 19 páginas, **zero menção** a atendimento domiciliar, escola ou equipe em campo. Fala em *"conflito de sala"* (p. 9) e *"orientação dada no corredor"* (p. 13).
2. **Zero menção a risco trabalhista / terapeutas PJ:** não toca na maior dor jurídica de quem opera com prestadores (app de ponto, WhatsApp cobrando horário e GPS contínuo gerando evidência de vínculo). Na p. 12 usa inclusive vocabulário CLT/RH (*"colaborador"*, *"desligamento"*).
3. **Promessas absolutas de glosa:** a capa promete **"acabar com as glosas"** e a p. 18 promete **"Financeiro sem glosa"** — promessa arriscada que o Registoo evita por princípio (*"ajuda a prevenir glosas"*).
4. **Contradição na prova de sessão (p. 10):** eles próprios listam *"Falta de comprovação: registro de sessão ou assinatura ausente"* como causa de glosa, mas não oferecem nenhuma âncora física com a família (QR Code + local pontual) que comprove a sessão.
5. **15 CTAs seguidos sem permitir testar o produto:** todas as 15 barras de conversão do PDF mandam para *"Agende uma demo grátis"* ou *"Diagnóstico grátis"* (ambos caem em reunião comercial).
6. **Autodiagnóstico enviesado para o produto deles:** itens da p. 15 penalizam quem não usa guias TISS automáticas ou app pago para pais, e o botão da p. 16 leva ao formulário de 12 campos com devolutiva travada em call.
7. **Omissão do modelo pago para famílias:** promove o `BlueFamily` na p. 9, 13 e 18 sem dizer que a clínica vende o app como mensalidade extra aos pais (revelado em `/bluefamily`).

### 5.4 Direção para um Material 100% Original do Registoo (insumo para decisão `Fury` + Gabriel)

> **Princípio inegociável:** nunca clonar "os 7 pilares da clínica física ABA". O Registoo deve criar um material que **só o Registoo consegue escrever com autoridade**, nascido do nosso DNA **Zen Tech**, do olhar triplo (**Gestor · Terapeuta em Campo · Família**) e do território completamente desocupado de **Atendimentos Fora do Consultório (Domicílio, Escola e Híbrido)**.

- **Formato-alvo (enxuto e autoral):** **14 a 16 páginas em estilo Deck Editorial A4** (paleta Emerald Premium `#00855D` / `#14B887`, Instrument Sans + Inter, telas **reais** da org demo do Registoo em vez de mockups inventados).
- **Diferenciais autorais que nenhum concorrente tem:**
  1. **Território 100% nosso:** focado em clínicas ABA/TEA, fono, TO, fisio, psico, home care terapêutico e autônomos PJ que atendem fora da sede (domicílio/escola) ou em modelo híbrido.
  2. **Tabela "De / Para" do Vocabulário Assistencial (*Registre a sessão, não a jornada*):** 1 página prática de bolso mostrando o que gera exposição na rotina (ex.: pedir *"cheguei"* no grupo, cobrar horário, usar app de ponto/rastreio contínuo) × o jeito assistencial de registrar a sessão do paciente. *(Ativo original de altíssimo compartilhamento entre gestores!)*
  3. **Calculadora de Papel "O Custo Invisível do Fim de Mês em Campo":** 4 linhas preenchíveis pelo leitor (horas conferindo WhatsApp/planilha para repasse + horas de evoluções atrasadas no domingo + sessões contestadas/sem comprovante + tempo respondendo família/auditoria) com aritmética declarada.
  4. **Dois olhares que a concorrência ignora:** 1 página dedicada à **proteção e rotina leve do terapeuta em campo** (4G lento, evolução na hora, zero vigilância) e 1 página dedicada à **tranquilidade da família sem baixar app nem criar senha**.
  5. **2 páginas de respiro visual com produto REAL (org demo):** (a) *"Da chegada ao término: 1 toque no QR Code + evolução na hora"* (Fluxo Zen) e (b) *"Do último atendimento ao Fechamento do mês pronto em PDF"* (Painel Assistencial + Sessões do paciente).
  6. **Termômetro da Operação em Campo (12 a 15 itens objetivos, nota na hora, zero call) + Plano de 30 Dias sincronizado ao Trial Grátis:** cada semana do plano espelha o que a clínica testa de graça nos 30 dias do Registoo (sem cartão e sem reunião), e a barrinha contextual no rodapé de cada página convida direto para **`Testar grátis por 30 dias → registoo.com.br`**.
- **Nota obrigatória de verificação de fontes (EDITH):** antes de usar qualquer dado estatístico ou legal mencionado no PDF da BlueSmiles (IBGE Censo 2022, CDC 2025, ANS RNs 539 e 541/2022, LGPD arts. 11 e 14, Lei 13.787/2018), a EDITH conferirá os textos originais diretamente nos portais oficiais (`ibge.gov.br`, `cdc.gov`, `gov.br/ans`, `planalto.gov.br`) na etapa de checagem regulatória (Lente 4 ou sob demanda), nunca citando de segunda mão.

---

## 6. Meta-aprendizado da Busca

- **O que trouxe ouro:**
  - Inspecionar o `sitemap.xml` completo (97 URLs), ler o HTML estruturado de **11 páginas reais** (`/`, `/guia-gestao-clinicas-tea-aba`, `/diagnostico-clinica`, `/diagnostico-clinica/questionario`, `/cadastro`, `/comparativo-sistemas-clinica-aba`, `/seguranca-e-lgpd`, `/bluefamily`, `/rede-blue`, `/sobre`, `/software-para-terapia-aba`, além dos 2 artigos-chave de domiciliar e preço) **e ler visualmente todas as 19 páginas do PDF** revelou tanto a fórmula editorial que funciona (Deck A4 respirável + barra contextual por página + 2 respiros visuais + calculadora em papel) quanto os 7 furos reais deles (falso self-serve, trava de devolutiva, `BlueFamily` cobrado das famílias, cegueira total para atendimento domiciliar e risco PJ).
- **O que trouxe ruído / limites verificados:**
  - Buscas genéricas por `"BlueSmiles"` misturam uma banda/artista musical e um café no Japão; o recorte `site:bluesmiles.com.br` + consulta direta via iTunes API BR + leitura de HTML e PDF resolveu 100% da ambiguidade.
  - **Não foi verificado (por limite de escopo/sem cadastro):** o interior do app `bluesmiles.app` após login e as tabelas de preço fechadas passadas na reunião comercial.
- **Próximo passo consolidado (EDITH + Fury):**
  - Ver **Seção 7** abaixo com a proposta unificada e as 6 decisões pontuais abertas para o Gabriel.

---

## 7. Consolidação Estratégica EDITH + Fury (Proposta Unificada — `2026-12-16`)

Base completa da análise estratégica do Fury preservada em `/var/lib/openbot/OpenBot/Shared/2026-12-16-fury-resposta-bluesmiles-landing-guia-e-seo.md`.

### 7.1 Landing Page: o que entra na `v1` agora × `Fase 2`
- **Entra na `v1` (reajuste atual):**
  1. **Bloco "Segurança e privacidade em linguagem humana"** na home com **4 cards verificáveis** (local só no QR Code, sem áudio, dados por clínica/papel, trilha de auditoria nas exceções); rota `/seguranca-e-lgpd` logo após confirmação técnica do Gabriel sobre criptografia/backup.
  2. **Frase-síntese "um gesto gera o resto"** no Hero/subtítulo e fluxo de 4 passos (*"o Painel Assistencial e o Fechamento do mês saem prontos do que já foi registrado"*).
  3. **Conta ilustrativa declarada estática (3 linhas)** substituindo `"até R$ 10.000"` (issue 116), com rótulo obrigatório *"exemplo ilustrativo, refaça com os seus números"*.
  4. **Reforma da seção Comparativo na home** por categorias (*WhatsApp/planilha × app de ponto/GPS contínuo × prontuário genérico × Registoo*), fechando com *"quando cada opção faz sentido"*.
- **Fica para `Fase 2`:** página `/comparativo` (SEO), **vídeo-caso capitulado** (travado na autorização de uma das 2 clínicas parceiras), calculadora clicável e bloco de isca na home (só entra quando a 1ª isca existir).

### 7.2 Ativo 100% original Registoo e estratégia em degraus (Trilho B + MillionSend)
- **Tese autoral:** **"Registre a sessão, não a jornada"** + 3 olhares (*Gestor · Terapeuta em campo · Família*).
- **Nome de trabalho:** **`Guia de Campo: provar, evoluir e fechar o mês fora do consultório`** (12–14 páginas modulares; sócia revisa apenas ~3 páginas clínicas: checklist, evolução e termômetro; rodapé de toda página com destino único **`Testar grátis por 30 dias`** + UTM por página; Plano de 30 dias espelhando um ciclo completo de fechamento no trial).
- **Sequenciamento em degraus (Trial direto segue como porta principal):**
  - **Agora:** LP v1 + Trial direto de 30 dias + eventos mínimos no GA4.
  - **Degrau 1 (isca mínima, baixo esforço):** **Tabela De/Para de Vocabulário + Checklist da Sessão (2 a 3 páginas)**, captura em **2 campos** (`e-mail` + 1 pergunta de perfil), PDF liberado na tela na hora, régua comportamental no MillionSend (`equipe@`, focada em levar ao 1º QR Code).
  - **Degrau 2:** expandir para o **Guia de Campo completo (12–14 págs.)** somente se o Degrau 1 mostrar sinal real após 2–4 semanas de linha de base.
  - **Degrau 3:** **Diagnóstico interativo web** (protótipo nasce no Termômetro de 12 itens do guia; 8–10 perguntas, nota na hora na tela, zero call).

### 7.3 Ordem de prioridade para LPs verticais e SEO (pós-LP v1 + GA4 + Search Console)
1. `/seguranca-e-lgpd` (barata, reutiliza o bloco da home)
2. `/clinicas-aba-domiciliar` (ICP principal, ticket Plus/Pro, autoridade da sócia)
3. `/autonomos-pj` (ciclo curto self-serve no Basic + vetor de indicação)
4. `/comparativo` (SEO de meio de funil por categorias)
5. `/home-care-terapeutico` (só após dados e cuidado redobrado de vocabulário)
- *Fono/TO/fisio domiciliar:* apenas se busca/dados no Search Console pedirem.

### 7.4 As 6 decisões abertas para o Gabriel destravar
1. **Isca:** aprova começar pelo **Degrau 1** (De/Para + Checklist em 2–3 págs., captura de 2 campos) antes do guia completo, ou prefere ficar só no trial direto por ora?
2. **Segurança e LGPD:** confirma que os 4 cards da v1 são verdade no produto hoje, e o que podemos afirmar com segurança sobre criptografia e backup?
3. **Aviso informativo de rodapé no guia** (*"este conteúdo é informativo e não substitui orientação jurídica"*): aplica a mesma exceção do blog?
4. **Ordem das LPs verticais:** `/clinicas-aba-domiciliar` primeiro ou prefere priorizar `/autonomos-pj`?
5. **Sócia:** 1 rodada pontual de revisão de ~3 páginas clínicas é viável em janeiro?
6. **Grade de preço (pendente de 12/12):** definição final para fechar os números da conta ilustrativa e a âncora `"menos de R$ 6 por dia"`.
