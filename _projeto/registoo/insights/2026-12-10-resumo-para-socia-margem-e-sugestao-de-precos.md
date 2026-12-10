---
date: 2026-12-10
projeto: registoo
type: insight
status: open
priority: medium
tags: [precificacao, margem, custos, socia, planos]
---

# Resumo para a sócia: margem hoje e sugestão de valores

Versão enxuta da análise completa em [[2026-12-10-custos-por-cliente-e-projecao-10-50-100-clinicas]]. Os números são
**projeção de planejamento**, não fatura: hoje há 2 clínicas fundadoras em plano Enterprise, e o mix de planos abaixo é
hipótese. Dólar de cálculo R$ 7,00, com gordura.

## O que realmente importa

1. **Evolução e histórico custam centavos.** Um paciente com 16 sessões por mês gera uns R$ 0,15 de infra. Tirar as cotas
   e o limite de histórico não pesa no custo.
2. **O custo de verdade é outro:** taxa da Stripe (~5% de cada mensalidade), imposto, a base fixa de ferramentas (~R$ 400
   por mês no stack definitivo) e o nosso tempo de suporte e onboarding.
3. **Com poucas clínicas, a base fixa come a margem.** Com 10 clínicas, se contarmos o nosso tempo, sobra quase nada.
   A margem melhora com escala, não com preço.
4. **Vercel e MEI vão exigir decisão.** A Vercel gratuita não vale para produto comercial. O MEI estoura em ~49
   clínicas; a migração para ME e a reforma tributária pedem um orçamento único de ~R$ 4 a 9 mil (contador, jurídico,
   INPI).
5. **Mapas:** hoje custam zero; viram custo só se evoluirmos para geocodificar a cada check-in (de ~R$ 250 a ~R$ 1.200 por
   mês com 100 clínicas).

## Para onde vai o dinheiro (custo por mês, valores atuais)

Stack definitivo (Railway Pro, Vercel Pro, Sentry pago), já em regime de ME. Dólar a R$ 7,00.

| Custo | 10 clínicas | 50 clínicas | 100 clínicas | De onde vem |
|---|---|---|---|---|
| Railway (banco, API, backups do Zenckup) | 210 | 245 | 350 | US$ 30 a 50 (plano Pro + uso) |
| Vercel (site e app) | 140 | 140 | 140 | Pro, US$ 20 (o grátis não vale para uso comercial) |
| Resend (e-mails do sistema) | 0 | 0 | 140 | Grátis até ~3 mil e-mails; depois US$ 20 |
| Sentry (monitoramento de erros) | 0 | 182 | 182 | US$ 26, só a partir de ~50 clínicas |
| Domínio, R2 e outros | 50 | 60 | 80 | Estimativa |
| Dados/banco por uso | 10 | 50 | 100 | Centavos por clínica |
| Google Maps | 0 | 0 | 250 | Grátis até 10 mil usos por serviço |
| **Subtotal de infra e serviços** | **410** | **677** | **1.242** | |
| Stripe (~5% da mensalidade) | 68 | 342 | 684 | 3,99% + R$ 0,39 + Billing 0,7% |
| Contador | 300 | 400 | 600 | Estimativa, depois de sair do MEI |
| Imposto (10% da receita) | 138 | 688 | 1.375 | Gordura sobre o Simples |
| **Custo de caixa total** | **916** | **2.107** | **3.901** | |
| Suporte e onboarding (nosso tempo) | 400 | 1.750 | 3.000 | R$ 30 a 40 por clínica |
| **Custo total com o nosso tempo** | **1.316** | **3.857** | **6.901** | |
| Custo por clínica (caixa) | R$ 92 | R$ 42 | R$ 39 | |

Hoje, no Hobby do Railway e com a Vercel grátis, o custo fixo de caixa é de cerca de R$ 50 por mês.

### Gastos únicos (uma vez só)

R$ 4 a 9 mil, estimados: migração de MEI para ME e planejamento da reforma tributária (R$ 1,5 a 3 mil), revisão de
Termos e LGPD (R$ 2 a 5 mil) e registro da marca no INPI (R$ 400 a 1.000).

### Riscos de custo para ficar de olho

- **Dólar:** Railway, Vercel, Resend, Sentry e Maps somam ~US$ 100 a 140 por mês. Cada R$ 1 a mais no dólar custa R$ 100
  a 140 por mês.
- **Mapas:** se a geocodificação passar a rodar a cada check-in, o Maps vai de ~R$ 250 para ~R$ 1.200 por mês com 100
  clínicas.
- **Programas:** mais dados e gráficos podem somar de US$ 10 a 20 por mês no Railway a partir de 50 clínicas.
- **Fora da conta:** IA e OpenBot, e-mail marketing, ferramenta de suporte e chargeback. Reservar 10 a 15% de gordura.

## Versão A: valores atuais (Basic R$ 89, Plus R$ 159, Pro R$ 249)

Mix assumido: 50% Basic, 35% Plus, 15% Pro. Receita média por clínica: R$ 137,50.

| | 10 clínicas | 50 clínicas | 100 clínicas |
|---|---|---|---|
| Receita por mês | R$ 1.375 | R$ 6.875 | R$ 13.750 |
| Custo (caixa) | R$ 916 | R$ 2.107 | R$ 3.901 |
| **Sobra (caixa)** | **R$ 459 (33%)** | **R$ 4.768 (69%)** | **R$ 9.849 (72%)** |
| Sobra descontando o nosso tempo | R$ 59 (4%) | R$ 3.018 (44%) | R$ 6.849 (50%) |

"Caixa" é o dinheiro que sai. "Descontando o nosso tempo" valoriza suporte e onboarding (R$ 30 a 40 por clínica por mês).

## Versão B: valores sugeridos (Basic R$ 89, Plus R$ 179, Pro R$ 299)

| | Atual | Sugerido | Diferença |
|---|---|---|---|
| Basic | R$ 89 | **R$ 89** | igual |
| Plus | R$ 159 | **R$ 179** | +R$ 20 (+12,6%) |
| Pro | R$ 249 | **R$ 299** | +R$ 50 (+20%), já com Programas incluso |

Receita média por clínica: R$ 152 (+10,5%).

| | 10 clínicas | 50 clínicas | 100 clínicas |
|---|---|---|---|
| Receita por mês | R$ 1.520 | R$ 7.600 | R$ 15.200 |
| Custo (caixa) | R$ 937 | R$ 2.213 | R$ 4.113 |
| **Sobra (caixa)** | **R$ 583 (38%)** | **R$ 5.387 (71%)** | **R$ 11.087 (73%)** |
| Sobra descontando o nosso tempo | R$ 183 (12%) | R$ 3.637 (48%) | R$ 8.087 (53%) |
| Ganho sobre a versão A | +R$ 124 | +R$ 619 | +R$ 1.238 por mês |

O custo sobe um pouco porque a Stripe cobra percentual.

### Por que isso não pesa como extorsão

- **O Basic não muda.** É a porta de entrada do autônomo e da clínica pequena, e já está barato para o que entrega.
- **O reajuste vem junto de valor novo.** O Plus passa a ter o Fechamento e os relatórios (hoje só existem no código);
  o Pro passa a incluir Programas, que até onde pesquisamos nenhum concorrente oferece neste formato (a confirmar na pesquisa).
- **A conta por dia continua leve.** Plus a R$ 179 dá R$ 5,97 por dia, ainda abaixo do "menos de R$ 6 por dia" da
  landing. Pro a R$ 299 dá R$ 9,97 por dia.
- **Preço por paciente fica na mesma faixa:** Plus a ~R$ 8,95 por paciente ativo (hoje R$ 7,95); Pro a ~R$ 6,00
  (hoje R$ 4,98). O doc interno de preços cita concorrentes de ABA entre R$ 350 e R$ 600 por mês, número que ainda não foi verificado.
- **Garantias para quem já assina:** manter o preço atual por 12 meses para clínicas atuais e fundadoras, e avisar com
  30 dias de antecedência.

## Leitura honesta

- **Preço não é a maior alavanca.** O reajuste da versão B melhora a margem em 1 a 5 pontos percentuais. O que
  transforma o negócio é chegar a 30 a 50 clínicas e reduzir o tempo de suporte (Central de Ajuda, tutoriais, onboarding
  padronizado).
- **O preço de Programas ainda é hipótese.** Entra como "incluso no Pro" na versão B; o add-on para Basic e Plus (algo
  entre R$ 79 e R$ 99) depende da pesquisa da EDITH e do Fury e da alpha com as nossas duas clínicas.
- **Não aplicar nenhum reajuste antes** de o Fechamento e os relatórios estarem em produção e dos Programas terem passado
  pela alpha.

## Pendências para firmar os números

- Fatura real do Railway, taxa atual da Stripe no painel e valor real do contador.
- Conferir se o CNAE de SaaS cabe no MEI e em qual anexo do Simples entraremos.
- Resultado da pesquisa de preço de Programas (Fury e EDITH).

---

## Versão para WhatsApp (enviada à sócia)

Versão final, mais enxuta que as seções acima. **O que muda em relação a elas:**

- **Cenário atual:** 5 clínicas no Basic (R$ 89), ainda nos recursos gratuitos e no MEI. O Founder de R$ 14,90 ficou de fora.
- **Médio/longo prazo:** todas as clínicas no **Plus**, em vez do mix 50/35/15 das versões A e B. As três variações são só o
  preço do Plus (R$ 159, 179 e 199). O Pro e os Programas ficam fora da conta.
- **Custos fixos:** passam a incluir o contador, somando ~R$ 700 por mês (servidor R$ 210, site e app R$ 140, domínio e
  outros R$ 50, contador R$ 300). Nas seções acima, a "base fixa de ~R$ 400" era só a infra.
- Os números por escala são **diferentes** dos das versões A e B, porque a receita média por clínica passa de R$ 137,50
  (mix) para R$ 159 (Plus). Não misturar as duas leituras.

```text
*Registoo: quanto sobra no nosso bolso*
(projeção, não fatura)

*Resumo:* hoje, com 5 clínicas no Basic e ainda nos recursos gratuitos, sobram uns *R$ 260 por mês*. Com 50 clínicas no Plus a R$ 159, cada uma deixa uns *R$ 114 por mês* no bolso. Com o Plus a R$ 179, uns *R$ 131*.

*Cenário atual: 5 clínicas no Basic (R$ 89), ainda nos recursos gratuitos*
• Faturamento R$ 445 − custo R$ 185 = sobra R$ 260
• O custo é: servidor e domínio R$ 70, cartão R$ 23, dados R$ 5 e imposto do MEI R$ 87
• Custo por clínica: R$ 37

*Cenário médio/longo prazo: todas as clínicas no plano Plus*
(planos pagos, já com os serviços definitivos)

*Com 10 clínicas*
• Plus a R$ 159: faturamento R$ 1.590 − custo R$ 947 = sobra R$ 643
• Plus a R$ 179 (sugestão): faturamento R$ 1.790 − custo R$ 977 = sobra R$ 813
• Plus a R$ 199 (mercado): faturamento R$ 1.990 − custo R$ 1.006 = sobra R$ 984

*Com 50 clínicas*
• Plus a R$ 159: faturamento R$ 7.950 − custo R$ 2.264 = sobra R$ 5.686
• Plus a R$ 179 (sugestão): faturamento R$ 8.950 − custo R$ 2.411 = sobra R$ 6.539
• Plus a R$ 199 (mercado): faturamento R$ 9.950 − custo R$ 2.558 = sobra R$ 7.392

*Com 100 clínicas*
• Plus a R$ 159: faturamento R$ 15.900 − custo R$ 4.217 = sobra R$ 11.683
• Plus a R$ 179 (sugestão): faturamento R$ 17.900 − custo R$ 4.511 = sobra R$ 13.389
• Plus a R$ 199 (mercado): faturamento R$ 19.900 − custo R$ 4.804 = sobra R$ 15.096

*Custo por clínica (Plus a R$ 159):* R$ 95 com 10 clínicas, R$ 45 com 50, R$ 42 com 100. É o custo total dividido pelo número de clínicas.

*O que são os custos fixos (~R$ 700 por mês)*
É o que pagamos todo mês, mesmo com poucas clínicas:
• Servidor e banco de dados: R$ 210
• Site e app: R$ 140
• Domínio, armazenamento e outros: R$ 50
• Contador: R$ 300

*Para ter em mente*
• Aqui todas as clínicas estão no Plus. Se algumas ficarem no Basic, sobra menos; se forem para o Pro, sobra mais.
• O custo sobe de R$ 185 para R$ 947 porque saímos dos serviços gratuitos para assinaturas pagas (servidor, banco, site e app) e do MEI (entram contador e imposto do Simples).
• Com poucas clínicas sobra pouco: os custos fixos pesam mais que tudo.
• Sobra = depois de todos os custos, mas sem contar o nosso tempo de suporte.
• Aumentar preço ajuda pouco. Ganhar escala ajuda muito mais.

*Preciso de você:* o Plus a R$ 179 parece justo para as clínicas?
```

**Ressalvas (não vão na mensagem):** contador (R$ 300 a 600), imposto de 10%, dólar a R$ 7,00 e a tarifa da Stripe
(3,99% + R$ 0,39 + Billing 0,7%, de fontes de terceiros) são estimativas. O Plus a R$ 199 ("mercado") é hipótese ilustrativa:
o benchmark de concorrentes do doc interno de preços não foi verificado. A Vercel Hobby descumpre os termos em produto
comercial e esse custo ainda não aparece no cenário atual.
