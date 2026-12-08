---
date: 2026-11-28
projeto: registoo
type: research
status: done
priority: high
tags: [tiktok, animacao, rafaella-tuma, stick-figure, remotion, claude, zoe, hill, fury, marketing, registoo]
---

# Dossiê de Viabilidade: Animações Minimalistas / Stick-Figure no TikTok (Referência Rafaella Tuma vs. Pipeline Claude + Remotion no Registoo)

> **Autora:** `EDITH` (Pesquisadora de Mercado, Concorrentes, Regulatório e Dores)
> **Contexto:** Validação estratégica, técnica, estética e jurídica da proposta do Gabriel de testar vídeos animados estilo desenho/boneco palito (inspirados no engajamento de `@rafaellatuma` e variações) no TikTok, Instagram Reels e YouTube Shorts do **Registoo**, utilizando Claude + código para ilustrar sub-dores reais (como a sexta-feira às 21h conferindo atendimentos e evoluções pendentes em vez de descansar vendo Netflix).
> **Referências internas:** [[2026-11-25-blueprint-zoe-produtora-videos-motion]], [[2026-11-25-benchmark-zoe-opus-vs-gemini]], `registoo-check/.agents/product-marketing.md` e `registoo-check/marketing/dores-e-subdores.md`.

---

## 1. Resumo Executivo & Veredito

- **Veredito:** **ALTAMENTE VIÁVEL E RECOMENDADO PARA TESTE PILOTO**, desde que executado como **"Stick-Figure / Storyboard Minimalista em Código (`Claude + Remotion SVG`)"** combinando as skills `stick-figure-shorts` + `animation-styles`, e **não** como cópia literal do processo manual de memes/áudios virais da Rafaella Tuma.
- **Por que não copiar o processo literal da `@rafaellatuma`:**
  1. **Custo humano inviável:** cada vídeo de 20–50s da Rafaella Tuma leva de **4 a 9 horas de desenho manual quadro a quadro** em estúdio (`Toon Boom Harmony`, `Adobe Animate`, `TVPaint`), sem uso de IA (`[FONTE VERIFICADA]`).
  2. **Risco jurídico de áudio comercial:** o perfil dela cresce animando áudios virais de terceiros (TV, músicas, memes). Em uma **Conta Comercial B2B** no TikTok, áudios fora da *Commercial Music Library (CML)* sofrem silenciamento, risco de notificação de direitos autorais e **proibição de cross-posting** para Instagram Reels e YouTube Shorts (`[FONTE VERIFICADA]`).
  3. **Risco de audiência de vaidade:** humor genérico atrai milhões de curiosos sem intenção de compra e descalibra o algoritmo da conta nova do Registoo (`[SEM FONTE — REVISAR ANTES DE CITAR]`).
- **Por que a variação combinada em código (`stick-figure-shorts` + `animation-styles` na `Zoe`) resolve tudo:**
  1. **100% compatível com a engine que o Registoo já roda (`apps/video/` em Remotion):** desenha personagens expressivos, iluminação dramática e objetos de cena via componentes SVG determinísticos a custo zero por vídeo (`[FONTE VERIFICADA]`).
  2. **Identidade preservada (Zen Tech / Emerald Premium):** combina fundo escuro sofisticado (`#0A0F0D`) ou papel editorial (`#F7F8F7`) com acentos esmeralda (`#00855D` / `#14B887`).
  3. **Qualificação de leads nos 0–3s:** o filtro acontece na primeira frase e nos objetos de cena (planilha de repasse, evoluções pendentes, WhatsApp às 21h), retendo donos de clínica (particulares e convênios) e terapeutas.

### Matriz Comparativa de Abordagens

| Critério / Capacidade | Estilo Rafaella Tuma Puro (`@rafaellatuma`) | Variação Storytime Manual (`TheOdd1sOut` / `@mayumi.nakashima`) | Variação Combinada em Código (`stick-figure-shorts` + `animation-styles`) |
|---|---|---|---|
| **Gerável por código com Claude + Remotion** | — | — | ✓ |
| **Sem necessidade de desenhista/animador manual** | — | — | ✓ |
| **Retenção visual nos 0–3s por cena cotidiana** | ✓ | ✓ | ✓ |
| **Áudio com licença comercial p/ cross-post (TikTok + Reels + Shorts)** | — | ✓ | ✓ |
| **Protege a autoridade B2B / Zen Tech do Registoo** | — | ✓ | ✓ |
| **Filtra decisores (gestor) e vetores (terapeuta)** | — | — | ✓ |

---

## 2. Anatomia do Formato `@rafaellatuma` e Variações de Mercado

### 2.1. Bastidores reais do perfil `@rafaellatuma`
- **Processo de produção e tempo:** formada em Design Gráfico com mais de 10 anos em animação tradicional, Rafaella Tuma produz junto ao marido (Rafael Santaella) e uma equipe dividida em núcleos de produção (`[FONTE VERIFICADA]` — https://www.cbnribeirao.com.br/ e https://www.nsctotal.com.br/). Cada vídeo curto (20 a 50 segundos) consome entre **4 e 9 horas de produção manual** (`[FONTE VERIFICADA]` — https://oglobo.globo.com/ e https://www.ig.com.br/).
- **Stack de softwares dela:** `Toon Boom Harmony`, `Adobe Animate`, `TVPaint`, `After Effects`, `Photoshop` e `Procreate`, com declaração pública de **zero uso de Inteligência Artificial** no desenho e na animação (`[FONTE VERIFICADA]` — https://veja.abril.com.br/).
- **O verdadeiro motor de retenção dela (o que podemos extrair):**
  1. **Economia extrema de traço:** ela elimina qualquer detalhe de cenário ou roupa que não seja essencial para contar a piada visual (`[FONTE VERIFICADA]` — https://www.nsctotal.com.br/).
  2. **Sobrancelhas e postura como centro emocional:** em bonecos minimalistas, a emoção (exaustão, desespero, alívio, ironia) é lida em 0,5 segundo pela inclinação da sobrancelha, gota de suor e posição dos braços.
  3. **Corte seco no ápice (*In Medias Res*):** zero introdução institucional; o vídeo abre direto no conflito cotidiano.

### 2.2. Perfis e variações similares mapeados
1. **Humor de Áudios / Cotidiano (Brasil):** `@rafaellatuma`, `@mayumi.nakashima` (Mayumi Nakashima), `@desenhosecafe` / Bruna Dmari (`[FONTE VERIFICADA]` — https://www.agazeta.com.br/). Todos dependem de ilustração manual quadro a quadro.
2. **Storytime Animation (Internacional):** `TheOdd1sOut` (James Rallison), `Domics`, `Jaiden Animations`. Usam avatares brancos minimalistas com contornos grossos e **troca de poses-chave (*pose-to-pose*)** em cima de narração própria — muito mais próximo do que o código em SVG replica com perfeição.
3. **Stick-Figure & Procedural Storytelling via Código (`Claude Code + Remotion`):** tendência global criada por desenvolvedores/criadores (destaque para Deenu Khan / `@neuraltech.ai`) que desenha histórias de 20 a 60 segundos 100% em React/SVG no Remotion sem editor de vídeo manual (`[FONTE VERIFICADA]` — https://github.com/deenukhan/stick-figure-shorts).

---

## 3. Viabilidade Técnica com Claude + Uso Combinado das 2 Skills na `Zoe`

> **Insight estratégico (Gabriel, 2026-11-28):** em vez de escolher entre uma skill ou outra, **combinar a arquitetura das duas skills open-source encontradas** (`stick-figure-shorts` + `animation-styles`) dentro da Frente B da `Zoe`.

### 3.1. O que cada skill entrega
1. **[deenukhan/stick-figure-shorts](https://github.com/deenukhan/stick-figure-shorts) (`[FONTE VERIFICADA]`):**
   - Entrega a **gramática cinematográfica e o rig do personagem (`<Figure>` em `kit.tsx`)**: cabeça circular branca (`r=62`, contorno `7px`), tronco com 1 cor de destaque por personagem, membros articulados por ângulo (`armL`, `armR`, `elbowL`, `elbowR`), 6 expressões faciais (`neutral`, `worried`, `sly`, `happy`, `surprised`, `sad`), nível de suor (`sweat: 0..1`), piscada automática (`blinkAt`) e suporte a objetos na mão (`holdR`: celular, caneca, folha).
   - Entrega **2 modos de movimento**:
     - **`frames-only` (recomendado para 80% das peças):** cada batida do áudio é um *tableau* expressivo com micro-vida (piscada, respiração, gota de suor, luz pulsando) enquanto a câmera faz o trabalho pesado (*handheld drift* suave `±8px` + *impact shake* nos cortes e revelações). Evita qualquer aspecto "robótico" de IA.
     - **`full animation`:** interpolação de caminhada (`walk={f * 0.3}`), giro e movimento de objetos para cenas de transição.
   - Regra de ouro anti-"AI slop": **zero *fact cards* ou placas de texto genéricas**. Todo conceito é atuado pelos bonecos e objetos; textos dentro da cena só existem quando pertencem a um objeto real do cenário (relógio na parede marcando `21:00`, tela do celular, calendário na mesa), além da legenda limpa na zona segura.
2. **[deenukhan/animation-styles](https://github.com/deenukhan/animation-styles) (`[FONTE VERIFICADA]`):**
   - Entrega **39 motores visuais/estéticos em SVG e HTML5 Canvas** para o Remotion (incluindo `01 · Whiteboard`, `02 · Chalkboard`, `05 · Notepad doodle`, `06 · Blueprint`, `08 · Hand-drawn pencil sketch`, `13 · One line`, `16 · Cel line boil`, `17 · Flat vector`, `22 · Stick figure`).

### 3.2. Como combinar as duas skills no Registoo (3 Combos Visuais para a `Zoe`)

```mermaid
flowchart TD
    S1["Skill 1: stick-figure-shorts (Rig <Figure>, Expressões, Câmera Drift/Shake, Timing por Palavra)"] --> COMBO["Motor Híbrido Frente B (Zoe / Remotion 9:16)"]
    S2["Skill 2: animation-styles (Texturas SVG/Canvas: Cel Line Boil, Notepad Doodle, Whiteboard, One-Light)"] --> COMBO
    BRAND["Manual 90/10 Registoo (Paleta Emerald #00855D / #14B887, Dark #0A0F0D, Off-White #F7F8F7)"] --> COMBO
    COMBO --> MP4["Render MP4 Determinístico 1080x1920 + Critique Loop de Frames"]
```

1. **Combo 1 — "Transição Caos → Paz Zen Tech" (`Cel Line Boil / Notepad Doodle` → `Emerald One-Light`):**
   - **Nos primeiros 15s (a dor/caos):** o boneco `<Figure>` e o cenário (planilhas, pilhas de papel, balões de WhatsApp) usam a estética **`16 · Cel line boil`** (contorno tremendo levemente a cada poucos frames, típico de animação tradicional tensa) ou **`05 · Notepad doodle`** (folha de caderno/planilha riscada).
   - **Nos últimos 10s (a virada com o Registoo):** no exato frame em que o QR Code é lido, o tremor do traço para instantaneamente e o estilo visual limpa para **`22 · Stick figure` / `17 · Flat vector` Emerald Premium** (traço firme, fundo `#0A0F0D` ou `#F7F8F7`, luz esmeralda `#14B887`). O próprio estilo visual conta a transformação do produto sem precisar de discurso comercial.
2. **Combo 2 — "Cinema Noir de Fim de Expediente" (`Stick-Figure Rig` + `Moody Dual-Light`):**
   - Cenário escuro noturno (`#0A0F0D`) com dois cones de luz em `mixBlendMode: "screen"`: a luz fria do monitor iluminando o rosto preocupado (`worried` + `sweat: 0.8`) do gestor/terapeuta às 21h vs. o brilho da TV na sala ao fundo.
3. **Combo 3 — "Quadro Clínico / Arquitetura da Prova" (`Stick-Figure Rig` + `01 · Whiteboard` / `06 · Blueprint`):**
   - Ideal para peças educativas/racionais (ex.: como funcionam as duas provas juntas — evolução + localização pontual — ou a conta de quanto custa perder o controle de atendimentos). O personagem interage com diagramas desenhados em tempo real (`stroke-dasharray`) no fundo editorial `#F7F8F7`.

---

## 4. Blindagem de Identidade, Funil (Seguidores vs. Leads) e Jurídico

### 4.1. Como manter a identidade do Registoo intacta
- **Tom de humor:** nunca humor pastelão, fofoca ou infantilização do trabalho clínico. O tom é **identificação cirúrgica de bastidor** (aquele momento em que o gestor ou terapeuta solta um riso nervoso e pensa *"estão filmando a minha sexta-feira"*).
- **Paleta e Tipografia:** manter rigorosamente `Instrument Sans` + `Inter`, fundo `#0A0F0D` ou `#F7F8F7` e verde esmeralda `#00855D` / `#14B887` como assinatura visual nas peças da solução.

### 4.2. Seguidores vs. Leads (Como evitar métrica de vaidade no TikTok)
- **O filtro dos 0–3 segundos:** todo vídeo animado do Registoo precisa abrir nomeando explicitamente um elemento do universo clínico/terapêutico (**evolução**, **repasse**, **sessão domiciliar**, **clínica**, **paciente/família**).
- **Por que isso converte em leads e indicações:**
  - Quando a cena mostra *"Sexta-feira, 21h: cobrando evolução no WhatsApp e conferindo quem atendeu para fechar o repasse"*, o público leigo rola o feed (o que protege o algoritmo da conta), enquanto **gestores e terapeutas salvam e compartilham nos grupos de WhatsApp da área** (`[HIPÓTESE DE CAMPO]`).
  - O CTA final conecta direto ao funil orgânico (`marketing/estrategia.md`): seguir o perfil / acessar `/links` na bio (teste grátis de 30 dias e isca do Checklist).

### 4.3. Blindagem Jurídica de Áudio e Vocabulário CLT
1. **Proibição de áudios virais protegidos (CML / Cross-posting):**
   - Contas comerciais no TikTok não podem usar músicas/áudios virais fora da *Commercial Music Library (CML)*, e mesmo os áudios da CML do TikTok **não têm licença de sincronização para republicação no Instagram Reels e YouTube Shorts** (`[FONTE VERIFICADA]` — https://www.tiktok.com/business/).
   - **Padrão Registoo:** usar locução original gerada pela `Zoe` com licença comercial via **`gemini-3.8-flash-tts`** (incluindo *dual-speaker screenplay control* para diálogos rápidos) ou voz **`Carolina` (ElevenLabs)** + efeitos sonoros pontuais (teclado, notificação, relógio, suspiro) mixados a `-16 LUFS` (`[FONTE VERIFICADA]` — [[2026-11-25-blueprint-zoe-produtora-videos-motion]]).
2. **Trava de vocabulário trabalhista (arts. 3º e 6º da CLT):**
   - Nas cenas de conferência para pagamento/fechamento, **nunca** usar *"fechar folha de ponto"*, *"controlar horário de chegada/saída"* ou *"pagar horas trabalhadas"*.
   - Usar sempre: **"conferir os atendimentos realizados para fechar o repasse"** e **"fechar as evoluções da semana"** (`[FONTE VERIFICADA]` — `registoo-check/.agents/product-marketing.md`).

---

## 5. Cardápio de 5 Episódios Piloto para Escolha do Gabriel

Abaixo estão 5 opções de episódios piloto (20 a 30 segundos, formato 9:16), já com o ajuste do Gabriel aplicado no **Piloto A** para abranger **tanto clínicas particulares quanto clínicas que atendem convênios**:

### Piloto A — "Sexta-feira, 21h: Netflix pausada vs. Fechamento da Semana" *(Foco: Gestor — Particular + Convênio)*
- **Estilo visual sugerido:** Combo 1 + Combo 2 (*Moody Dual-Light* no início com leve tremor `Cel line boil` nas pilhas/balões → transição limpa para *Emerald Premium* na virada).
- **00:00–00:03 (Gancho visual + filtro de nicho):**
  - *Cena:* Sala escura. No canto, a TV ligada com a tela pausada em *"Você ainda está assistindo?"*. Na mesa, o boneco do gestor iluminado pela luz fria do notebook, relógio na parede marcando `21:14 · SEX`, cercado por 3 planilhas e balões de áudio no WhatsApp.
  - *Voz / Legenda:* `"Sexta-feira, nove da noite. A TV pausada na sala... e você ainda no notebook da clínica."`
- **00:03–00:15 (Conflito universal — sem restringir a convênio/glosa):**
  - *Cena:* O boneco olha da planilha para o celular com expressão `worried` + gota de suor; aparecem fichas com pontos de interrogação e áudios não ouvidos.
  - *Voz / Legenda:* `"Tentando cruzar quem realmente atendeu na semana para fechar o repasse da equipe e cobrando no WhatsApp as evoluções que ainda faltam."`
- **00:15–00:25 (Virada Registoo + CTA):**
  - *Cena:* O traço estabiliza e a luz esmeralda `#14B887` acende. Um QR Code na casa da família conecta `Sessão realizada + Local na leitura + Evolução na hora`. No notebook do gestor, o Painel Assistencial mostra `Combinado vs. Realizado: 100%` às `18:00`. O boneco fecha o notebook e vai para o sofá.
  - *Voz / Legenda:* `"Quando o atendimento e a evolução são registrados na hora da sessão, a sua sexta termina às seis. Registoo: cada sessão, comprovada."`

---

### Piloto B — "O Fantasma das 12 Evoluções Acumuladas" *(Foco: Terapeuta em Campo — Vetor de Indicação)*
- **Estilo visual sugerido:** Combo 1 (`05 · Notepad doodle` / papel riscado na dor → `22 · Stick figure` Emerald na virada).
- **00:00–00:03 (Gancho):**
  - *Cena:* Sexta às 21h (ou domingo às 20h). O boneco do terapeuta sentado diante de uma pilha de 12 folhas/fichas em branco que cresce na mesa, com a mão na cabeça (`worried`).
  - *Voz / Legenda:* `"Sexta à noite. Doze evoluções da semana inteira encarando você."`
- **00:03–00:15 (Conflito):**
  - *Cena:* Um balão de pensamento tenta puxar um calendário voltando até `TERÇA · 14h`, mas o texto dentro do balão vai apagando/desfocando.
  - *Voz / Legenda:* `"Você atendeu na terça. Na sexta, já não lembra dos detalhes. Escrever com a sessão fresca leva dois minutos; acumular pra sexta rouba a sua noite."`
- **00:15–00:25 (Virada Registoo + CTA):**
  - *Cena:* O boneco do terapeuta na porta da casa do paciente: lê o QR Code com o celular, digita a evolução ali mesmo em 2 toques (check esmeralda `#14B887`) e sai leve.
  - *Voz / Legenda:* `"Um toque no QR Code, evolução feita na hora e fim de semana livre de verdade. Conheça o Registoo."`

---

### Piloto C — "Palavra contra Palavra quando a Família Liga" *(Foco: Gestor — Particular Premium + Convênio)*
- **Estilo visual sugerido:** Combo 2 (*Stick-Figure Rig* em palco dividido / gangorra visual).
- **00:00–00:03 (Gancho):**
  - *Cena:* O boneco do gestor no centro da tela segurando um telefone que treme (`impact shake`).
  - *Voz / Legenda:* `"A mãe do paciente acabou de ligar dizendo que o atendimento de terça não aconteceu."`
- **00:03–00:15 (Conflito):**
  - *Cena:* A câmera abre: do lado esquerdo, o boneco da família apontando para um calendário vazio; do lado direito, o boneco do terapeuta apontando que foi. O gestor fica espremido no meio sem nenhuma prova na mão.
  - *Voz / Legenda:* `"O terapeuta garante que foi. A família diz que não. Sem registro da sessão, você fica no meio — entre a palavra da família e a da sua equipe."`
- **00:15–00:25 (Virada Registoo + CTA):**
  - *Cena:* O QR Code físico na casa da família brilha em esmeralda quando o celular do terapeuta encosta; um fio de luz conecta o pino do mapa e o horário da sessão para os três personagens ao mesmo tempo.
  - *Voz / Legenda:* `"Com o QR Code na casa da família, a sessão nasce comprovada para quem contrata, para quem coordena e para quem atende. Registoo."`

---

### Piloto D — "As 47 Mensagens de 'Cheguei' no Grupo do WhatsApp" *(Foco: Gestor & Terapeuta — Caos + Risco PJ)*
- **Estilo visual sugerido:** Combo 1 (*Stick-Figure* + chuva de balões empilhando na tela até sufocar o cenário).
- **00:00–00:03 (Gancho):**
  - *Cena:* `08:05` da manhã. O celular do gestor na mesa dispara dezenas de balões verdes empilhando pelo quarto: `"Cheguei"`, `"Foto do portão"`, `"Iniciando"`, `"Esqueci de mandar ontem"`.
  - *Voz / Legenda:* `"Oito da manhã e o grupo da clínica já tem quarenta mensagens de 'cheguei' e foto de portão."`
- **00:03–00:15 (Conflito):**
  - *Cena:* De um lado, o terapeuta se sentindo vigiado com uma lupa gigante sobre ele; do outro, o gestor perdido no fim da semana tentando achar uma mensagem no rolo do WhatsApp.
  - *Voz / Legenda:* `"Quem atende se sente vigiado. Quem coordena perde horas caçando mensagem antiga. E cobrar horário no grupo ainda pode virar prova de vínculo contra a clínica."`
- **00:15–00:25 (Virada Registoo + CTA):**
  - *Cena:* A lupa e a pilha de mensagens desaparecem. Aparece apenas o QR Code da sessão com captura pontual (um único pulso esmeralda no momento da leitura, sem rastro contínuo).
  - *Voz / Legenda:* `"O registro é do atendimento. Não de quem atende. Localização só na leitura do QR Code, sem grupo lotado. Registoo."`

---

### Piloto E — "Dia 30, 22h: A Conta do Repasse que Não Fecha" *(Foco: Gestor — Fechamento Mensal)*
- **Estilo visual sugerido:** Combo 3 (`Stick-Figure Rig` + estética `01 · Whiteboard` / `06 · Blueprint` na paleta do Registoo).
- **00:00–00:03 (Gancho):**
  - *Cena:* Calendário na mesa vira para `DIA 30`. Relógio marca `22:10`. O boneco do gestor está cercado por três pilhas desiguais: uma planilha no monitor, folhas de papel e um ícone de áudio de `04:12` no WhatsApp.
  - *Voz / Legenda:* `"Dia trinta, dez da noite. Hora de cruzar planilha, papel e áudio para calcular o repasse da equipe."`
- **00:03–00:15 (Conflito):**
  - *Cena:* O boneco coloca dois blocos na balança (`Sessões na Planilha: 18` vs. `Sessões no Áudio: 21`) e a balança pende com um ponto de interrogação vermelho.
  - *Voz / Legenda:* `"Basta uma sessão divergente para travar o fechamento. Fechar repasse na mão sempre gera dúvida — e dúvida desgasta quem trabalha certo."`
- **00:15–00:25 (Virada Registoo + CTA):**
  - *Cena:* A tela limpa para o Painel Assistencial em vetor esmeralda mostrando a lista de profissionais com as sessões realizadas e homologadas lado a lado com o previsto.
  - *Voz / Legenda:* `"No Registoo, cada sessão realizada já entra na trilha da semana. Repasse justo por atendimento entregue, sem planilha na madrugada."`

---

## 6. Duplo Impacto (Munição de Marketing + Oportunidades de Produto)

### 6.1. Munição de Marketing (→ `Fury`, `Hill` e `Zoe`)
- **Atualização em `dores-e-subdores.md`:** incorporada a nuance universal da **Sexta-feira às 21h (Netflix pausada vs. conferência de atendimentos realizados para repasse + cobrança das evoluções que faltam)**, funcionando tanto para clínicas particulares quanto para convênios, além da indicação do formato **Stick-Figure Híbrido (`stick-figure-shorts` + `animation-styles`)** para testes A/B de retenção no TikTok/Reels/Shorts.
- **Implementação técnica na `Zoe`:** criar um kit base `StickFigureRegistoo.tsx` em `apps/video/` (ou HTML/SVG na Frente B) unindo o `<Figure>` parametrizado do `stick-figure-shorts` em proporção `9:16 (1080×1920)` com os filtros de traço do `animation-styles` (`Cel line boil` para o caos → `Emerald Flat/Noir` para a virada).

### 6.2. Oportunidades de Produto (→ Avaliação do Gabriel para o `backlog/`)
1. **Visão de "Fechamento da Sexta / Resumo da Semana Pronto" no Painel Assistencial:**
   - Criar um indicador visual rápido (ex.: filtro ou card *"Semana Fechada: X atendimentos realizados · Y evoluções pendentes"*) que dê ao gestor a sensação tangível de "sexta-feira encerrada às 18h sem pendência oculta".
2. **Atalho de Evolução Rápida pós-QR Code para o Terapeuta:**
   - Garantir que o fluxo logo após a leitura do QR Code de encerramento leve direto ao campo de evolução com o mínimo de toques (e avaliar futuro suporte a ditado por voz nativo do teclado mobile), sustentando a promessa real de *"evoluir em 2 minutos com a sessão fresca"*.

---

## 7. Registro de Reserva dos Pilotos Gerados (Decisão do Gabriel — 2026-12-08)

- **Decisão:** os dois vídeos do Piloto A (`v1-remotion` e `v2-livre-opus`, renderizados em `2026-11-29` pela Zoe em Claude Opus 5.5) **não serão publicados agora**, mas ficam **salvos e documentados em reserva** para uso nos próximos meses visando uma fatia específica de público. *(A pauta de 04/12 saiu com a versão da Via 1 em rig 3D `etapa3-a-rig3d-v2.mp4`.)*
- **Onde os arquivos de vídeo estão salvos (fora do git, sincronizáveis via `midia/`):**
  - `registoo-check/marketing/pecas/2026-12-06-sexta-21h-stick-figure/midia/2026-12-06-sexta-21h-stick-figure-v1-remotion.mp4` *(24,40 s · 10,8 MB · Remotion + `stick-figure-shorts` + `animation-styles`)*
  - `registoo-check/marketing/pecas/2026-12-06-sexta-21h-stick-figure/midia/2026-12-06-sexta-21h-stick-figure-v2-livre-opus.mp4` *(24,40 s · 19,9 MB · "Luz de sexta", Canvas 2D puro sem Remotion)*
  - Cópias originais preservadas também em `registoo-check/apps/video/out/` e código-fonte versionado em `registoo-check/apps/video/src/pecas/2026-12-06-sexta-21h-stick-figure/` + documentação técnica em `registoo-check/marketing/pecas/2026-12-06-sexta-21h-stick-figure/producao-licencas.md`.
- **Checklist rápido antes de resgatar da reserva e publicar no futuro (regras posteriores a 29/11):**
  1. Conferir se a locução de 29/11 usa a pronúncia oficial **`"registô"`** (regra de `2026-12-03`) e o CTA leve preso à cena (regra de `2026-11-28`, sem a fórmula antiga *"salve ou envie..."*).
  2. Escrever **legenda estratégica por rede** na hora da publicação (regra de `2026-12-07`: não repetir a fala do vídeo).
  3. Conferir se a representação do **Painel Assistencial** na cena final (`42/42 sessões`) segue coerente com a versão vigente do produto (`plan-053`).
- **Próxima frente anunciada pelo Gabriel (`2026-12-08`):** explorar em chat dedicado uma nova via de geração de vídeos — **"stick evoluída"** com **mais de um personagem**.
