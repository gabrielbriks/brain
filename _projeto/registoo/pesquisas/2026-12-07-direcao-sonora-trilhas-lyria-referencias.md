---
date: 2026-12-07
projeto: registoo
type: research
status: in-progress
tags: [registoo, marketing, video, audio, trilha-sonora, lyria, direcao-sonora, referencias]
---

# Direção Sonora e Trilhas de Vídeo no Registoo (Lyria 3.5 — Rodadas 1 e 2)

> **Estado:** `in-progress` — estudo pausado aguardando nova leva de referências menos agitadas que o Gabriel vai pesquisar ao longo da semana (retomar com **EDITH** ou **Fury**). Nenhuma regra foi gravada ainda no `registoo-check`.

---

## 1. Decisão de direção estratégica (Gabriel, 2026-12-07)

- **Por que estamos fazendo isso:** em vídeos curtos sem rosto (*faceless*) de 20–30 s (Reels, TikTok, Shorts), só a narração deixa os respiros secos. Uma cama musical certa muda retenção e percepção de produto.
- **Trilha sob medida por vídeo (não biblioteca fixa repetida):** o Gabriel descartou repetir 3–4 MP3s fixos em vários vídeos. Como cada peça aborda dores, ritmos e naturezas distintas, o objetivo é fechar um **Guia de Direção Sonora** (receitas de geração no `lyria-3.5` + regras de mixagem/SFX) para gerar uma trilha adequada a cada roteiro dentro de um mesmo DNA de marca.
- **Calibração final precisa ser com vídeo rodando:** ouvir áudio isolado engana. O ajuste fino dos próximos testes deve ser avaliado com imagem/edição real (não só MP3 solto).

---

## 2. Diagnóstico das duas rodadas de teste

| Rodada | Modelo | O que foi testado | Veredito do Gabriel |
|---|---|---|---|
| **Rodada 1** | `lyria-3-clip-preview` | 3 faixas ~80–100 BPM inspiradas no termo *"Zen Tech"* (felt piano, pad quente, marimba leve) + 1 mix com `livia-desabafo` | **Orgânico/contemplativo demais ("nada a ver com o Registoo").** Faltou o toque tecnológico. No playground do Gabriel, o termo `"Zen"` puxou sonoridade japonesa/asiática. |
| **Rodada 2** | `lyria-3.5` | 4 arquétipos baseados na decupagem de 8 vídeos da Apple Brasil + Notion (`108–120 BPM` em 3 deles; `84 BPM` no 4º) + 1 mix A/B com `livia-desabafo` e micro-SFX na virada | **Ótima qualidade técnica, mas todas agitadas demais para o Registoo.** Os vídeos escolhidos como base (comerciais publicitários de cortes rápidos) puxaram energia pesada demais para o ritmo real das nossas peças. |

### Hipótese para a Rodada 3 (ponto a encontrar na próxima pesquisa)
O ponto ideal do Registoo provavelmente mora no **meio-termo entre a Rodada 1 e a Rodada 2**:
- **Limpo, contemporâneo e tecnológico** (notas secas, *short decay*, sem reverb pastoso de spa, sem escala oriental, sem cara de banco corporativo);
- **Mas com pulso mais contido e respirável** (menos frenético que comerciais de corte rápido de `112–120 BPM` — testar referências reais de vídeos mais calmos de produto/saúde/SaaS, possivelmente na zona de `85–102 BPM` ou arranjos mais esparsos);
- **Sempre testado acoplado a um vídeo real** antes de aprovar o padrão.

---

## 3. Referências já decupadas (Lote 1 — Apple Brasil + Notion)

Decupagem completa segundo a segundo (instrumentação, BPM, SFX e tags) disponível na VPS em `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-8-referencias-apple-notion.md` (análise feita via `gemini-3.8-flash` direto nas URLs públicas do YouTube, `[FONTE VERIFICADA]` nos links abaixo).

| # | Vídeo | Canal | URL | Estética real ouvida | BPM | Uso cogitado pelo Gabriel |
|---|---|---|---|---|---|---|
| **V1** | Saúde com iPhone + Apple Watch | Apple Brasil | https://www.youtube.com/watch?v=kXum9iEK02U | Percussão eletrônica seca sincopada → corte seco (`0:19`) → groove limpo | ~120 | Dilemas com caos/atrito (app travando, recuperar senha, sexta 21h) |
| **V2** | App Saúde: vídeo Visão geral | Apple Brasil | https://www.youtube.com/watch?v=4CIo6G5-PmU | Eletrônico orgânico minimalista (*plucks* curtos, *rimshots*, *sub-bass*) | ~116 | Reels leves tipo *"família sem senha QR"* e *"honrar o horário"* |
| **V3** | Apple e a saúde - Nutrição | Apple Brasil | https://www.youtube.com/watch?v=m57xzYfpMDk | Pop acústico/tech minimalista (*upright bass*, *snaps*, *foley* no ritmo) | ~108 | Contrastes de diferenciais / passo a passo deixando a rotina leve |
| **V4** | App Saúde: vídeo Atividade | Apple Brasil | https://www.youtube.com/watch?v=FQU7MQbFBJM | Indie-eletrônico percussivo com guitarra *palm-muted* e *foley* diegético | ~110 | Histórias estruturadas (início-meio-fim, antes × depois do Registoo) |
| **V5** | Apple e a saúde - Atenção Plena | Apple Brasil | https://www.youtube.com/watch?v=OPAl7rwbpfo | Início caótico por SFX → *felt piano* seco + *pad* filtrado + *sub-bass* | ~82–85 | Sair do caos (planilhas/WhatsApp/evoluções) para clareza zen |
| **V6** | Como transformar letra de mão em notas num passe de mágica | Apple Brasil | https://www.youtube.com/watch?v=fXMw0sbs70I | Indie-eletrônico lúdico e seco (*woodblocks*, marimba curta, baixo *staccato*) | ~112 | Tutoriais ágeis e demonstrações de produto |
| **V7** | History of Search | Notion | https://www.youtube.com/watch?v=siOeaIJ-Ldg | Híbrido 3 atos fechando em groove eletrônico minimalista (`0:16–0:27`) + cliques de UI | ~120 (Ato 3) | Contraste histórico/antigo → solução moderna instantânea |
| **V8** | The Search \| Notion: For your life's work | Notion | https://www.youtube.com/watch?v=vO9YGI5Gf4s | Indie funk / soul beat instrumental seco (baixo *flatwound*, guitarra *chops*, bateria seca) | ~110 | Dilemas de rotina, dor × solução e contrastes |

> **Nota factual:** todos os 8 vídeos são 100% instrumentais na faixa de fundo (nos vídeos #7 e #8 do Notion, o texto de pesquisa prévia citava a música cantada *"Notion"* do The Rare Occasions, mas na escuta real ambos usam instrumentais originais).

---

## 4. Achados técnicos validados (Gemini API + `lyria-3.5`)

- **Mesma chave do cofre (`GEMINI_API_KEY`, Paid Tier):** não precisa de chave nova. Libera `lyria-3.5`, `lyria-3-clip-preview`, `lyria-3-pro-preview` e `lyria-realtime-exp` via `POST https://generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent` com `generationConfig.responseModalities: ["AUDIO","TEXT"]`.
- **Análise de referências do YouTube direto pela URL:** `yt-dlp` na VPS esbarra em bloqueio anti-bot do YouTube, mas enviar links **públicos** do YouTube direto no campo `file_data.file_uri` da Gemini API (`gemini-3.8-flash`) analisa áudio e vídeo com precisão sem precisar baixar os arquivos.
- **`lyria-3.5` vs `lyria-3-clip-preview`:** o `lyria-3.5` devolve faixas mais longas (`~58–89 s`, latência ~18–25 s) mesmo quando o prompt pede `30 s`, mas tem salto grande de qualidade estéreo, definição de grave e musicalidade. Recortar no compasso (`~28–30 s`) superou o `lyria-3-clip-preview`.
- **3 armadilhas confirmadas de prompt no `lyria-3.5` (guardar para o futuro Guia de Direção Sonora):**
  1. **Armadilha `"Zen"` / `"spa"`:** palavras como `Zen`, `spa`, `relaxing`, `meditation` puxam escala oriental/asiática ou clima sonolento.
  2. **Nome de marca trava a geração:** citar `"Apple-like"` fez uma chamada retornar vazia (0 tokens); descrever tecnicamente (`near-zero reverb`, `short decay`, `crisp transients`, `modern studio precision`) destravou na hora.
  3. **Efeito "elefante rosa" com voz:** escrever `"no spoken words"` ou `"no audio tags"` fez o `lyria-3.5` alucinar tags/falas fantasmas em trechos de faixas longas. Usar apenas `Strictly instrumental only` (sem citar palavras de fala) e manter **escuta direta obrigatória** antes de mixar.
- **Pendência legal/operacional antes de publicar com Lyria:** todas as faixas carregam marca d'água inaudível **SynthID**; antes de padronizar em produção comercial, conferir os termos comerciais vigentes do Google AI Studio Paid Tier para o Lyria e registrar a origem em `producao-licencas.md` de cada peça.

---

## 5. Arquivos de referência na VPS (fora do git)

- Decupagem detalhada dos 8 vídeos: `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-8-referencias-apple-notion.md`
- Áudios Rodada 1 (`lyria-3-clip-preview` — orgânicos/contemplativos): `/var/lib/openbot/OpenBot/Shared/teste-lyria/` (`01` a `04`)
- Áudios Rodada 2 (`lyria-3.5` — Apple + Notion, mais agitados): `/var/lib/openbot/OpenBot/Shared/teste-lyria/rodada-2/` (`01` a `05`)

---

## 6. Como retomar (checklist para EDITH, Fury e Zoe)

1. **Gabriel** traz (ou pesquisa junto com a **EDITH**) uma nova leva de referências de vídeos com ritmo mais calmo, limpo e tecnológico — sem agito publicitário frenético e sem clima de meditação/spa.
2. **EDITH / Fury** decupam o novo lote via Gemini API (links públicos do YouTube bastam) e identificam o andamento, a densidade de instrumentos e os momentos de respiro que casam com os formatos reais do Registoo (Reels leves, animações de dor/alívio e demonstrações).
3. **Zoe** gera 2–3 testes no `lyria-3.5` **já aplicados sobre um corte real de vídeo do Registoo** (com narração da Lívia e *ducking*) para avaliação audiovisual, não só em MP3 isolado.
4. Só depois da aprovação do Gabriel sobre o resultado no vídeo, formalizar o **Guia de Direção Sonora** por PR no `registoo-check` (atualizando manuais de Fury, Hill, Zoe e `.agents/MUDANCAS.md`).
