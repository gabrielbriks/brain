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

## 1. Decisões para bater o martelo

### 1.1. Fluxo e UX de Programas e Coletas (telas do Stitch + fluidez no dia a dia)

- **Contexto:** Fluxo ponta a ponta em desenho no Stitch (`MIGRATED [C] Programas — fluxo ponta a ponta`, já avançado até W7), apoiado pelas decisões de UX em [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]] e pelo rascunho de domínio em [[2026-12-11-glossario-de-dominio-de-programas-v0]].
- **Objetivo do Gabriel:** Garantir uma UX de alto nível, funcional e prazerosa (fricção zero e clareza do DNA Zen Tech) tanto para quem domina Programas ABA quanto para quem está começando, evitando atrito/estresse ao criar programas e vinculá-los aos pacientes.
- **Perguntas e pontos de validação para a sócia:**
  1. **Jornada real do dia a dia:** A sequência **Banco de Programas -> Área -> Subárea -> Programa -> Vincular ao Paciente -> Coleta na Sessão** flui de forma natural na rotina clínica? Falta algum passo ou há cliques sobrando?
  2. **Clareza para diferentes níveis de experiência:** Os rótulos, explicações e programas pré-definidos ajudam quem não domina ABA sem engessar quem já é especialista? (Validar termos e siglas como `DG`, `DVM`, `Critério de domínio`, `Hierarquia de dicas`, `Editar` vs. `Duplicar`).
  3. **Regras de uso que moldam a tela:** Quem pode atribuir programas ao paciente (só gestor ou também profissional), como é o registro na sessão (tentativa a tentativa vs. percentual direto) e quais são os status oficiais do programa (Linha de base, Em aquisição, Em manutenção, etc.).
- **Critério de saída da call:** Telas validadas (ou lista fechada de ajustes pontuais) + respostas clínicas para fechar o Glossário v1 e destravar o Plan técnico de Programas.

### 1.2. Custos, valores e virada de chave (curto, médio e longo prazo)

- **Contexto:** Projeções detalhadas em [[2026-12-10-custos-por-cliente-e-projecao-10-50-100-clinicas]], resumo já enviado em [[2026-12-10-resumo-para-socia-margem-e-sugestao-de-precos]] e pesquisa mais nova de hoje em [[2026-12-12-planos-preco-e-custos]] (EDITH).
- **Mapa de custos e gatilhos de virada de chave (do gratuito para o pago):**
  - **Curto prazo (hoje, recursos gratuitos):** custo fixo de caixa em torno de **R$ 50/mês** (Railway Hobby US$ 5–7, Vercel grátis, Resend grátis, Google Maps grátis, MEI). *Ponto de atenção imediato:* Vercel Hobby proíbe uso comercial (Pro custa ~R$ 140/mês) e o alerta fiscal aponta que SaaS/sociedade exige migração **MEI -> ME** antes de escalar (contador ~R$ 300–600/mês + gasto único estimado de R$ 4 a 9 mil para abertura/contador, Termos/LGPD e INPI).
  - **Médio prazo (~10 a 50 clínicas):** entra o stack pago essencial (Railway Pro ~R$ 210–245, Vercel Pro ~R$ 140, domínio/R2 ~R$ 50, contador ~R$ 300–400; Sentry ~R$ 182 por volta de 50 clínicas). Com 10 clínicas a base fixa (~R$ 700/mês) consome quase toda a margem; o negócio ganha folga real entre **30 e 50 clínicas** (~69–71% de margem de caixa).
  - **Longo prazo (~100+ clínicas):** disparam limites de volume do Resend Pro (~R$ 140/mês acima de 3.000 e-mails/mês), Google Maps (~R$ 250/mês acima de 10 mil usos, podendo subir se geocodificar cada check-in) e planejamento da Reforma Tributária (CBS/IBS em 2027).
- **Perguntas e decisões para alinhar com a sócia:**
  1. **Reserva e momento da virada MEI -> ME + Vercel Pro:** alinhar quando acionar o contador para formalizar a ME e assumir o custo fixo de transição (~R$ 700/mês recorrente + orçamento único de jurídico/contábil/INPI).
  2. **Ajuste de grade e preços dos planos:** validar a correção do Basic (ex.: `2 prof / 20 pac` a R$ 89 para não canibalizar o Plus), o reajuste do Plus (`R$ 159 -> R$ 179` já com Fechamento e Relatórios) e o modelo do módulo de Programas ABA (incluso no Pro a `R$ 299` ou `R$ 329–349` vs. add-on de `R$ 99` no Basic/Plus após a alpha).
  3. **Caixa e conversão:** alinhar ativação de **Pix Automático na Stripe** (reduz taxa de ~5% para ~1,89%) e oferta de **Plano Anual** (~16% de desconto) para antecipar caixa e sustentar os custos fixos iniciais.
- **Critério de saída da call:** Acordo sobre o teto de caixa para virar a chave de infra/ME e definição preliminar da nova escada de preços/planos (para só aplicar após entrega de relatórios/alpha de Programas).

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
