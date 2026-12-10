---
date: 2026-12-10
projeto: registoo
type: research
status: open
tags: [custos, precificacao, infra, stripe, tributario, projecao]
---

# Custos por cliente e projeção para 10, 50 e 100 clínicas

Análise pedida pelo Gabriel em 2026-12-10, durante o alinhamento do plan-054 (catálogo único de planos e fim das travas
de histórico e de evolução). Serve de base para repensar pacotes, quantidades e preços. O resumo para a sócia está em
[[2026-12-10-resumo-para-socia-margem-e-sugestao-de-precos]].

> **Tudo aqui é estimativa de planejamento, não fatura.** Dólar de cálculo **R$ 7,00** (gordura; a cotação do dia não
> foi conferida). Itens marcados com ⚠️ são suposição minha, sem fonte. O custo real do Railway e as taxas da Stripe
> devem ser trocados pelos números da fatura quando o gerenciador de custos existir
> (ver [[2026-11-20-gestao-de-custos-mensais-dos-apps]], em `_area/financeiro/logs/`).

## 1. Ponto de partida

- Hoje: Railway **Hobby** (hospeda o banco e o Zenckup, que faz os backups para o R2), Vercel no **free tier**, Resend no
  free. Custo real do Railway informado pelo Gabriel: cerca de US$ 5 a 7 por mês.
- Em produção há 2 clínicas, ambas em plano Enterprise/Founder, e nenhuma bateu em limite. Toda a projeção abaixo é
  hipótese de escala, não receita atual.
- O stack **definitivo** considerado: Railway Pro com uso, Vercel Pro, Resend Pro a partir de ~100 clínicas, Sentry pago.

## 2. Custo de infra por paciente

Base: ~15 KB por sessão no banco e R$ 0,008 a R$ 0,012 de infra por sessão (já com a base fixa rateada), segundo
`docs/business/estimativa-custos-infraestrutura.md` do repositório.

| Cenário | Sessões/mês | Dados novos/mês | Infra/mês | Infra/ano |
|---|---|---|---|---|
| 3x por semana, mês de 4 semanas | 12 | ~180 KB | R$ 0,10 a 0,14 | R$ 1,15 a 1,73 |
| 3x por semana, mês de 5 semanas | 15 | ~225 KB | R$ 0,12 a 0,18 | R$ 1,44 a 2,16 |
| Teto (16 evoluções por mês) | 16 | ~240 KB | R$ 0,13 a 0,19 | R$ 1,54 a 2,30 |

Um paciente no teto gera ~3 MB de dados por ano. **Evolução e histórico custam centavos**: nenhuma cota ou prazo de
retenção se justifica por custo.

## 3. Preços pesquisados (2026-12-10)

| Item | Preço | Observação |
|---|---|---|
| Railway Hobby | US$ 5/mês, com US$ 5 de uso incluído | Pro: US$ 20/mês com US$ 20 de uso |
| Vercel Hobby | grátis, **só uso pessoal e não comercial** | Registoo é comercial: o free tier já foge dos termos. Pro: US$ 20/mês por assento |
| Stripe Brasil, cartão nacional | **3,99% + R$ 0,39** por cobrança | Cartão internacional +2%; Pix 1,19% |
| Stripe Billing | **~0,7%** do volume | Fontes de terceiros divergem; confirmar no painel |
| Resend | Free: 3.000 e-mails/mês, 100 por dia. Pro: US$ 20 para 50.000 | Marketing cobrado à parte |
| Google Maps | 10.000 usos grátis por SKU/mês; Geocoding US$ 5/mil; Autocomplete ~US$ 2,83/mil (tabela legada) | Dynamic Maps e Places Pro não confirmados: ⚠️ ~US$ 7/mil |
| MEI 2026 | DAS de R$ 82 a 87/mês; teto de R$ 81 mil/ano | Propostas de subir o teto (R$ 110 a 144 mil) ainda não aprovadas |
| Reforma tributária | CBS/IBS em teste em 2026; CBS em vigor em 2027 | Para o Simples, destaque de CBS/IBS a partir de 01/01/2027 |

### Stripe por plano (cartão + Billing)

| Plano | Preço | Taxa | % |
|---|---|---|---|
| Basic | R$ 89 | R$ 4,56 | 5,1% |
| Plus | R$ 159 | R$ 7,85 | 4,9% |
| Pro | R$ 249 | R$ 12,07 | 4,8% |

Pix (1,19%) seria bem mais barato; falta validar se serve para cobrança recorrente na Stripe Brasil.

## 4. Projeção por escala

Mix assumido ⚠️: 50% Basic, 35% Plus, 15% Pro (receita média R$ 137,50 por clínica). Regime de ME já em vigor:
contador ⚠️ R$ 300 a 600 e imposto ⚠️ 10% da receita (gordura sobre o Simples).

| | 10 clínicas | 50 clínicas | 100 clínicas |
|---|---|---|---|
| Receita | R$ 1.375 | R$ 6.875 | R$ 13.750 |
| Stripe | 68 | 342 | 684 |
| Infra fixa (Railway, Vercel, Resend, Sentry, domínio, R2) | 400 | 627 | 892 |
| Dados/banco (inclui Zenckup) | 10 | 50 | 100 |
| Google Maps (cenário "evoluído") | 0 | 0 | 250 |
| Contador | 300 | 400 | 600 |
| Imposto (10%) | 138 | 688 | 1.375 |
| **Custo de caixa** | **916** | **2.107** | **3.901** |
| **Margem de caixa** | R$ 459 (33%) | R$ 4.768 (69%) | R$ 9.849 (72%) |
| Suporte e onboarding ⚠️ (R$ 40, 35 e 30 por clínica) | 400 | 1.750 | 3.000 |
| **Margem com o tempo valorizado** | **R$ 59 (4%)** | R$ 3.018 (44%) | R$ 6.849 (50%) |

Custo por clínica (caixa): ~R$ 92, ~R$ 42 e ~R$ 39. Com o tempo incluído: ~R$ 132, ~R$ 77 e ~R$ 69.

Hoje, no Hobby e com a Vercel grátis, o custo fixo de caixa é ~R$ 50 por mês.

## 5. O que muda a decisão

- **Até ~10 clínicas o custo fixo domina.** Com o tempo valorizado, a margem é quase zero. A base fixa (~R$ 400) só se
  dilui a partir de ~30 clínicas.
- **Infra de dados é irrelevante por cliente.** Pesam Stripe, imposto, suporte e a base fixa.
- **O MEI estoura com ~49 clínicas** (R$ 6.750/mês). A migração para ME precisa estar pronta antes. Não foi validado se
  o CNAE de SaaS cabe no MEI nem em qual anexo do Simples o Registoo cai: depende de contador.
- **Vercel Hobby em produto comercial** descumpre os termos hoje; a migração para o Pro entra no custo de qualquer jeito.
- **Dólar:** Railway, Vercel, Resend, Sentry e Maps somam ~US$ 100 a 140/mês no stack definitivo. Cada R$ 1 a mais no
  dólar custa R$ 100 a 140 por mês.
- **Orçamento único de jurídico e tributário** ⚠️ R$ 4 a 9 mil: migração MEI para ME e planejamento da reforma
  (R$ 1,5 a 3 mil), revisão de Termos e LGPD (R$ 2 a 5 mil) e INPI (R$ 400 a 1.000, valor das conversas com a sócia).

## 6. Mapas

Hoje: Google Maps JS (mapa, marcador, auditoria de localização) e Places Autocomplete no endereço; geocodificação por
Nominatim (grátis) e ViaCEP.

| Cenário (100 clínicas) | Uso | Custo/mês |
|---|---|---|
| Atual | ~100 cargas de mapa e ~40 autocompletes por clínica | ~R$ 0 (dentro dos 10 mil grátis) |
| Evoluído | ~150 mapas por clínica, geocodificação pelo Google | ~R$ 250 |
| Pesado | geocodificação reversa a cada check-in (~44 mil/mês) | ~R$ 1.200 (R$ 12 por clínica) |

Risco: o Nominatim público tem política de uso justo e não é feito para volume comercial. A migração para o Google tende
a ser necessária com a escala.

## 7. Programas e Coletas

Tudo ⚠️: o volume de dados por sessão sobe de 3 a 5 vezes (~R$ 1 a 5 de dados por clínica). O peso real é computação para
gráficos: +US$ 10 a 20 de Railway a partir de 50 clínicas. Armazenamento chega a ~12 GB/ano com 100 clínicas, irrelevante.
A alpha com as duas clínicas da sócia deve medir o volume real antes de fixar preço.

## 8. Fora da conta

IA e OpenBot (custo por projeto, não por cliente), e-mail marketing (MillionSend), Cloudflare além do free, ferramenta de
helpdesk e chargeback. Reservar gordura de 10 a 15% sobre o total.

## Fontes

- Railway: https://docs.railway.com/pricing/plans
- Vercel Pro: https://vercel.com/docs/plans/pro-plan
- Google Maps Platform: https://developers.google.com/maps/billing-and-pricing/pricing
- Resend: https://resend.com/pricing
- Stripe (métodos locais, Brasil): https://stripe.com/en-br/pricing/local-payment-methods
- AbacatePay, taxas da Stripe no Brasil: https://www.abacatepay.com/blog/taxas-da-stripe
- Itaú, reforma e MEI: https://blog.itau.com.br/empresas/reforma-tributaria-mei
- Omie, reforma e MEI: https://www.omie.com.br/blog/reforma-tributaria-mei-impactos/
