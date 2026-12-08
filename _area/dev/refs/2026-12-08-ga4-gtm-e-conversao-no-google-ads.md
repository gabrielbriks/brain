---
date: 2026-12-08
area: dev
type: ref
status: done
tags: [google-analytics, ga4, gtm, google-ads, measurement-protocol, conversao, lgpd, aplicado-registoo, pictae]
---

# GA4 no site, evento de conversão pelo servidor e importação no Google Ads

> Origem: plan-049 e ADR-021 do Registoo Check (2026-11-29 a 2026-12-08).
> Vale para qualquer SaaS com site de divulgação e app separado (Registoo, Pictae, Historuja…).
>
> **Aplicado e resolvido no Registoo** (tag `aplicado-registoo`): em produção desde a v3.23.0, com a conversão
> importada no Google Ads em 2026-12-08. Nos outros projetos ainda não foi aplicado: ao aplicar, acrescentar a
> tag `aplicado-<projeto>`.

## 1. Desenho que funcionou

| Onde | O quê | Por quê |
|---|---|---|
| Site (landing) | GA4 como **tag dentro do GTM** que já existe | Não carrega um segundo script do Google; o Consent Mode do GTM cobre o GA4 também |
| App logado | **Nenhum script do Google** | Dado sensível (no Registoo, saúde) não pode vazar em URL ou título de tela |
| Servidor (API) | Evento de conversão (`sign_up`) via **Measurement Protocol** | O cliente nasce no app; o servidor avisa o GA4 sem script no navegador |

Para o evento do servidor **herdar a origem da visita** (canal, campanha, anúncio):
- o app lê os cookies `_ga` (→ `client_id`) e `_ga_<ID>` (→ `session_id`) e os manda à API na criação da conta;
- os cookies precisam estar no domínio-pai, com o ponto (`.registoo.com.br`), para o subdomínio do app os ler;
- o `session_id` é obrigatório, e o envio tem que acontecer **até 24h** depois do início da visita.
  Sem ele, o evento chega, mas sem origem.
- Sem `_ga`, nada é enviado: a contagem pura já está no banco, e isso respeita a recusa de cookies sem lógica
  extra.

**Formato dos cookies:**
- `_ga = GA1.1.<n>.<ts>`: o `client_id` é `<n>.<ts>`.
- `_ga_<ID sem "G-">`: formato antigo `GS1.1.<sid>.…` ou novo `GS2.1.s<sid>$o1$…`. Tratar os dois.

**Segurança:**
- O `api_secret` vai na URL do POST: nunca logar a URL.
- Nunca mandar nome, e-mail, documento ou ID interno.
- O envio não pode bloquear nem derrubar o cadastro: sem `await`, com timeout, nunca lança.
- Variável mal configurada desliga o envio, não derruba o boot.

**Política de privacidade:** declarar o GA4 no site e o aviso do servidor, com a finalidade ("saber de qual
canal ou anúncio a cliente veio"). Cuidado com frases antigas tipo "dados do app nunca vão para publicidade":
quando a conversão vai ao Google Ads, isso deixa de ser verdade.

## 2. Painel do GA4 (uma vez por projeto)

1. Criar a propriedade com o fuso de São Paulo e a moeda BRL. Criar um fluxo **Web** e copiar o `G-…`.
2. **Retenção de dados → 14 meses** (o padrão é 2).
3. **Google Signals desligado** (LGPD; não precisa de dado demográfico).
4. No GTM: nova **Tag do Google** com o `G-…` e o acionador **Initialization - All Pages**. Testar em
   Visualizar, depois Publicar.
5. Conferir no DevTools que `_ga` e `_ga_<ID>` aparecem com domínio `.dominio.com.br`.
6. Fluxo de dados → **Chaves secretas da API do Measurement Protocol** → criar uma. Vai só para o `.env` do
   servidor.
7. Depois do primeiro evento real:
   - **Administrador → Eventos:** marcar como **evento principal** (antigo "evento-chave").
   - Parâmetro próprio (ex.: `origem`): **Definições personalizadas → dimensão de evento**, senão não aparece
     nos relatórios.

## 3. Importar a conversão no Google Ads — O CAMINHO QUE FUNCIONA

**Pela lista do Ads, não deu.** Em Metas → Conversões → Importar → GA4, o `sign_up` não apareceu nem 5 dias
depois de marcado como evento principal.

**Pelo GA4, deu na hora:**
1. GA4 → **Publicidade** (menu da esquerda) → Ferramentas → **Gerenciamento de conversões**.
2. Em **"Mostrando conversões de"**, escolher a conta do Ads (no caso, "Morais Corp MAIN").
3. **Criar ação de conversão** → marcar o evento → categoria **Inscrição** → salvar.

Requisitos:
- papel de pelo menos **Profissional de marketing** na propriedade GA4;
- vínculo GA4 ↔ Ads **concluído dos dois lados** (Administrador → Links de produtos → Links do Google Ads).
  Há casos em que o Ads mostra "vinculado" e o GA4 mostra 0 links: refazer o vínculo a partir do GA4;
- com conta de administrador (MCC) e conta de cliente, usar a conta **onde rodam as campanhas**.

## 4. Armadilhas depois de importar

- **"Secundário" não otimiza.** A ação entra como *Secundária* em "Otimização de ações". Secundária só
  aparece nos relatórios, e o lance automático ignora. Para a campanha buscar cadastros, mudar para
  **Primária** (no Google Ads → Metas → Conversões → a ação → Configurações).
- **Contagem dupla.** Se já existe uma conversão antiga para o mesmo fato (no Registoo, "Início de Trial" por
  tag), deixar só uma primária e remover ou rebaixar a outra.
- **Contagem "Uma"** por clique para cadastro (não "Todas"): a mesma pessoa criando duas contas não vale duas
  conversões.
- O Measurement Protocol responde 2xx mesmo com payload errado. Validar antes em
  `https://www.google-analytics.com/debug/mp/collect` e conferir em **Relatórios → Tempo real**.

## Referências

- Registoo: `docs/adr/adr-021-ga4-no-site-e-cadastro-pelo-servidor.md`,
  `docs/plans/plan-049-ga4-e-evento-de-cadastro.md`, `apps/api/src/lib/ga4.ts`, `apps/web/src/lib/cookies-do-ga.ts`.
- Pictae: o GA4 entrou via `@next/third-parties` só na landing (sem GTM). Lá, o ID está fixo no código como
  fallback, e por isso o localhost e os previews sujam a propriedade de produção. Corrigir quando mexer.
- Google: atribuição de sessão no MP (https://developers.google.com/analytics/devguides/collection/protocol/ga4/use-cases)
  e criação de conversões pelo GA4 (https://support.google.com/analytics/answer/14710559).
