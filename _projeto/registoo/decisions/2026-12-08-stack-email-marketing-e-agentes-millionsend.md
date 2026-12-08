---
date: 2026-12-08
projeto: registoo
type: decision
status: done
priority: medium
tags: [email-marketing, millionsend, resend, mcp, agentes, marketing, decisao, registoo]
---

# Decisão: Stack $0 de E-mail Marketing, Iscas e Agentes (Resend + MillionSend)

> **Dossiê completo com fontes verificadas:** [[2026-12-08-comparativo-email-marketing-mcp-resend-millionsend-agentmail-loops]]
> **Runbook de configuração, caixas, tópicos, segmentos e migração de VPS:** [[2026-12-08-runbook-setup-millionsend-mcp-openbot]]

## Decisão

Adotar uma arquitetura custo zero (`$0/mês`) em duas camadas — com uma terceira camada opcional sob demanda:

1. **Manter o Resend** exclusivamente nos e-mails transacionais/convites já em produção (estabilidade comprovada, zero retrabalho).
2. **Adotar o MillionSend Free ($0/mês)** para **e-mail marketing inicial** (até 1.000 contatos, broadcasts com segmentos/tópicos e RFC 8058) e **caixas de entrada de agentes** (3 inboxes com threads, *prompt-injection screening*, política `reply_only` e servidor MCP oficial via OAuth 2.1 em `https://api.millionsend.com/mcp`).
3. **Manter o Loops.so Free em reserva (opcional):** só plugar se/quando quisermos construir réguas visuais multi-etapas (*drip sequences* com espera de dias e bifurcação por clique) sem orquestrar filas no backend ou via rotinas do OpenBot.

## Por que MillionSend em vez de AgentMail ou concentrar tudo no Resend

- **Unifica 2 ferramentas em 1 ($0):** entrega Broadcasts + Audiência (que o AgentMail não tem) e 3 Agent Inboxes com segurança nativa contra *prompt injection* + rascunhos para aprovação humana.
- **Lock-in quase zero:** API *wire-compatible* com o SDK do Resend (migração/recuo trocando 2 variáveis de ambiente) e código aberto (`AGPL-3.0`) com opção de *self-host* em AWS SES próprio.
- **Escala previsível e barata:** ao ultrapassar 1.000 contatos ou 100 envios/dia, o plano **Starter ($9/mês)** libera **contatos ilimitados**, 1.500 envios/dia e 25 inboxes (contra $40+/mês só para 5k contatos no Resend Marketing).

## Riscos Aceitos e Mitigação

- **Maturidade:** o MillionSend é recente (repositório criado em ago/2026) e *Inboxes* está em Beta. **Mitigação:** manter os convites críticos do produto no Resend, usar subdomínio separado para marketing/agentes e preservar portabilidade via API compatível com Resend.
- **Métricas agregadas via MCP:** o MCP oficial expõe cota (`get_usage`), e-mails e broadcasts, mas não um relatório agregado pronto de open/click rate. **Mitigação:** acompanhar o painel nativo ou ingerir os eventos de webhook (`opened`, `clicked`, `bounced`) quando o volume exigir análise semanal automatizada pelo `Fury`.

## Governança no Time de Agentes (Evolução em 2 Fases)

- **Fase 1 (adaptação e definição dos fluxos base — agora):** A responsabilidade fica concentrada no **`Fury`** (estratégia, definição dos primeiros fluxos de isca/recuperação e operação via MCP do MillionSend), enquanto o time valida formato, copy e métricas na prática.
- **Fase 2 (quando o fluxo equalizar):** Avaliar a criação de um **agente dedicado a E-mail / Lifecycle & CRM** (seguindo o protocolo de `_docs/agentes/README.md`), atuando em parceria com o `Fury` para gerir cadências, segmentação, respostas nas *Agent Inboxes* e otimização contínua de conversão.

## Status Operacional (Atualizado em 2026-12-08)

- **Domínio `contato.registoo.com.br`:** 100% verificado em `sa-east-1` para envio e recebimento (6/6 registros DNS: DKIM, SPF MX/TXT, DMARC, Tracking `look`, Receiving `MX`), sem interferir no `mail.registoo.com.br` (Resend) nem no `oi@registoo.com.br` (Brevo).
- **Estrutura criada:** 2 caixas (`gabriel@` com aprovação obrigatória e `equipe@`, mantendo a 3ª vaga livre), 3 tópicos públicos (`Guias e Materiais`, `Novidades do Registoo`, `Trial e Onboarding`) e 3 segmentos iniciais (`Leads de Iscas`, `Em Trial (Teste)`, `Clientes Ativos`).
- **MCP no OpenBot (Piloto Azure):** como a VM piloto está em `Central India`, o login OAuth 2.1 oficial retornou `HTTP 403` por bloqueio geográfico; contorno resolvido com servidor MCP local `stdio` (`/var/lib/openbot/OpenBot/Shared/millionsend-mcp/server.py`, 48 ferramentas via API REST + cofre `MILLIONSEND_API_KEY`). Na migração para VPS no Brasil, testar primeiro o OAuth oficial (detalhes em [[2026-12-08-runbook-setup-millionsend-mcp-openbot]]).
