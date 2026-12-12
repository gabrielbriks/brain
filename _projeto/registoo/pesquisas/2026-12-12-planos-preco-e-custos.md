---
date: 2026-12-12
projeto: registoo
type: research
status: done
priority: high
tags: [registoo, pesquisa, precificacao, planos, programas-aba, custos, stripe, gateways, reforma-tributaria, plan-054]
---

# Pesquisa de Planos, Preço, Empacotamento e Custos do Registoo (`plan-054`, F6)

- **Data da pesquisa e leitura das páginas oficiais:** `2026-12-12`
- **Pesquisadora:** EDITH (varredura primária em páginas oficiais, documentação regulatória e vitrine ao vivo do Registoo)
- **Escopo:** Auditoria da vitrine atual (`https://registoo.com.br`), avaliação crítica da retirada das cotas de evolução e histórico (`plan-054`), e Blocos **A** (Programas ABA e Coletas), **B** (Grade de Planos e Capacidades), **C** (Alavancas do Plus) e **D** (Stripe, Gateways Alternativos, Reforma Tributária 2027 e Piso Financeiro).
- **Legenda de rigor (padrão `marketing/dores-e-subdores.md`):**
  - `[FONTE VERIFICADA]`: número, preço, regra ou relato lido diretamente em fonte oficial/primária na data indicada.
  - `[HIPÓTESE DE CAMPO]`: leitura nossa a partir da prática de clínicas e do estágio atual do negócio.
  - `[MARCA]`: frase ou promessa do próprio Registoo.
  - `[ILUSTRATIVO]`: conta aritmética declarada ou exemplo para dar escala, não estatística de mercado.
  - `[SEM FONTE — REVISAR ANTES DE CITAR]`: dado mencionado em terceiros ou documentos internos antigos sem página primária ativa confirmada.
- **Separação epistemológica:** ao longo do dossiê, cada bloco distingue explicitamente **FATO (com fonte)**, **INFERÊNCIA (leitura analítica)** e **HIPÓTESE (a validar com dados próprios)**.
- **Aviso fiscal/jurídico obrigatório:** toda a seção tributária e societária (Bloco D.3) é **pesquisa informativa** — nenhuma decisão sobre desenquadramento do MEI, escolha de CNAE, Fator R ou opção pelo regime híbrido de IBS/CBS substitui orientação formal de contador ou advogado tributarista.

---

## Resumo para o Gabriel e a Gabs (1 página — pronto para levar à sócia)

### O que encontramos (sem proteger o que já decidimos)
1. **Tirar as cotas de evolução e o corte de 6 meses foi a decisão CERTA para o produto, mas deixou a monetização vulnerável.** Evolução custa centavos (`~R$ 0,15/paciente/mês`) e limitar histórico a 6 meses contradizia a promessa de prova auditável. Porém, sem essa trava, **o plano Basic atual (`R$ 89` com 5 profissionais) e o add-on `+20 pacientes` (`R$ 29`) canibalizam o Plus (`R$ 159`)**: uma clínica de 5 profissionais e 25 pacientes paga `R$ 118` no Basic + add-on em vez de `R$ 159` no Plus (que só dá 20 pacientes) — e leva praticamente o mesmo produto na vitrine atual.
2. **A capacidade do Basic (`5 profissionais / 10 pacientes`) está invertida em relação à vida real.** Pelos parâmetros dos conselhos (COFFITO/CFFa) e pela própria fala da sócia, **1 profissional autônomo atende de 12 a 25 pacientes ativos**. Dar `10 pacientes` aperta o autônomo; dar `5 profissionais` entrega o plano para clínicas pequenas que deveriam estar no Plus.
3. **Estamos muito abaixo do mercado de ABA — e o "ABANotes R$ 350–600" do doc antigo não existe assim no Brasil.** O `ABANotes` (`abanotes.ai`) é norte-americano em dólar. Mas no **Brasil real**, sistemas com programas ABA + coleta + gráficos cobram de **R$ 300 a R$ 1.198/mês para 20 pacientes** (`Psynote` R$ 29,99/pac; `ABAPlay` R$ 35/pac; `ComportaTUDO` R$ 59,90–99,90/pac) ou **R$ 247 a R$ 387/mês** por faixa de terapeutas (`ABA Digital`). O `Pro` a `R$ 299` com Programas ABA incluso (hipótese da "Versão B") ainda deixa dinheiro relevante na mesa frente ao valor entregue.
4. **Não vale criar um plano abaixo de R$ 89 para autônomo.** Abaixo de `R$ 79–89`, taxa + imposto + tempo de suporte deixam margem quase zero ou negativa. O caminho certo é **arrumar o Basic para servir bem ao autônomo/dupla** (`2 profissionais / 20 pacientes` por `R$ 89/mês` ou `R$ 74/mês` no anual).
5. **Não precisa trocar de gateway agora — a própria Stripe Brasil já tem Pix Automático para assinaturas!** A taxa oficial da Stripe no cartão (`3,99% + R$ 0,39 + 0,7% Billing` ≈ **5%**) cai para **1,89%** (`1,19% Pix + 0,7% Billing`) ativando o **Pix Automático** na própria Stripe — sem custo de migração e sem churn de clientes antigos. Trocar para Asaas economizaria só `~R$ 130 a R$ 173/mês` em 50–100 clínicas.
6. **Alerta fiscal urgente (não esperar 49 clínicas):** pela Resolução CGSN nº 140/2018 (Anexo XI), **atividade de software/SaaS (`CNAEs 6202/6203`) não pode ser MEI** — além de MEI não admitir sócio. E no Simples Nacional (ME), SaaS cai no **Anexo V (`15,5%`)** se não cumprir o **Fator R** (folha/pró-labore ≥ 28% da receita para cair no **Anexo III a partir de `6%`** + INSS). Validar a migração para ME com contador **antes** de escalar vendas é prioridade nº 1 de risco.

### O que recomendamos fazer (em ordem prática)

| Decisão | Recomendação da EDITH | Por quê |
|---|---|---|
| **1. Cotas de evolução e histórico** | **Manter ilimitados** em todos os planos (não voltar teto). | Custo marginal é irrelevante; bloqueava o "Aha!" no Trial e no autônomo. |
| **2. Grade de Planos (capacidade e degraus)** | **Trial (30d):** 3 prof / 15 pac · **Basic (`R$ 89`):** **2 prof / 20 pac** · **Plus (`R$ 159` hoje → `R$ 179` com relatórios na vitrine):** **10 prof / 35 pac** + Gestão/Fechamento/Relatórios PDF · **Pro (`R$ 249` hoje → `R$ 329–349` pós-alpha com Programas ABA):** **25 prof / 70 pac** + Programas ABA incluso. | Elimina a inversão de capacidade, mata a canibalização do Plus e ancora o Pro no valor real de ABA sem assustar clínicas não-ABA. |
| **3. Módulo Programas ABA (+ gráficos)** | **Modelo Híbrido:** **Add-on de `R$ 99/mês`** para Basic/Plus + **incluso no Pro (`R$ 329–349/mês`)** *(só cobrar após validação na alpha)*. | Clínica de fisio/fono não paga por ABA que não usa; clínica ABA pequena entra fácil (`Plus + Add-on = R$ 278`) e o Pro (`R$ 329–349`) vira upgrade óbvio. |
| **4. Add-ons de capacidade** | `+10 pacientes` por `R$ 29` (ou `+20 pac` por `R$ 59`); `+5 profissionais` por `R$ 59` (**só no Plus e Pro**). | Fecha o furo de arbitragem onde Basic + add-on ficava mais barato que o Plus. |
| **5. Anual e Pix** | Lançar **Plano Anual com ~16% de desconto ("2 meses grátis")** + ativar **Pix Automático na Stripe** para o mensal. | Reduz churn (anual retém 3–5× melhor no SaaS B2B), antecipa caixa e corta a taxa de pagamento de ~5% para ~1,89% sem trocar de gateway. |
| **6. Vitrine (`registoo.com.br`) e Fiscal** | Alinhar as **6 divergências da landing** (retenção 12m vs 90d, "em breve" nos relatórios já prontos, "R$ 10.000", "RH" na Ajuda) e **consultar contador agora** sobre MEI→ME e Fator R para 2027. | Evita promessa contraditória na conversão e blinda a operação antes de faturar em escala. |

---

## 1. Retrato da Vitrine Hoje (`https://registoo.com.br`) e Divergências Encontradas

Leitura direta ao vivo realizada em **`2026-12-12`** nas URLs `https://registoo.com.br`, `/support` (incluindo tópicos de Relatórios e Atendimento), `/blog/prevencao-de-glosas-home-care`, `/privacy` e `/terms`, cruzada com a fonte de verdade `apps/landing/src/config/plans.ts` e `.agents/MUDANCAS.md` `[FONTE VERIFICADA]`.

### 1.1 O que um visitante vê hoje na página inicial
- **Promessa principal (Hero):** *"Sua clínica sabe que o atendimento aconteceu. Mas consegue provar?"* — QR Code físico no local, GPS capturado no momento da leitura e histórico auditável. *"Prova clínica. Não controle de jornada."* CTA: **Testar Grátis por 30 Dias** (`Sem cartão de crédito · Sem fidelidade`).
- **Prova e confiança:** seção *"Prova real, não forjada"* — assume abertamente não ter vitrine de depoimentos e informa operação real com *"uma clínica parceira usando o fluxo completo hoje"*, suporte direto com quem constrói e origem num quase-processo trabalhista.
- **Comparação:** tabela comparativa `Métodos Manuais × PEP Genérico × Registoo` (comprovação, âncora física, GPS, prova auditável, risco trabalhista, curva de aprendizado). Posicionamento explícito: *"Encaixe direto. Sem migração."*
- **Âncora de preço:** *"Uma glosa evitada. Meses de Registoo. ... Tudo isso por menos de R$6 por dia."*
- **Ordem e destaque dos planos na vitrine (`2026-12-12`):**
  1. Banner superior: **Grátis por 30 Dias** (`Até 2 profissionais · 10 pacientes · QR Code + GPS · Sem cartão de crédito`).
  2. **Basic — `R$ 89,00/mês`** (*"Para autônomos e clínicas individuais / Ideal para profissionais autônomos e duplas."* — `Até 5 profissionais e 10 pacientes ativos`, QR+GPS, agendamentos, Painel de consolidação assistencial, evolução, histórico ilimitado).
  3. **Plus — `R$ 159,00/mês`** (**destacado com selo `Mais Popular` e subtítulo `O mais escolhido por clínicas em crescimento`** — `Até 10 profissionais e 20 pacientes ativos`, lista idêntica ao Basic + apenas a linha `"Convite e gestão de equipe"`).
  4. **Pro — `R$ 249,00/mês`** (*"Para clínicas com múltiplas equipes em campo"* — `Até 25 profissionais e 50 pacientes ativos`, mesmos itens do Plus + `"Acesso antecipado a novas funcionalidades"`, `"Suporte Premium prioritário"`, `"Relatórios assistenciais (em breve)"`).
  5. **Enterprise — `Sob Consulta`** (*"Rede de clínicas e franquias"*).
- **FAQ (8 perguntas):** ponto/vigilância, app de loja, glosas, prontuário existente, família, autônomo PJ, privacidade LGPD, clínica particular.
- **Central de Ajuda (`/support`):** 6 tópicos bem estruturados, incluindo `/support/fechamento-do-mes-e-sessoes-do-paciente` (publicado em `2026-12-08`) explicando os dois relatórios prontos (*Fechamento do mês* e *Sessões do paciente* com PDF, planilha e envio por WhatsApp/e-mail).
- **Blog (`/blog`):** 1 único artigo publicado em `2026-09-21` (*"Como Comprovar Atendimento Domiciliar e Reduzir Glosas"*).

### 1.2 Achados e Divergências Registradas (sem corrigir os arquivos) `[FONTE VERIFICADA — leitura 2026-12-12]`

| # | URL | Trecho exato na página ao vivo | Divergência / Risco encontrado |
|---|---|---|---|
| **1** | `https://registoo.com.br` (seção Planos e CTA final — 2×) | *"Se precisar pausar, seus registros ficam intactos por **12 meses** — retome exatamente de onde parou, sem perder nada."* | Diverge da decisão interna em `.agents/MUDANCAS.md` (`2026-12-11`, `plan-054`): retenção após cancelamento definida em **90 dias** (issue 152). Também diverge de `/terms` (seção 8), que fala em carência de 90 dias. |
| **2** | `https://registoo.com.br` (seção de planos — Card `Pro`) | *"Relatórios assistenciais **(em breve)**"* | Diverge do produto atual e da própria Central de Ajuda (`/support/fechamento-do-mes-e-sessoes-do-paciente`, `2026-12-08`), que já documenta a emissão do *Fechamento do mês* e *Sessões do paciente* em PDF/planilha. Além disso, o **Plus** não menciona esses relatórios, deixando os cards Basic e Plus quase indiferenciados! |
| **3** | `https://registoo.com.br` (seção de dores) | *"Convênio glosa sessão sem prova auditável — **até R$10.000 por mês em receita perdida**."* | Número sem fonte primária (`[SEM FONTE — REVISAR ANTES DE CITAR]`), já vetado nas redes pela issue 116 / `.agents/product-marketing.md`, mas ainda visível na home. |
| **4** | `https://registoo.com.br` (seção Prova vs. Card `Plus`) | Seção Prova: *"com **uma clínica parceira** usando o fluxo completo hoje."* vs. Card Plus: *"Mais Popular / **O mais escolhido por clínicas em crescimento**"* | (a) Hoje já são **2 clínicas** em operação real (desatualizado); (b) o selo *"O mais escolhido por clínicas em crescimento"* colide com a honestidade radical declarada duas seções acima (*"Preferimos mostrar isso a inventar..."*). Recomenda-se trocar o rótulo do Plus por **"Recomendado para clínicas"** em vez de *"Mais escolhido"*. |
| **5** | `https://registoo.com.br` (seção de planos vs. `plans.ts`) | Basic: *"Até 5 profissionais..."* **sem** o item *"Convite e gestão de equipe"* (que só aparece no Plus) + **nenhuma menção aos add-ons** (`+20 pac R$ 29`, `+3 prof R$ 49`). | Incoerência visual: se o Basic aceita 5 profissionais, o visitante não entende se consegue ou não convidar equipe no Basic. E os add-ons ficam invisíveis na vitrine. |
| **6** | `https://registoo.com.br/support/fechamento-do-mes-e-sessoes-do-paciente` e `/terms` (seção 9) | Ajuda: *"...conferir profissional por profissional e mandar ao **RH** ou ao financeiro."* · Termos: *"...o **Registoo Check** garante ao titular..."* | (a) **"RH"** na Ajuda flerta com vocabulário trabalhista/CLT — melhor dizer *"mandar ao financeiro ou à contabilidade"* (repasse PJ); (b) **"Registoo Check"** nos Termos fere a regra de nome público só **"Registoo"** (issue 119). *(Nota: `/privacy` e `/terms` ainda mencionam retenção por plano — já mapeado na issue 152 e não usado como evidência do produto atual.)* |

**Leitura comparativa de vitrine (`INFERÊNCIA`):** frente a concorrentes como `ABAPlay`, `Terapee`, `ComportaTUDO` e `Psynote`, a vitrine do Registoo **ganha de lavada em transparência** (preço aberto + 30 dias grátis sem cartão + honestidade sobre estágio), mas **perde em clareza de diferenciação entre planos** e em **mostrar o produto em movimento** (concorrentes recentes como `Psynote` e `Terapee` colocam telas reais interativas, toggle Mensal/Anual com economia explícita e calculadora de porte na própria seção de preços).

---

## 2. Avaliação Crítica da Mudança de `2026-12-10/12` (Evolução e Histórico Ilimitados)

### 2.1 Veredicto objetivo: **DECISÃO POSITIVA NO PRODUTO, ARRISCADA (INCOMPLETA) NA MONETIZAÇÃO**

#### O que apoia a decisão (`FATO` + `INFERÊNCIA`)
1. **Economia de infraestrutura (`FATO`):** segundo o estudo interno `2026-12-10-custos-por-cliente-e-projecao-10-50-100-clinicas.md`, 1 paciente no teto de 16 sessões/mês gera `~240 KB/mês` (`~3 MB/ano`) e custa **`R$ 0,13 a R$ 0,19/mês`** de infra. Travar evolução ou histórico nunca protegeu margem.
2. **Coerência com o valor central e com o mercado (`FATO`):**
   - Nenhum concorrente de saúde/ABA auditado (`ABAPlay`, `ComportaTUDO`, `Psynote`, `ABA Digital`, `Terapee`, `ZenFisio`, `PSIO`) limita o **histórico clínico a 6 meses** ou bloqueia o **registro de evolução no plano pago de entrada** `[FONTE VERIFICADA — 2026-12-12]`. Até o plano **gratuito** do `PSIO` (`R$ 0`, até 10 pacientes) libera prontuário básico `[FONTE VERIFICADA]`.
   - O próprio blog do Registoo (`/blog/prevencao-de-glosas-home-care`) afirma que o que reverte glosa é a **evolução clínica associada ao registro da sessão**. Bloquear evolução no Trial e no Basic impedia o cliente de viver o valor principal do produto.
   - Em literatura de PLG B2B saúde (`OpenView` / `ProductLed` / `Growth Method`, sintetizado em busca `2026-12-12`), travas artificiais no *core value* derrubam a ativação no trial, enquanto limites ligados a **escala da equipe/operação e conformidade/gestão** geram upgrades naturais e sem ressentimento.
3. **Correção de um bug matemático do Plus (`FATO`):** no Plus (`20 pacientes`), uma clínica típica de terapia (2–3 sessões/semana por paciente) realiza **`160 a 240 sessões/mês`** `[ILUSTRATIVO]`. A cota antiga de `100 evoluções/mês` travava a operação no dia 15 — gerando raiva, não upgrade saudável.

#### Onde a decisão criou um risco real (e por que precisamos agir agora) (`FATO` + `INFERÊNCIA`)
1. **Furo grave de arbitragem e canibalização imediata (`FATO` aritmético sobre os preços atuais):**
   - Com evolução e histórico liberados em tudo e o `Basic` mantendo **5 profissionais**, compare o custo de uma clínica pequena com **5 profissionais e 25 pacientes**:
     - **Caminho 1 (Basic + 1 add-on `+20 pacientes`):** `R$ 89 + R$ 29` = **`R$ 118/mês`** → entrega **5 profissionais e 30 pacientes** + tudo ilimitado!
     - **Caminho 2 (Plus):** **`R$ 159/mês`** → entrega **10 profissionais e apenas 20 pacientes**!
   - E para uma clínica média com **10 profissionais e 50 pacientes**:
     - **Caminho 1 (Plus + 2 add-ons `+20 pacientes`):** `R$ 159 + R$ 58` = **`R$ 217/mês`** → entrega **10 profissionais e 60 pacientes**!
     - **Caminho 2 (Pro):** **`R$ 249/mês`** → entrega **25 profissionais e 50 pacientes**!
   - **Diagnóstico franco:** do jeito que a grade e os add-ons estão hoje, **o cliente racional que sabe fazer conta NÃO sobe para o Plus nem para o Pro**. A canibalização não é teoria — ela é matematicamente incentivada pela própria tabela atual!
2. **Risco de "baratear demais" o Basic:** o preço de `R$ 89` **não** é barato demais para 1 profissional autônomo (está perfeitamente alinhado ao mercado: `ZenFisio R$ 79`, `Terapee R$ 79`, `PSIO R$ 87,90–109,90`). Ele é **barato demais para uma clínica de 5 profissionais** (que paga `R$ 17,80/profissional` no Registoo vs. `R$ 179–439` em concorrentes de gestão).

#### Algum teto antigo deve voltar?
- **NÃO.** Voltar cota de evolução ou corte de 6 meses de histórico seria um retrocesso comercial e de confiança.
- **O que deve entrar no lugar como separador real:**
  1. **Capacidade corrigida de profissionais** no Basic (**de 5 → 2 profissionais**; ver Bloco B);
  2. **Recorte funcional de Gestão/Fechamento/Relatórios PDF** no Plus (ver Bloco C);
  3. **Módulo Programas ABA + Coletas + Gráficos** como Add-on / incluso no Pro (ver Bloco A);
  4. **Precificação coerente dos add-ons** para eliminar a arbitragem (ver Bloco B.3).

### 2.2 Indicadores próprios para validar a decisão com dados reais (`HIPÓTESE`)

> **Premissa realista:** com apenas 2 clínicas fundadoras e tráfego quase zero hoje, os indicadores abaixo só passam a ter significância estatística após o início de fluxo recorrente de cadastros (meta mínima de **30 a 50 trials acumulados** via orgânico + teste de tráfego pago).

| Indicador | Como medir | Meta saudável (sinal verde) | Alerta de problema (sinal vermelho) | Janela de leitura |
|---|---|---|---|---|
| **Taxa de Ativação no Trial** | `%` de contas criadas que registram `≥ 5 sessões` e `≥ 3 evoluções` em 14 dias | `≥ 35%` | `< 20%` (atrito no onboarding ou falta de fit) | Primeiros **30 dias** após fluxo de trials |
| **Conversão Trial → Pago** | `%` de trials (30d sem cartão) que viram assinatura paga até o dia 45 | **`8% a 15%`** *(benchmark PLG sem cartão)* | `< 5%` (promessa/preço ou ativação fraca) | **60 a 90 dias** (mín. 30 trials encerrados) |
| **Mix de Entrada (Canibalização)** | `%` de novas clínicas com `3+ profissionais` escolhendo `Basic` vs `Plus` | `< 15%` de clínicas `3+ prof` no Basic *(0% se Basic cair p/ 2 prof)* | `> 40%` de clínicas pequenas paradas no Basic | Contínuo (revisar aos **60 dias**) |
| **Upgrade `Basic → Plus`** | `%` de pagantes Basic que sobem para Plus (ou compram add-on) em 90 dias | `≥ 15%` entre contas com `2+ prof` | `< 5%` com uso alto de relatórios manuais | **90 a 120 dias** |
| **Logo Churn Mensal** | `%` de pagantes que cancelam por mês após o 1º pagamento | `< 3% a 5%/mês` *(benchmark SMB)* | `> 7%/mês` (falha de hábito ou preço/valor) | **90 a 180 dias** |
| **Adoção do Fechamento (Plus)** | `%` de contas Plus que geram `≥ 1` relatório de Fechamento/Sessões no mês | `≥ 70%` | `< 40%` (recorte "gestão" não está puxando uso) | **60 dias** após relatório visível no app |

---

## 3. BLOCO A — Programas e Coletas (+ Gráficos): Modelo e Preço

### 3.1 Mapa Real de Preços de Concorrentes (ABA, Terapias e Home Care)

Todas as páginas abaixo foram **abertas e lidas diretamente** entre `2026-12-09` e `2026-12-12` `[FONTE VERIFICADA]`.

| Concorrente | Categoria | Modelo de cobrança | Valores oficiais verificados (`2026-12-12`) | Equivalente p/ **10 pac.** | Equivalente p/ **20 pac.** | Equivalente p/ **50 pac.** | Programas + Coleta + Gráficos? | Fonte e data |
|---|---|---|---|---|---|---|---|---|
| **Psynote Clínicas** (`psynote.com.br`) | ABA / Multi | **Por paciente atendido/mês** (mín. 5 pac.; até 50 prof. sem custo extra) | **Individual:** `R$ 14,99/pac` · **Clínica:** `R$ 29,99/pac` (+50 créd. IA; pacotes avulsos a partir de R$ 14,99) | `R$ 149,90` (Indiv.) / **`R$ 299,90`** (Clín.) | `R$ 299,80` (Indiv.) / **`R$ 599,80`** (Clín.) | **`R$ 1.499,50`** (Clín.) | **Sim** (coleta ao vivo, protocolos VB-MAPP/ABLLS/Denver, gráficos, TISS, repasse) | `[FONTE VERIFICADA]` ([psynote.com.br](https://psynote.com.br/), 2026-12-12) |
| **ABAPlay** (`abaplay.app.br`) | ABA / Multi | **Por paciente ativo/mês** (plano único, equipe ilimitada) | **`R$ 35,00/pac/mês`** (a partir de 1 pac.; 7d grátis sem cartão, sem fidelidade) | **`R$ 350,00`** | **`R$ 700,00`** | **`R$ 1.750,00`** | **Sim** (+2.500 programas, DTT/NET, gráficos automáticos, portal pais) | `[FONTE VERIFICADA]` ([abaplay.app.br/precos](https://www.abaplay.app.br/precos), 2026-12-12) |
| **ComportaTUDO** (`comportatudo.com.br`) | ABA | **Por paciente ativo/mês** em 3 tiers (mín. 10 pac.; sem fidelidade) | **Essencial:** `R$ 59,90/pac` · **Gestão:** `R$ 79,90/pac` · **Completa:** `R$ 99,90/pac` | **`R$ 599`** a **`R$ 999`** | **`R$ 1.198`** a **`R$ 1.998`** | **`R$ 2.995`** a **`R$ 4.995`** | **Sim** (programas, coleta, gráficos, IA Whisper, portal; Gestão adiciona repasse/financeiro) | `[FONTE VERIFICADA]` ([comportatudo.com.br](https://comportatudo.com.br/), 2026-12-12) |
| **ABA Digital** (`abadigital.com.br`) | ABA / Avaliações | **Por faixa de terapeutas** (pacientes e avaliações **ilimitados**) | **Transformação** (só Avaliações, 3 terap): `R$ 147/mês` · **Desenvolvimento** (+Módulo Sessões, 5 terap): **`R$ 247/mês`** · **Evolução** (20 terap): **`R$ 387/mês`** | **`R$ 247,00`** (até 5 terap.) | **`R$ 247–387`** | **`R$ 387,00`** (até 20 terap.) | **Sim** a partir do plano Desenvolvimento (**delta de +R$ 100/mês** sobre só Avaliações) | `[FONTE VERIFICADA]` ([abadigital.com.br](https://abadigital.com.br/), 2026-12-12) |
| **ABA+** (`abamais.com`) | ABA | Por paciente ativo (sob consulta no site atual) | Página `/planos` deu **404**; site pede demonstração. Busca citou `R$ 49,90–89,90/pac` `[SEM FONTE — REVISAR ANTES DE CITAR]` | Sob consulta | Sob consulta | Sob consulta | **Sim** (programas, coleta, gráficos, IA) | `[FONTE VERIFICADA]` ([abamais.com](https://abamais.com/), 2026-12-09/12) |
| **ODAPP** (`odapp.app.br`) | ABA / Multi | Faixas de pacientes (5, 10, 25, 50, 100... 500+) + taxa de implantação | **Sob consulta** (não publica valores) | Sob consulta | Sob consulta | Sob consulta | **Sim** (programas, coleta, PEI, repasses, TISS) | `[FONTE VERIFICADA]` ([odapp.app.br](https://odapp.app.br/clinicas/), 2026-12-09) |
| **NeoAba** (`neoaba.com.br`) | ABA / Multi | Faixas (20, 40, 100 pac.) + fidelidade 12m (multa 50%) + adesão | **Sob consulta** (exige CNPJ; cobra extra por WhatsApp, storage e IA) | Sob consulta | Sob consulta | Sob consulta | **Sim** (tentativa a tentativa, gráficos, TISS, honorários) | `[FONTE VERIFICADA]` ([neoaba.com.br](https://www.neoaba.com.br/), 2026-12-09) |
| **bHave** (`bhave.life`) | ABA | Por estudante ativo (sob consulta; 15d grátis travados por demo) | **Sob consulta** | Sob consulta | Sob consulta | Sob consulta | **Sim** (coleta, gráficos, relatórios) | `[FONTE VERIFICADA]` ([bhave.life](https://bhave.life/), 2026-12-09) |
| **Átrio Multi** (`atriosoftwares.com.br`) | Multi / ABA | Sob consulta por porte/unidades | **Sob consulta** | Sob consulta | Sob consulta | Sob consulta | **Sim** (gestão multi + IA; check-in só na clínica) | `[FONTE VERIFICADA]` ([atriosoftwares.com.br](https://www.atriosoftwares.com.br/segmentos/atrio-multi), 2026-12-09) |
| **+Vidas (Hope Solution)** | Home Care | Plano Start fixo + sob consulta | **Start:** `R$ 370/mês` fixo (pac./prof. ilimitados; sem self-serve) | `R$ 370` | `R$ 370` | `R$ 370`+ | **Não** (ERP Home Care / "Conferência de Ponto") | `[FONTE VERIFICADA]` ([hopesolution.com.br](https://www.hopesolution.com.br/sistema-para-home-care/), 2026-12-09) |
| **LonVi** (`lonvi.com.br`) | Home Care | Mínimo mensal + por atendimento | **Mínimo `R$ 499,90/mês`** (teto `R$ 60/pac/mês`) | `R$ 499,90` | `R$ 499,90`+ | `R$ 499,90`+ | **Não** (ERP Home Care + GPS) | `[FONTE VERIFICADA]` ([lonvi.com.br/home-care](https://www.lonvi.com.br/home-care), 2026-12-09) |

#### Verificação obrigatória: o `"R$ 350 a 600 do ABANotes"` em `docs/business` → **DERRUBADO** `[FONTE VERIFICADA — 2026-12-12]`
- **FATO:** Não foi localizado nenhum software brasileiro com domínio `.br` chamado "ABANotes" cobrando R$ 350 a R$ 600/mês. As páginas oficiais encontradas (`https://abanotes.ai/pricing`, lida em `2026-12-12`; `https://abanote.com/pricing`, SPA sem preço público) são plataformas **norte-americanas em inglês** voltadas a RBTs/BCBAs e HIPAA (EUA), cobrando **por clínico ativo/mês** sem tabela aberta em reais e com pacientes ilimitados.
- **INFERÊNCIA:** O intervalo "R$ 350 a R$ 600" que constava no `docs/business` coincide na prática com o **ticket mensal de mercado no Brasil para uma clínica de 10 a 20 pacientes ABA** (`ABAPlay` 10 pac = `R$ 350`; `Psynote` 20 pac = `R$ 599,80`; `ComportaTUDO Essencial` 10 pac = `R$ 599`), mas a atribuição ao "ABANotes" era incorreta e não deve ser citada.

#### Faixa estatística observada no Brasil (4 players ABA com preço aberto verificado em `2026-12-12`) `[FONTE VERIFICADA]`
- **Modelo dominante no ABA brasileiro:** **por paciente ativo/mês** (3 de 4 players abertos + ODAPP, bHave, ABA+ e NeoAba por faixa de pacientes). Apenas o `ABA Digital` cobra por faixa de terapeutas com pacientes ilimitados.
- **Preço por paciente ativo (clínicas):** Mínimo **`R$ 29,99`** (`Psynote Clínica`) · Mediana **`R$ 35,00 a R$ 59,90`** (`ABAPlay` / `ComportaTUDO Essencial`) · Máximo **`R$ 99,90`** (`ComportaTUDO Completa`). *(Individual solo: `R$ 14,99/pac` no Psynote Individual.)*
- **Mensalidade equivalente para 20 pacientes ABA:** Mínimo **`R$ 247`** (`ABA Digital`, até 5 terap.) · Mediana **`R$ 599,80 a R$ 700`** (`Psynote` / `ABAPlay`) · Máximo **`R$ 1.198 a R$ 1.998`** (`ComportaTUDO`).
- **Mensalidade equivalente para 50 pacientes ABA:** Mínimo **`R$ 387`** (`ABA Digital`, até 20 terap.) · Mediana **`R$ 1.499,50 a R$ 1.750`** (`Psynote` / `ABAPlay`) · Máximo **`R$ 2.995 a R$ 4.995`** (`ComportaTUDO`).

### 3.2 Como o mercado empacota módulos clínicos (e os riscos de cada modelo para um produto pequeno)

| Modelo de empacotamento | Quem usa no BR (`[FONTE VERIFICADA]`) | Vantagens para o Registoo | Riscos para um produto pequeno |
|---|---|---|---|
| **A. Plano único ("tudo incluído")** | `ABAPlay` (`R$ 35/pac`), `ABA Notes` (EUA) | Mensagem ultra-simples; zero atrito de upgrade. | **Mata o posicionamento multidisciplinar.** Clínicas de fisio, fono, TO e home care não usam programas ABA — ou pagam caro pelo que não usam (e não compram) ou o Registoo vende ABA barato demais para todo mundo. |
| **B. Só no plano superior (`Pro`)** | `ABA Digital` (Sessões entra no `Desenvolvimento R$ 247`, +R$ 100 sobre `R$ 147`), `ComportaTUDO` (Protocolo 288 itens só no `Completa`) | Empurra clínicas para o maior ARPU; fácil de explicar na tabela. | **Expulsa a clínica ABA pequena (2–5 ATs, 8–15 pac.)**, que quer Programas ABA mas se recusa a pagar por 25 profissionais e 50–70 pacientes ociosos. |
| **C. Add-on avulso** | `ZenFisio` (módulos a +R$ 19 a R$ 49), `Terapee` (IA a +R$ 49 ou +R$ 159), `Ninsaúde` (IA +R$ 99 a R$ 999) | Quem não é ABA não paga; quem é ABA pequeno compra já no Basic/Plus. | Se for barato demais, tira o motivo de subir para o `Pro`; se houver muitos add-ons, a tabela vira "cardápio complexo" (atrito cognitivo). |
| **D. Híbrido: Add-on no Plus/Basic + Incluso no Pro** | `Terapee` (IA é add-on no Individual/Clínica e **inclusa** no `Clínica Max`), `ZenFisio` (Financeiro é add-on nos menores e **incluso** no `Clínica`) | **Une o melhor dos dois mundos:** multidisciplinar paga preço enxuto; clínica ABA pequena compra o add-on; clínica ABA média sobe para o `Pro` porque fica mais vantajoso (efeito *decoy*). | Exige cuidado para calibrar o preço do add-on vs. o salto para o Pro (regra: `Plus + Add-on` deve ficar a ~75%–85% do `Pro`). |

### 3.3 Disposição a pagar: o custo invisível de planilha, Word e WhatsApp
- **FATO (mercado e relatos públicos):** buscas em conteúdos do setor ABA (`CollectABA`, `Tivita`, `BlueSmiles`, `2026-12-12`) e o próprio relato da sócia (`2026-11-29-alinhamento-socia-programas-e-produto.md`) convergem na mesma dor operacional:
  - Na planilha/PDF, o AT tem dificuldade para ler e preencher no celular durante a sessão; a supervisão semanal exige mandar **Word/PDF separado + resumo no WhatsApp**, e depois o supervisor perde horas compilando gráficos na mão antes de enviar relatório para família/convênio.
  - Em `2026-12-10-alinhamento-socia...`, a tabela de pacotes particulares domiciliares citada pela sócia fica entre **`R$ 2.750` e `R$ 6.875/mês` por paciente** `[HIPÓTESE DE CAMPO — referência interna da sócia]`, e o mercado nacional cita pacotes ABA particulares entre `R$ 2.000` e `R$ 10.000+/mês` `[SEM FONTE — REVISAR ANTES DE CITAR]`.
- **INFERÊNCIA:** Se 1 único paciente ABA gera de `R$ 2.500 a R$ 4.000+/mês` de receita bruta para a clínica, pagar `R$ 99/mês` (por toda a clínica pequena!) ou `R$ 329–349/mês` (para até 70 pacientes no Pro) equivale a **menos de 2% a 4% da mensalidade de UM único paciente** — além de economizar horas de supervisão toda semana. A trava real para pagar **não é preço**: é **confiança de que o AT vai conseguir coletar no celular sem travar** e de que **o módulo entrega o que o supervisor precisa** (base editável + passos/critério de domínio + gráfico limpo).

### 3.4 Recomendação Clara da EDITH (Bloco A)

> **Posição recomendada (Confiança: ALTA para o modelo; MÉDIA para o preço exato antes da alpha):**
> Adotar o **Modelo Híbrido** — **Módulo Programas ABA como Add-on de `R$ 99/mês`** (disponível no `Plus`, e opcionalmente no `Basic` para supervisor autônomo) **+ INCLUSO no plano `Pro` reajustado para `R$ 329` ou `R$ 349/mês`** *(aplicar o novo preço do Pro apenas quando Programas sair da alpha para produção)*.

- **Por que discordamos da "Versão B" (`Pro R$ 299` com Programas incluso):**
  1. `R$ 299` para até 50–70 pacientes com **Prova Domiciliar (QR+GPS) + Evolução + Fechamento + Programas ABA + Gráficos** sai a `R$ 4,27–R$ 5,98/paciente` — **5× a 10× mais barato** que `Psynote` (`R$ 1.499` p/ 50 pac.) e `ABAPlay` (`R$ 1.750` p/ 50 pac.), e até mais barato que `ABA Digital Evolução` (`R$ 387`, que nem faz prova domiciliar!).
  2. Em SaaS B2B de saúde, **preço muito abaixo do mercado gera percepção de "sistema simples demais / amador"** (`INFERÊNCIA`). A `R$ 349/mês` (`~R$ 11,60/dia`), o Registoo continua **75% a 80% mais barato** que `ABAPlay`/`Psynote` em 50 pacientes, mas captura **+R$ 50/clínica/mês** de margem pura sobre a Versão B e cria âncora saudável contra `Plus + Add-on` (`R$ 179 + R$ 99 = R$ 278` → por apenas `+R$ 51 a +R$ 71`, o cliente sobe ao `Pro` e dobra/triplica a capacidade!).
- **O que contraria nossa sugestão (honestidade radical):**
  - O MVP de Programas do Registoo nasce **enxuto** (base pré-cadastrada editável + coleta por data + gráficos simples), **sem** os protocolos fechados de avaliação (`VB-MAPP`, `ABLLS-R`, `Portage`, `Denver`) nem faturamento `TISS` que `Psynote`, `ABA Digital` e `ABAPlay` já têm. Se a clínica esperar um "substituto total de prontuário ABA" já na v1, pode achar `R$ 99` caro para um módulo ainda inicial — por isso **não cobrar nada durante a alpha** e considerar um preço de lançamento (*early adopter*) de `R$ 79/mês` no add-on caso a v1 ainda não tenha gráficos exportáveis em PDF ou critério automático de maestria.
- **Comparação com 2 alternativas:**
  1. *Alternativa 1 — Cobrar por paciente ABA (ex.: `+R$ 10 a R$ 15/paciente com programa ativo`):* captura muito mais receita em clínicas grandes (50 pac. = `+R$ 500–750/mês`), mas **quebra o maior trunfo comercial do Registoo** frente a `ABAPlay`/`ComportaTUDO`/`Psynote`: **previsibilidade sem punir o crescimento de pacientes** (mesma tese vencedora do `ABA Digital` e do `ABA Notes` EUA: *"Your caseload is never a meter"*). Só considerar por paciente acima de 70 pacientes (Enterprise).
  2. *Alternativa 2 — Incluir Programas só no Pro (`R$ 349`), sem add-on no Plus:* simplifica a tabela, mas deixa sem opção a supervisora ABA com 3 ATs e 12 pacientes (justamente o perfil que mais indica na base da sócia!).
- **O que provaria na alpha (com as 2 clínicas) que a sugestão está errada (`HIPÓTESE` a testar):**
  1. **Falha de aderência em campo:** se `< 70%` das sessões com programa ativo tiverem coleta registrada no app (ATs voltando para papel/WhatsApp), o módulo ainda não está pronto para monetização separada.
  2. **Barreira de escopo:** se os supervisores disserem na entrevista pós-alpha que *"sem VB-MAPP / sem PDF do gráfico para o convênio / sem coleta tentativa-a-tentativa, eu continuo pagando o ABAPlay/ODAPP em paralelo"*, o add-on de `R$ 99` sofrerá rejeição — exigindo priorizar o PDF de gráficos/maestria antes de cobrar `R$ 99` (ou começar em `R$ 59–69`).
  3. **Sinal oposto (de que estamos baratos demais):** se clínicas pequenas toparem pagar `R$ 99` sem hesitar e cancelarem o software ABA antigo para ficar só no Registoo, há espaço para evoluir o Pro para `R$ 389–449` na v2 (quando entrarem protocolos e relatórios evolutivos completos).

---

## 4. BLOCO B — A Grade Atual É Realista? (Planos, Capacidades, Valores e Anual/Pix)

### 4.1 Benchmark de Sistemas de Gestão de Clínicas e Terapias no Brasil (`2026-12-12`)

| Sistema | Foco | Autônomo (1 prof.) | Pequena clínica (~5 prof.) | Clínica média (~15–20 prof.) | Desconto anual / modelo | Fonte e data |
|---|---|---|---|---|---|---|
| **ZenFisio** (`zenfisio.com`) | Fisio / Pilates / Terapias | **`R$ 79/mês`** (1 prof., 1.000 pac.; +R$ 29 financeiro) | **`R$ 179/mês`** (5 prof., 5.000 pac.; +R$ 39 financeiro = `R$ 218`) | **`R$ 439/mês`** (20 prof., 20.000 pac., financeiro incluso) | Descontos semestral, anual e bianual; add-ons de R$ 19–49 | `[FONTE VERIFICADA]` ([zenfisio.com](https://www.zenfisio.com/), 2026-12-12) |
| **Terapee** (`terapee.com.br`) | Clínicas de terapia (fono, TO, psico, ABA) | **A partir de `R$ 79/mês`** (`Individual`, 1 usuário; IA +R$ 49) | `Clínica` (até 15 usuários; repasse + convênios; IA +R$ 159) *(preço via JS, não lido no HTML estático)* | `Clínica Max` (ilimitados + 300 créd. IA inclusos) | **Anual `-20%`**; 14 dias grátis sem cartão; preço por clínica, não por prof. | `[FONTE VERIFICADA]` ([terapee.com.br](https://www.terapee.com.br/), 2026-12-12) |
| **PSIO** (`psio.com.br`) | Psicologia | **Grátis** (até 10 pac.) · **Essencial:** `R$ 109,90/mês` (`R$ 87,90` anual) · **Avançado:** `R$ 149,90` (`R$ 119,90` anual) | Por profissional | Por profissional | **Anual `-20%`**; pacientes ilimitados nos pagos | `[FONTE VERIFICADA]` ([psio.com.br](https://psio.com.br/), 2026-12-12) |
| **Psynote** (`psynote.com.br`) | ABA / Multi | `R$ 14,99/pac` (mín. 5 = `R$ 74,95`; **15 pac. = `R$ 224,85`**) | `R$ 29,99/pac` (**20 pac. = `R$ 599,80`**; até 50 prof.) | `R$ 29,99/pac` (**50 pac. = `R$ 1.499,50`**) | Sem fidelidade; só paga por paciente atendido no mês | `[FONTE VERIFICADA]` ([psynote.com.br](https://psynote.com.br/), 2026-12-12) |
| **ABA Digital** (`abadigital.com.br`) | Avaliações + Sessões ABA | `R$ 147` (só aval., 3 terap.) | **`R$ 247/mês`** (5 terap., pac. ilimitados) | **`R$ 387/mês`** (20 terap., pac. ilimitados) | Mensal sem fidelidade | `[FONTE VERIFICADA]` ([abadigital.com.br](https://abadigital.com.br/), 2026-12-12) |
| **Afya iClinic / Feegow / Shosp / Ninsaúde** | Clínicas médicas/multi | `R$ 99 a R$ 199/prof/mês` *(páginas `/planos` deram 404 ou variam por imposto)* | `R$ 495 a R$ 995` (5 prof. × mensalidade) | `R$ 1.485 a R$ 3.000+` | Por profissional; anual `-8%` a `-15%` | `[SEM FONTE — REVISAR ANTES DE CITAR]` *(síntese de busca, páginas oficiais não abriram)* |
| **Registoo (ATUAL)** | Registro Assistencial + Evolução | **`R$ 89`** (5 prof. / **10 pac.**) | **`R$ 159`** (10 prof. / **20 pac.**) | **`R$ 249`** (25 prof. / **50 pac.**) | Só mensal hoje; 30d grátis sem cartão e sem fidelidade | `[FONTE VERIFICADA]` (`plans.ts`, 2026-12-12) |

### 4.2 Capacidade Real de Pacientes Ativos por Profissional (Por que o Basic está invertido)

- **FATO — Parâmetros oficiais dos Conselhos de Classe (`[FONTE VERIFICADA — busca 2026-12-12]`):**
  - **Fonoaudiologia (Resoluções CFFa nº 419/2012, 426/2013 e 488/2016):** referência de **~8 atendimentos/dia** em jornada de 6h (~40 atendimentos individuais/semana em dedicação de 30h). Com pacientes indo 1–2×/semana, **1 única fonoaudióloga autônoma mantém facilmente 15 a 30 pacientes ativos** (`INFERÊNCIA`).
  - **Fisioterapia e Terapia Ocupacional (Resoluções COFFITO nº 387/2011 e 444/2014):** até **8 pacientes por turno de 6h** em neurologia, pediatria, geriatria e terapias manuais (ou até 12 em ambulatório geral). Em atendimento domiciliar (com deslocamento), 4–5 sessões/dia × 5 dias = 20–25 sessões/semana → **1 profissional autônomo atende de 10 a 20 pacientes ativos** (`INFERÊNCIA`).
  - **Psicologia (CFP):** sem limite numérico fixo pelo Conselho; a agenda típica de consultório autônomo gira entre **15 e 25 pacientes semanais** `[HIPÓTESE DE CAMPO]`.
  - **Clínica pequena (2 a 5 profissionais):** multiplicando a realidade acima — mesmo em **ABA intensivo** (onde cada AT atende 2–4 crianças em cargas altas de 10–20h/sem) — uma clínica de **5 profissionais** tem tipicamente **12 a 25 pacientes** (em ABA intensivo) ou **35 a 80 pacientes** (em fono/fisio/psico/TO domiciliar) `[HIPÓTESE DE CAMPO]`.
  - **Validação interna (sócia, `2026-12-10-alinhamento-socia...`):** citou explicitamente *"profissionais autônomas que atendem sozinhas **10–20 pacientes** (ex.: fonoaudióloga)"*.

- **Diagnóstico direto da capacidade atual (`INFERÊNCIA`):**
  - **Basic (`5 prof / 10 pac`):** razão de **2 pacientes por profissional**! Aperta quem atende sozinho (1 prof com 15 pacientes estoura o teto!) e presenteia clínicas pequenas com 5 vagas de profissionais por `R$ 89`.
  - **Plus (`10 prof / 20 pac`):** continua numa razão apertada de **2 pacientes por profissional**! Uma clínica multidisciplinar pequena com 6 profissionais (2 fonos, 2 TOs, 2 fisios) tem facilmente **30 a 45 pacientes** — mesmo usando apenas 6 das 10 vagas de profissionais, estoura o teto de 20 pacientes no primeiro mês.
  - **Pro (`25 prof / 50 pac`):** mesma razão artificial de **2 pacientes por profissional**.
  - **Como o mercado define degraus e "uso justo":**
    - Sistemas de **gestão clínica geral** (`ZenFisio`, `Terapee`, `ABA Digital`, `PSIO`) cobram **por número de profissionais/usuários** e deixam **pacientes ilimitados** (ou em tetos altíssimos de `1.000–5.000`, que servem apenas como uso justo anti-abuso).
    - Sistemas **puros de ABA** (`ABAPlay`, `ComportaTUDO`, `Psynote`) fazem o inverso: cobram **por paciente ativo** e deixam **equipe ilimitada** (porque em ABA 1 criança pode ter 3–5 profissionais: supervisor + ATs + fono + TO).
    - **O Registoo tem as duas travas simultâneas**, mas hoje com proporção `1:2` que não casa bem nem com o autônomo multidisciplinar nem com a clínica pequena. Subir a proporção para **`~1:3,5` a `1:10` (no Solo/Basic)** resolve o atrito sem abrir mão de proteger a escala!

### 4.3 Resposta Direta à Ideia da Sócia ("Plano específico para autônomo PJ")

- **Recomendação da EDITH: NÃO criar um 4º plano pago barato (ex.: `R$ 49` ou `R$ 59`). Transformar o próprio `Basic` em plano Solo/Dupla de verdade (`2 prof / 20 pac` por `R$ 89/mês` mensal | `R$ 74/mês` no anual).**
- **Por quê (`FATO` + `INFERÊNCIA`):**
  1. **Matemática do Bloco D:** um cliente de `R$ 49/mês` deixa apenas **`~R$ 41` de margem de caixa** após Stripe + imposto (Simples Anexo III 10%). Se consumir apenas `1 hora/mês` de suporte/onboarding (`R$ 35–40`), sobram **`R$ 1 a R$ 6/mês`** — e qualquer dúvida no WhatsApp dá prejuízo!
  2. **Referência de mercado:** `ZenFisio Profissional` custa `R$ 79` (sem financeiro; `R$ 108` com financeiro), `Terapee Individual` parte de `R$ 79`, `PSIO Essencial` custa `R$ 109,90` (`R$ 87,90` anual) e `Psynote Individual` custa **`R$ 224,85`** para 15 pacientes! Portanto, **`R$ 89/mês` (ou `R$ 74/mês` no anual) para até 20 pacientes já é altamente competitivo para o autônomo PJ** — desde que ele **não trave em 10 pacientes**!
  3. **A dor real da sócia já foi meio resolvida:** quando ela sugeriu o plano autônomo em `2026-11-29`, o motivo era *"o Basic/gratuito não libera evolução"*. Agora que a evolução está liberada no Basic, ajustar o limite de pacientes de `10 → 20` (e baixar profissionais de `5 → 2`) atende o autônomo perfeitamente sem poluir a grade nem destruir o ARPU.

### 4.4 Grade Recomendada pela EDITH × Grade Atual × Versão B (Claude Code)

| Plano | Grade Atual (`plans.ts`) | Versão B (Claude Code — hipótese) | **Grade Recomendada (EDITH)** | O que muda e por quê |
|---|---|---|---|---|
| **Teste Grátis (30d)** | 2 prof / 10 pac · sem cartão | 2 prof / 10 pac | **3 prof / 15 pac** · acesso completo (incl. preview do Fechamento) · sem cartão | 3 prof permite testar equipe real; ver o Fechamento no fim dos 30 dias cria desejo pelo Plus (*reverse trial light*). |
| **Basic** *(ou "Solo & Dupla")* | **`R$ 89`** · 5 prof / 10 pac | `R$ 89` · 5 prof / 10 pac | **`R$ 89/mês`** *(`R$ 74/mês` anual)* · **2 prof / 20 pac** · QR+GPS, agenda, evolução e histórico ilimitados *(sem Fechamento de equipe nem relatórios multi-prof.)* | Dobra pacientes para acolher o autônomo PJ real (12–20 pac.) e corta prof de 5→2 para **zerar a canibalização do Plus**. |
| **Plus** *(Clínica — "Recomendado")* | **`R$ 159`** · 10 prof / 20 pac | `R$ 179` · 10 prof / 20 pac | **`R$ 159` hoje → `R$ 179/mês`** *(`R$ 149/mês` anual)* quando Fechamento/Relatórios estiverem destacados na vitrine · **10 prof / 35 pac** · Tudo do Basic + **Gestão de equipe (papéis)** + **Fechamento do mês (repasse)** + **Relatório PDF/planilha de Sessões do Paciente (auditoria/reembolso)** | Sobe pacientes para 35 (proporção realista p/ 5–10 prof.) e amarra o aumento de `+R$ 20` a entregas tangíveis de gestão (ainda `R$ 5,97/dia` = *"menos de R$ 6/dia"*!). |
| **Pro** *(Clínica ABA / Multiequipes)* | **`R$ 249`** · 25 prof / 50 pac | `R$ 299` · 25 prof / 50 pac (+Programas) | **`R$ 249` hoje → `R$ 329 a R$ 349/mês`** *(`R$ 279–290/mês` anual)* **pós-alpha de Programas ABA** · **25 prof / 70 pac** · Tudo do Plus + **Módulo Programas ABA, Coletas e Gráficos INCLUSO** + suporte prioritário + onboarding assistido | Captura o valor real de ABA (ainda 75–80% abaixo de ABAPlay/Psynote em 50 pac.), cria salto lógico sobre `Plus + Add-on ABA` (`R$ 278`) e protege a margem em ME. |
| **Enterprise** | Sob consulta | Sob consulta | **Sob consulta** (`>25 prof` / `>70 pac`, multi-unidades, SLA, implantação assistida) | Mantém espaço para redes/franquias e projetos high-ticket. |
| **Add-ons (corrigidos)** | `+20 pac R$ 29` · `+3 prof R$ 49` *(invisíveis na landing; geram arbitragem!)* | Não reviu | **`+10 pac`: `R$ 29/mês`** (ou `+20 pac`: `R$ 59`) · **`+5 prof`: `R$ 59/mês`** *(disponível apenas no Plus e Pro)* · **`Programas ABA`: `R$ 99/mês`** *(disponível no Basic e Plus; já incluso no Pro)* | **Elimina a arbitragem:** `Basic R$ 89 + 20 pac R$ 59 = R$ 148` (continua limitado a 2 prof e sem Fechamento); `Plus R$ 179 + ABA R$ 99 = R$ 278` (empurra quem cresce para o Pro `R$ 329–349`). |

> **Regra de transição (ética comercial):** manter o preço contratado protegido por **12 meses** para as clínicas atuais/fundadoras e avisar sempre com 30 dias de antecedência — nenhum reajuste do `Plus` ou do `Pro` deve ser ativado na vitrine **antes** de os respectivos diferenciais (Relatórios no Plus; Programas ABA fora da alpha no Pro) estarem entregues e claros na página.

### 4.5 Plano Anual e Pix com Desconto: Vale a Pena?
- **FATO (mercado BR e benchmark SaaS B2B):**
  - Concorrentes diretos oferecem desconto anual explícito na tabela: **`Terapee` (`-20%`)**, **`PSIO` (`-20%`)**, **`ZenFisio`** (descontos progressivos semestral/anual/bianual) `[FONTE VERIFICADA — 2026-12-12]`.
  - Benchmark SaaS B2B (`2025/2026`): o padrão saudável é **15% a 20% de desconto ("2 meses grátis")**; assinantes mensais cancelam **3× a 5× mais rápido** que anuais (`CustomerScore` / benchmarks SaaS B2B). Descontos acima de 25–30% geram choque de preço na renovação do mês 13.
- **Recomendação prática para o Registoo:**
  1. **Lançar opção Anual com ~16,7% de desconto ("2 meses grátis" — pague 10, leve 12):**
     - `Basic`: `R$ 890/ano` (`R$ 74,17/mês`) · `Plus`: `R$ 1.790/ano` (`R$ 149,17/mês`) · `Pro` (pós-ABA): `R$ 3.390–3.490/ano` (`~R$ 282–291/mês`).
     - Mostrar o toggle **Mensal | Anual (2 meses grátis)** na landing, destacando a economia em reais.
  2. **Combinar Anual + Pix (sem dar "desconto em dobro" no mensal):**
     - No **Anual via Pix à vista** (Stripe Pix `1,19%` + Billing `0,7%` = **`1,89%`**), o Registoo recebe 10 meses de caixa na hora (financia tráfego pago e migração para ME!) e economiza `~3%` em taxa de cartão — a economia de taxa ajuda a bancar o desconto anual!
     - No **Mensal via Pix Automático (Stripe)**: **não** precisa dar desconto de preço (ou no máximo testar 5% no futuro); a conveniência de "não ocupar limite do cartão da clínica" + taxa de `1,89%` já melhora conversão e sobe a margem líquida em `+3 pontos percentuais`!

---

## 5. BLOCO C — Alavancas de Conversão do Plus

### 5.1 O recorte "gestão" (Fechamento do mês + Relatórios) se sustenta sozinho?
- **Veredicto franco (`INFERÊNCIA`):** **PARCIALMENTE.**
  - **Sustenta muito bem** para clínicas com **3+ profissionais** — **DESDE QUE** o Basic seja restrito a **1–2 profissionais** e o **Fechamento consolidado + Relatórios PDF/planilha** fiquem de fato exclusivos do Plus (e apareçam com destaque na landing!).
  - **NÃO se sustenta sozinho** se o Basic continuar aceitando **5 profissionais** e liberando o Painel Assistencial completo com visão por profissional — porque uma clínica pequena de 4 terapeutas consegue olhar a tela do Painel e anotar os totais numa folha em 5 minutos para economizar `R$ 70–90/mês`.
- **Evidência direta dos concorrentes (`[FONTE VERIFICADA — 2026-12-12]`):**
  - **`Psynote`:** separa `Individual` (`R$ 14,99/pac`) de `Clínicas` (`R$ 29,99/pac` — exatamente o dobro!) dizendo literalmente no site: *"Ficam de fora só as partes de equipe, como **repasse, lote de convênio (TISS), conferência**."*
  - **`ComportaTUDO`:** cobra **+R$ 20/paciente/mês** para subir de `Essencial` (`R$ 59,90`) para `Gestão` (`R$ 79,90`), e a lista do que justifica o upgrade é exatamente: **repasse automático de terapeutas, módulo financeiro, convênios/tabelas de preços, pacotes mensais e permissões personalizáveis**.
  - **`Terapee`:** separa `Individual` (1 usuário) de `Clínica` (até 15 usuários) por **convênios, repasse por profissional e acesso para recepção/financeiro**.

### 5.2 Ranking de Alavancas Candidatas para Upgrade `Basic → Plus` (por força da evidência)

| Ordem | Alavanca de Upgrade | Força da evidência | Base de evidência | Custo técnico / prazo |
|---|---|---|---|---|
| **1º** | **Teto de profissionais (Basic = 2 prof → Plus = 10 prof) + Papéis de equipe (Gestor/Financeiro vs. Terapeuta)** | **MUITO ALTA** `[FONTE VERIFICADA]` | Usado como principal divisor em `ZenFisio`, `Terapee`, `Psynote`, `ABA Digital` e literatura PLG B2B saúde. Crescer de 2 para 3 profissionais é um evento real de expansão de receita da clínica — o upgrade é aceito sem fricção. | **Baixo** (ajuste de catálogo/limites + papéis já existentes). |
| **2º** | **Fechamento do mês (repasse por sessão) + Relatório PDF Auditável "Sessões do Paciente" (com folha de assinaturas, CRP/conselho, QR e perímetro)** | **ALTA** `[FONTE VERIFICADA]` | Dor confirmada na clínica fundadora (`product-marketing.md`), na call da sócia (`2026-12-10` — reembolso particular e auditoria rigorosa de convênios) e no upgrade do `Psynote`/`ComportaTUDO`/`Terapee`. Já parcialmente pronto (`/support/fechamento-do-mes-e-sessoes-do-paciente`)! | **Baixo / Médio** (já existe base no app; falta gating claro no Plus + folha de assinaturas/carimbo + vitrine). |
| **3º** | **Transparência passiva para a família (link/resumo mensal sem app e sem senha)** | **MÉDIA-ALTA** `[FONTE VERIFICADA + HIPÓTESE]` | Reviews 1★ do `Odapp` (famílias odiando portal com 1 e-mail por filho) + dor recorrente de pais contestando atendimentos. Entregar à clínica no Plus um "resumo verificável do mês para enviar no WhatsApp da mãe em 1 clique" diferencia o Plus sem criar trabalho para a família. | **Médio** (roadmap futuro; alinhado 100% ao DNA Zen Tech). |
| **4º** | **Alertas leves de pendência assistencial (evolução não preenchida / divergência de perímetro / resumo semanal para o gestor)** | **MÉDIA** `[HIPÓTESE DE CAMPO]` | Resolve a sub-dor *"Sexta-feira 21h cobrando evolução no WhatsApp"* (`marketing/dores-e-subdores.md`). **Trava obrigatória:** sempre formulado como pendência documental da sessão do paciente, nunca alerta de atraso ou cobrança de horário do profissional. | **Médio** (e-mail/notificação semanal via Resend). |
| **5º** | **Visão financeira simples de repasse (valor configurável por sessão/profissional → total estimado a repassar no mês)** | **MÉDIA** `[FONTE VERIFICADA]` | `ComportaTUDO`, `Psynote` e `Terapee` monetizam "repasse automático" no plano Gestão/Clínica. No Registoo, multiplicar automaticamente `sessões validadas × valor combinado por sessão` transforma o Fechamento de "contagem" em "fechamento pronto para pagar" (sem virar ERP contábil). | **Médio** (avaliar no backlog pós-Programas). |

### 5.3 Voz do Cliente: O que gestores fazem à mão hoje no fechamento
- **Repasse por sessão (`[FONTE VERIFICADA — product-marketing.md + call 2026-12-10]`):** hoje a clínica cruza agenda, confirmações perdidas no WhatsApp e folhas assinadas para contar quantas sessões cada terapeuta realizou e calcular o repasse — gerando erro, desgaste com a equipe e perda da sexta-feira à noite.
- **Auditoria e reembolso de convênio (`[FONTE VERIFICADA — call sócia 2026-12-10 + blog]`):** operadoras estão mais rígidas (inclusive exigindo token/comprovação por sessão em vários casos) e famílias que pedem reembolso no plano de saúde precisam de relatório mensal limpo com datas, horários, assinatura e registro de conselho (CRP/CREFITO/CRFa) do profissional.
- **Compilação de evolução/supervisão ABA (`[FONTE VERIFICADA — alinhamento 2026-11-29 + setor ABA]`):** terapeutas anotam em papel/planilha/app instável (`SpinCare`, `IW-Mobile`, `+Vidas` com dezenas de relatos 1★ de travamento e perda de evolução em `2025–2026`) e supervisores gastam horas montando gráficos e documentos manualmente.

---

## 6. BLOCO D — Custos, Taxas, Gateways e o Próximo Ano (2027)

### 6.1 Taxas Reais e Atuais da Stripe Brasil (`[FONTE VERIFICADA — lidas em 2026-12-12]`)

Fontes oficiais conferidas diretamente hoje:
- [`https://stripe.com/br/pricing`](https://stripe.com/br/pricing)
- [`https://stripe.com/br/pricing/local-payment-methods`](https://stripe.com/br/pricing/local-payment-methods)
- [`https://stripe.com/br/billing/subscriptions/pricing`](https://stripe.com/br/billing/subscriptions/pricing)
- [`https://docs.stripe.com/payments/pix`](https://docs.stripe.com/payments/pix)

| Item Stripe Brasil | Estimativa interna anterior | **Taxa oficial verificada (`2026-12-12`)** | Status |
|---|---|---|---|
| **Cartão nacional (crédito/débito)** | `3,99% + R$ 0,39` | **`3,99% + R$ 0,39`** por transação realizada | **CONFIRMADA** `[FONTE VERIFICADA]` |
| **Cartão internacional** | `+2%` | **`+2%`** adicional sobre a tarifa de cartão | **CONFIRMADA** `[FONTE VERIFICADA]` |
| **Pix (avulso e recorrente)** | `1,19%` *(não sabia se servia p/ recorrência)* | **`1,19%`** por Pix pago — **E SUPORTA ASSINATURA RECORRENTE VIA PIX AUTOMÁTICO!** | **CONFIRMADA + DESCOBERTA-CHAVE** `[FONTE VERIFICADA]` |
| **Boleto bancário** | Não detalhado | **`R$ 3,45`** por boleto pago | **CONFIRMADA** `[FONTE VERIFICADA]` |
| **Stripe Billing (Assinaturas — pay-as-you-go)** | `~0,7%` *(marcado como divergente)* | **`0,7%` do volume de faturamento** (sem mensalidade fixa) | **CONFIRMADA NA PÁGINA OFICIAL** `[FONTE VERIFICADA]` |
| **Stripe Invoicing (fatura avulsa)** | — | `0,4%` por fatura avulsa paga | `[FONTE VERIFICADA]` |
| **Contestação (Chargeback)** | Fora da conta | `R$ 55,00` por disputa *(busca web; não conferido na página BR principal)* | `[SEM FONTE — REVISAR ANTES DE CITAR]` |

> **Descoberta estratégica sobre Pix Recorrente na Stripe (`[FONTE VERIFICADA — docs.stripe.com/payments/pix, 2026-12-12]`):**
> A documentação oficial da Stripe confirma que **o Pix Automático (lançado pelo Banco Central em 16/06/2025, Res. BCB nº 402/2024) já funciona nativamente no Stripe Checkout (modo assinatura), Payment Links e Billing em `BRL`!** O cliente autoriza o mandato uma única vez no app do banco (inclusive com suporte a *free trial* via `SetupIntent` sem cobrança inicial, e pré-aviso bancário de 3 dias antes de cada renovação).
> **Impacto imediato no custo:** a taxa total no `Plus R$ 159` despenca de **`R$ 7,85 (4,94%)`** no cartão para **`R$ 3,01 (1,89%)`** no Pix Automático — **sem trocar de gateway**! *(Atenção técnica para validar no painel Stripe: checar se o Pix Automático já está habilitado na conta do Registoo e se aceita pagadores PJ além de PF, já que a adesão de bancos PJ ao Pix Automático do BC vem evoluindo gradualmente.)*

### 6.2 Vale Trocar de Gateway no Médio/Longo Prazo? (Comparativo Real — `2026-12-12`)

| Gateway | Mensalidade fixa | Cartão à vista (padrão) | Pix / Pix Automático | Boleto | NFS-e integrada? | Antecipação / Recebimento | Estabilidade & Risco de migração | Fonte e data |
|---|---|---|---|---|---|---|---|---|
| **Stripe Brasil** *(atual)* | **R$ 0** | `3,99% + R$ 0,39` (+`0,7%` Billing = **`4,69% + R$ 0,39`**) | **`1,19%`** (+`0,7%` Billing = **`1,89%`**) · **Pix Automático nativo** | `R$ 3,45` | **Não** (exige conector externo: eNotas / Focus NFe / NFe.io) | Padrão de liquidação Stripe (sem taxa extra de antecipação D+30 como subadquirentes BR) | **Alta estabilidade**, melhor motor de dunning/recovery (anuncia recuperação de 55% de falhas). **Risco de migração: ZERO.** | `[FONTE VERIFICADA]` ([stripe.com/br/pricing](https://stripe.com/br/pricing), 2026-12-12) |
| **Asaas** *(já usado antes)* | **R$ 0** | **`2,99% + R$ 0,49`** *(promo 3 meses: `1,99% + R$ 0,49`)* | **`R$ 2,15`** *(promo 3 meses: `R$ 1,08`)* · **Pix Automático nativo** | `R$ 2,15` *(promo `R$ 1,08`)* | **Sim** (`R$ 0,49` por nota emitida) | Antecipação cartão: `1,25%/mês` (ou grátis no Tap/condições) | Boa para PME/NFS-e, mas **Registoo já migrou dele para a Stripe**; voltar exige reescrever webhooks/billing e pedir recadastro de cartão aos assinantes. | `[FONTE VERIFICADA]` ([asaas.com/precos-e-taxas](https://www.asaas.com/precos-e-taxas), 2026-12-12) |
| **Vindi** | **A partir de `R$ 299/mês`** *(Pro `R$ 499`)* | + taxas de transação (negociadas) | Sim (via adquirente/parceiro) | Sim | Via integrações | Depende da adquirente | Excelente motor de recorrência B2B, mas **mensalidade de `R$ 299` inviabiliza abaixo de 150–200 clínicas**. | `[FONTE VERIFICADA]` ([vindi.com.br/precos](https://vindi.com.br/precos/), 2026-12-12) |
| **AbacatePay** | **R$ 0** | Não exibida em texto estático na home *(calculadora JS)* | **`R$ 0,80` fixo** (avulso; assinaturas anunciadas na home, sem doc pública de Pix Automático conferida) | `R$ 2,50` | Não destacado | Pix na hora | Gateway jovem focado em builders; ótimo preço de Pix fixo, mas maturidade e dunning de cartão inferiores à Stripe. | `[FONTE VERIFICADA]` ([abacatepay.com](https://www.abacatepay.com/), 2026-12-12) |
| **Pagar.me (agora Stone Digital) / Iugu / Mercado Pago** | Variável (`R$ 0` MP / Pagar.me; Iugu sob consulta) | Pagar.me virou **Stone Digital** (sem tabela aberta na URL `/taxas`); Iugu `/precos` deu **404**; MP não exibiu tabela numérica na página de ajuda | MP e Iugu oferecem Pix/recorrência | Sim | Iugu/parceiros | D+1 a D+30 conforme taxa | Sem vantagem líquida clara que justifique migração na escala de 2–100 clínicas. | `[FONTE VERIFICADA]` (páginas lidas sem tabela aberta em 2026-12-12) |

#### Comparação financeira real por escala (`ARPU = R$ 159/mês`, cálculo exato)

| Escala (Receita/mês) | Stripe 100% Cartão | **Stripe 50% Cartão / 50% Pix Auto** | Stripe 100% Pix Auto | Asaas 100% Cartão | Asaas 50/50 | Vindi (base + est. cartão) |
|---|---|---|---|---|---|---|
| **10 clínicas** (`R$ 1.590`) | `R$ 78` | **`R$ 54`** | `R$ 30` | `R$ 52` | `R$ 37` | `~R$ 355` |
| **50 clínicas** (`R$ 7.950`) | `R$ 392` | **`R$ 271`** | `R$ 150` | `R$ 262` | `R$ 185` | `~R$ 578` |
| **100 clínicas** (`R$ 15.900`) | `R$ 785` | **`R$ 543`** | `R$ 301` | `R$ 524` | `R$ 370` | `~R$ 857` |

- **Veredicto direto (Bloco D.2): NÃO TROCAR A STRIPE NA ESCALA DE 2 A 100 CLÍNICAS.**
  - **Por quê:** entre 50 e 100 clínicas, a economia de migrar de `Stripe 50/50` para `Asaas 50/50` é de apenas **`R$ 86 a R$ 173/mês`** — valor irrisório diante do custo de desenvolvimento, da perda de estabilidade/recovery de cartão e do risco de **churn involuntário** ao forçar clientes ativos a recadastrarem cartão (cartões tokenizados na Stripe exigem processo formal PCI para portabilidade).
  - **O que fazer em vez de trocar:** **habilitar Pix Automático na própria Stripe** (corta o custo do gateway em até 62% sem migrar nada!) e, quando o volume de notas fiscais justificar (>20–30 clínicas), plugar emissor barato de NFS-e (ex.: Focus NFe / NFe.io / eNotas) via webhook da Stripe.
  - **Quando reavaliar gateway:** apenas acima de **150–200 clínicas (`R$ 25–35 mil+/mês`)** — começando por **negociar taxa personalizada (IC+) com a própria Stripe** — ou se a adaptação técnica ao *Split Payment* em 2027/2028 exigir um subadquirente local integrado à NFS-e.

### 6.3 MEI → ME e Reforma Tributária de 2027 (O que é certo, provável e proposta)

> **⚠️ Aviso obrigatório:** pesquisa informativa com base na legislação vigente lida em `2026-12-12`. **Decisões de enquadramento, CNAE, Fator R e regime fiscal devem ser fechadas com contador ou advogado tributarista.**

#### Alerta Crítico Imediato: MEI e CNAE de SaaS (`[FONTE VERIFICADA — Resolução CGSN nº 140/2018, Anexo XI]`)
- **O QUE É CERTO (LEI VIGENTE HOJE):**
  1. **SaaS / desenvolvimento e licenciamento de software (`CNAEs 6201-5/01`, `6202-3/00`, `6203-1/00`) NÃO são atividades permitidas no MEI.** O Anexo XI da Resolução CGSN nº 140/2018 permite apenas atividades periféricas de informática (manutenção de computador, instrutor de informática, instalador de rede, comércio de suprimentos). Operar SaaS faturando sob CNAE incompatível no MEI expõe a empresa a **desenquadramento retroativo com multa e juros**.
  2. **MEI não pode ter sócio.** Como o Registoo tem sociedade/divisão com a sócia (e já projeta escala B2B com emissão de NFS-e para clínicas), a migração para **ME (LTDA ou SLU)** no **Simples Nacional** **não deveria esperar o teto de R$ 81 mil (~49 clínicas)** — precisa entrar na pauta com o contador **agora**, antes de escalar vendas.
  3. **Regra do Fator R no Simples Nacional (LC 123/2006):** os CNAEs de desenvolvimento/licenciamento de software (`6202/6203`) são tributados pelo **Anexo V (alíquota inicial `15,5%`)**, **a menos que** a folha de pagamento + pró-labore nos últimos 12 meses seja **`≥ 28%` da receita bruta**, o que migra a empresa para o **Anexo III (alíquota inicial `6%`)**.
     - *Conta prática (`INFERÊNCIA` para validar com contador):* no Anexo III com pró-labore de 28% da receita, paga-se `6%` de DAS + `11%` de INSS sobre os 28% (`3,08%` da receita) = **`~9,08%` de carga efetiva inicial** (mais eventual IRPF sobre o pró-labore quando passar da faixa isenta). Sem Fator R (Anexo V), pula para **`15,5%` direto**. **A estimativa interna de "10% de imposto" só se sustenta SE o contador estruturar corretamente o Fator R (Anexo III)!**

#### Reforma Tributária de 2027 (EC 132/2023 + LC nº 214/2025) — Mapa de Certeza

| Nível | O que muda em 2027 para um SaaS no Brasil | Impacto direto no Registoo (margem e preço) |
|---|---|---|
| **CERTO (já em lei — LC nº 214/2025)** `[FONTE VERIFICADA]` | • **01/01/2027:** entra em vigor pleno a **CBS** (federal, substituindo PIS/Cofins) e começa a alíquota-teste do **IBS** (`0,1%`, estadual/municipal).<br>• **Simples Nacional continua existindo**, recolhendo no DAS; porém a LC 214/2025 criou a opção do **regime híbrido** (recolher CBS/IBS por fora para transferir crédito integral ao cliente B2B).<br>• **Princípio do destino** (imposto no município/estado do cliente) e adaptação obrigatória da **NFS-e** (padrão nacional com campos de CBS/IBS).<br>• **Split Payment** (retenção automática de CBS/IBS na liquidação de cartão/Pix/boleto) previsto em lei, com entrada gradual. | • **Para o Registoo no Simples (DAS puro):** a alíquota do Simples **não salta automaticamente** para a alíquota-padrão do IVA (~26–28% no futuro), porque o Simples foi preservado.<br>• **Quem compra o Registoo (clínicas pequenas/autônomos)?** A maioria das clínicas pequenas/médias de terapias também está no **Simples Nacional ou Lucro Presumido** (não aproveita crédito amplo de IVA como grandes indústrias). Portanto, **permanecer no Simples DAS puro (com Fator R) tende a ser muito mais vantajoso** que ir para o regime híbrido — evitando aumento de carga tributária e preservação de margem! *(Validar caso a caso se vender para redes Enterprise no Lucro Real.)* |
| **PROVÁVEL (regulamentação em curso para 2027)** `[FONTE VERIFICADA]` | • **Implantação gradual e facultativa do Split Payment em operações B2B ao longo de 2027**, com testes a partir do 1º trimestre/2027.<br>• **Adequação obrigatória de emissores de NFS-e** (padrão nacional) e sistemas de cobrança para destacar CBS/IBS mesmo em empresas do Simples. | • Se o Split Payment alcançar cobranças do Simples/híbrido, acaba o *float* de caixa (o imposto sai na hora do pagamento, não no dia 20 do mês seguinte).<br>• Pode gerar pequeno custo mensal de software emissor de NFS-e (`R$ 50–100/mês`) integrado à Stripe. |
| **PROPOSTA (NÃO APROVADO — não contar com isso)** `[FONTE VERIFICADA]` | • **Elevação do teto do MEI** (PLPs debatendo R$ 130–144 mil/ano) e atualização da tabela do Simples Nacional: **continuam em tramitação / não aprovados** (teto vigente do MEI segue `R$ 81 mil/ano`). | • Irrelevante para o Registoo no longo prazo porque **CNAE de SaaS já não cabe no MEI** e há sociedade. |

### 6.4 Piso de Clínicas e de Preço Médio (Break-Even e Sustentação)

Base de cálculo exata (stack definitivo em ME: **Infra fixa `R$ 400`** [Railway Pro `R$ 210` + Vercel Pro `R$ 140` + Domínio/R2 `R$ 50`] + **Contador `R$ 300`** = **`R$ 700/mês` de custo fixo caixa**; dados por clínica `R$ 1/mês`; suporte/onboarding valorizado **`R$ 35/clínica/mês`**; dólar de planejamento `R$ 7,00` da pesquisa anterior). *(Nota: acima de ~50 clínicas entram Sentry `R$ 182` + aumento de contador/infra, elevando o fixo para ~`R$ 1.000–1.200/mês`.)*

| Cenário (ARPU / Gateway / Regime) | Margem de contribuição (caixa / clínica) | **Piso p/ empatar CAIXA** (Fixo `R$ 700`) | **Piso p/ empatar c/ TEMPO** (`+R$ 35/cli`) | **Clínicas p/ sobrar `R$ 5.000/mês` (caixa)** |
|---|---|---|---|---|
| **Se Basic canibalizar tudo (`R$ 89`)** · Stripe Cartão · Anexo III (`10%`) | `R$ 74,54` | **10 clínicas** | **18 clínicas** | **77 clínicas** |
| **Se Basic canibalizar tudo (`R$ 89`)** · Stripe Cartão · Anexo V (`15,5%`) | `R$ 69,64` | **11 clínicas** | **21 clínicas** | **82 clínicas** |
| **Grade Atual (`ARPU R$ 137,50`)** · Stripe Cartão · Anexo III (`10%`) | `R$ 115,91` | **6 clínicas** | **9 clínicas** | **50 clínicas** |
| **Grade Atual (`ARPU R$ 137,50`)** · Stripe Cartão · Anexo V (`15,5%`) | `R$ 108,35` | **7 clínicas** | **10 clínicas** | **53 clínicas** |
| **Versão B (`ARPU R$ 152,00`)** · Stripe Cartão · Anexo III (`10%`) | `R$ 128,28` | **6 clínicas** | **8 clínicas** | **45 clínicas** |
| **Grade EDITH (`ARPU R$ 175,00`*)** · Stripe Cartão · Anexo III (`10%`) | `R$ 147,90` | **5 clínicas** | **7 clínicas** | **39 clínicas** |
| **Grade EDITH (`ARPU R$ 175,00`*)** · **Stripe 50% Pix Auto** · Anexo III (`10%`) | **`R$ 150,54`** | **5 clínicas** | **7 clínicas** | **38 clínicas** |
| **Grade EDITH (`ARPU R$ 175,00`*)** · Stripe Cartão · Anexo V (`15,5%`) | `R$ 138,28` | **6 clínicas** | **7 clínicas** | **42 clínicas** |

*\*Mix EDITH ilustrativo (`40% Basic R$ 89` + `40% Plus R$ 179` + `20% Pro R$ 339` = `R$ 175,00`, sem nem contar add-ons). Mesmo num mix mais conservador (`50% Basic` / `35% Plus` / `15% Pro` + `15%` add-on ABA `R$ 99` = `R$ 172,85`), o resultado é praticamente idêntico.*

#### O que MAIS pesa na sustentação (ranking de impacto real)
1. **Tempo de suporte e onboarding (`~20% a 25%` da receita se manual):** é o maior ladrão silencioso de margem. Automatizar onboarding, manter Central de Ajuda limpa e evitar clientes de ticket muito baixo (`< R$ 79`) protege o negócio mais do que qualquer negociação de centavos em gateway.
2. **Enquadramento fiscal (`10%` no Anexo III c/ Fator R vs. `15,5%` no Anexo V):** errar o Fator R custa **`5,5 pontos percentuais` de receita bruta** — quase o dobro da diferença inteira entre Stripe Cartão e Pix!
3. **ARPU / Prevenção de canibalização:** a diferença entre deixar as clínicas presas no Basic (`R$ 89`) e conduzir o mix para `ARPU R$ 175` **corta pela metade** o número de clínicas necessárias para gerar `R$ 5.000/mês` de sobra (de **77–82 clínicas** para **38–42 clínicas**!).
4. **Taxa de pagamento (`5% → 1,89%` com Pix Automático na própria Stripe):** ganho limpo de `+3 p.p.` sem trocar de plataforma.
5. **Infraestrutura por cliente (`~R$ 0,15/paciente/mês`):** irrelevante na decisão de preço.

- **Piso recomendado de sustentação para o planejamento:**
  - **Piso mínimo de ARPU (preço médio):** **`≥ R$ 150/clínica`** (meta saudável pós-Programas ABA: **`R$ 175 a R$ 200+`**).
  - **Piso mínimo de clínicas para "pagar as contas de ME" (zero prejuízo com tempo valorizado):** **`~8 a 10 clínicas`** no mix saudável (e **`~40 clínicas`** para gerar uma base líquida de `R$ 5.000/mês` antes de salários plenos).

---

## 7. Meta-aprendizado da Busca

### O que foi pesquisado e verificado com sucesso
- **Vitrine completa do Registoo ao vivo (`2026-12-12`):** home, 6 tópicos da Central de Ajuda (incluindo o artigo de Relatórios de `2026-12-08`), blog, Privacidade e Termos, cruzados com `apps/landing/src/config/plans.ts` e `.agents/MUDANCAS.md` — revelando **6 divergências concretas** que não estavam no radar.
- **Concorrentes ABA e clínicas com preço aberto oficial (`2026-12-12`):** `Psynote`, `ABAPlay`, `ComportaTUDO`, `ABA Digital`, `ZenFisio`, `PSIO`, `Terapee` (estrutura e entrada), além da base verificada em `2026-12-09` (`ABA+`, `ODAPP`, `NeoAba`, `bHave`, `Átrio`, `+Vidas`, `Hausecare`, `LonVi`) e a checagem direta do `abanotes.ai/pricing` (derrubando o dado antigo do `docs/business`).
- **Parâmetros oficiais de capacidade:** resoluções do `COFFITO` (`387/2011` e `444/2014`), `CFFa` (`419/2012` e alterações) e diretriz do `CFP`.
- **Gateways e Tributação (`2026-12-12`):** páginas oficiais da **Stripe Brasil** (`/pricing`, `/local-payment-methods`, `/billing/subscriptions/pricing` e **`docs.stripe.com/payments/pix`** confirmando **Pix Automático em assinaturas**!), **Asaas** (`/precos-e-taxas` — capturando a tarifa atualizada de `R$ 2,15` no Pix/boleto, que buscas genéricas ainda listavam como `R$ 1,99`), **Vindi** (`/precos`), **AbacatePay**, **Resolução CGSN nº 140/2018 (Anexo XI)** e **LC nº 214/2025**.

### O que NÃO conseguiu confirmar (e por quê)
1. **Preços exatos dos planos `Clínica` e `Clínica Max` da `Terapee` (`terapee.com.br`):** o HTML estático mostrou *"a partir de R$ 79/mês"*, os 3 cards e o desconto anual `-20%`, mas os valores dos 2 planos maiores são renderizados via estado JS.
2. **Tabelas abertas de `PsicoManager`, `Afya iClinic`, `Feegow`, `SimplesAgenda`, `Iugu`, `Pagar.me (Stone Digital)` e `Mercado Pago`:** retornaram SPA vazio (`PsicoManager`), HTTP 404 (`/planos` do `iClinic`, `ABA+`, `Iugu`), HTTP 403 (`SimplesAgenda`), migração de marca sem tabela aberta (`Pagar.me → Stone Digital`) ou central de ajuda sem números fixos (`Mercado Pago`). Números desses players ficaram explicitamente marcados como `[SEM FONTE — REVISAR ANTES DE CITAR]` quando citados por síntese.
3. **Taxa de cartão da `AbacatePay`:** a página inicial só exibe Pix (`R$ 0,80`) e Boleto (`R$ 2,50`) em texto estático; cartão exige interação na calculadora JS.
4. **Valor exato de chargeback na Stripe Brasil** (`R$ 55,00` veio de síntese web, não da página `/br/pricing` lida diretamente) e **adesão de bancos PJ ao Pix Automático na Stripe** (exige teste prático no painel real da conta Stripe do Registoo).
5. **Preços fechados dos 8 concorrentes consultivos** (`ABA+`, `ODAPP`, `NeoAba`, `bHave`, `Átrio`, `SpinCare`, `IW Software`, `Hausecare`), que ocultam valores atrás de reuniões comerciais.

### O que trouxe ouro vs. o que trouxe ruído
- **Ouro:** abrir **diretamente as páginas oficiais de preço e documentação técnica** (`stripe.com/br`, `docs.stripe.com/payments/pix`, `asaas.com/precos-e-taxas`, `comportatudo.com.br`, `psynote.com.br`, `abadigital.com.br`, `zenfisio.com`, `registoo.com.br`) desmontou 3 premissas internas antigas de uma vez (Asaas já subiu Pix para `R$ 2,15`; Stripe já tem Pix Automático em assinatura; "ABANotes R$ 350–600" era dado fantasma; e os add-ons atuais quebram a escada do Plus).
- **Ruído:** comparativos de blog de terceiros (que repetiam taxas desatualizadas de 2023/2024 do Asaas e da Stripe e misturavam preços de terapia ABA para pais com preços de software ABA).

### O que faria a seguir (próximos passos recomendados)
1. **Decisão de alinhamento Gabriel + Sócia:** definir se adotam a correção imediata da capacidade (`Basic: 2 prof / 20 pac`, `Plus: 10 prof / 35 pac`), o ajuste dos add-ons e o plano anual ("2 meses grátis").
2. **Consulta rápida com contador especializado em SaaS/TI (prioridade alta):** validar **hoje** a migração MEI → ME (SLU/LTDA com sócia), o CNAE correto (`6203-1/00` / `6202-3/00`), a engenharia do **Fator R (Anexo III vs. V)** e a emissão de NFS-e integrada ao volume da Stripe.
3. **Teste técnico no painel Stripe:** confirmar se o **Pix Automático** já está liberado para a conta do Registoo e testar um ciclo em sandbox (inclusive com conta PJ).
4. **Pesquisa complementar já no backlog (`2026-12-10`):** aprofundar **exigências de reembolso de planos de saúde e auditoria** (folha de assinaturas, carimbo/conselho, token/QR) para transformar o relatório do Plus numa alavanca de conversão ainda mais forte.
5. **Na alpha de Programas ABA (com as 2 clínicas):** medir semanalmente taxa de preenchimento pelos ATs no celular, tempo economizado pela supervisão e fazer a pergunta direta de disposição a pagar (`R$ 99` add-on vs. `Pro R$ 329–349`) antes de travar o preço em produção.
