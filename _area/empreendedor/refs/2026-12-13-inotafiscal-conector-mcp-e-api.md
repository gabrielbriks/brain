---
date: 2026-12-13
area: empreendedor
type: ref
status: done
tags: [inotafiscal, nota-fiscal, nfse, mcp, claude, api, automacao]
---

# iNotaFiscal — Conector MCP (Claude) e API de Emissão Fiscal

> Referência capturada em 13/12/2026 a partir das páginas públicas de `inotafiscal.com.br` (`/`, `/claude-e-chatgpt` e `/api/precos`).
> Nota: o link do diretório da Anthropic (`https://claude.ai/directory/inotafiscal`) estava atrás de desafio anti-bot Cloudflare no momento da coleta.

## 1. O que é
- **Produto:** emissor brasileiro de nota fiscal (foco em **NFS-e** no padrão nacional via WhatsApp, ChatGPT e Claude, além de **API** para sistemas com suporte a NF-e, NFC-e, CT-e e MDF-e).
- **Fabricante:** Banana Software (`contato@inotafiscal.com.br`).
- **Público atendido (via Claude/WhatsApp):** MEI de qualquer município e empresas do Simples Nacional (ME e EPP) em municípios conveniados ao padrão nacional da NFS-e (desde 01/11/2026 obrigatório para ME/EPP do Simples). A API também atende Lucro Presumido e Lucro Real.
- **Requisito fiscal:** certificado digital **A1** (`.pfx`) enviado por link seguro de 24h (não passa pelo chat; criptografado com chave gerenciada no Google Cloud).

## 2. Preços e Franquia (atualizado em 01/12/2026 no site oficial)
- **Teste grátis:** 3 notas reais grátis por CNPJ (mais ambiente de homologação/simulado sem custo).
- **Plano / API mensal:** **R$ 20/mês** com **400 notas autorizadas incluídas** (sem fidelidade nem taxa de adesão).
- **Excedente:** **R$ 0,05 por nota** a partir da 401ª (desligado por padrão; só cobra se ativar).
- **CNPJs:** ilimitados na mesma conta, compartilhando a mesma franquia (sem cobrança por CNPJ extra).
- **Notas que contam:** apenas notas autorizadas (recusadas ou simuladas não descontam da franquia); proteção contra duplicidade em queda de conexão.

## 3. Como Conectar nos Fluxos (Claude / MCP / ChatGPT)
- **Endpoint MCP remoto:** `https://inotafiscal.com.br/mcp`
- **No Claude Web (`claude.ai`):**
  1. Abrir `Plugins` → `Adicionar` → `Adicionar conector personalizado`.
  2. Nomear como `iNotaFiscal`, colar `https://inotafiscal.com.br/mcp` e conectar.
  3. Confirmar vínculo via WhatsApp (código de 6 dígitos) e liberar as empresas autorizadas.
- **No Claude Code (CLI):**
  ```bash
  claude mcp add --transport http inotafiscal https://inotafiscal.com.br/mcp
  ```
  Depois rodar `/mcp` dentro do Claude Code, escolher `iNotaFiscal` e concluir o login no navegador.
- **No ChatGPT Web:** `chatgpt.com/plugins` → `+` → servidor MCP personalizado com `https://inotafiscal.com.br/mcp` e autenticação OAuth (pode exigir modo desenvolvedor).

## 4. Capacidades Úteis nos Fluxos
- Emitir NFS-e por comando em linguagem natural (com resumo prévio obrigatório antes de confirmar emissão) e buscar razão social na Receita por CNPJ novo.
- Consultar saldo da franquia, notas emitidas por período, clientes e serviços cadastrados.
- Obter links (validade de 24h) para baixar **PDF e XML** (ou receber direto no WhatsApp + pacote mensal único para o contador).
- Cancelar nota emitida mediante confirmação prévia.

## 5. Links Úteis
- Site oficial: https://inotafiscal.com.br
- Guia MCP para Claude e ChatGPT: https://inotafiscal.com.br/claude-e-chatgpt
- Preços da API: https://inotafiscal.com.br/api/precos
- Diretório Claude (link original enviado): https://claude.ai/directory/inotafiscal
