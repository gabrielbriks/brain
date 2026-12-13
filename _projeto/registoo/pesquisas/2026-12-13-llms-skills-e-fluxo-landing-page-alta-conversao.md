---
date: 2026-12-13
projeto: registoo
type: research
status: open
priority: high
tags: [registoo, landing-page, cro, copywriting, llms, skills, claude, gemini, chatgpt, conversao]
---

# Dossiê: Melhores LLMs, Agent Skills e Fluxo para Landing Page de Alta Conversão (Registoo)

- **Data:** `2026-12-13`
- **Autora:** EDITH (Pesquisadora de Mercado, Concorrentes, Ferramentas e Dores)
- **Pedido:** Gabriel — mapear quais modelos (ChatGPT/GPT, Claude e Gemini) e quais Agent Skills têm maior respaldo técnico e da comunidade para **auditar e reconstruir a landing page do Registoo** com foco real em promessa, gancho, estratégia de copy e conversão (além da auditoria de higiene feita pelo Fury em `2026-12-12`).

---

## Resumo Executivo

**Não existe um único LLM vencedor para todas as etapas de uma landing page de alta conversão.** O consenso atual entre especialistas em CRO, copywriting e benchmarks de interface (Design Arena / WebDev Arena) aponta para um **pipeline híbrido**:

1. **Modelo principal para estratégia de copy, persuasão em PT-BR e acabamento visual:** **Claude Opus 5.5** (com **Claude Fable 5.2** como apoio de arquitetura/fluxo longo). É o mais consistente em cadência natural em português, obediência a restrições duras (como nosso vocabulário assistencial), crítica honesta de UX/CRO (menos "puxa-saco") e bom gosto de frontend.
2. **Modelo principal para pesquisa, contexto massivo e revisão de pontos cegos:** **Gemini 4 (Neon/Carbon)**. Imbatível para ingerir dossiês grandes, transcrições de entrevistas, concorrentes ao vivo e tradução visual (*Image-to-Frontend*).
3. **Modelo complementar para explosão de variações e auditoria rígida por checklist:** **ChatGPT (GPT-5.5 / GPT-6)**. Excelente como "segundo par de olhos" para multiplicar ângulos de headline e testar checklists objetivos, desde que travado contra exageros promocionais ("hype de IA").
4. **Combo de Skills nº 1 para o Registoo:** **`coreyhaines31/marketingskills`** (66.041 estrelas no GitHub em `2026-12-13`) + **`pbakaus/impeccable`** (125.950 estrelas) + **`vercel-labs/agent-skills@web-design-guidelines`** (35.884 estrelas). O `marketingskills` lê nativamente `.agents/product-marketing.md` — arquivo que o Registoo já possui e mantém atualizado.

---

## 1. Diagnóstico do Incômodo Atual: Por Que a Landing Ainda Não Convence

A auditoria do Fury (`brain/_projeto/registoo/pesquisas/2026-12-12-estrategia-de-conversao-da-landing.md`) resolveu muito bem a **camada de higiene e consistência de produto** (remover `"12 meses"`, cortar `"até R$10.000"`, corrigir `plan-054`, expor Evolução e Fechamento do mês). Porém, ela trabalhou no modo **"remendar a página atual"**, mantendo quase intacta a espinha dorsal antiga da copy.

Cruzando a home atual (`https://registoo.com.br`) com os 3 frameworks mais respeitados de LP B2B SaaS (**FletchPMM**, **Wynter/Peep Laja** e **Copyhackers/Joanna Wiebe**) `[FONTE VERIFICADA: metodologias FletchPMM, Wynter, Copyhackers]`, aparecem **4 gargalos reais de conversão** que explicam o incômodo do Gabriel:

1. **Falha no Teste dos 5 Segundos (Wynter / FletchPMM):**
   - O H1 atual (*"Sua clínica sabe que o atendimento aconteceu. Mas consegue provar?"*) é uma **pergunta retórica abstrata**. Em 3 segundos, o visitante não sabe *o que* é o produto, *para quem* é e *qual resultado prático* entrega — precisa ler o subtítulo inteiro para descobrir.
   - O eyebrow (*"Protocolo de Sessão Assistencial"*) soa institucional/técnico em vez de chamar diretamente o decisor (*"Para clínicas ABA, multidisciplinares e home care"*).
2. **Tese abstrata antes da dor visceral (Copyhackers VoC):**
   - A página abre vendendo um conceito ("prova auditável") antes de espelhar a rotina real que tira o sono do gestor (caçar `"cheguei"` no WhatsApp, fechar repasse na planilha sexta à noite, ter sessão glosada/contestada, medo de processo trabalhista usando app de ponto).
3. **Atenção dividida acima da dobra (Dual/Triple CTA Trap):**
   - O Hero hoje divide o olhar entre 3 saídas (*Testar Grátis por 30 Dias*, *Ver como funciona*, *Vídeo 1min43*) e badges decorativos em vez de 1 CTA dominante + prévia real e imediata da interface entregando o "momento Aha!".
4. **Skills locais atuais são focadas em Direct Response de anúncios, não em SaaS B2B CRO:**
   - O repositório `registoo-check/.agents/skills/` possui boas peças de fundação e anúncios (`copy-chief/*`, `operator-os/*`, `generic-language-killer`), mas são playbooks curtos de direct response; falta um motor especializado em **CRO de páginas SaaS, arquitetura de oferta/pricing, simplificação de tela e crítica visual anti-slop**.

---

## 2. Comparativo de LLMs: Claude vs. ChatGPT vs. Gemini para Landing Pages

> **Fontes verificadas (`2026-12-13`):** benchmarks crowdsourced da **Design Arena / LMArena WebDev**, avaliações comparativas de copywriting/CRO (r/copywriting, r/marketing, guias técnicos de CRO com IA) e disponibilidade real verificada no OpenBot (`openbot.list_models`).

| Dimensão da Landing Page | Claude (Opus 5.5 / Fable 5.2 / Sonnet 5.5) | ChatGPT / OpenAI (GPT-5.5 / GPT-6) | Gemini (Gemini 4 Neon / Carbon) | Vencedor para o Registoo |
|---|---|---|---|---|
| **Copywriting em PT-BR (naturalidade, zero "cara de IA")** | **Excelente.** Melhor cadência humana, menos clichês ("solução completa", "revolucione"), segue restrições duras sem vazar termos proibidos. | **Muito bom**, ótimo para ganchos agressivos e volume de variações, mas tende ao "hype" comercial se não levar restrições negativas rígidas. | **Bom como editor**, mas rascunho bruto costuma sair mais genérico/institucional e exige mais rodadas de refinamento. | **Claude Opus 5.5** |
| **Auditoria crítica de CRO & psicologia do comprador** | **Excelente.** Menos "puxa-saco"; aponta fricção cognitiva, falhas de lógica e promessas fracas com rigor. | **Muito bom** em checklists estruturados (Heurísticas de Nielsen, MECLABS, Cialdini) e hipóteses tabulares. | **Bom** para checar coerência contra documentos extensos e apontar pontos cegos do texto. | **Claude Opus 5.5 / Fable 5.2** (com checagem cruzada) |
| **Explosão de ângulos, headlines e variações A/B** | **Muito bom**, mais cirúrgico e coerente com a voz da marca. | **Excelente** em volume rápido de 20+ ângulos distintos para destravar bloqueio criativo. | **Bom**, especialmente ancorado em termos reais de busca (SEO). | **ChatGPT** (volume) → **Claude** (lapidação) |
| **Pesquisa de mercado, concorrentes e VoC massiva** | **Bom**, mas janela/pesquisa ao vivo menos orientada à web bruta. | **Muito bom** com busca e análise de entrevistas. | **Excelente.** Janela de contexto gigante + aterramento nativo em busca real (Google). | **Gemini 4 Neon** |
| **Design visual, hierarquia e código frontend (Tailwind/React)** | **Topo em estética, tipografia, espaçamento e polimento de LP** (Design Arena / WebDev Arena). | **Topo em lógica complexa, estado e componentes interativos** (ex.: calculadora de glosa/repasse). | **Topo em Image-to-Frontend** (traduzir print/wireframe de referência em código fiel). | **Claude Opus 5.5 / Fable 5.2** (UI/LP) + **Gemini 4** (referência visual) |
| **Disponibilidade hoje no seu ambiente** | **Conectado** no OpenBot (Opus 5.5, Sonnet 5.5, Fable 5.2) + **Claude Code local**. | Codex desconectado no OpenBot no momento (disponível via app ChatGPT ou ativando provider). | **Conectado** no OpenBot (Gemini 4 Neon, Carbon, Hydrogen). | **Claude + Gemini já prontos hoje** |

### Regra prática de escolha de modelo (sem gastar tempo trocando à toa)

- **Se for usar apenas 1 modelo para quase tudo na LP:** **Claude Opus 5.5** (em esforço `high`), rodando no Claude Code local com as skills instaladas.
- **Combo ideal já operacional hoje (custo/atrito zero):** **Gemini 4 Neon** (EDITH/pesquisa de dores, concorrentes e revisão de pontos cegos) + **Claude Opus 5.5 / Fable 5.2** (auditoria CRO, copywriting PT-BR, reescrita e implementação/polimento visual).
- **Quando chamar o ChatGPT (GPT-5.5/6):** apenas como "advogado do diabo" externo na etapa de validação de headlines/ganchos ou se for criar uma ferramenta interativa complexa (ex.: calculadora interativa de perdas/tempo na LP).

---

## 3. Ranking Verificado das Melhores Agent Skills para Landing Page de Alta Conversão

Todos os números abaixo foram verificados diretamente na **API pública do GitHub em `2026-12-13`** `[FONTE VERIFICADA: api.github.com]`.

| Repositório / Skill | Estrelas GitHub (`2026-12-13`) | Último push | Foco principal | Veredito para o Registoo |
|---|---:|---|---|---|
| **`coreyhaines31/marketingskills`** | **66.041** | `2026-12-11` | **53 skills de marketing SaaS/CRO** (`cro`, `copywriting`, `copy-editing`, `marketing-psychology`, `offers`, `pricing`, `signup`, `marketing-council`, `ab-testing`, `conversion-tracking`). | **INSTALAR (Prioridade 1).** Lê `.agents/product-marketing.md` nativamente! |
| **`pbakaus/impeccable`** | **125.950** | `2026-12-13` | **Vocabulário cirúrgico de design + crítica visual + 63 regras determinísticas anti-AI-slop** (`/impeccable critique`, `audit`, `distill`, `bolder`, `typeset`, `polish`, `document`). | **INSTALAR (Prioridade 1 para UI/UX).** Feita para evoluir páginas *existentes* respeitando `DESIGN.md` (nosso Emerald Premium / Zen Tech). |
| **`vercel-labs/agent-skills`** (`web-design-guidelines`) | **35.884** | `2026-12-11` | Auditoria objetiva de interface (`arquivo:linha`): contraste WCAG, hierarquia tipográfica, espaçamento, acessibilidade e boas práticas React. | **INSTALAR (Prioridade 2 — QA técnico).** Complemento leve e sem conflito. |
| **`anthropics/skills`** (`frontend-design`) | **207.598** | `2026-12-04` | Direção de arte anti-genérica oficial da Anthropic para páginas novas. | **Opcional.** Boa para protótipos novos; em página existente com design system próprio, `impeccable` é mais preciso. |
| **`nextlevelbuilder/ui-ux-pro-max-skill`** | **163.148** | `2026-12-12` | Inteligência de design com busca em CSVs de paletas, tipografias, estilos por nicho e presets de motion. | **Não prioritária agora.** Brilha quando não há identidade visual; o Registoo já tem `dna-zen-tech` + Emerald Premium. |
| **`Leonxlnx/taste-skill`** | **128.847** | `2026-12-13` | Direção de arte com dials (`DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY`) + checagem em browser. | **Opcional.** Evitar instalar junto com `impeccable` na mesma sessão para não gerar regras concorrentes de estilo. |
| **`wshobson/agents`** | **43.536** | `2026-12-12` | Coleção ampla de plugins/agentes/comandos (inclui `brand-landingpage`). | **Opcional.** Muito amplo; `marketingskills` + `impeccable` são mais profundos e focados. |

### 3.1 Por que `coreyhaines31/marketingskills` é o divisor de águas para a nossa LP

Inspeção direta dos arquivos `SKILL.md` em `2026-12-13` confirmou **7 módulos de altíssima densidade** que atacam exatamente o problema da nossa landing:

1. **`marketing-council` (v1.0.3, 161 linhas):** convoca um conselho simulado com frameworks documentados de especialistas que *discordam entre si* (April Dunford para posicionamento, David Ogilvy para clareza/prova, Seth Godin, Byron Sharp etc.). Serve para **destravar a estratégia antes de escrever uma linha de copy**, expondo trade-offs reais (ex.: abrir por "risco trabalhista/glosa" vs. "fechamento sem planilha" vs. "categoria nova").
2. **`offers` (v1.0.6, 155 linhas):** parte da premissa *"a oferta é o jogo, não só a página"*. Ajuda a empacotar o Trial de 30 dias + implantação no mesmo dia + suporte com o fundador + sem migração de prontuário como uma oferta irresistível de risco zero.
3. **`cro` (v2.2.1, 204 linhas + 3 referências):** audita clareza da proposta de valor em 5s, alinhamento de tráfego, hierarquia visual, fricção e objeções. Traz `references/screen-simplification.md` com o **teste das 3 respostas** e contagem objetiva antes/depois de palavras, botões, saídas e passos.
4. **`copywriting` (v2.4.1, 380 linhas):** diagnostica o input antes de redigir, constrói bloco a bloco, **proíbe promessas sem evidência** (exigindo declarar qual prova destravaria a frase — 100% alinhado à nossa regra anti-alucinação!) e bloqueia estruturas típicas de IA (*"não é X, é Y"*, listas *"sem X, sem Y, sem Z"* em excesso).
5. **`copy-editing` (v2.2.4, 491 linhas):** faz múltiplas passadas cirúrgicas em copy já rascunhada (clareza, corte de gordura, ritmo falado, especificidade), preservando a promessa central.
6. **`marketing-psychology` (v2.0.3, 455 linhas):** aplica modelos mentais éticos — crucial para o Registoo converter **mesmo com pouca prova social pública** (usando transparência radical, concretude de interface, ancoragem de custo de uma sessão perdida, efeito de propriedade no trial e redução de atrito percebido).
7. **`pricing` (v2.1.8, 297 linhas) + `signup` + `conversion-tracking`:** fecha a arquitetura da grade de planos, reduz abandono no cadastro do trial e define os eventos mínimos no GA4.

### 3.2 Como integrar com o que o Registoo JÁ tem (sem bagunçar o repo)

- **Manter como fonte de verdade obrigatória:** `.agents/product-marketing.md`, `.agents/rules/01-identity-and-vocabulary.md`, `marketing/dores-e-subdores.md`, `marketing/zen-tech-para-conteudo.md`, `apps/landing/src/config/plans.ts`.
- **Manter como guarda-chuva final de QA:** `.agents/skills/qa/generic-language-killer/` (para garantir português natural do Brasil) e `.agents/skills/legal-compliance/lgpd-audit/`.
- **Instalação enxuta recomendada (só as skills úteis, evitando poluição de contexto):**
  ```bash
  # 1. Instalar as skills selecionadas do marketingskills (ou o pacote completo)
  npx skills add coreyhaines31/marketingskills --skill cro copywriting copy-editing marketing-psychology offers pricing marketing-council signup conversion-tracking

  # 2. Instalar Impeccable para crítica/polimento visual respeitando o Emerald Premium / Zen Tech
  npx impeccable install

  # 3. Instalar auditoria técnica de UI da Vercel
  npx skills add vercel-labs/agent-skills@web-design-guidelines
  ```
  *(Lembrando da preferência local do Gabriel: manter symlinks em `.claude/skills/` para uso no Claude Code local.)*

---

## 4. Fluxo Recomendado de Ponta a Ponta para a Nova Landing Page do Registoo

```mermaid
flowchart TD
    S1["1. Munição Real (VoC + Concorrentes)<br/>Modelo: Gemini 4 Neon · EDITH<br/>Base: dores-e-subdores.md + calls reais"] --> S2["2. Conselho de Posicionamento & Oferta<br/>Modelo: Claude Opus 5.5<br/>Skills: marketing-council + offers + pricing"]
    S2 --> S3["3. Auditoria de CRO & Simplificação<br/>Modelo: Claude Opus 5.5<br/>Skills: cro + screen-simplification + Fury"]
    S3 --> S4["4. Reescrita da Copy em PT-BR<br/>Modelo: Claude Opus 5.5<br/>Skills: copywriting + marketing-psychology + copy-editing"]
    S4 --> S5["5. Crítica Cruzada & Travas Registoo<br/>Modelo: Gemini 4 ou GPT (2º par de olhos)<br/>Checks: generic-language-killer + Vocabulário + Jurídico"]
    S5 --> S6["6. Construção Visual & Polimento Anti-Slop<br/>Modelo: Claude Opus 5.5 / Fable 5.2<br/>Skills: impeccable + web-design-guidelines + DNA Zen Tech"]
    S6 --> S7["7. Instrumentação & Validação Real<br/>Skills: conversion-tracking + ab-testing<br/>GA4 + teste de 5 segundos com 3-5 gestores reais"]
```

### Detalhamento Prático de Cada Etapa (Sob Medida para o Nicho do Registoo)

1. **Etapa 1 — Injetar Voz Real do Cliente (antes de qualquer copy):**
   - Preencher a lacuna marcada `[PREENCHER]` em `.agents/product-marketing.md` com **frases literais** das 2 clínicas parceiras e das dores já mineradas pela EDITH (`marketing/dores-e-subdores.md`). *Copy de alta conversão se coleta, não se inventa.*
2. **Etapa 2 — Destravar Promessa, Gancho e Oferta (`marketing-council` + `offers`):**
   - Rodar o `marketing-council` em cima da landing atual perguntando: *"Qual o gancho mais forte para clínicas ABA/home care que ainda não conhecem o Registoo: (A) Comprovação sem risco trabalhista, (B) Fim do fechamento de mês no WhatsApp/planilha, ou (C) Evolução na hora + prova no local + fechamento pronto?"*
   - Escolher **1 tese dominante** (regra FletchPMM: *Para quem + O que faz + Resultado concreto em 5 segundos*), sem tentar abraçar tudo no H1.
3. **Etapa 3 — Arquitetura e Corte de Gordura (`cro` + `screen-simplification`):**
   - Aplicar a auditoria de CRO medindo contagem de palavras, número de CTAs acima da dobra (reduzir para **1 CTA primário dominante** + microcopy de risco zero: *30 dias grátis · Sem cartão · Opera hoje mesmo*), fundir seções repetitivas e trazer capturas reais da nova interface do Painel Assistencial e do Fechamento do mês.
4. **Etapa 4 — Copywriting + Psicologia + Copy-Editing em PT-BR (`Claude Opus 5.5`):**
   - Gerar **3 opções completas de Hero + Subtítulo + Dores** (1 orientada a dor operacional/fechamento, 1 orientada a prova/risco jurídico-glosa, 1 híbrida orientada a resultado).
   - Aplicar `marketing-psychology` para suprir a falta de logos/depoimentos sem forjar prova: **prova de produto** (mostrar o fluxo real em 3 passos visuais + PDF do relatório), **prova de origem** (a história real da clínica que quase virou réu), **prova de proximidade** (suporte direto com quem constrói) e **reversão total de risco** (30 dias grátis sem cartão, sem migrar prontuário).
   - Rodar `copy-editing` em passadas separadas (clareza → corte de palavras → ritmo falado PT-BR → especificidade).
5. **Etapa 5 — Segundo Par de Olhos + Travas Duras:**
   - Passar a copy final pelo `generic-language-killer`, pelas restrições de `.agents/product-marketing.md` (zero termo de ponto/RH/vigilância, zero promessa absoluta de glosa, zero dado sem fonte) e por uma revisão cruzada com **Gemini 4** (ou **ChatGPT**) no papel de *"gestora cética de clínica ABA com 8 terapeutas que já paga um prontuário e tem 15 segundos no celular"*.
6. **Etapa 6 — Execução e Polimento Visual (`impeccable` + `web-design-guidelines`):**
   - Rodar `/impeccable document` para travar o `DESIGN.md` no **Emerald Premium / Zen Tech** (Instrument Sans + Inter, `#00855D` / `#14B887`, leveza sem cara de app genérico).
   - Aplicar `/impeccable critique` e `/impeccable distill` na landing nova para eliminar excesso de cards, melhorar contraste/ritmo mobile e garantir que a interface real do Registoo seja a protagonista visual.
7. **Etapa 7 — Medição e Teste de 5 Segundos (antes de achar que acabou):**
   - Instrumentar os 5 eventos no GA4 já mapeados pelo Fury (`cta_hero_click`, `video_play`, `plan_card_click`, `pricing_toggle_annual`, `trial_signup_complete`) usando `conversion-tracking`.
   - Antes de gastar mídia ou esperar meses de tráfego, fazer um **teste qualitativo de 5 segundos** com 3 a 5 gestores ou terapeutas reais (mostrar só a primeira dobra no celular por 5s e perguntar: *"O que essa empresa faz? É pra você? O que te faria clicar?"*).

---

## 5. Meta-aprendizado da Busca

- **O que trouxe ouro:** consultar a API direta do GitHub para checar estrelas reais, datas de push e ler os `SKILL.md` reais de `coreyhaines31/marketingskills` e `pbakaus/impeccable`. Isso revelou o encaixe nativo com `.agents/product-marketing.md` e a existência de `marketing-council`, `screen-simplification.md` e das 63 regras determinísticas do Impeccable — detalhes que artigos genéricos de blog não mostram.
- **O que trouxe ruído:** artigos de SEO comparando modelos genéricos com versões antigas ("GPT-4o vs Claude 3.5") sem separar estratégia de copy em PT-BR de execução de frontend. Cruzar com a Design Arena/WebDev Arena e com a lista real de modelos conectados no OpenBot (`openbot.list_models`) filtrou esse ruído.
- **Ajuste para próximas pesquisas de ferramentas/skills:** sempre validar repositórios via API do GitHub e inspecionar o `SKILL.md` bruto antes de recomendar, e sempre inventariar o que já existe em `.agents/skills/` do projeto para evitar sobreposição.
