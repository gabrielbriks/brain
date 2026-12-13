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

- **Contexto:** Fluxo ponta a ponta em desenho no Stitch (`MIGRATED [C] Programas — fluxo ponta a ponta`, já avançado até W7; W3 a W7 ainda aguardando revisão visual do Claude), apoiado pelas decisões de UX em [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]] e pelo rascunho de domínio em [[2026-12-11-glossario-de-dominio-de-programas-v0]].
- **Objetivo do Gabriel:** Garantir uma UX de alto nível, funcional e prazerosa (fricção zero e clareza do DNA Zen Tech) tanto para quem domina Programas ABA quanto para quem está começando, evitando atrito/estresse ao criar programas e vinculá-los aos pacientes.
- **Cola rápida para a call (o que já fechamos vs. o que falta confirmar):**
  - *Já definido (não precisa rediscutir do zero):* visual limpo Emerald (sem pastas coloridas por área, sem `+` por linha, toca na linha inteira para abrir o protocolo); telas separadas por nível no banco para manter web e PWA leves e consistentes, compensado por busca global por nome ou operante verbal (ex.: tato, mando, CAA); gestor/admin cria e vincula programas na web (item `Programas` na sidebar), profissional executa e coleta na sessão (`Registrar sessão`), sem acesso da família por enquanto; atribuição nos dois sentidos (pelo programa e pela aba Programas do perfil do paciente); barra de progresso com marcador de meta no card; siglas sempre com legenda/texto por extenso; catálogo já nasce com programas pré-definidos.
  - *Em aberto no Glossário v0 para confirmar com ela:*
    1. Conjunto oficial de áreas e subáreas (no laboratório havia 14 áreas e 6 subáreas em Linguagem).
    2. Significado de `DG` e `DVM`, conjunto fechado de siglas de ajuda e se a hierarquia de dicas (`física -> gestual -> independente`) é fixa ou muda por programa.
    3. Unidade de registro na sessão (tentativa a tentativa na hora ou só percentual final), existência de etapas/alvos por programa e valores padrão de critério de domínio (ex.: 80% independente em 3 sessões consecutivas).
    4. Todos os status possíveis (Linha de base, Em aquisição, Em manutenção, Dominado/Pausado/Descontinuado) e se a transição é automática ou manual.
    5. Uso de `Editar` vs. `Duplicar` em programas pré-definidos, quem pode atribuir ao paciente (só gestor ou profissional também) e se o gestor vê contagem de uso ("Em uso por N pacientes") direto no catálogo.
- **Perguntas-guia na conversa:**
  1. Passando pelas telas esboçadas (até W7), a sequência **Banco de Programas -> Área -> Subárea -> Programa -> Vincular ao Paciente -> Coleta na Sessão** flui naturalmente no dia a dia real ou há cliques sobrando/faltando?
  2. Para uma terapeuta ou gestor iniciante em ABA, os campos, pré-definidos e textos deixam o uso leve e prazeroso em vez de intimidador?
- **Critério de saída da call:** Telas validadas (ou lista fechada de ajustes pontuais) + respostas clínicas para fechar o Glossário v1 e destravar o Plan técnico de Programas.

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
- **Perguntas e decisões para alinhar com a sócia:**
  1. **Reserva e momento da virada MEI -> ME + Vercel Pro:** quando acionar o contador para formalizar a ME e assumir a base fixa de transição (~R$ 700/mês recorrente + orçamento único de jurídico/contábil/INPI).
  2. **Ajuste de grade e preços dos planos:** validar a correção do Basic para `2 prof / 20 pac` (R$ 89, sem canibalizar o Plus), Plus de `R$ 159 -> R$ 179` (`10 prof / 35 pac` + Fechamento e Relatórios), e modelo de Programas ABA (incluso no Pro a `R$ 299` ou `R$ 329–349` vs. add-on de `R$ 99` no Basic/Plus, só após alpha). Garantir 12 meses de preço congelado para clínicas atuais/fundadoras.
  3. **Caixa e conversão:** validar ativação de **Pix Automático na Stripe** e **Plano Anual** (~16% de desconto, equivalente a 2 meses grátis) para antecipar caixa e sustentar a virada de infraestrutura.
- **Critério de saída da call:** Acordo sobre o teto de caixa e o momento para virar a chave de infra/ME + definição preliminar da nova escada de preços/planos (para aplicar só após entregas em produção).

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
