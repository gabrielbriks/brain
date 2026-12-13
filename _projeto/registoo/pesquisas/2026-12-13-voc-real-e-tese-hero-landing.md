---
date: 2026-12-13
projeto: registoo
type: research
status: open
priority: high
tags: [registoo, landing-page, voc, copywriting, cro, fury, edith]
---

# Pacote de Voz Real do Cliente (VoC Fase 1) e Tese Dominante do Hero — Landing Page Registoo

- **Data:** `2026-12-13`
- **Autoria conjunta:** EDITH (curadoria de evidências e travas) + Fury (priorização estratégica por dobra e tese de Hero)
- **Finalidade:** Destravar imediatamente a Etapa 1 ("Voz real do cliente") do fluxo de reconstrução da landing page no Claude Code local, **sem inventar falas atribuídas às 2 clínicas parceiras** e sem esperar resposta delas no domingo. Depoimentos nominais das 2 clínicas entram como **Fase 2**, sem bloquear a nova LP hoje.

> **Travas obrigatórias (`.agents/product-marketing.md`):** zero nome de concorrente na copy pública; vocabulário 100% assistencial (nunca controle de ponto/jornada/RH); sem promessa jurídica absoluta nem garantia de glosa; não prometer recurso em backlog ou alpha (Programas ABA fica fora da promessa ativa; checar com o Gabriel se rascunho automático local da evolução já existe antes de mencionar).

---

## 1. Top 10 Evidências de Voz Real (VoC) por Persona e Dobra da LP

### Dono / Gestor de Clínica (Decisor)
1. **Atrito comercial e preço escondido** `[FONTE VERIFICADA — review App Store ABA, jul/2026 + FAQ mercado ABA, dez/2026]`
   - *"Só quero saber valores e usar o aplicativo, não fazer uma entrevista de 30 minutos com alguém pra usar."*
   - Mercado travando em *"3 dias de acesso completo"* + *"fidelidade de 12 meses com multa de 50%"*.
   - **Dobra:** Microcopy sob o CTA do Hero + Oferta/Planos (*"Preço aberto · 30 dias grátis sem cartão, sem reunião comercial e sem fidelidade"*).
2. **Risco trabalhista oculto no jeito errado de provar** `[FONTE VERIFICADA — site mercado home care, dez/2026 + pesquisa jurídica 2026-11-15]`
   - Sistemas de home care chamando a tela principal de *"Conferência de Ponto"* e *"Mapa Operacional ao vivo"*, somado à história real de origem (*"O Registoo existe porque uma clínica quase virou réu pelo jeito errado de provar atendimento"*).
   - **Dobra:** Dores (Agitação) + Diferenciação + FAQ #1.
3. **Equipe travada sem conseguir registrar** `[FONTE VERIFICADA — review Google Play home care, jan/2026]`
   - *"todos os dias tranca em alguma coisa diferente e os profissionais não conseguem registrar."*
   - **Dobra:** Dores + Como Funciona (1 toque no QR Code) + Objeção de adoção.
4. **Fechamento do mês por sessão e auditoria/reembolso** `[OPERAÇÃO REAL — sócia/clínica, nov–dez/2026]`
   - Fechar repasse justo **por atendimento realizado** (previsto vs. realizado) sem cruzar planilha e WhatsApp, e entregar folha de sessões/assinaturas com prova de local/horário para reembolsos e auditorias mais rígidas de convênios (até token por sessão), sem criar evidência de vínculo.
   - **Dobra:** Hero (resultado concreto) + Dobra do Painel Assistencial & Fechamento do Mês (tela real).

### Profissional / Terapeuta em Campo (Usuário & Vetor de Indicação)
5. **GPS indoor falhando na casa do paciente** `[FONTE VERIFICADA — review Google Play home care, nov/2023]`
   - *"A gente dentro da casa do paciente e o app fala que não estamos no local."*
   - **Dobra:** Como Funciona (QR Code físico com a família + Perímetro de Atendimento).
6. **App travando no celular e jogando evolução para fora do horário** `[FONTE VERIFICADA — reviews App Store home care, ago/2024 e nov/2021]`
   - *"O app trava e não tem como evoluir pelo celular. Isso é horrível pois gera trabalho depois do horário finalizado os atendimentos."*
   - *"Você está evoluindo e do nada ele fecha. Tudo que foi digitado é perdido!"*
   - **Dobra:** Dobra de Evolução Clínica / Benefício para o Terapeuta (evolução leve escrita na hora no celular, sem levar trabalho pro fim de semana).
7. **Atualização pesada no 4G lento na rua** `[FONTE VERIFICADA — reviews Google Play home care, mai–jun/2026]`
   - *"sempre tem uma atualização que prejudica nos atendimentos. Pois estamos na rua e dados móveis é lento."*
   - *"home care não dá para perder tempo: chegou, observou com o paciente ou responsável e iniciar o atendimento."*
   - **Dobra:** Como Funciona / Prova de Produto (PWA leve direto na tela inicial, sem loja de apps e sem atualização pesada na rua).
8. **Privacidade e medo de ferramenta invasiva** `[FONTE VERIFICADA — review App Store ABA, jun/2026]`
   - *"A IA gravou conversas pessoais minhas sem ter sido ativada..."* (além do receio de rastreamento GPS contínuo).
   - **Dobra:** Bloco de Confiança / Privacidade & LGPD ("O que o Registoo NÃO faz: zero áudio, zero rastreio contínuo, local lido só no instante do QR Code").

### Autônomo PJ (10–20 pacientes, sem equipe)
9. **Google Agenda/WhatsApp sem querer pagar sistema inchado de clínica** `[OPERAÇÃO REAL — sócia/produto, dez/2026]`
   - Fono, TO, fisio ou psicóloga que atende sozinha precisa comprovar sessões e registrar evoluções ilimitadas sem pagar estrutura de clínica grande.
   - **Dobra:** Seção "Para quem é" (trilha Autônomo PJ) + Card Basic (`< R$ 3/dia`, histórico e evolução ilimitados).

### Família / Responsável (Guardiã do QR Code)
10. **Fricção zero para quem já carrega a sobrecarga do cuidado** `[FONTE VERIFICADA — reviews App Store/Google Play ABA, 2024]`
    - *"gera stress e trabalho extra para famílias que já têm que lidar com as dificuldades do autismo."*
    - *"tenho que cadastrar um e-mail diferente para cada paciente."*
    - **Dobra:** Como Funciona ("Para a família: zero app, zero senha — dois filhos = dois QR Codes") + FAQ.

*(Bônus para Oferta/Confiança: `"Estou 2 dias tentando sanar dúvidas... Não adianta respostas automatizadas de WhatsApp"` `[FONTE VERIFICADA — set/2026]` -> ancora suporte humano direto com quem constrói.)*

---

## 2. Top 5 Objeções Reais e Contra-argumentos de Conversão

1. **"Isso parece app de ponto / vai gerar risco trabalhista com PJs (ou a equipe vai achar que é vigilância)."**
   - O Registoo registra **a sessão do paciente**, nunca a jornada do profissional. Não grava áudio, não faz rastreio contínuo e não cobra horário de chegada: a localização é capturada uma única vez, no instante da leitura do QR Code com a família. A prova protege a clínica em auditorias e protege o trabalho do terapeuta se alguém contestar.
2. **"Minha equipe já sofre com app que trava na rua — eles não vão usar mais um sistema."**
   - Não exige loja de apps nem atualização pesada no 4G. Abre leve direto da tela inicial, inicia e finaliza a sessão com 1 toque no QR Code e deixa escrever a evolução ali mesmo no celular enquanto o atendimento está fresco. A maioria das equipes opera no próprio dia. *(Nota EDITH: só citar "rascunho automático local no aparelho" se o Gabriel confirmar que já está em produção; no `dores-e-subdores.md` ainda consta como backlog.)*
3. **"Já pago prontuário eletrônico — não quero migrar tudo nem duplicar trabalho."**
   - Encaixe direto, sem migração. Seu prontuário organiza o histórico clínico; o Registoo resolve o que ele não comprova: prova da sessão no local, evolução feita na hora e fechamento do mês (previsto vs. realizado) sem planilha nem `"cheguei"` no WhatsApp.
4. **"A família já está sobrecarregada — vai rejeitar baixar app ou criar senha por filho."**
   - A família não baixa app, não cria senha e não cadastra nada. Só guarda o QR Code do paciente (dois filhos = dois QR Codes, zero login).
5. **"Todo sistema de saúde esconde preço, força reunião de 30 min, dá 3 dias de teste e amarra em fidelidade de 12 meses (com suporte de robô)."**
   - Preço aberto na página, sem call obrigatória e sem cartão. São 30 dias grátis completos (um ciclo inteiro de fechamento do mês), histórico e evolução ilimitados em todos os planos, cancelamento sem multa nem fidelidade e suporte direto com quem constrói.

---

## 3. Tese Dominante Recomendada para o Hero (Teste dos 5 Segundos — FletchPMM)

A pergunta retórica atual (*"Sua clínica sabe que o atendimento aconteceu. Mas consegue provar?"*) funciona melhor descendo para a **Dobra 2 (Dores)**. Para o Hero passar no teste dos 5 segundos, a proposta base para rodar no `marketing-council` + `copywriting` é:

- **Eyebrow (chama o decisor de cara):** `Para clínicas ABA, multidisciplinares, home care e autônomos PJ`
- **H1 Principal (clareza máxima em 5s):** `Comprove cada atendimento com QR Code, evolua na hora e feche o mês sem planilha.`
- **H1 Alternativo (mais visceral / dor imediata para testar no council):** `Chega de "cheguei" no WhatsApp e planilha sexta à noite. Comprove cada sessão e feche o mês em minutos.`
- **Subtítulo (mecanismo + trava jurídica + zero migração):** `Plataforma de registro assistencial que comprova a sessão no QR Code da família, registra a evolução clínica no celular e entrega o fechamento do mês pronto — sem app de loja, sem vigiar sua equipe e sem migrar seu prontuário.`
- **CTA único dominante acima da dobra:** `Testar grátis por 30 dias`
- **Microcopy sob o CTA:** `Preço aberto · Sem cartão · Sem reunião comercial · Sem fidelidade`
- **Visual protagonista:** captura real combinada do fluxo QR Code + Painel Assistencial (Previsto vs. Realizado / Fechamento do mês), sem badges decorativos competindo com a tela.

---

## 4. Blocos Prontos para Preencher `.agents/product-marketing.md` (Fase 1)

### A) Substituir `[PREENCHER]` em `## Linguagem do cliente` (linhas 232–233)
```markdown
- **Como descrevem o problema (literal — Fase 1, antes dos depoimentos nominais das 2 clínicas parceiras):**
  - *Gestor — adoção e comercial* `[FONTE VERIFICADA — VoC mercado, marketing/dores-e-subdores.md]`:
    - "todos os dias tranca em alguma coisa diferente e os profissionais não conseguem registrar."
    - "Só quero saber valores e usar o aplicativo, não fazer uma entrevista de 30 minutos com alguém pra usar."
    - Contratos do nicho travando em 3 dias de teste + fidelidade de 12 meses com multa de 50%; sistemas de home care chamando a tela principal de "Conferência de Ponto".
  - *Gestor — fechamento e auditoria* `[OPERAÇÃO REAL — sócia/produto, nov–dez/2026]`:
    - Fechar repasse justo por sessão realizada (previsto vs. realizado) sem cruzar planilha e WhatsApp, sem gerar evidência de vínculo empregatício.
    - Responder a auditorias e pedidos de reembolso mais rígidos de planos de saúde com comprovação de sessão e folha de assinaturas.
  - *Autônomo PJ (10–20 pacientes)* `[OPERAÇÃO REAL — sócia/produto, dez/2026]`:
    - Controlar agenda e sessões no Google Agenda/WhatsApp por não querer pagar nem operar um sistema pesado feito para clínica grande, precisando de registro de sessão + evolução ilimitada.
  - *Profissional / Terapeuta em campo* `[FONTE VERIFICADA — VoC mercado, marketing/dores-e-subdores.md]`:
    - "A gente dentro da casa do paciente e o app fala que não estamos no local."
    - "O app trava e não tem como evoluir pelo celular. Isso é horrível pois gera trabalho depois do horário finalizado os atendimentos." / "Você está evoluindo e do nada ele fecha. Tudo que foi digitado é perdido!"
    - "sempre tem uma atualização que prejudica nos atendimentos. Pois estamos na rua e dados móveis é lento."
    - "home care não dá para perder tempo: chegou, observou com o paciente ou responsável e iniciar o atendimento."
    - "A IA gravou conversas pessoais minhas sem ter sido ativada..." / "Estou 2 dias tentando sanar dúvidas... Não adianta respostas automatizadas de WhatsApp."
  - *Família / Responsável* `[FONTE VERIFICADA — VoC mercado, marketing/dores-e-subdores.md]`:
    - "gera stress e trabalho extra para famílias que já têm que lidar com as dificuldades do autismo." / "tenho que cadastrar um e-mail diferente para cada paciente."
  - *(Fase 2 — a coletar sem bloquear a LP atual: falas literais e autorizadas das 2 clínicas parceiras após retorno ao Gabriel.)*
```

### B) Substituir `[PREENCHER]` em `## Objeções` (linha 221)
```markdown
| "Vou ter que fazer reunião de 30 min, testar em 3 dias ou assinar fidelidade de 12 meses?" `[FONTE VERIFICADA — VoC mercado]` | Não. Preço aberto na página, 30 dias grátis sem cartão nem reunião, e cancelamento livre sem multa ou fidelidade. |
| "O app vai travar no 4G lento ou o GPS vai dizer que não estou na casa do paciente?" `[FONTE VERIFICADA — VoC mercado]` | Abre leve direto da tela inicial (sem loja nem atualização pesada na rua), usa o QR Code físico da família como âncora e permite registrar a evolução ali mesmo no celular. |
| "Vou ficar preso em robô de WhatsApp quando precisar de ajuda?" `[FONTE VERIFICADA — VoC mercado]` | Não. Quem responde o suporte é quem constrói o produto. |
| "Atendo sozinho (autônomo PJ) — isso não é grande e caro demais pra mim?" `[OPERAÇÃO REAL — sócia/produto]` | O plano Basic atende o autônomo com histórico e evolução ilimitados, sem pagar estrutura de clínica grande. |
```

### C) Destravar os outros 2 `[PREENCHER]` (linhas 136 e 297)
- **Anti-persona (linha 136):** acrescentar `Clínica que busca faturamento TISS completo ou substituição integral do prontuário atual; quem busca monitoramento contínuo por GPS ou gravação automática de sessão por IA.` `[OPERAÇÃO REAL — produto]`
- **Provas (linha 297):** `nenhum depoimento nominal público ainda (coleta com as 2 clínicas parceiras prevista para a Fase 2; nunca inventar). Na Fase 1, a página converte com prova de produto (telas reais do QR Code, evolução e Fechamento do mês), história de origem real, transparência de preço e reversão de risco (30 dias grátis sem cartão).`
