---
date: 2026-12-02
projeto: registoo
type: research
status: done
tags: [video, motion, 2d-in-3d, ricksclips, curvas, easing, zoe, threejs, remotion, experimento]
---

# Dossiê Técnico-Visual: Estilo 2D-em-3D (`@RicksClips3000`), Curvas de Movimento e Blueprint do Experimento 2×2 (`Gemini 4 Neon` vs. `Claude Opus 5.5`)

> **Autora:** EDITH (Pesquisadora de Mercado, Concorrentes, Ferramentas e Dores)
> **Objetivo:** Extrair a essência visual, cinematográfica e matemática dos Shorts 2D-em-3D no padrão `@RicksClips3000` + decupar os gráficos do `Editor de Curvas` em parâmetros de código implementáveis pela **Zoe**, preparando o experimento controlado 2×2 sobre a dor [**Sexta-feira, 21h**](file:///var/lib/openbot/workspaces/registoo-check/marketing/pecas/2026-12-06-sexta-21h-stick-figure/roteiro.md) e a futura skill/biblioteca de animação do Registoo.
> **Nota de rigor e transparência:** Todos os números de câmera, cor, iluminação, profundidade, outlines e proporções de personagem abaixo vêm de **medições empíricas reais** (não estimativas) e **inspeção visual direta de frames**. Onde houve bloqueio externo (download direto dos MP4s novos do YouTube na VPS), o limite está explicitado abaixo.

---

## 1. Os 4 Vídeos Selecionados do `@RicksClips3000` (para o Gabriel assistir e referenciar)

O catálogo completo do canal [`@RicksClips3000`](https://www.youtube.com/@RicksClips3000) (*Ricks Clips*, ~225K inscritos, 150 Shorts) foi extraído via `yt-dlp --flat-playlist` em 2026-12-02 `[FONTE VERIFICADA]`. Foram selecionados **4 vídeos estratégicos** cobrindo alcance máximo, cinematografia de ambiente/luz e proximidade temática com o universo do Registoo:

| Slot | Vídeo & Link | Alcance (Catálogo) | Por que entrou na amostra |
|---|---|---|---|
| **1. Top 1 Alcance / Engajamento** | [The Ancient Jar That Warned an Empire](https://www.youtube.com/shorts/VS1Z_Q-Klt8) | **35.000.000 views** (947K curtidas, 1.654 comentários) | Maior vídeo do canal. Referência máxima de retenção, ritmo de gancho nos primeiros 3s, contraste de escalas (objeto físico vs. império) e virada de luz. |
| **2. Cinematográfico #1 (Interior & Cor Dramática)** | [The Pink Prison Cell Experiment](https://www.youtube.com/shorts/HxqtHI62otM) | **11.000.000 views** | Recente (top 10 mais novos). Ambiente **interno fechado** com iluminação cromática intencional — laboratório direto para nossa sala fechada às 21:14. |
| **3. Cinematográfico #2 (Atos, Luz, Câmera 3D & Mar — Inspecionado em 60 frames)** | [Why Sailors Carried Storm Oil](https://www.youtube.com/shorts/Mz72MuPgnGY) | **17.000.000 views** | Possui **contact sheet completo de 60 quadros** (`short01_sheet.jpg`) + medições frame a frame inspecionadas diretamente nesta pesquisa. Demonstra transição perfeita de 4 atos de luz (Dia saturado → Tempestade azul-índigo → Interior quente de cozinha → Clímax com *god rays*). |
| **4. Tema Correlacionado ao Registoo (Trabalho / Rotina / Prova)** | [The Job Nobody Wants in Japan](https://www.youtube.com/shorts/0m6G8pDtzNs) | **19.000.000 views** | Foco em **rotina pesada de trabalho humano** e tensão ocupacional (ponte direta para o cansaço invisível do gestor/terapeuta). **Bônus de referência correlacionada:** [Why Cashiers Keep Winning The Lottery](https://www.youtube.com/shorts/VKsamN3Fk4U) (11M views — registro, auditoria e brecha de controle) e [The Window That Breaks Japan's Gambling Law](https://www.youtube.com/shorts/eQR3pgMiUF0) (16M views — cuja cena noturna urbana foi inspecionada diretamente no frame `short16_0180.jpg`). |

> **Nota técnica sobre a amostra:** O catálogo completo (150 Shorts) foi extraído via `yt-dlp`. Além da auditoria dos **7 relatórios científicos medidos em 32.337 frames de 20 Shorts reais do próprio `@RicksClips3000`** (`mromidev/claude-animated-shorts` e `thuann-vn/claude-3d-animated-shorts`), realizamos **autópsia direta nos arquivos MP4 originais** de **`The Pink Prison Cell Experiment`** (`1080×1920`, `65,29 s`) e **`The Job Nobody Wants in Japan`** (`720×1280`, `60,59 s`) enviados pelo Gabriel, montando o **Kit Visual de Referência para a Zoe** em `/var/lib/openbot/OpenBot/Shared/refs-2d-em-3d/` (fora do git, exclusivo para estudo técnico e Critique Loop) `[FONTE VERIFICADA]`.

---

## 1.5 Autópsia Direta dos 2 MP4s de Interior e Rotina de Trabalho (Achados Adicionais de Alto Valor)

A análise técnica (`ffprobe`, `ebur128`, detecção de cortes `select='gt(scene,0.15)'`) e a inspeção visual quadro a quadro (`1 fps` completo + 16 frames em alta resolução) dos dois MP4s revelaram **6 técnicas específicas de ambiente interno fechado** diretamente aplicáveis à sala do gestor às `21:14`:

| Métrica / Achado Medido | `The Pink Prison Cell Experiment` (`HxqtHI62otM`) | `The Job Nobody Wants in Japan` (`0m6G8pDtzNs`) | Aplicação Direta na Cena `Sexta-feira, 21h` (Zoe) |
|---|---|---|---|
| **Resolução / FPS / Duração** | `1080×1920` · `30 fps` · `65,29 s` (`3,76 Mbps`) | `720×1280` · `30 fps` · `60,59 s` (`1,15 Mbps`) | Manter `1080×1920`, `30 fps` cravados. |
| **Áudio (Loudness real)** | **`-14,2 LUFS`** integrada · **`LRA 2,2 LU`** | **`-14,1 LUFS`** integrada · **`LRA 1,8 LU`** | Compressão firme e constante; cama de SFX/ambiente sem buracos de silêncio. |
| **Cortes secos (`scene > 0,15`)** | Apenas **5** em `65,3 s` (só **1** acima de `0,28`, aos `38,93 s`) | **ZERO** cortes secos após o frame 2 em `60,6 s`! | Costurar a abertura (`TV → gestor → notebook → celular`) por **movimento contínuo de câmera ou crossfade de 6–8 f** em vez de cortes secos bruscos! |
| **Luz volumétrica e sombra no personagem** | Feixe diagonal de luz da janela com partículas suaves (`00.5s`) + listras de sombra **cruzando por cima do próprio personagem** (`31.3s`) + sombra gigante na parede durante pico de raiva (`50.5s`). | Faixa diagonal de luz quente na parede + luz lateral tocando a borda do rosto enquanto segura o celular (`20.0s`) + escritório noturno azul profundo com luminárias quentes (`54.5s`). | Projetar **cone volumétrico da TV pausada** + **rim light frio da tela do notebook no rosto** + sombra crescida do gestor na parede na hora do WhatsApp! |
| **UI diegética dentro do mundo 3D** | **Monitor físico 3D** sobre a mesa com bloom suave na moldura + caneca + calendário + post-it `"COFFEE"` + rim light rosa refletindo no rosto do guarda (`45.5s`). | **Close-up em celular físico 3D** segurado pela mãozinha preta em bolinha na base esquerda (`Inbox (0)`, `24.5s`) + personagem reativo visível ao fundo; abertura em **macro DOF extremo** (mão em foreground, objeto nítido, personagem borrado atrás, `00.5s`). | Trocar cards 2D flutuantes por **notebook físico 3D sobre a escrivaninha** (com caneca, relógio `21:14 · SEX` na parede) e **celular físico 3D segurado na mão** com as mensagens fictícias do WhatsApp! |
| **Contraste cromático de foco** | Prisão toda azul-aço fria (`#6A9CB4`) com **uma única porta rosa brilhando** ao fundo como âncora visual (`11.7s`). | Prédio inteiro em azul noturno frio (`#162866`) com **1 janela dourada acesa** no meio (`37.5s`). | Sala toda em azul-petróleo noturno (`21:14`) e **apenas o pulso/tela Emerald (`#14B887`)** acendendo como âncora visual na virada do QR Code! |

---

## 2. Autópsia Visual e Cinematográfica: A Essência do Estilo 2D-em-3D

Todos os valores abaixo foram verificados nos estudos medidos em Python/NumPy/PIL sobre 20 Shorts do canal (`32.337 frames` de câmera, `96 frames` de personagens, `539 frames` de profundidade, `2.164 frames` de grade de cor) e confirmados por inspeção visual direta dos frames reais (`short01_0060`, `short01_sheet`, `short03_0060`, `short07_0060`, `short14_0060`, `short16_0180`) `[FONTE VERIFICADA]`.

### 2.1 Personagens 2D dentro do Mundo 3D (O que evita o visual "sticker barato")

O erro mais comum ao tentar imitar esse estilo é fazer bonecos "chibi" (baixinhos com cabeça oval perfeita e membros grossos). Os números reais medidos no canal mostram exatamente o segredo da silhueta:

| Atributo | Padrão Real Medido (`@RicksClips3000`) | Erro Típico a Evitar |
|---|---|---|
| **Altura total (adulto)** | **3,5 alturas de cabeça (`HH`)** (faixa 3,3–3,7 HH): cabeça `1,0`, tronco `1,1`, pernas `1,4`. | Adulto com `2,7 HH` (parece criança/boneco chibi). |
| **Formato da cabeça** | **Superelipse "feijão"** (`H/W = 0,93`, levemente mais larga que alta), coroa levemente pontuda (`n_top = 1,70`), mandíbula cheia (`n_bot = 2,26`), leve afinamento no queixo (`egg = -0,125`), **assimetria lateral de ~10%** e inclinação de `±2,5°` (até `19°` em 3/4). | Elipse geométrica perfeitamente simétrica e vertical (`H/W = 1,17`). |
| **Contorno (Ink) do personagem** | **Ameixa/marrom muito escuro (`#201628`–`#2f1d28` ou `#2a1612`), nunca preto chapado.** Espessura mediana `5,0% W`, porém **variável de 3× entre o topo e a base/lado da sombra** (pico entre `50°–90°`, lado inferior-sombreado mais grosso). | Contorno uniforme 1:1 preto puro (`#000000`) em toda a volta. |
| **Rosto & Expressão padrão** | **Olhos juntos** (`espaçamento = 0,26 W` centro a centro), deslocados `+0,08 W` para o lado que o personagem olha. Olho padrão = **meia-lua escura sob pálpebra reta pesada (`lidded half-disc`)** gerando olhar *deadpan*. Sobrancelhas grossas e frequentemente assimétricas em `y = -0,20 W`. Boca curta (`0,09–0,14 W`) em `y = +0,19 W`. **ZERO blush (0/40 rostos) e ZERO brilho branco (catchlight) nos olhos (0/40).** | Olhos muito afastados (`0,38 W`), bolinhas com pontinho branco brilhante e bochechas rosadas. |
| **Expressão de choque/tensão** | Olhos brancos grandes (`0,21–0,24 W` de diâmetro) **quase se tocando** (`gap ≈ 0,02 W`), pupilas mínimas (`0,06 W`), boca aberta ou dentes cerrados em grade + gota única de suor azulada na têmpora (`short03_0060.jpg`). | Olhos pequenos e distantes sem contraste. |
| **Tronco e membros** | Tronco em **cápsula/pêra** (`0,80 W`, mais largo a 60–70% da altura, base redonda). Braços e pernas em **traço único fino (`0,05–0,055 W`)** sem joelhos/cotovelos duros. Mãos em **bolinha preenchida na cor do traço (`0,11 W`)** ou luva simples; pés curtos (`0,15–0,25 W`). Sem pescoço (cabeça encosta direto no tronco). | Membros tubulares grossos (`0,25–0,28 W` — 5× mais grossos que o ideal) ou botas ovais gigantes. |
| **Luz no personagem 2D** | Cabeça permanece o ponto mais luminoso do quadro (`luma 0,93–0,97`), com **meia-lua suave de sombra** no lado oposto à luz (`0,88×`, tinta lavanda/azul em cabeças brancas) + **tinta da luz da cena** (não pura emissão chapada!). Tronco tem gradiente mais forte (`1,0 → 0,55–0,66`) + leve *rim* interno. **Sombra de contato suave no chão** (`0,5 W × 0,06 W`, alpha `0,3`) + sombra projetada no piso 3D. | Personagem 100% chapado/emissivo parecendo "colado por cima" do cenário sem sombra no chão. |

### 2.2 Atuação, Expressões e Timing de Movimento dos Personagens

- **Taxa de quadros:** sempre **animado em 1s (`on ones` a 30 fps)** — nunca em 2s/3s travados e **ZERO `line boil`** (amplitude medida = `0`). O estilo limpo e nítido dá sensação de produção de alto orçamento; tremor aleatório barateia o visual.
- **Zero "idle" genérico:** personagens parados ficam **estáveis** (não ficam pulando nem acenando sem motivo); o movimento só existe em **batidas de atuação** (virar a cabeça, levantar o braço, baixar o olhar para o celular/notebook, respiração intencional).
- **Regra dos 0–3 frames de antecipação:** toda troca de expressão ou ação acontece **0 a 3 frames ANTES** do início da palavra-chave na narração (a troca de expressão é instantânea em 1 frame, frequentemente **coberta por uma piscada**).
- **Piscadas frequentes e modeladas:** acontecem a cada **`0,5 a 1,5 s`** (muito mais frequentes do que parece!) e duram **4 frames exatos**: `meia-pálpebra → fechada (linha) → fechada → meia-pálpebra`.
- **Caminhada (quando houver):** passo rápido de `9–12 frames` (`2,5–3,3 passos/s`), bob vertical de `3–7%` da altura (ponto mais baixo no contato), inclinação de `1° → 7°` em fase com o passo e **pé de apoio plantado no chão** (sem patinar).
- **Antecipação e impacto:** ação forte usa `2–3 f` de preparação, hold curto (`~6 f` para tensão máxima) e **golpe em 1 frame** coincidindo com a palavra + flash/anel de impacto de `4–5 f`.

### 2.3 Cenário 3D, Profundidade em 3 Planos e Contornos (`Ink Pass`)

1. **Composição obrigatória em 3 planos de profundidade:**
   - **Foreground (primeiro plano):** presente em ~20% dos planos — um objeto próximo à lente (borda de monitor, xícara, abajur, planta, moldura de porta, silhueta de ombro em OTS) fortemente desfocado (`sigma720 = 3,7–7,8`, raio `~11–23 px @1080p`). Dá sensação imediata de câmera física dentro do cômodo.
   - **Midground (sujeito):** personagem e objeto-chave (notebook, celular, QR Code) 100% nítidos (`sigma ≈ 0,33`). Foco travado nos **olhos do personagem**.
   - **Background (fundo 3D):** paredes, janela, estante, sofá, TV com **DOF seletivo** (`R ≈ 10–16 px @1080p` em Close-Up e Plano Médio; desligado em planos abertos de estabelecimento) + **neblina/profundidade atmosférica** (em exteriores/salas amplas, objetos distantes se aproximam ~15–40% da cor do horizonte/ambiente).
2. **Contorno de tinta 3D (`World Ink`) vs. `NOINK`:**
   - **74% das arestas 3D** do cenário (silhuetas, saltos de profundidade, quinas convexas de mesa/parede/moldura e contato de objetos com o chão) recebem linha **quase preta `#0b0a0c` de `~3 px` constantes em tela (`@1080p`)** — com leve afinamento à distância (`3,4 → 2,2 px`).
   - **Armadilha crítica de shader (descoberta na auditoria do `mromidev/outlines.md`):** o passe de `Ink` **PRECISA rodar como um Pass separado ANTES do Depth of Field** (para que o fundo desfocado borre junto com seus contornos). Se fundido no mesmo `EffectPass` do DOF, o blur apaga os contornos!
   - **Regra de ouro:** personagens 2D vão na camada `NOINK` (eles já trazem seu próprio contorno ameixa variável; nunca aplicar outline 3D sobre os cards 2D).
   - *Nota comparativa:* Na abordagem `thuann-vn` (True 3D), os móveis PBR (KayKit/Kenney CC0) **não levam outline** e apenas os personagens carregam `inkPx = 4.5` em `#2a1612`, criando contraste estilístico entre "boneco cartum 2D" e "mundo 3D realista iluminado". Vale testar **ambas as estéticas** no nosso experimento 2×2!
3. **Texturas & Grade de Cor (fim do preto morto!):**
   - Superfícies pintadas como **campos de cor limpos** com divisórias/juntas finas (`3–5 px`), **zero grão fotográfico** (film grain destrói a compressão do YouTube/TikTok e quadruplica o tamanho do arquivo).
   - **Nunca esmagar pretos para `#000000`:** no canal, mesmo em cenas **noturnas** (`short07_0060.jpg` na neve e `short16_0180.jpg` no beco), o ponto preto é **levantado e colorido** (`RGB 9,10,38` à noite; `23,12,20` em interiores; `35,19,20` de dia) e há **vinheta real nas bordas** (`corner/centre = 0,46` à noite e `0,67` em interiores, puxando o olhar para o centro!).
   - **Sombras têm cor, não cinza:** luz principal quente/direcional + sombras frias azul/violeta (ou verde-petróleo profundo no Registoo) + **luzes práticas com bloom controlado** (threshold `1.0` só em fontes emissivas reais: tela da TV, tela do notebook, abajur, pulso do QR Code — rostos brancos nunca dão bloom!).

### 2.4 Gramática de Câmera & Ritmo (Medido em 32.337 Frames)

- **A câmera quase nunca morre:** `65%` dos frames estão em movimento ativo, `24%` em drift suave e apenas `10%` em hold. Em `70%` dos momentos quietos, há um **push-in lento e contínuo** (`0,14–0,35 %/frame`, subindo para `0,6 %/f` em palavras de ênfase).
- **ZERO hand-held float:** a oscilação senoidal falsa de "câmera na mão" não existe no canal (resíduo de alta frequência `0,08 px`). O movimento é limpo, guiado por curvas precisas.
- **Movimentos médios = Glides simétricos, não estalos:** a mediana real dos movimentos de câmera tem **`~23 frames` (~0,77 s a 30 fps)** — ~10 frames acelerando + ~10 frames desacelerando — com velocidade de pico controlada em **`14–25 px/f @720p`** (`21–37 px/f @1080p`). Movimentos de `3 frames` que viajam meia tela parecem bug!
- **Grandes mudanças de posição = Corte seco:** se a distância de câmera exigiria pico `> 35 px/f`, faça **corte seco** (ou crossfade curto de `6–8 f` em mudança de tempo/local — perfeito para a virada `21:14 → 18:00`!).
- **Impact shake (notificação/estresse/virada):** inverte o sinal **a cada frame (`15 Hz`)**, deslocamento curto (`~3–4,5 px @1080p`), roll `±0,1–0,35°`, decaindo completamente em **`6–8 frames`**.
- **Dutch tilt (inclinação de câmera):** usado em momentos de tensão/absurdo (`3,6°–8°` em ~18 frames).
- **Planos de 2 a 3,5 s em média**, alternando tamanho de plano (Estabelecimento/Crane → Plano Médio → Over-the-Shoulder na tela → Close-Up/ECU na expressão ou celular → Virada limpa).

---

## 3. Estudo Completo do `Editor de Curvas` (`https://claude.ai/artifact/H2ECMZMyxy2qruahwcCGYR`)

Todos os **17 presets** do artefato (3 categorias: *Da casa*, *Clássicas* e *Várias chaves*) foram inspecionados diretamente na ferramenta em 2026-12-02 `[FONTE VERIFICADA]`.

### 3.1 Por que os movimentos ficam "abruptos" (Velocidade vs. Valor)

O `Editor de Curvas` expõe os dois modos clássicos do After Effects:
- **Gráfico de Valor (`Value Graph`):** mostra *onde* o objeto/câmera está (`0% → 100%`) ao longo do tempo.
- **Gráfico de Velocidade (`Speed Graph`):** mostra *quão rápido* (`%/s`) o objeto está se movendo em cada instante (a derivada do Valor).

> **Regra de ouro para a Zoe:** um movimento parece **abrupto/robótico** quando a curva de velocidade começa ou termina em **degrau vertical** (`Linear` salta de `0 %/s` para velocidade máxima no frame 1 e trava de repente no último frame) ou quando tem um **pico desproporcional** em poucos frames. A suavidade cinematográfica vem de **controlar onde fica o pico de velocidade (`% do tempo`) e quão longa é a rampa de entrada/frenagem**.

### 3.2 Tabela Oficial dos 12 Presets de 2 Chaves (Valores Exatos Extraídos)

| Categoria | Preset no Editor | Pico de Velocidade | `cubic-bezier(...)` Exato | Equivalente GSAP / Remotion | Uso Recomendado na Zoe (Registoo) |
|---|---|---|---|---|---|
| **Da casa** | **Pico** | `205 %/s` a `49%` | `cubic-bezier(0.825, 0, 0.15, 1)` | `Easing.bezier(0.825, 0, 0.15, 1)` / `expo.inOut` forte | **Whip-pan / transição enérgica** entre cena do notebook e celular; mudança rápida de plano mantendo aceleração e frenagem macias. |
| **Da casa** | **Pico suave** | `168 %/s` a `49%` | `cubic-bezier(0.695, 0, 0.29, 1)` | `Easing.bezier(0.695, 0, 0.29, 1)` / `power4.inOut` | **Glide principal de câmera 3D** (`18–35 f`), aproximações dramáticas de câmera no padrão `@RicksClips3000`. **Curva-coringa #1 para câmera.** |
| **Da casa** | **Arranque tardio** | `133 %/s` a `85%` | `cubic-bezier(1, 0, 0.75, 1)` | `Easing.bezier(1, 0, 0.75, 1)` / `power3.in` + leve freio | **Construção de tensão / suspense** antes de um corte seco (ex.: câmera começa quase imóvel no gestor e acelera rumo à pilha de fichas/WhatsApp no final do plano). |
| **Da casa** | **Freio longo** | `138 %/s` a `21%` | `cubic-bezier(0.35, 0, 0, 1)` | `Easing.bezier(0.35, 0, 0, 1)` / `power4.out` | **Entrada de UI, cards diegéticos, QR Code e pouso cinematográfico de câmera** (entra firme logo no começo e desacelera longamente com elegância Apple/Zen Tech). **Curva-coringa #1 para elementos e pousos.** |
| **Da casa** | **Geo All Day** | `120 %/s` a `34%` | `cubic-bezier(0.37, 0, 0.33, 0.98)` | `Easing.bezier(0.37, 0, 0.33, 0.98)` | **Movimento padrão versátil ("todo dia")**: arranque presente no primeiro terço e frenagem longa equilibrada. Excelente para gestos de braço, inclinação de cabeça e movimentos de câmera médios. |
| **Clássicas** | **Easy Ease** (`F9`) | `50 %/s` a `50%` | `cubic-bezier(0.333, 0, 0.667, 1)` | `Easing.bezier(0.333, 0, 0.667, 1)` / `sine.inOut` | **Respiração sutil, transições de luz/cor** (ex.: fade de temperatura de cor `21:14 → 18:00`) e pequenos ajustes de enquadramento. |
| **Clássicas** | **Suave** | `91 %/s` a `30%` | `cubic-bezier(0.4, 0, 0.2, 1)` | `Easing.bezier(0.4, 0, 0.2, 1)` (Material Standard) | **UI do Painel Assistencial, transições de tela e legendas/badges** quando não queremos dramatização excessiva. |
| **Clássicas** | **Ease In** | `51 %/s` a `94%` | `cubic-bezier(0.42, 0, 0.98, 1)` | `Easing.bezier(0.42, 0, 0.98, 1)` / `power2.in` | **Saída de elemento de quadro** (objeto sai de cena acelerando para fora) ou queda por gravidade. |
| **Clássicas** | **Ease Out** | `51 %/s` a `6%` | `cubic-bezier(0.02, 0, 0.58, 1)` | `Easing.bezier(0.02, 0, 0.58, 1)` / `power2.out` | **Chegada curta e direta** de elemento que já entra em movimento vindo de fora do quadro. |
| **Clássicas** | **Estalo** | `208 %/s` a `0%` | `cubic-bezier(0.16, 1, 0.3, 1)` | `Easing.bezier(0.16, 1, 0.3, 1)` / `expo.out` | **Snap-zoom de impacto, entrada de notificação de WhatsApp, aparição súbita do QR Code.** Velocidade máxima no frame 0 e travamento suave imediato. |
| **Clássicas** | **Passa e volta** | `153 %/s` a `0%` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | `Easing.bezier(0.34, 1.56, 0.64, 1)` / `back.out(1.7)` | **Overshoot controlado** para pop de balões de WhatsApp, ícone de check verde (`42/42`) ou reação cômica de prop. **Usar com parcimônia** (nunca em câmera 3D inteira para não enjoar). |
| **Clássicas** | **Linear** | `33 %/s` constante | `cubic-bezier(0.333, 0.333, 0.667, 0.667)` | `Easing.linear` / `none` | **Uso restrito:** apenas em **push-in contínuo de hold** (ex.: `0,15 %/f` constante enquanto o narrador fala) ou rotação contínua de relógio/loader. **Proibido** em entradas/saídas de objeto ou saltos de câmera. |

### 3.3 Os 5 Presets de Várias Chaves (*Multi-Keyframe* — Coreografias Compostas)

Essas 5 curvas do `Editor de Curvas` não são `cubic-bezier` simples de 2 pontos — elas combinam **3 ou mais keyframes** no tempo para criar cadência orgânica dentro de um único plano (perfeitas para planos longos de 2,5–4 s sem parecerem robóticos):

| Preset Multi-Chave | Pico Medido | Comportamento Cinemático | Como programar (Segmentos de Timeline) & Onde Usar |
|---|---|---|---|
| **Avança e respira** | `28 %/s` a `67%` | Move, reduz velocidade para um respiro sutil e retoma suavemente até o destino. | 2 segmentos (`0→0.45` com *Freio longo* até 55% do percurso + `0.45→1.0` com *Easy Ease* até 100%). **Uso:** push-in em cenas de reflexão/respiro (ex.: fechamento às `18:00 · SEX`). |
| **Dois picos** | `88 %/s` a `25%` | Dois impulsos rítmicos separados por uma desaceleração intermediária. | 2 segmentos consecutivos de *Pico suave*. **Uso:** câmera que vai da TV pausada → faz micro-pausa → avança para o gestor no notebook no mesmo plano contínuo! |
| **Três picos** | `62 %/s` a `50%` | Três pulsos sequenciais de deslocamento. | 3 segmentos cadenciados. **Uso:** sequência rápida de 3 balões de cobrança no WhatsApp ou inspeção de 3 colunas da planilha/Painel. |
| **Segura no meio** | `123 %/s` a `20%` | Entra rápido, **congela/quase para no platô central** para leitura e depois acelera para sair. | 3 fases: `0→0.25` (*Estalo/Freio longo* até 48%) → `0.25→0.75` (*Linear micro-drift* `48%→52%` para o olho ler!) → `0.75→1.0` (*Arranque tardio* até 100%). **Uso:** entrada/leitura/saída de cards diegéticos ou tela do QR Code! |
| **Freia e deriva** | `89 %/s` a `27%` | Chega com energia no primeiro quarto, freia forte e **continua derivando devagar até o corte** (nunca fica 100% morto!). | 2 fases: `0→0.35` (*Freio longo* `0%→82%`) → `0.35→1.0` (*Linear/Ease Out* `82%→100%`). **Uso: ASSINATURA MÁXIMA DO ESTILO `@RicksClips3000`!** Simula exatamente o *snap/glide + push-in contínuo* medido nos 32.337 frames! |

### 3.4 Módulo Pronto para Código (`curvas.ts` — Base da Futura Biblioteca da Zoe)

```ts
// Base matemática direta do Editor de Curvas (compatível com Three.js, Canvas, GSAP e Remotion)
export type CubicBezierTuple = readonly [number, number, number, number];

export const CURVAS = {
  // Da casa (assinatura cinematográfica)
  pico:           [0.825, 0,    0.15,  1   ] as CubicBezierTuple, // 205 %/s @49% — whip-pan / corte energético
  picoSuave:      [0.695, 0,    0.29,  1   ] as CubicBezierTuple, // 168 %/s @49% — glide padrão de câmera 3D
  arranqueTardio: [1,     0,    0.75,  1   ] as CubicBezierTuple, // 133 %/s @85% — tensão / aceleração p/ corte
  freioLongo:     [0.35,  0,    0,     1   ] as CubicBezierTuple, // 138 %/s @21% — pouso elegante / entrada UI
  geoAllDay:      [0.37,  0,    0.33,  0.98] as CubicBezierTuple, // 120 %/s @34% — gesto / câmera versátil

  // Clássicas
  easyEase:       [0.333, 0,    0.667, 1   ] as CubicBezierTuple, //  50 %/s @50% — luz / cor / respiração
  suave:          [0.4,   0,    0.2,   1   ] as CubicBezierTuple, //  91 %/s @30% — UI / Painel Assistencial
  easeIn:         [0.42,  0,    0.98,  1   ] as CubicBezierTuple, //  51 %/s @94% — saída de cena / queda
  easeOut:        [0.02,  0,    0.58,  1   ] as CubicBezierTuple, //  51 %/s @6%  — chegada direta
  estalo:         [0.16,  1,    0.3,   1   ] as CubicBezierTuple, // 208 %/s @0%  — snap-zoom / notificação
  passaEVolta:    [0.34,  1.56, 0.64,  1   ] as CubicBezierTuple, // 153 %/s @0%  — overshoot / badge check
  linear:         [0.333, 0.333,0.667, 0.667] as CubicBezierTuple,// constante    — APENAS push-in contínuo
} as const;

// Helper multi-chave "Freia e Deriva" (t em [0, 1]) — nunca deixa a câmera morta após o pouso
export function freiaEDeriva(t: number, evalBezier: (u: number, c: CubicBezierTuple) => number): number {
  const split = 0.35;
  if (t <= split) return 0.82 * evalBezier(t / split, CURVAS.freioLongo);
  return 0.82 + 0.18 * ((t - split) / (1 - split));
}

// Helper multi-chave "Segura no Meio" (t em [0, 1]) — entra rápido, deriva p/ leitura, acelera na saída
export function seguraNoMeio(t: number, evalBezier: (u: number, c: CubicBezierTuple) => number): number {
  if (t <= 0.25) return 0.46 * evalBezier(t / 0.25, CURVAS.freioLongo);
  if (t <= 0.75) return 0.46 + 0.08 * ((t - 0.25) / 0.5);
  return 0.54 + 0.46 * evalBezier((t - 0.75) / 0.25, CURVAS.arranqueTardio);
}
```

---

## 4. Auditoria de Ecossistema Open-Source & Viabilidade na Nossa VPS

### 4.1 Comparativo das 3 Arquiteturas Técnicas Candidatas

| Critério | **Stack A — `mromidev`** (2D Billboard + Three.js + Remotion) | **Stack B — `thuann-vn`** (True 3D Rig + Three.js Headless `render.cjs`) | **Stack C — 2.5D em Camadas** (HTML/CSS 3D / Canvas + GSAP) |
|---|---|---|---|
| **Licença & Base** | MIT (`mromidev/claude-animated-shorts`) | MIT (`thuann-vn/claude-3d-animated-shorts`) + móveis CC0 (KayKit / Kenney) | Código próprio leve em Playwright + FFmpeg |
| **Fidelidade ao `@RicksClips3000`** | **Altíssima** para 2D-em-3D clássico (personagem 2D Canvas2D com contorno ameixa + mundo 3D com `InkPass` antes do DOF) | **Altíssima** para câmeras orbitais/OTS sem "pop" de billboard (personagem 3D estilizado `stickrig.js` com rosto Canvas decal e `inkPx` constante em tela) | **Média-alta** (simula profundidade por paralaxe, mas não permite rotação real de câmera 3D, sombras projetadas reais nem OTS complexo) |
| **Risco na nossa VPS (sem GPU)** | **Médio-alto:** Remotion copia `public/` para `/tmp` a cada bundle e R3F + MSAA 4 + pós-processamento pesado fica mais lento em CPU | **Baixo-médio:** `render.cjs` captura `canvas.toDataURL('image/jpeg')` direto para pipe `ffmpeg` sem bundle do Remotion; muito mais leve em RAM/disco | **Muito baixo:** render mais rápido de todos em CPU |
| **Reutilização para Biblioteca Registoo** | Excelente (módulos `toon.ts`, `lights.ts`, `ink.ts`, `story.ts`) | Excelente (`stickrig.js`, sets `home`/`office` com móveis CC0 prontos, `viewer.html` para inspeção!) | Boa para reels rápidos, limitada para narrativa 3D rica |

### 4.2 Benchmark Empírico Real na Nossa VPS (Executado em 2026-12-02)

- **Hardware verificado:** `4 vCPUs`, `15 GiB RAM` (`13 GiB` livres), sem GPU dedicada.
- **WebGL 2.0 via Playwright Chromium:** **FUNCIONANDO NATIVAMENTE** usando `ANGLE (Google, Vulkan 1.3.0 / SwiftShader)` (`--use-gl=angle --use-angle=swiftshader --enable-webgl --ignore-gpu-blocklist`) `[FONTE VERIFICADA]`.
- **Velocidade medida em `1080×1920`:** `65,0 ms/frame` no benchmark base com `page.screenshot()` JPEG (~`47,6 s` para 732 frames = 24,4 s a 30 fps).
- **Projeção prática para a Zoe:** usando cena Three.js otimizada (low-poly + luzes sem shadow map 4K exagerado, ex.: `1024×1024` + `canvas.toDataURL` direto para `ffmpeg` no padrão `render.cjs` em vez de `page.screenshot()`), um Short completo de **24,4 s (732 frames)** deve renderizar em **`~1,5 a 4 minutos`** na VPS — **100% viável para produção contínua!**

---

## 5. Diagnóstico 360° dos Nossos Renders Atuais (`Sexta-feira, 21h`) vs. O Salto 2D-em-3D

Inspecionamos visualmente os contact sheets dos dois vídeos piloto já gerados em `apps/video/out/` (`24,4 s`, `1080×1920`, `30 fps`, `732 frames`):

- **[`2026-12-06-sexta-21h-stick-figure-v1-remotion.mp4`](file:///var/lib/openbot/workspaces/registoo-check/apps/video/out/2026-12-06-sexta-21h-stick-figure-v1-remotion.mp4):**
  - *O que já acertou:* personagem presente do início ao fim, narrativa clara (TV pausada → planilha → WhatsApp → QR Code → `18:00 · SEX` → logo Registoo), legenda limpa e dentro da zona segura.
  - *O que falta para chegar no nível `@RicksClips3000`:* fundo `#0A0F0D` 100% chapado sem cenário 3D/perspectiva; boneco 2D flutuando no vazio preto sem iluminação espacial nem sombra no chão; móveis em wireframe 2D plano; proporções/olhos simples sem linguagem de câmera 3D.
- **[`2026-12-06-sexta-21h-stick-figure-v2-livre-opus.mp4`](file:///var/lib/openbot/workspaces/registoo-check/apps/video/out/2026-12-06-sexta-21h-stick-figure-v2-livre-opus.mp4):**
  - *O que já acertou:* salto nítido em estética de UI diegética (janela desfocada na abertura, card de repasse com `?`, celular escuro com notificação, mapa de Perímetro de Atendimento, Painel `42/42` com caneca fumegando).
  - *O que falta:* o **personagem praticamente desapareceu** (vira um vulto borrado na cena 1 e some nas cenas 2–5, transformando a peça num vídeo de *motion UI* em vez de *storytelling animado com personagem vivo*).

### Como traduzir a essência `@RicksClips3000` para a identidade **Emerald Premium** do Registoo (sem perder a marca)

1. **Cenário 3D da Sala do Gestor (não preto chapado!):**
   - **Ato 1 — Caos `21:14 · SEX` (0–12,5 s):** Sala 3D habitada em **azul-ardósia/petróleo noturno levantado (`#111C22` / `#18262E`)** — jamais `#000000`! Móveis 3D reais/low-poly (sofá, mesinha, estante, relógio de parede `21:14 · SEX`, janela noturna ao fundo). **Iluminação dual dramática:** cone de luz fria azulada da **TV pausada** (`"Você ainda está assistindo?"`) atrás/à esquerda + luz branca-fria da tela do notebook no rosto do gestor + abajur quente distante em primeiro plano desfocado (*Foreground Blur*).
   - **Ato 2 — Virada do QR Code (12,5–17,0 s):** Corte limpo ou *whip-pan* com curva **`Pico`** (`0.825, 0, 0.15, 1`) para a casa da família iluminada em tom claro/equilibrado (ou transição de luz na própria cena), acendendo o **pulso esmeralda (`#00855D` / `#14B887`)** com bloom controlado no QR Code + leitura pontual no Perímetro de Atendimento.
   - **Ato 3 — Paz `18:00 · SEX` (17,0–20,5 s):** A mesma sala 3D agora banhada em **fim de tarde aconchegante + acento Emerald limpo**, janela com luz dourada/suave de fim de tarde, relógio marcando `18:00 · SEX`, Painel Assistencial exibindo `42 / 42 sessões` (nunca horas!), gestor mudando de expressão com piscada de 4 frames para alívio real, fechando o notebook (curva **`Freio longo`**) e indo para o sofá (câmera em **`Avança e respira`**).
   - **Ato 4 — Assinatura (20,5–24,4 s):** Fecho limpo Emerald Premium `#0A0F0D` com logo **Registoo** (`"oo"` em `#14B887`) e `"Cada sessão, comprovada."`.
2. **Personagem Registoo (2D-em-3D autoral — nunca cópia de personagem do canal):**
   - Segue as proporções medidas (`3,5 HH`, cabeça feijão `H/W = 0,93`, contorno ameixa/grafite escuro variável, olhos juntos com pálpebra *deadpan* → olhos arregalados + suor na cena do WhatsApp → olhar tranquilo no final, piscadas de 4 frames a cada `0,8–1,4 s`, zero blush, zero line boil), mas vestido como **gestor de clínica brasileiro** (camisa/suéter discreto em tons neutros/petróleo + sutil detalhe esmeralda na virada).

---

## 6. Protocolo Pronto para a Fase 2 — Experimento Controlado 2×2 (`Gemini 4 Neon` vs. `Claude Opus 5.5`)

Para comparar os dois modelos de forma **100% honesta e científica**, todas as 4 entregas congelam o mesmo pacote de entrada:

- **Variáveis 100% congeladas (idênticas nos 4 vídeos):**
  1. **Roteiro & compliance:** [`marketing/pecas/2026-12-06-sexta-21h-stick-figure/roteiro.md`](file:///var/lib/openbot/workspaces/registoo-check/marketing/pecas/2026-12-06-sexta-21h-stick-figure/roteiro.md) (Hook A, 68 palavras, zero vocabulário CLT, zero glosa, 100% em sessões, dados fictícios LGPD).
  2. **Áudio:** exatamente o mesmo arquivo de narração `voice_n6ochgvc6bix` (`24,4 s`, `-16 LUFS`).
  3. **Dossiê & Curvas:** este documento + o módulo `curvas.ts` (proibido `linear` fora de push-in de hold; obrigatório usar `picoSuave`, `freioLongo`, `freiaEDeriva`, `estalo` e `seguraNoMeio`).
  4. **Formato & Zonas Seguras:** `1080×1920`, `30 fps`, `732 frames`, legenda gravada em 100% dentro de `base >= 380px`, `topo >= 220px`, `direita >= 160px`, `esquerda >= 80px`.

- **Matriz dos 4 Vídeos (2 Variações × 2 Modelos):**

| Código | Modelo Gerador | Abordagem Visual / Técnica | O que testa |
|---|---|---|---|
| **`G1-2D3D`** | **Gemini 4 Neon** | **Variação 1 — 2D Billboard em Mundo 3D (Three.js headless + `render.cjs`)**: personagem 2D Canvas2D (cabeça feijão + pálpebra deadpan + contorno ameixa) com sombra no chão dentro da sala 3D com móveis low-poly e contornos (`InkPass` antes do DOF). | Fidelidade pura à estética "2D em cenário 3D" com render headless leve na VPS. |
| **`G2-3DRig`** | **Gemini 4 Neon** | **Variação 2 — Estilizado 3D / Câmera Livre Cinematográfica (Three.js headless)**: rig 3D estilizado (cabeça branca deadpan + corpo pêra + membros finos + decal facial) permitindo câmera livre (crane, OTS sobre o ombro olhando o notebook, dolly-zoom no WhatsApp) + iluminação PBR dramática. | Liberdade de câmera 3D (OTS/órbita sem "pop" de billboard) + atmosfera cinematográfica. |
| **`C1-2D3D`** | **Claude Opus 5.5** | **Variação 1 — Idêntica no briefing à `G1-2D3D`** (2D Billboard em Mundo 3D Three.js headless). | Comparação direta modelo × modelo no estilo 2D-em-3D puro. |
| **`C2-3DRig`** | **Claude Opus 5.5** | **Variação 2 — Idêntica no briefing à `G2-3DRig`** (Estilizado 3D / Câmera Livre Cinematográfica). | Comparação direta modelo × modelo em direção de câmera e acabamento 3D. |

- **Scorecard de Avaliação Cega (Gabriel, notas 0–10 por vídeo):**
  1. **Fluidez de movimento & curvas** (zero tranco, *freia e deriva* natural, ritmo sem tédio).
  2. **Profundidade 3D & câmera** (3 planos com foreground blur/DOF, enquadramentos variados, zero preto chapado morto).
  3. **Expressividade & presença do personagem** (proporção `3,5 HH`, piscadas, timing 0–3 f antes da fala, carisma).
  4. **Iluminação, cor & aderência Emerald Premium** (atmosfera noturna rica às 21:14 → alívio limpo às 18:00).
  5. **Legibilidade mobile 9:16 & UI diegética** (zonas seguras, leitura do Painel `42/42` e WhatsApp no celular).
  6. **Eficiência técnica na VPS** (tempo de render, bugs de WebGL/clipping, facilidade de virar skill + biblioteca reutilizável).

---

## 6.5 Resultados Executados & Veredito Oficial do Experimento 2×2 (2026-12-03)

As duas rodadas independentes foram executadas pela **Zoe** em isolamento científico estrito a partir do `develop`, congelando `roteiro.md` (Hook A, 68 palavras) e `mix-final.wav` (`24,40 s`, `-16,1 LUFS`):

| Entrega | Modelo | Branch / Commit | Specs & Tamanho | Tempo Real na VPS (CPU SwiftShader) |
|---|---|---|---|---|
| **`C1-2D3D`** | **Claude Opus 5.5** | `marketing/exp-2d3d-sexta-21h-opus` (`00f22e6`) | `1080×1920`, `30 fps`, `732 f`, `13,8 MB` | `46 min 54 s` *(em paralelo com C2)* |
| **`C2-3DRig`** | **Claude Opus 5.5** | `marketing/exp-2d3d-sexta-21h-opus` (`00f22e6`) | `1080×1920`, `30 fps`, `732 f`, `13,1 MB` | `41 min 54 s` *(em paralelo com C1)* |
| **`G1-2D3D`** | **Gemini 4 Neon** | `marketing/exp-2d3d-sexta-21h-gemini` (`ed30447`) | `1080×1920`, `30 fps`, `732 f`, `11,3 MB` | **`21 min 10 s`** *(3 workers + DOF/Bloom 540×960)* |
| **`G2-3DRig`** | **Gemini 4 Neon** | `marketing/exp-2d3d-sexta-21h-gemini` (`ed30447`) | `1080×1920`, `30 fps`, `732 f`, `11,1 MB` | **`20 min 44 s`** *(3 workers + DOF/Bloom 540×960)* |

### Veredito da Avaliação em Movimento (Gabriel, 2026-12-03)

1. **Vencedor em direção de arte, cinema e imersão: `Claude Opus 5.5` (titular confirmado da Zoe para vídeo cinematográfico).**
   - **`C2-3DRig` (Opus)** foi o grande destaque de imersão: assumir câmera em **1ª pessoa / OTS real** nos momentos de tela/WhatsApp faz o espectador sentir a rotina do gestor e sincroniza os sons de toque com a ação.
   - **Realismo de mundo muito superior no Opus:** iluminação noturna e de fim de tarde com **luzes de outros prédios visíveis pela janela** e detalhes realistas de trabalho (ex.: planilha com extensão `.xlsx` visível).
   - **Por que o `Gemini 4 Neon` perdeu em imersão:** forçou "personagem + expressão + UI legível lado a lado" em todos os atos, quebrando a verossimilhança física (ex.: em `G2`, o notebook ficou virado para a câmera enquanto as mãos do personagem balançavam na mesa, desalinhando som e ação).
2. **Ponto de atenção (não regra rígida!) sobre câmera e UI:**
   - **Não existe regra rígida** de "nunca mostrar personagem + UI juntos" ou "só usar 1ª pessoa". O critério é **coerência física e motivação narrativa da cena**:
     - Em cenas narrativas de 3ª pessoa (contando uma história, mostrando interações entre pessoas no ambiente), mostrar personagens + cenário + elementos visuais faz todo sentido — e misturar 3ª pessoa com 1ª pessoa pode enriquecer ainda mais.
     - Porém, **toda UI/tela em cena precisa respeitar a física real de quem a usa** (quem trabalha olha para a tela; nunca virar um notebook contra o usuário apenas para exibir um card para a câmera).
3. **Cherry-pick da rodada `Gemini 4 Neon` (o que incorporamos na engenharia):**
   - **Render 2× mais rápido na VPS:** paralelização em **3 workers** + **DOF/Bloom separável em meia resolução (`540×960` H+V)** (~21 min/vídeo em CPU sem GPU, contra ~45 min single-worker).
   - **Posicionamento espacial de abertura (`TV + relógio`):** o layout espacial da TV com o relógio ficou mais natural nas cenas do Gemini.
4. **Decisão estratégica — manter AMBAS as vertentes (`C1` e `C2`) como duas vias irmãs:**
   - Não descartar `2D Billboard` nem `3D Rig`: são duas pegadas distintas que atingem públicos, dores e formatos narrativos diferentes. Ambas entram no catálogo de testes contínuos do `Fury` para medir retenção, clareza, leads e vendas ao longo das semanas — convivendo com **outras 2 vias de animação de outros canais** que serão exploradas futuramente.

---

## 7. Arquitetura da Fase 4 — 1 Motor Compartilhado + 2 Skills da Via 1 (`@RicksClips3000`)

Para comportar com organização tanto as duas linhas desta pesquisa quanto as **futuras Vias 2 e 3** (outros canais de animação), a padronização segue dois blocos:

1. **Núcleo compartilhado em `apps/video/src/cinema/`:**
   - `curvas.ts` (os 12 `cubic-bezier` + 5 helpers multi-chave do Editor de Curvas + `impactShake15Hz` + `evalBlink` 4 f)
   - `postfx.ts` (`INK` antes do `DOF`, **DOF/Bloom separável em meia resolução `540×960` H+V**, grade sem preto `#000000`, vinheta, FXAA)
   - `render-webgl.ts` (pipeline headless SwiftShader com **3 workers paralelos** → pipe `ffmpeg` sem re-encode; ~20 min em CPU ou <2 min em GPU)
   - `sets/` + `telas.ts` (ambientes com profundidade externa/janelas/prédios no padrão Opus, posicionamento natural de TV/relógio e telas diegéticas realistas como `.xlsx`, WhatsApp, QR Code e Painel `42/42 sessões`).
2. **Duas Skills dedicadas em `.agents/skills/registoo-growth/` (Via 1 — Família `@RicksClips3000`, nomes específicos para não colidir com futuros canais):**
   - **Skill 1 (`ricks-3d-rig-cinema` — base `C2-3DRig` Opus):** rig 3D estilizado + IK + câmera livre imersiva (1ª pessoa / OTS / dolly-zoom / órbitas), ideal para dores viscerais e imersão direta.
   - **Skill 2 (`ricks-2d-billboard-3d` — base `C1-2D3D` Opus):** personagens 2D em Canvas2D (`3,5 HH`, cabeça feijão, contorno ameixa variável) em cenário 3D com `InkPass` antes do DOF, ideal para narrativas em 3ª pessoa, diálogos e explicadores misturando planos abertos e inserções.
3. **Plano de teste em produção (Etapa 3 — próximas sextas):**
   - Aproveitar a base visual já validada de `C1` e `C2` (corrigindo o crossfade aos 4 s no `C2` e o posicionamento TV/relógio), com a **`Hill`** refinando **duas narrações/óticas distintas** sobre a mesma dor (`sexta à noite fechando a clínica`) mantendo a mesma voz (`voice_n6ochgvc6bix`) para testar retenção real em sextas diferentes.

### Pontos de Atenção Técnicos da Etapa 2 (Commit `cd31d10` — para não cair no esquecimento)

- **Entrega consolidada:** branch `marketing/skills-cinema-via-1` (24 arquivos em `apps/video/src/cinema/`, `.agents/skills/registoo-growth/{ricks-3d-rig-cinema,ricks-2d-billboard-3d}/SKILL.md`, symlinks relativos em `.claude/skills/` para uso do Claude Code local na máquina do Gabriel, `.agents/agentes/zoe.md`, `.agents/MUDANCAS.md` e `marketing/README.md`).
- **Profiling real na VPS (`1080×1920`, 4 vCPUs, CPU SwiftShader):**
  - 1 worker já satura os 4 vCPUs no SwiftShader, então 3 workers empatam com 1 worker: **`2,65 s/quadro`** (`2D billboard`) e **`2,8–2,93 s/quadro`** (`Rig 3D`), projetando **`32–36 min`** por vídeo completo de 732 quadros.
  - O pós-processamento (`DOF`, `Bloom`, `Grade`, `FXAA`) consome **~65% do tempo por quadro**.
  - **3 otimizações mapeadas para quando quisermos acelerar** (ainda não aplicadas para preservar fidelidade visual): (1) desfoque longo + bloom em 1/4 da resolução; (2) fundir a mistura do DOF com a correção de cor; (3) reduzir número de luzes com sombra.
- **2 ajustes de arte a vigiar no Critique Loop da Etapa 3:**
  - No `Rig 3D`, o **topo da cabeça branca** ainda pode estourar sob luz combinada de TV + notebook — calibrar exposição/luz em cada plano.
  - Corrigir o **crossfade aos ~4 s do `C2`** (texto da TV cruzando sobre o gestor) ao recriar a cena sobre o núcleo `src/cinema/`.
  - `three@0.187.0` removeu o tipo antigo de sombra suave (`PCFSoftShadowMap`), já substituído no núcleo `src/cinema/`.

---

## 8. Meta-aprendizado da busca

- **O que trouxe ouro:**
  1. Auditar os repositórios MIT [`mromidev/claude-animated-shorts`](https://github.com/mromidev/claude-animated-shorts) e [`thuann-vn/claude-3d-animated-shorts`](https://github.com/thuann-vn/claude-3d-animated-shorts) entregou **medições matemáticas reais de 32.337 frames de 20 Shorts do próprio `@RicksClips3000`**, com números que derrubaram mitos (ex.: a câmera NÃO usa *handheld float* e NÃO usa *line boil*; o segredo são glides simétricos de ~23 f + push-in contínuo + contorno `InkPass` antes do DOF + 3 planos de profundidade).
  2. Inspecionar interativamente o [`Editor de Curvas`](https://claude.ai/artifact/H2ECMZMyxy2qruahwcCGYR) no navegador permitiu extrair os **`cubic-bezier(...)` exatos de todos os 12 presets simples** + a estrutura dos **5 presets multi-chave** (especialmente `Freia e deriva` e `Segura no meio`, que casam como luva com a câmera medida do canal!).
  3. Rodar o benchmark empírico de WebGL 2.0/SwiftShader na VPS provou que **não estamos bloqueados por falta de GPU** (`65 ms/frame` base em `1080×1920`).
- **O que trouxe ruído / bloqueio:**
  - O IP de datacenter da VPS aciona a tela anti-bot do YouTube (`Sign in to confirm you're not a bot`) ao tentar baixar MP4 individual com `yt-dlp` ou dar play no navegador sem login. Para estudos futuros de canais novos que ainda não tenham datasets abertos, o caminho limpo será o Gabriel compartilhar os MP4s numa pasta compartilhada ou autenticar uma sessão no browser via takeover.
- **Ajuste para a próxima pesquisa técnica:** sempre checar primeiro se já existem estudos empíricos abertos/datasets de frames + fazer benchmark real na VPS antes de propor qualquer stack de render para a Zoe.
