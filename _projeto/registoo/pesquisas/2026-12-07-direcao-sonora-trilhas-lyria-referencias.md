---
date: 2026-12-07
updated: 2026-12-08
projeto: registoo
type: research
status: in-progress
tags: [registoo, marketing, video, audio, trilha-sonora, lyria, direcao-sonora, referencias]
---

# Direção Sonora e Trilhas de Vídeo no Registoo (Lyria 3.5 — Rodadas 1 a 3)

> **Estado:** `in-progress` (pausado em áudio isolado). Atualizado em **2026-12-08** com o fechamento da Rodada 3 e a decisão do Gabriel de **cortar novos testes de MP3 solto** e **validar as trilhas já montadas nos próximos vídeos reais em produção**. Nenhuma regra foi gravada ainda no `registoo-check`.

---

## 1. Decisão de direção estratégica (Gabriel, 2026-12-07 / 2026-12-08)

- **Por que estamos fazendo isso:** em vídeos curtos sem rosto (*faceless*) de 20–30 s (Reels, TikTok, Shorts), só a narração deixa os respiros secos. Uma cama musical certa muda retenção e percepção de produto.
- **Trilha sob medida por vídeo (não biblioteca fixa repetida):** o Gabriel descartou repetir 3–4 MP3s fixos em vários vídeos. Como cada peça aborda dores, ritmos e naturezas distintas, o objetivo é fechar um **Guia de Direção Sonora** (receitas de geração no `lyria-3.5` + regras de mixagem/SFX) para gerar uma trilha adequada a cada roteiro dentro de um mesmo DNA de marca.
- **Regra de validação (Gabriel, 2026-12-08):** **CORTAR testes de MP3 isolado no escuro.** Ouvir faixa sozinha engana — o próximo teste será feito **diretamente montado sobre os próximos vídeos reais do Registoo** (com imagem, cortes e voz da Lívia rodando juntos).

---

## 2. Diagnóstico e triagem das 3 rodadas de teste

### Rodada 1 (`lyria-3-clip-preview`) — Descartada
- 3 faixas ~80–100 BPM inspiradas no termo *"Zen Tech"* (felt piano, pad quente, marimba leve) + 1 mix com `livia-desabafo`.
- **Veredito:** orgânico/contemplativo demais ("nada a ver com o Registoo"); faltou toque tecnológico. No playground do Gabriel, `"Zen"` puxou sonoridade japonesa/asiática.

### Rodada 2 (`lyria-3.5` sobre 8 referências Apple Brasil + Notion) — Triagem (2026-12-08)
| Arquivo (`rodada-2/`) | Decisão (2026-12-08) | Leitura e próximo uso |
|---|---|---|
| `01-tensao-seca-virada-tech.mp3` | **DESCARTAR** | Agitada/tensa demais; fora do catálogo. |
| `02-pulso-tech-fluido.mp3` | **MANTER (base de reserva)** | Boa pegada para demonstrações leves e ideias específicas de produto. |
| `03-groove-humano-historia.mp3` | **MANTER (base de reserva)** | Utilizável em peças mais vivas e como ponto de partida para variações mais suaves. |
| `04-caos-para-respiro-tech.mp3` | **MANTER (base de reserva)** | Utilizável como base para variações em outros cenários. |

### Rodada 3 (`lyria-3.5` — Pixar light swing + versões mais suaves) — Fechamento (2026-12-08)
| Arquivo (`rodada-3/`) | Decisão (2026-12-08) | Leitura do Gabriel e diagnóstico |
|---|---|---|
| `01-light-swing-animacao.mp3` | **NÃO ENCAIXOU** | Ficou elegante/comportado demais ("jazz de cafeteria"): ao cortar demais os elementos de humor por medo de soar infantil, perdeu o **calor humano + pitada bem-humorada/cúmplice** da referência da Pixar (*O Novo Carro do Mike*). |
| `02-groove-humano-suave.mp3` | **NÃO VISUALIZADO EM USO** | Qualidade boa, mas em áudio isolado não conectou com nenhuma das animações já produzidas. |
| `03-respiro-tech-leve.mp3` | **CANDIDATO A TESTAR NO VÍDEO** | Única da rodada com chance real de entrar em alguma variação — ainda duvidosa só no áudio isolado; precisa ser testada com imagem e voz rodando. |

### Síntese do aprendizado das 3 rodadas (para o teste com vídeo)
1. **Não esterilizar o humor nas animações de dilema:** quando a cena retrata perrengue real (ex.: GPS travando, senha esquecida, sexta à noite), a trilha precisa de **calor humano e leve cumplicidade bem-humorada** — nem circo/caricato, nem jazz comportado de cafeteria.
2. **Avaliar sempre no corte real (teste em 3 vias):** comparar direto na montagem do próximo vídeo: (a) **calorosa com leve humor de perrengue** (para animações de dilema), (b) **variação limpa na linha da `03-respiro-tech-leve.mp3`** (para clareza/produto) e (c) **trilha gerada 100% sob medida no `lyria-3.5` a partir do roteiro e dos cortes daquele vídeo específico** (em vez de adaptar apenas bases pré-montadas).

---

## 3. Referências decupadas (Lote 1: Apple Brasil + Notion | Lote 2: Pixar)

Decupagens detalhadas segundo a segundo disponíveis na VPS em:
- `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-8-referencias-apple-notion.md` (V1 a V8)
- `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-v9-pixar.md` (V9)

*(Todas analisadas diretamente nas URLs públicas do YouTube via `gemini-3.8-flash`, `[FONTE VERIFICADA]` nos links abaixo.)*

| # | Vídeo | Canal | URL | Estética real ouvida | BPM | Uso cogitado / nota |
|---|---|---|---|---|---|---|
| **V1** | Saúde com iPhone + Apple Watch | Apple Brasil | https://www.youtube.com/watch?v=kXum9iEK02U | Percussão eletrônica seca sincopada → corte seco (`0:19`) → groove limpo | ~120 | Dilemas com atrito *(variação `01` descartada por agito excessivo)* |
| **V2** | App Saúde: vídeo Visão geral | Apple Brasil | https://www.youtube.com/watch?v=4CIo6G5-PmU | Eletrônico orgânico minimalista (*plucks* curtos, *rimshots*, *sub-bass*) | ~116 | Reels leves tipo *"família sem senha QR"* e *"honrar o horário"* |
| **V3** | Apple e a saúde - Nutrição | Apple Brasil | https://www.youtube.com/watch?v=m57xzYfpMDk | Pop acústico/tech minimalista (*upright bass*, *snaps*, *foley* no ritmo) | ~108 | Contrastes de diferenciais / passo a passo deixando a rotina leve |
| **V4** | App Saúde: vídeo Atividade | Apple Brasil | https://www.youtube.com/watch?v=FQU7MQbFBJM | Indie-eletrônico percussivo com guitarra *palm-muted* e *foley* diegético | ~110 | Histórias estruturadas (início-meio-fim, antes × depois do Registoo) |
| **V5** | Apple e a saúde - Atenção Plena | Apple Brasil | https://www.youtube.com/watch?v=OPAl7rwbpfo | Início caótico por SFX → *felt piano* seco + *pad* filtrado + *sub-bass* | ~82–85 | Sair do caos (planilhas/WhatsApp/evoluções) para clareza zen |
| **V6** | Como transformar letra de mão em notas num passe de mágica | Apple Brasil | https://www.youtube.com/watch?v=fXMw0sbs70I | Indie-eletrônico lúdico e seco (*woodblocks*, marimba curta, baixo *staccato*) | ~112 | Tutoriais ágeis e demonstrações de produto |
| **V7** | History of Search | Notion | https://www.youtube.com/watch?v=siOeaIJ-Ldg | Híbrido 3 atos fechando em groove eletrônico minimalista (`0:16–0:27`) + cliques de UI | ~120 (Ato 3) | Contraste histórico/antigo → solução moderna instantânea |
| **V8** | The Search \| Notion: For your life's work | Notion | https://www.youtube.com/watch?v=vO9YGI5Gf4s | Indie funk / soul beat instrumental seco (baixo *flatwound*, guitarra *chops*, bateria seca) | ~110 | Dilemas de rotina, dor × solução e contrastes |
| **V9** | O Novo Carro do Mike (2002) — Curta *Monstros S.A.* | Central Cartoon (Pixar) | https://www.youtube.com/watch?v=yhgjLbUpOqk | Ragtime / Trad Jazz leve (piano *stride*, clarinete, trompete com surdina, tuba, bateria com vassourinhas e *mickey-mousing* nos SFX) | ~112–116 (swing leve) | **Animações, novidades e dilemas** — referência de **calor humano + leve humor** (a `01` da Rodada 3 ficou séria/elegante demais; resgatar o tempero bem-humorado no teste com vídeo) |

> **Nota factual:** todos os 9 vídeos são 100% instrumentais na trilha de fundo (nos vídeos #7 e #8 do Notion, a pesquisa prévia citava a música cantada *"Notion"* do The Rare Occasions, mas na escuta real ambos usam instrumentais originais).

---

## 4. Achados técnicos validados (Gemini API + `lyria-3.5`)

- **Mesma chave do cofre (`GEMINI_API_KEY`, Paid Tier):** libera `lyria-3.5`, `lyria-3-clip-preview`, `lyria-3-pro-preview` e `lyria-realtime-exp` via `POST https://generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent` com `generationConfig.responseModalities: ["AUDIO","TEXT"]`.
- **Análise de referências do YouTube direto pela URL:** `yt-dlp` na VPS esbarra em bloqueio anti-bot do YouTube, mas enviar links **públicos** do YouTube direto no campo `file_data.file_uri` da Gemini API (`gemini-3.8-flash`) analisa áudio e vídeo sem precisar baixar os arquivos.
- **`lyria-3.5` vs `lyria-3-clip-preview`:** `lyria-3.5` tem salto grande de definição estéreo, grave limpo e musicalidade. Incluir `"Short 30-second"` segura a faixa bruta em ~60 s (~20 s de geração); omitir gera faixas de 2–3 min (~35–40 s) com ótimos trechos e finais acústicos naturais para recortar no compasso.
- **4 armadilhas confirmadas de prompt no `lyria-3.5` (guardar para o futuro Guia de Direção Sonora):**
  1. **Armadilha `"Zen"` / `"spa"`:** puxam escala oriental/asiática ou clima sonolento.
  2. **Nome de marca trava a geração:** citar `"Apple-like"` ou `"Pixar"` pode retornar resposta vazia (0 tokens); descrever tecnicamente os instrumentos e a produção.
  3. **Efeito "elefante rosa" com voz:** escrever `"no spoken words"` ou `"no audio tags"` induziu fala/tag fantasma em faixas longas. Usar apenas `Strictly instrumental only` e fazer **escuta direta obrigatória** antes de mixar.
  4. **Evitar a palavra `pop` em instrumentais:** `"pop-electronic"` puxou vocais `"oh-oh"` nos primeiros 12 s; usar **`underscore`** eliminou 100% dos vocais.
- **Pendência legal/operacional antes de publicar com Lyria:** faixas carregam marca d'água inaudível **SynthID**; antes de publicar vídeo comercial com trilha gerada, conferir os termos comerciais vigentes do Google AI Studio Paid Tier e registrar a origem em `producao-licencas.md`.

---

## 5. Arquivos de referência na VPS (fora do git)

- Decupagens: `/var/lib/openbot/OpenBot/Shared/teste-lyria/decupagem-8-referencias-apple-notion.md` e `decupagem-v9-pixar.md`
- Rodada 1 (`lyria-3-clip-preview` — descartada): `/var/lib/openbot/OpenBot/Shared/teste-lyria/` (`01` a `04`)
- Rodada 2 (`lyria-3.5` — `01` descartado; `02`, `03`, `04` em reserva): `/var/lib/openbot/OpenBot/Shared/teste-lyria/rodada-2/` (`01` a `05`)
- Rodada 3 (`lyria-3.5` — `03` candidato a testar em vídeo; `01` e `02` não encaixaram isolados): `/var/lib/openbot/OpenBot/Shared/teste-lyria/rodada-3/` (`01` a `03`)

---

## 6. Próximos passos (quando entrar a produção dos próximos vídeos)

1. **Não gerar mais MP3 isolado.**
2. **Na produção dos próximos vídeos** (ex.: **Sex 18/12 — "Dentro da casa do paciente e o app diz que você não está lá"** e o próximo vídeo da fila), assim que a Zoe tiver o corte visual + narração da Lívia prontos, testar **3 vias de trilha já montadas na cena**: (a) linha **calorosa + leve humor de perrengue** com timing junto aos cortes/SFX, (b) variação limpa da **`03-respiro-tech-leve.mp3`** e (c) **trilha gerada 100% sob medida no `lyria-3.5` para aquele roteiro/corte específico** — somando também eventuais referências novas que o Gabriel garimpar na semana (com apoio da EDITH, se quiser).
3. Conferir termos comerciais do Lyria no Paid Tier antes da 1ª publicação com trilha gerada.
4. Só após aprovação audiovisual do Gabriel no vídeo real, formalizar o **Guia de Direção Sonora** por PR no `registoo-check` (atualizando manuais de Fury, Hill, Zoe e `.agents/MUDANCAS.md`).
