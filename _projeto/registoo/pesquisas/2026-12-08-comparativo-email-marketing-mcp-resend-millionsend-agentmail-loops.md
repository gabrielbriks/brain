---
date: 2026-12-08
projeto: registoo
type: research
status: done
priority: medium
tags: [email-marketing, transacional, mcp, millionsend, resend, agentmail, loops, brevo, mailerlite, sender, marketing, registoo, fury, agentes]
---

# Dossiê Comparativo: Stack de E-mail Marketing & Agentes no Registoo (Resend vs. MillionSend vs. AgentMail vs. Loops.so e Alternativas)

> **Autora:** `EDITH` (Pesquisadora de Mercado, Concorrentes, Ferramentas e Dores)
> **Contexto:** Definição de uma infraestrutura custo zero (`$0/mês`) para o **Registoo** disparar e-mails de marketing, entregas de iscas digitais, nutrição e fluxos de recuperação de trial/vendas — com leitura de métricas e operação via **MCP** pelos agentes do OpenBot, preservando a estabilidade do envio atual de convites via **Resend**.
> **Decisão Fechada (2026-12-08):** Manter o **Resend** nos envios transacionais/convites já em produção; adotar o **MillionSend Free ($0/mês)** para **marketing inicial (até 1.000 contatos + broadcasts)** e **caixas de entrada de agentes (3 inboxes com *agent safety* + MCP oficial)**; manter o **Loops.so Free** como complemento opcional futuro caso sejam necessárias réguas visuais multi-etapas (*drip sequences*) sem orquestração própria no backend.
> **Referência cruzada:** [[2026-12-08-stack-email-marketing-e-agentes-millionsend]] e [[2026-11-27-comparativo-zernio-postiz-buffer]].

---

## 1. Resumo Executivo & Comparativo Geral (Free Tier $0)

| Critério no Plano Gratuito ($0) | Resend | MillionSend | AgentMail | Loops.so | Brevo | MailerLite | Sender.net |
|---|---|---|---|---|---|---|---|
| **Envios gratuitos** | 3.000/mês (máx. 100/dia) transacional + broadcasts ilimitados p/ até 1.000 contatos (`[FONTE VERIFICADA]`) | 100/dia (~3.000/mês) combinados (`[FONTE VERIFICADA]`) | 3.000/mês (máx. 100/dia) (`[FONTE VERIFICADA]`) | 4.000/mês combinados (janela móvel de 30d) (`[FONTE VERIFICADA]`) | 300/dia (~9.000/mês) (`[FONTE VERIFICADA]`) | 2.500/mês (`[FONTE VERIFICADA]`) | 15.000/mês (`[FONTE VERIFICADA]`) |
| **Contatos no Free Tier** | Até 1.000 contatos (`[FONTE VERIFICADA]`) | Até 1.000 contatos (`[FONTE VERIFICADA]`) | N/A (foco em inboxes/threads) (`[FONTE VERIFICADA]`) | Até 1.000 contatos ativos (`[FONTE VERIFICADA]`) | Até 100.000 salvos (2.000 em automação ativa) (`[FONTE VERIFICADA]`) | Até 250 ativos (`[FONTE VERIFICADA]`) | Até 2.500 (`[FONTE VERIFICADA]`) |
| **Domínio próprio no Free** | ✓ (até 3) | ✓ (até 3) | ✓ (1 domínio) | ✓ | ✓ | ✓ | ✓ |
| **Servidor MCP oficial no Free** | ✓ (`mcp.resend.com/mcp`) | ✓ (`api.millionsend.com/mcp`) | ✓ (`mcp.agentmail.to/mcp`) | ✓ (`mcp.loops.so`) | ✓ (bloqueia envio ao vivo) | ✓ (`mcp.mailerlite.com/mcp`) | — (apenas API REST) |
| **Disparo de e-mail ao vivo via MCP** | ✓ | ✓ | ✓ | ✓ | — | ✓ | — |
| **Caixa de entrada bidirecional p/ agentes (threads)** | ✓ (beta/inbound) | ✓ (3 inboxes + *agent safety*) | ✓ (3 inboxes) | — | — | — | — |
| **Triagem nativa de *prompt injection* e quarentena** | — | ✓ | — | — | — | — | — |
| **Construtor visual de réguas automáticas (drip)** | — | — | — | ✓ | ✓ | ✓ (3 fluxos, 5 passos) | ✓ |
| **Métricas de abertura e clique** | ✓ | ✓ (painel/webhooks/REST) | Parcial (`opened` nativo; `clicked` requer wrapper) | ✓ (inclui Metrics API no Free) | ✓ | ✓ | ✓ |
| **Compatível 1:1 com SDK do Resend** | ✓ | ✓ (2 variáveis de ambiente) | — | — | — | — | — |
| **Open-Source / Self-Host (AWS SES)** | — | ✓ (`AGPL-3.0`) | — | — | — | — | — |

---

## 2. Análise Detalhada por Plataforma

### 2.1 MillionSend — A Escolha Principal para Marketing Inicial + Agentes

- **Proposta:** Plataforma open-source (`AGPL-3.0`) de e-mail transacional, broadcasts e caixas de entrada para agentes/pessoas, com API *wire-compatible* com o Resend. Roda na nuvem gerenciada da MillionSend ou em *self-host* (1 container + Postgres) sobre a própria conta AWS SES (`[FONTE VERIFICADA]` — https://millionsend.com/pt/ e https://github.com/MillionSend/millionsend).
- **Migração sem lock-in:** Compatível endpoint por endpoint com o SDK do Resend (`RESEND_BASE_URL=https://api.millionsend.com` + troca de chave `ms_...`). Caso seja necessário recuar no futuro, a volta para o Resend exige apenas reverter as duas variáveis de ambiente (`[FONTE VERIFICADA]` — https://docs.millionsend.com/migrate-from-resend).
- **Plano Free ($0/mês, sem cartão):**
  - **100 e-mails/dia** (~3.000/mês) + recebimento dentro do limite diário (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
  - **Até 1.000 contatos**, segmentos e tópicos ilimitados, broadcasts personalizados com *merge fields* e descadastro em 1 clique (RFC 8058) (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
  - **3 domínios de envio** e **3 caixas de entrada (*inboxes*)** para agentes e pessoas (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
  - **Servidor MCP oficial** incluso em todos os planos (`https://api.millionsend.com/mcp`) + **Agent Skills oficiais** (`MillionSend/skills`) (`[FONTE VERIFICADA]` — https://docs.millionsend.com/mcp).
- **Escada de Preços (Cloud — muito abaixo do mercado ao escalar):**
  - **Starter ($9/mês):** 1.500 e-mails/dia (~45.000/mês), **contatos ilimitados**, 10 domínios, 25 inboxes, recebimento de até 3.000/dia (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
  - **Pro ($20/mês):** 100.000 e-mails/mês ($0,30/1k excedente), contatos/domínios/inboxes ilimitados (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
  - **Pro 200k ($35/mês):** 200.000/mês; **Scale 500k ($75/mês)**; **Scale 1M ($140/mês)** (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
  - **Self-Host ($0 de licença):** Sem limites de plano; custo apenas de infra + AWS SES (~$0,10/1.000 e-mails) (`[FONTE VERIFICADA]` — https://docs.millionsend.com/billing).
- **Inboxes + Segurança para Agentes (*Agent Safety*):**
  - Cada inbox pode ser do tipo `agent` ou `human`. No modo `agent`, aplica por padrão: verificação de remetente (`accept_from: verified`), varredura de vírus, **triagem de *prompt injection* e phishing**, quarentena automática, remoção de texto oculto, marcação de texto não confiável (*fencing*) nas respostas do MCP e política `send_policy: reply_only` — ou seja, o agente responde dentro de threads existentes, mas qualquer conversa nova iniciada fora de thread vira **rascunho aguardando aprovação humana** (`[FONTE VERIFICADA]` — https://docs.millionsend.com/concepts/inboxes e https://docs.millionsend.com/concepts/agent-safety).
- **MCP Oficial (OAuth 2.1 com escopos granulares):**
  - Autenticação via OAuth sem colar chaves fixas, com permissões revogáveis em 1 clique (`emails:send`, `emails:read`, `audience:read`, `audience:write`, `broadcasts:write`, `receiving:read`, `receiving:reply`, `receiving:manage`, `domains:read`) (`[FONTE VERIFICADA]` — https://docs.millionsend.com/mcp).
  - Tools confirmadas: `get_usage`, `list_emails`, `get_email`, `send_email`, `send_email_batch`, `list_broadcasts`, `get_broadcast`, `list_contacts`, `list_segments`, `list_topics`, `list_templates`, `list_inboxes`, `list_threads`, `get_thread`, `list_received_emails`, `get_received_email`, `get_draft`, `list_quarantined_emails`, além de respostas/encaminhamentos em threads (`[FONTE VERIFICADA]` — https://docs.millionsend.com/mcp).
- **Métricas & Entregabilidade:**
  - Painel e webhooks (assinados via Standard Webhooks) com linha do tempo completa por e-mail: enviados, entregues, abertos, clicados, devolvidos e reclamações + diagnóstico SMTP (`[FONTE VERIFICADA]` — https://millionsend.com/pt/).
  - **Deliverability Insights (`GET /emails/{id}/insights`):** avalia automaticamente DMARC, SPF/DKIM, header `List-Unsubscribe`, tamanho do HTML (alerta de corte do Gmail >100 KB), versão plain-text, link visível de descadastro e ausência de encurtadores/anexos em marketing (`[FONTE VERIFICADA]` — https://docs.millionsend.com/concepts/deliverability-insights).
  - **Circuit Breaker de reputação:** pausa broadcasts automaticamente ao atingir **5% de bounce** ou **0,1% de reclamações**, protegendo o domínio (`[FONTE VERIFICADA]` — https://millionsend.com/pt/).
  - *Lacuna de métricas no MCP:* não há hoje uma tool pronta no MCP de "relatório agregado de open/click rate por período"; o agente lê uso (`get_usage`), status individual (`get_email`) e broadcasts (`get_broadcast`), ou consome webhooks/API REST para consolidar taxas agregadas (`[FONTE VERIFICADA]` — https://docs.millionsend.com/mcp e https://docs.millionsend.com/openapi.json).
- **Riscos e Pontos de Atenção:**
  - **Projeto recente:** repositório criado em **13/08/2026** (305 stars e 32 forks em 08/12/2026), e o módulo de **Inboxes** está em **Beta** (`[FONTE VERIFICADA]` — https://api.github.com/repos/MillionSend/millionsend e https://docs.millionsend.com/concepts/inboxes).
  - **Sem construtor visual de jornadas (drip):** não há editor visual condicional ("espera 2 dias → se não clicou, dispara e-mail B").
  - *Ponto ainda não testado:* `[SEM FONTE — REVISAR ANTES DE CITAR]` latência real de entrega do cloud da MillionSend e fluxo OAuth 2.1 do endpoint `https://api.millionsend.com/mcp` conectado diretamente no OpenBot (exige criação de conta e teste prático).

### 2.2 Resend — Stack Atual do Registoo (Manter nos Convites/Transacionais)

- **Free Tier ($0/mês):** 3.000 e-mails transacionais/mês (máx. 100/dia), 3 domínios, 3 inboxes + trilha de Marketing (*Audiences & Broadcasts*) gratuita até **1.000 contatos** com broadcasts ilimitados (`[FONTE VERIFICADA]` — https://resend.com/pricing).
- **MCP Oficial:** Hospedado (`https://mcp.resend.com/mcp`) ou local (`npx -y resend-mcp`), cobrindo envio, broadcasts, audiências e leitura de recebidos (`[FONTE VERIFICADA]` — https://github.com/resend/resend-mcp).
- **Por que não concentrar o crescimento de marketing nele:** O marketing do Resend cobra caro por faixa de contatos (**$40/mês para 5.000 contatos**, **$80/mês para 10.000**, fora o plano transacional Pro de **$20/mês**) e também não possui construtor visual de automações (`[FONTE VERIFICADA]` — https://resend.com/pricing).
- **Papel no Registoo:** Permanece intocado nos convites e fluxos críticos já em produção pela maturidade e estabilidade.

### 2.3 AgentMail (`agentmail.to`) — Superado pelo MillionSend neste Cenário

- **Free Tier ($0/mês):** 3 inboxes, 3.000 e-mails/mês (máx. 100/dia), 1 domínio customizado, rodapé *"Sent via AgentMail"*, MCP oficial (`https://mcp.agentmail.to/mcp`) e API de taxas/métricas (`query-rates`) (`[FONTE VERIFICADA]` — https://www.agentmail.to/pricing).
- **Por que ficou atrás do MillionSend:** Não é plataforma de broadcasts/audiências de marketing (não tem segmentos, tópicos nem descadastro RFC 8058 nativo), não possui evento nativo `message.clicked` nos webhooks (apenas `message.opened`), inclui assinatura *"Sent via AgentMail"* no plano gratuito e pula direto para **$20/mês** no plano Developer (10 inboxes, 10k e-mails) (`[FONTE VERIFICADA]` — https://www.agentmail.to/pricing).

### 2.4 Loops.so — Complemento Opcional se Precisar de Réguas Visuais (Drip)

- **Free Tier ($0/mês):** Até **1.000 contatos ativos** e **4.000 envios/mês** combinados (com rodapé da Loops), **construtor visual de fluxos (*Loops*)**, **Email Metrics API liberada no Free Tier** (aberturas, cliques, bounces, descadastros) e **MCP Server oficial** (`https://mcp.loops.so`) (`[FONTE VERIFICADA]` — https://loops.so/pricing).
- **Papel no Registoo:** Não precisa ser ativado no dia 1; entra como peça complementar **somente se** o time quiser montar réguas visuais multi-etapas para iscas digitais (esperas de dias + ramificações por clique) sem programar filas/agendadores no backend ou em rotinas do OpenBot.

### 2.5 Outras Alternativas Avaliadas e Descartadas para o Papel Principal

- **Brevo:** Free Tier generoso (300/dia, 100k contatos salvos, 2.000 em automação), porém seu **MCP oficial bloqueia o disparo/agendamento ao vivo de campanhas** por política de segurança (fica restrito a rascunhos e consulta) (`[FONTE VERIFICADA]` — https://www.brevo.com/pricing/).
- **MailerLite:** Tem MCP oficial excelente (`https://mcp.mailerlite.com/mcp`) com criação de automações e análise de métricas, mas **cortou o Free Tier em 2025/2026 para apenas 250 contatos ativos e 2.500 envios/mês**, travando cedo demais (`[FONTE VERIFICADA]` — https://www.mailerlite.com/pricing).
- **Sender.net:** Maior teto gratuito bruto (2.500 contatos e 15.000 envios/mês com automações), mas sem servidor MCP oficial nativo (`[FONTE VERIFICADA]` — https://www.sender.net/pricing/).

---

## 3. Arquitetura $0 Aprovada para o Registoo

```mermaid
flowchart LR
    Lead["Lead / Gestor de Clínica"] --> Isca["Landing Page / Isca Digital"]
    Lead --> App["Cadastro / Trial Registoo"]

    App -->|"Convites e Senhas (estabilidade atual)"| Resend["Resend Free (Transacional)"]
    Isca -->|"Broadcasts, Segmentos, Tópicos (até 1.000 contatos)"| MillionSend["MillionSend Free ($0)"]
    App -->|"Trial inativo / Recuperação 1:1 / Suporte"| MSInboxes["MillionSend Agent Inboxes (3 caixas + Agent Safety)"]

    OpenBot["Agentes OpenBot (Fury / futuros fluxos)"] <-->|"MCP Oficial OAuth 2.1 (api.millionsend.com/mcp)"| MillionSend
    OpenBot <-->|"MCP Oficial (threads, rascunhos, respostas)"| MSInboxes

    Isca -.->|"Opcional futuro: réguas visuais drip"| Loops["Loops.so Free (Opcional)"]
```

### Divisão de Papéis nas Pontas e Fluxos Futuros

1. **Transacional Core (`Resend`):**
   - Convites de equipe/clínica, links mágicos, redefinição de senha e alertas do sistema já implementados. Permanece isolado para risco zero de regressão.
2. **Base de Contatos, Iscas Digitais e Broadcasts (`MillionSend`):**
   - Centraliza os leads captados via iscas digitais (ex.: guias/checklists para clínicas ABA e Home Care) em **Contatos + Segmentos + Tópicos** (com descadastro RFC 8058 e checagem automática de entregabilidade).
   - Permite que agentes (como o `Fury`) criem/agendem broadcasts e inspecionem uso e entregas via MCP.
3. **Recuperação de Vendas, Onboarding Consultivo e Retenção 1:1 (`MillionSend Agent Inboxes`):**
   - Usa as **3 caixas gratuitas** (ex.: em um subdomínio dedicado como `contato.registoo.com.br` ou similar a definir) para abordagens 1:1 em texto limpo com alta entregabilidade.
   - Se o dono de clínica responder a um e-mail de trial travado ou de entrega de isca, o agente lê a resposta na mesma *thread* com triagem contra *prompt injection* e prepara/envia resposta dentro das regras de governança.
4. **Caminho de Escala (quando houver faturamento/demanda):**
   - Passou de 1.000 contatos ou 100 envios/dia → **MillionSend Starter ($9/mês)** libera contatos ilimitados, 1.500 envios/dia e 25 inboxes.
   - Precisou de volume massivo com custo mínimo → **Self-host na VPS + AWS SES** ($0 de licença, mesma API).
   - Precisou de editor visual de réguas condicionais → plugar **Loops.so Free** para nutrição de iscas.

---

## 4. Checklist de Setup Inicial (Próximos Passos Técnicos)

- [ ] Criar conta gratuita no **MillionSend Cloud** (`https://app.millionsend.com`) — sem cartão.
- [ ] Configurar subdomínio de envio/recebimento para marketing e agentes (isolando a reputação do domínio principal de convites no Resend), validando SPF, DKIM e DMARC (`Deliverability Insights`).
- [ ] Criar os primeiros **Tópicos** (ex.: `iscas-e-materiais`, `novidades-produto`) e **Segmentos** (ex.: `leads-isca`, `trial-ativo`, `trial-inativo`, `clientes`) e definir a convenção de tags/propriedades de contato.
- [ ] Criar até 3 **Inboxes** (definindo quais serão `kind: "agent"` com `send_policy: "reply_only"` e aprovação humana para primeiros contatos frios).
- [ ] Conectar o servidor MCP `https://api.millionsend.com/mcp` via OAuth 2.1 no OpenBot (no `Fury` e/ou futuro agente de relacionamento) com escopos mínimos necessários.
- [ ] Se precisarmos de painel consolidado de taxa de abertura/clique para o `Fury` na rotina semanal, configurar webhook do MillionSend salvando eventos (`delivered`, `opened`, `clicked`, `bounced`, `complained`) em tabela/endpoint leve.

---

## 5. Impacto Duplo (Marketing & Produto)

- **Munição de Marketing (→ `Fury`):** destrava a captura de leads próprios fora da dependência exclusiva de algoritmo social (Instagram/TikTok/Shorts), permitindo transformar visualizações em lista própria com custo zero e métricas rastreáveis para testar iscas digitais e ofertas de turma fundadora/trial.
- **Oportunidade de Produto / Operação (→ `Registoo`):** a compatibilidade 1:1 com o SDK do Resend e a presença de *Agent Inboxes* com `reply_only` abrem espaço para no futuro ligar eventos reais do app (ex.: clínica criou conta mas não cadastrou primeiro paciente em 48h) a fluxos assistidos de onboarding sem custo fixo mensal.
