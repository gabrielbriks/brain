---
date: 2026-12-07
updated: 2026-12-08
projeto: registoo
type: research
status: in-progress
tags: [registoo, marketing, video, audio, trilha-sonora, lyria, direcao-sonora, referencias]
---

# Direção Sonora e Trilhas de Vídeo no Registoo (Lyria 3.5 — Rodadas 1 a 3)

> **Estado:** `in-progress` — estudo vivo em calibração. Atualizado em **2026-12-08** com a revisão matinal do Gabriel sobre a Rodada 2, a inclusão da referência **V9 (Pixar — O Novo Carro do Mike)** e a encomenda da **Rodada 3** com a Zoe. Nenhuma regra foi gravada ainda no `registoo-check`.

---

## 1. Decisão de direção estratégica (Gabriel, 2026-12-07 / 2026-12-08)

- **Por que estamos fazendo isso:** em vídeos curtos sem rosto (*faceless*) de 20–30 s (Reels, TikTok, Shorts), só a narração deixa os respiros secos. Uma cama musical certa muda retenção e percepção de produto.
- **Trilha sob medida por vídeo (não biblioteca fixa repetida):** o Gabriel descartou repetir 3–4 MP3s fixos em vários vídeos. Como cada peça aborda dores, ritmos e naturezas distintas, o objetivo é fechar um **Guia de Direção Sonora** (receitas de geração no `lyria-3.5` + regras de mixagem/SFX) para gerar uma trilha adequada a cada roteiro dentro de um mesmo DNA de marca.
- **Calibração final precisa ser com vídeo rodando:** ouvir áudio isolado engana — o ajuste fino deve ser avaliado sobre imagem/animação real.

---

## 2. Diagnóstico e triagem das rodadas de teste

### Rodada 1 (`lyria-3-clip-preview`) — Descartada como direção principal
- 3 faixas ~80–100 BPM inspiradas no termo *"Zen Tech"* (felt piano, pad quente, marimba leve) + 1 mix com `livia-desabafo`.
- **Veredito:** orgânico/contemplativo demais ("nada a ver com o Registoo"); faltou toque tecnológico. No playground do Gabriel, o termo `"Zen"` puxou sonoridade japonesa/asiática.

### Rodada 2 (`lyria-3.5` sobre 8 referências Apple Brasil + Notion) — Revisão final (2026-12-08)
No primeiro contato à noite todas pareceram agitadas demais, mas na reescuta descansada pela manhã (**2026-12-08**) o Gabriel fechou a triagem peça a peça:

| Arquivo (`rodada-2/`) | Decisão (2026-12-08) | Leitura e próximo uso |
|---|---|---|
| `01-tensao-seca-virada-tech.mp3` | **DESCARTAR** | Agitada/tensa demais; fora do catálogo. |
| `02-pulso-tech-fluido.mp3` | **MANTER (utilizável)** | Boa pegada para demonstrações leves e ideias específicas de produto. |
| `03-groove-humano-historia.mp3` | **MANTER + VARIAR MAIS SUAVE** | Utilizável como está em peças mais vivas e excelente base para **variações com ritmo mais suave** em ocasiões específicas. |
| `04-caos-para-respiro-tech.mp3` | **MANTER + VARIAR CENÁRIOS** | Utilizável e boa base para **variações adaptadas a outros cenários** (menos tenso na entrada, mantendo clareza sem cara de spa). |

### Rodada 3 (`lyria-3.5`, em andamento — 2026-12-08)
- **Nova vertente — Referência V9 (Pixar):** trilha leve e bem-humorada estilo *light jazz / swing acústico* (bateria com vassourinhas, piano leve, baixo acústico, clarinete/vibrafone) adaptada para o universo moderno do Registoo (sem soar desenho infantil antigo/circo), mirando **animações, novidades e conteúdos de dilemas**.
- **Variações mais suaves dos aprovados:** versão mais cadenciada/suave do `03` (`~90–96 BPM`) e variação mais versátil/leve do `04` (`~86–92 BPM`).

---

## 3. Referências decupadas (Lote 1: Apple Brasil + Notion | Lote 2: Pixar)

Decupagens detalhadas segundo a segundo disponíveis na VPS em:
- `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-8-referencias-apple-notion.md` (V1 a V8)
- `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-v9-pixar.md` (V9)

*(Todas analisadas diretamente nas URLs públicas do YouTube via `gemini-3.8-flash`, `[FONTE VERIFICADA]` nos links abaixo.)*

| # | Vídeo | Canal | URL | Estética real ouvida | BPM | Uso cogitado pelo Gabriel |
|---|---|---|---|---|---|---|
| **V1** | Saúde com iPhone + Apple Watch | Apple Brasil | https://www.youtube.com/watch?v=kXum9iEK02U | Percussão eletrônica seca sincopada → corte seco (`0:19`) → groove limpo | ~120 | Dilemas com caos/atrito *(variação `01` descartada por agito excessivo)* |
| **V2** | App Saúde: vídeo Visão geral | Apple Brasil | https://www.youtube.com/watch?v=4CIo6G5-PmU | Eletrônico orgânico minimalista (*plucks* curtos, *rimshots*, *sub-bass*) | ~116 | Reels leves tipo *"família sem senha QR"* e *"honrar o horário"* |
| **V3** | Apple e a saúde - Nutrição | Apple Brasil | https://www.youtube.com/watch?v=m57xzYfpMDk | Pop acústico/tech minimalista (*upright bass*, *snaps*, *foley* no ritmo) | ~108 | Contrastes de diferenciais / passo a passo deixando a rotina leve |
| **V4** | App Saúde: vídeo Atividade | Apple Brasil | https://www.youtube.com/watch?v=FQU7MQbFBJM | Indie-eletrônico percussivo com guitarra *palm-muted* e *foley* diegético | ~110 | Histórias estruturadas (início-meio-fim, antes × depois do Registoo) |
| **V5** | Apple e a saúde - Atenção Plena | Apple Brasil | https://www.youtube.com/watch?v=OPAl7rwbpfo | Início caótico por SFX → *felt piano* seco + *pad* filtrado + *sub-bass* | ~82–85 | Sair do caos (planilhas/WhatsApp/evoluções) para clareza zen |
| **V6** | Como transformar letra de mão em notas num passe de mágica | Apple Brasil | https://www.youtube.com/watch?v=fXMw0sbs70I | Indie-eletrônico lúdico e seco (*woodblocks*, marimba curta, baixo *staccato*) | ~112 | Tutoriais ágeis e demonstrações de produto |
| **V7** | History of Search | Notion | https://www.youtube.com/watch?v=siOeaIJ-Ldg | Híbrido 3 atos fechando em groove eletrônico minimalista (`0:16–0:27`) + cliques de UI | ~120 (Ato 3) | Contraste histórico/antigo → solução moderna instantânea |
| **V8** | The Search \| Notion: For your life's work | Notion | https://www.youtube.com/watch?v=vO9YGI5Gf4s | Indie funk / soul beat instrumental seco (baixo *flatwound*, guitarra *chops*, bateria seca) | ~110 | Dilemas de rotina, dor × solução e contrastes |
| **V9** | O Novo Carro do Mike (2002) — Curta *Monstros S.A.* | Central Cartoon (Pixar) | https://www.youtube.com/watch?v=yhgjLbUpOqk | Ragtime / Trad Jazz leve (piano *stride*, clarinete, trompete com surdina, tuba, bateria com vassourinhas e *mickey-mousing* nos SFX) | ~112–116 (swing leve) | **Animações, novidades e conteúdos de dilemas** — traduzir leveza/vassourinhas para *modern light swing* sem cair em desenho infantil/circo |

> **Nota factual:** todos os 9 vídeos são 100% instrumentais na trilha de fundo (nos vídeos #7 e #8 do Notion, a pesquisa prévia citava a música cantada *"Notion"* do The Rare Occasions, mas na escuta real ambos usam instrumentais originais).

---

## 4. Achados técnicos validados (Gemini API + `lyria-3.5`)

- **Mesma chave do cofre (`GEMINI_API_KEY`, Paid Tier):** libera `lyria-3.5`, `lyria-3-clip-preview`, `lyria-3-pro-preview` e `lyria-realtime-exp` via `POST https://generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent` com `generationConfig.responseModalities: ["AUDIO","TEXT"]`.
- **Análise de referências do YouTube direto pela URL:** `yt-dlp` na VPS esbarra em bloqueio anti-bot do YouTube, mas enviar links **públicos** do YouTube direto no campo `file_data.file_uri` da Gemini API (`gemini-3.8-flash`) analisa áudio e vídeo sem precisar baixar os arquivos.
- **`lyria-3.5` vs `lyria-3-clip-preview`:** o `lyria-3.5` devolve faixas longas (`~58–89 s`, latência ~18–25 s) mesmo pedindo `30 s`, mas tem salto grande de definição estéreo, grave limpo e musicalidade; recortar no compasso (`~28–30 s`) superou o `lyria-3-clip-preview`.
- **3 armadilhas confirmadas de prompt no `lyria-3.5`:**
  1. **Armadilha `"Zen"` / `"spa"`:** puxam escala oriental/asiática ou clima sonolento.
  2. **Nome de marca trava a geração:** citar `"Apple-like"` ou `"Pixar"` pode retornar resposta vazia (0 tokens); descrever tecnicamente os instrumentos e a produção.
  3. **Efeito "elefante rosa" com voz:** escrever `"no spoken words"` ou `"no audio tags"` induziu fala/tag fantasma em faixas longas. Usar apenas `Strictly instrumental only` e fazer **escuta direta obrigatória** antes de mixar.
- **Pendência legal/operacional antes de publicar com Lyria:** faixas carregam marca d'água inaudível **SynthID**; antes de padronizar em produção comercial, conferir os termos comerciais vigentes do Google AI Studio Paid Tier e registrar a origem em `producao-licencas.md`.

---

## 5. Arquivos de referência na VPS (fora do git)

- Decupagens: `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-8-referencias-apple-notion.md` e `decupagem-v9-pixar.md`
- Rodada 1 (`lyria-3-clip-preview`): `/var/lib/openbot/OpenBot/Shared/teste-lyria/` (`01` a `04`)
- Rodada 2 (`lyria-3.5` — `01` descartado; `02`, `03`, `04` mantidos como base): `/var/lib/openbot/OpenBot/Shared/teste-lyria/rodada-2/` (`01` a `05`)
- Rodada 3 (`lyria-3.5` — Pixar light swing + variações mais suaves de `03` e `04`): `/var/lib/openbot/OpenBot/Shared/teste-lyria/rodada-3/`

---

## 6. Próximos passos (para retomar com EDITH, Fury e Zoe)

1. Avaliar os 3 áudios da **Rodada 3** (Pixar *light swing* moderno + `03` mais suave + variação leve do `04`) junto com eventuais novas referências que o Gabriel garimpar durante a semana.
2. Quando tivermos um corte real de vídeo novo (ex.: **Sex 18/12 — GPS indoor** ou uma animação de teste), testar a trilha escolhida **já montada na imagem com a voz da Lívia e *ducking*** para validar o encaixe real.
3. Só após aprovação audiovisual do Gabriel, formalizar o **Guia de Direção Sonora** por PR no `registoo-check` (atualizando manuais de Fury, Hill, Zoe e `.agents/MUDANCAS.md`).
