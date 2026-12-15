---
date: 2026-12-12
projeto: registoo
type: insight
status: open
priority: high
tags: [registoo, alinhamento-socia, pauta-reuniao, programas-aba, ux]
---

# Pauta Viva — Próxima Reunião com a Sócia (Registoo)

> Documento vivo para ir acumulando, estruturando e priorizando os tópicos da próxima call com a sócia (data a definir). Ao fechar a reunião, transformar em resumo de decisões e abrir a pauta seguinte.

---

## Overview em 1 minuto

> **Meta da reunião:** sair com o fluxo de Programas e Coletas validado na prática e os novos planos e virada de custos alinhados.

| # | Tema | Foco da conversa | Decisões que precisam sair fechadas |
|---|---|---|---|
| **1.1** | **Fluxo e UX de Programas e Coletas** | Validar as telas do Stitch (até W7) e a fluidez para iniciantes e especialistas | Ajustes de fluxo/linguagem, siglas (`DG`, `DVM`), dicas, registro na sessão, status e quem atribui |
| **1.2** | **Custos, virada de chave e Planos 2027** | Alinhar do gratuito ao pago (curto/médio/longo prazo) e a nova tabela de planos | Momento da virada ME + Vercel Pro, nomes dos planos em PT, valor do Pro (`R$ 329` ou `R$ 349`), Etapa 1 (anual + Pix) |

- **Alinhamentos rápidos:** nenhum item ainda.
- **Estacionamento:** vazio por enquanto.

---

## 1. Decisões para bater o martelo

### 1.1. Fluxo e UX de Programas e Coletas (telas do Stitch + fluidez no dia a dia)

- **Contexto:** Fluxo ponta a ponta em desenho no Stitch (`MIGRATED [C] Programas — fluxo ponta a ponta`). As telas W3 a W7 foram revisadas pelo Claude e readequadas à realidade do Registoo em 2026-12-15 (12 telas aprovadas: W3, W3.1, W4, W4.1, W4.2, W5, W6, W7, W7.1, W7.2), apoiado pelas decisões de UX em [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]] e pelo rascunho de domínio em [[2026-12-11-glossario-de-dominio-de-programas-v0]].
- **Objetivo do Gabriel:** Garantir uma UX de alto nível, funcional e prazerosa (fricção zero e clareza do DNA Zen Tech) tanto para quem domina Programas ABA quanto para quem está começando, evitando atrito/estresse ao criar programas e vinculá-los aos pacientes.
- **Cola rápida para a call (o que já fechamos vs. o que falta confirmar):**
  - *Já definido (não precisa rediscutir do zero):* visual limpo Emerald (sem pastas coloridas por área, sem `+` por linha, toca na linha inteira para abrir o protocolo); telas separadas por nível no banco para manter web e PWA leves e consistentes, compensado por busca global por nome ou operante verbal (ex.: tato, mando, CAA); gestor/admin cria e vincula programas na web (item `Programas` na sidebar), profissional coleta **dentro do atendimento iniciado, no celular** (Iniciar Atendimento → programas do atendimento → registro de cada programa → Finalizar Atendimento → evolução), sem acesso da família por enquanto; programa pré-definido não se edita ("Duplicar e editar"); o termo "plano clínico" não é usado; atribuição nos dois sentidos (pelo programa e pela aba Programas do perfil do paciente); barra de progresso com marcador de meta no card; siglas sempre com legenda/texto por extenso; catálogo já nasce com programas pré-definidos.
  - *Em aberto para confirmar com ela:* ver o **Roteiro de perguntas sobre Programas** logo abaixo (lista única; junta
    as perguntas do Glossário v0 e as da revisão das telas).
- **Perguntas-guia na conversa:**
  1. Passando pelas telas esboçadas (até W7), a sequência **Banco de Programas -> Área -> Subárea -> Programa -> Vincular ao Paciente -> Coleta no atendimento** flui naturalmente no dia a dia real ou há cliques sobrando/faltando?
  2. Para uma terapeuta ou gestor iniciante em ABA, os campos, pré-definidos e textos deixam o uso leve e prazeroso em vez de intimidador?
- **Critério de saída da call:** Telas validadas (ou lista fechada de ajustes pontuais) + respostas clínicas para fechar o Glossário v1 e destravar o Plan técnico de Programas.

#### Roteiro de perguntas sobre Programas (na ordem do canvas)

> **Como conduzir:** abrir o canvas do Stitch na tela indicada em cada pergunta e mostrar antes de perguntar. Em paralelo,
> abrir uma sessão nova do Claude no `registoo-check` com a nota [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]]
> para registrar cada resposta e ajustar as telas na hora. Cada resposta vira entrada do Glossário v1 ou decisão.
> "Nossa proposta" é o que as telas mostram hoje: se ela concordar, basta confirmar.

**A. Banco e criação de programas** *(W1, W2, W3, W3.1)*

1. **Quais são as áreas e subáreas oficiais?** No laboratório havia 14 áreas e 6 subáreas em Linguagem; precisamos do
   conjunto real para o catálogo pré-definido. *Telas:* W1, W2.
2. **O que significam `DG` e `DVM`? A hierarquia de dicas é fixa ou muda por programa?** Existem outros níveis (verbal,
   modelagem, visual)? *Nossa proposta:* hierarquia editável por programa, com "Independente" sempre no fim; os botões da
   coleta seguem essa hierarquia. *Telas:* W3.1, W7.1.
3. **Os exemplos do programa são só ilustração ou são o banco de onde saem os alvos de cada paciente?** Quem define os
   alvos do paciente, e quando? Cada alvo tem seu próprio percentual? Alvo dominado sai e entra outro? *Nossa proposta:* na v0, exemplos em texto ("Tato de
   objetos: bola, carro, livro") e alvo opcional na coleta. *Telas:* W3.1, W4, W7.1. **É a resposta que mais muda o
   modelo de dados.**
4. **Faz sentido um programa da clínica ficar em "Rascunho" antes de ser usado?** *Nossa proposta:* não; nasce ativo.
   *Tela:* W3.1.

**B. Manter programas** *(W4, W4.1, W4.2)*

5. **Ao editar um programa já em uso, a mudança vale para todos os pacientes?** *Nossa proposta:* mudanças no protocolo
   valem a partir do próximo atendimento; critério de domínio e hierarquia só valem para novas atribuições. E o
   pré-definido: "Duplicar e editar" (a cópia vira "Da clínica") atende? *Telas:* W4, W4.1.

**C. Atribuir ao paciente** *(W5)*

6. **Quem pode atribuir programa ao paciente: só o gestor, ou o profissional também?** *Nossa proposta:* gestor/admin
   na web. *Telas:* W5, W6.
7. **O critério de domínio é do programa ou de cada paciente? Quais valores são comuns?** *Nossa proposta:* o programa
   traz um padrão (ex.: 80% em 3 sessões consecutivas) e a atribuição permite personalizar. *Telas:* W3.1, W5.

**D. Acompanhar o paciente** *(W6, W4.2)*

8. **Quais são todas as fases e quem muda a fase?** Linha de base, em aquisição e em manutenção são todas? Existe
   dominado, pausado, descontinuado? Ao atribuir, começa sempre em linha de base? A mudança é automática pelo critério,
   do profissional ou do gestor? *Nossa proposta:* começa em linha de base. *Telas:* W5, W6, W4.2.
9. **Acerto com dica conta no percentual, ou só o independente?** *Nossa proposta:* só o independente. *Telas:* W6,
   W7.1.

**E. Coleta durante o atendimento** *(W7, W7.1, W7.2, no celular)*

10. **Como a coleta é anotada hoje, no papel: tentativa a tentativa, por totais, ou depende da fase?** O modo deveria
    seguir a fase (ex.: tentativa na aquisição, totais na manutenção)? *Nossa proposta:* o profissional escolhe por
    registro ("Por tentativa" ou "Totais"); trocar com dados já anotados pede confirmação. *Telas:* W7.1, W7.2.
11. **Quantos programas, em média, são trabalhados num mesmo atendimento?** Define o peso da lista de programas do
    atendimento. *Tela:* W7.
12. **Dá para finalizar o atendimento sem registrar todos os programas?** *Nossa proposta:* sim; os sem registro
    ficam como "não trabalhados neste atendimento". *Tela:* W7.

*Já respondida:* "plano clínico" não é um termo usado nesse contexto (Gabriel, 2026-12-13); saiu das telas.

### 1.2. Custos, valores e virada de chave (curto, médio e longo prazo)

- **Contexto:** Projeções detalhadas em [[2026-12-10-custos-por-cliente-e-projecao-10-50-100-clinicas]], resumo já enviado em [[2026-12-10-resumo-para-socia-margem-e-sugestao-de-precos]] e pesquisa mais nova de hoje em [[2026-12-12-planos-preco-e-custos]] (EDITH).
- **Cola rápida para a call (números e alertas para ter na mão — projeções com dólar a R$ 7,00):**
  - *Custo de uso clínico é irrisório:* cada paciente gera ~R$ 0,10 a R$ 0,19/mês (~3 MB/ano no teto de 16 sessões/mês). Por isso, manter evoluções e histórico ilimitados não pesa no caixa; o que pesa é a base fixa, imposto, Stripe e nosso tempo de suporte.
  - *Comparativo rápido de caixa (mix atual R$ 89 / R$ 159 / R$ 249 vs. Versão B com Plus R$ 179 e Pro R$ 299):*
    - **Hoje (2 clínicas fundadoras, gratuito + MEI):** ~R$ 50/mês de infra (Railway Hobby US$ 5–7, Vercel/Resend/Maps grátis) + MEI ~R$ 82–87/mês.
    - **10 clínicas (já no stack pago + ME):** receita R$ 1.375–1.520 | custo caixa ~R$ 916–937 | sobra caixa R$ 459–583 (mas descontando nosso tempo de suporte/onboarding, sobra só R$ 59–183).
    - **50 clínicas:** receita R$ 6.875–7.600 | custo caixa ~R$ 2.107–2.213 | sobra caixa **R$ 4.768–5.387 (69%–71%)**.
    - **100 clínicas:** receita R$ 13.750–15.200 | custo caixa ~R$ 3.901–4.113 | sobra caixa **R$ 9.849–11.087 (72%–73%)**.
  - *Gatilhos exatos de virada de chave:*
    - **Curto prazo / Imediato (compliance):** Vercel Hobby proíbe uso comercial (Pro ~R$ 140/mês). Além disso, a pesquisa fiscal de 12/12 alerta que CNAE de SaaS (`6202/6203`) não pode ser MEI e MEI não admite sócio: no Simples Nacional, sem Fator R (>= 28% folha/pró-labore para cair no Anexo III a partir de 6%), entra no Anexo V (15,5%). Prever gasto único de **R$ 4 a 9 mil** (abertura/migração ME, Termos/LGPD, INPI) + contador (**R$ 300–600/mês**).
    - **Médio prazo (~10 a 50 clínicas):** entra Railway Pro (~R$ 210–245/mês) e, por volta de 50 clínicas, Sentry pago (~R$ 182/mês). Base fixa (~R$ 700/mês entre infra + contador) só dilui bem a partir de **30 a 50 clínicas**.
    - **Longo prazo (~100+ clínicas):** Resend Pro (~R$ 140/mês acima de 3.000 e-mails/mês), Google Maps (~R$ 250/mês acima de 10 mil usos; pode ir a ~R$ 1.200 se geocodificar cada check-in) e adaptação à Reforma Tributária (CBS/IBS em 2027). Risco cambial: ~US$ 100–140/mês em dólar (+R$ 1 no dólar = +R$ 100–140/mês).
  - *Achados da pesquisa de planos (12/12):* Basic atual (`5 prof / 10 pac` a R$ 89) + add-on `+20 pac` (R$ 29) = R$ 118 por 25 pacientes, canibalizando o Plus (R$ 159 / 20 pac) e apertando autônomos (que atendem 12–25 pacientes sozinhos). Mercado brasileiro com Programas ABA cobra de R$ 247 a R$ 1.198/mês para 20 pacientes (`ABA Digital`, `Psynote`, `ABAPlay`, `ComportaTUDO`). Stripe Brasil já tem **Pix Automático** (~1,89% vs. ~5% no cartão).
- **Proposta de Planos do Registoo para 2027 (versão simples da EDITH pronta para mostrar/alinhar na call):**

| Plano | Para quem é | Limite de uso | Valor mensal | Valor anual *(pague 10, leve 12)* | O que entra no plano |
|---|---|---|---|---|---|
| **Teste Grátis (30 dias)** | Quem quer conhecer na prática | **3 prof. e 15 pacientes** | **Grátis** *(sem cartão)* | — | Acesso completo para testar com equipe real e ver o Fechamento do mês |
| **Basic** *(Solo e Dupla)* | Profissional autônomo ou dupla | **2 prof. e 20 pacientes** | **R$ 89/mês** | **R$ 74/mês** *(R$ 890/ano)* | Leitura de QR Code com local só na sessão, agenda, evoluções e histórico ilimitados |
| **Plus** *(Clínica)* | Clínica pequena e média com equipe | **10 prof. e 35 pacientes** | **R$ 159 hoje -> R$ 179/mês** | **R$ 149/mês** *(R$ 1.790/ano)* | Tudo do Basic + perfis de equipe + Fechamento do mês (repasse) + Relatórios em PDF e planilha |
| **Pro** *(Clínica ABA)* | Clínica maior ou focada em ABA | **25 prof. e 70 pacientes** | **R$ 249 hoje -> R$ 329 a R$ 349/mês** | **R$ 279 a R$ 290/mês** | Tudo do Plus + **Programas ABA, coletas e gráficos inclusos** + suporte prioritário |
| **Sob medida** *(Enterprise)* | Redes e grandes operações | **Acima de 25 prof. ou 70 pac.** | **Sob consulta** | **Sob consulta** | Múltiplas unidades, implantação acompanhada e atendimento dedicado |

  - *Extras opcionais (crescer num ponto sem trocar de plano):*
    - **Mais 10 pacientes:** `+ R$ 29/mês` (ou pacote de `+20 pacientes` por `+ R$ 59/mês`).
    - **Mais 5 profissionais:** `+ R$ 59/mês` (somente nos planos Plus e Pro).
    - **Módulo Programas ABA:** `+ R$ 99/mês` (para quem está no Basic ou Plus; no Pro já vem incluso).
  - *Implantação em 2 etapas:*
    1. **Etapa 1 (agora):** ajustar os limites (Basic para 20 pacientes, Plus para 35), corrigir os extras e liberar o **plano anual** e o **pagamento recorrente no Pix**.
    2. **Etapa 2 (após testar Programas ABA com as primeiras clínicas):** ativar o extra de Programas ABA (`R$ 99`) e o novo valor do Pro (`R$ 329–349`). **Clientes atuais mantêm o preço antigo garantido por 12 meses.**
- **Perguntas e decisões para alinhar com a sócia:**
  1. **Reserva e momento da virada MEI -> ME + Vercel Pro:** quando acionar o contador para formalizar a ME e assumir a base fixa de transição (~R$ 700/mês recorrente + orçamento único de R$ 4–9 mil para jurídico/contábil/INPI).
  2. **Nomes dos planos em português:** testar com ela o que soa mais natural para colegas donas de clínica e terapeutas: manter `Basic / Plus / Pro` ou adotar **Solo / Clínica / Clínica ABA** (ou **Essencial / Gestão / Completo**).
  3. **Fechar valor único do Pro e confirmar Plus:** travar um único número redondo para o Pro (`R$ 329` ou `R$ 349` — mesmo a R$ 349, empata com plano máximo de generalistas como Terapee e fica abaixo dos softwares ABA) e confirmar o Plus a `R$ 179`.
  4. **Etapa 1 imediata e proteção à base atual:** alinhar a liberação imediata de **Pix Automático na Stripe**, **Plano Anual** (pague 10, leve 12) e reforçar a garantia de **12 meses de preço congelado** para os clientes atuais.
- **Critério de saída da call:** Acordo sobre o teto de caixa/momento para virar a chave de infra/ME + nomes, valores fechados e sinal verde para a Etapa 1 dos planos.

---

## 2. Alinhamentos rápidos

*(Nenhum tópico adicionado ainda.)*

---

## 3. Estacionamento (assuntos fora do foco imediato)

*(Espaço reservado para ideias ou desvios que surgirem antes ou durante a call e não couberem nesta reunião.)*

---

## Referências relacionadas

- [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]]
- [[2026-12-11-glossario-de-dominio-de-programas-v0]]
- [[2026-12-10-alinhamento-socia-programas-precos-estrategias]]
- [[2026-12-10-resumo-para-socia-margem-e-sugestao-de-precos]]
- [[2026-12-10-custos-por-cliente-e-projecao-10-50-100-clinicas]]
- [[2026-12-12-planos-preco-e-custos]]
