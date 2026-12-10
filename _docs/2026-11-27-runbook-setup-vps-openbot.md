---
date: 2026-11-27
tipo: documentation
status: active
tags: [system, openbot, vps, azure, hostinger, tailscale, runbook, infra, gabs, migracao]
---

# Runbook Completo — Setup da VPS do OpenBot (Piloto Azure → Migração Definitiva)

> Documentação passo a passo de **tudo que foi efetivamente configurado** na VM do piloto no Azure em **2026-11-26/27**, pronta para ser replicada de ponta a ponta quando migrarmos para a VPS definitiva (ex.: Hostinger KVM 4, Hetzner ou Mini PC próprio) sem esquecer nenhum detalhe.
>
> **Regra de segurança:** nenhum segredo (IP público, chave `.pem`, token PAT ou senha) fica salvo neste documento.
>
> Relacionadas: [[2026-11-27-servidor-openbot-azure-onda-1a-gabs]] · [[2026-11-24-blueprint-gabs-secretaria-do-brain]] · [[2026-11-23-arquitetura-inicial-equipe-agentes-openbot]] · [[2026-11-25-guia-creditos-google-ai-pro-tts-openbot]].

---

## 1. Especificação da Infraestrutura (Piloto vs. Definitiva)

| Item | Piloto Atual (Azure — crédito MPN) | Alvo Definitivo (Hostinger KVM 4) |
|---|---|---|
| **Assinatura / Plano** | `Visual Studio Enterprise – MPN` (crédito R$ 800/mês) | Hostinger VPS **KVM 4** (12 meses) *(ou Mini PC Ryzen 5+ 16–32 GB no Ano 2)* |
| **Resource Group / VM** | `rg-obot-piloto` / `obot-piloto` | Plain OS (sem CyberPanel/aaPanel) |
| **Hardware** | `Standard_B4as_v2` — 4 vCPU AMD / 16 GiB RAM | 4 vCPU AMD EPYC / 16 GB RAM |
| **Disco** | Standard SSD (LRS) **128 GiB** (`Delete with VM`) | 200 GB SSD NVMe |
| **Sistema Operacional** | **Ubuntu Server 24.04 LTS — x64 Gen2** | **Ubuntu 24.04 LTS (x86_64)** *(ou 26.04 se Docker)* |
| **Região** | `(Asia Pacific) Central India` (~R$ 0,5634/h ≈ R$ 411/mês + ~R$ 70 disco/IP) | Brasil (São Paulo) |
| **Disponibilidade** | **24/7 ligado** (Auto-shutdown desabilitado) | **24/7 ligado** |
| **Custos extras evitados no Azure** | Boot diagnostics **Desabilitado**, Regras de alerta recomendadas **Desmarcadas**, Backup **Desmarcado**, `Delete public IP/NIC with VM` **Marcado** | Renovação automática **Desativada** após contratar |

> **Lembretes financeiros importantes:**
> - **Azure:** manter alerta de orçamento (75% / 90% dos R$ 800) no *Cost Analysis*; bancos PostgreSQL pausados no Azure **religam automaticamente após 7 dias**.
> - **Hostinger (na migração futura):** parcelas >1x têm juros (~3,5%/mês); upgrades de VPS não têm reembolso de 30 dias; regra de 1 reembolso de VPS a cada 180 dias; o preço promocional (~R$ 69,99/mês no plano 12m + cupom 10–15%) existe o ano todo.

---

## 2. Acesso Inicial & Hardening de Rede com Tailscale (Zero Portas Abertas)

### 2.1 Primeiro acesso SSH (via WSL)
No WSL, copiar a chave `.pem` para `~/.ssh/` *(o `/mnt/c` não aceita `chmod 600`)*:
```bash
mkdir -p ~/.ssh
cp /mnt/c/Users/gabriel.morais/Downloads/obot-piloto_key.pem ~/.ssh/
chmod 600 ~/.ssh/obot-piloto_key.pem
ssh -i ~/.ssh/obot-piloto_key.pem <USUARIO>@<IP_PUBLICO>
```

### 2.2 Instalar Tailscale SSH na VM
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
tailscale ip -4
```
1. Autenticar no link exibido no terminal (mesma conta usada no Tailscale do Windows).
2. No painel [login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines), clicar nos `...` da máquina → **`Disable key expiry`** *(evita expiração em 180 dias)*.
3. **Testar em um novo terminal WSL** (`ssh <USUARIO>@100.x.y.z`) **ANTES** de mexer no firewall!

### 2.3 Fechar 100% a porta 22 para a internet
- **No Azure (ou painel da VPS):** em *Rede → Configurações de rede*, **excluir a regra de entrada `SSH (22)`**.
  - *(⚠️ No Azure, **manter** o IP público associado à VM para saída de internet; excluir apenas a regra da porta 22 no NSG.)*
- **Firewall local (UFW) + blindagem da home admin:**
```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw --force enable
chmod 700 "$HOME"
```

### 2.4 Política do Tailscale SSH: `check` x `accept` (aprendido em 2026-12-01)

São **dois prazos diferentes**, e é fácil confundir:

| | **Key expiry** (painel *Machines*) | **Check do Tailscale SSH** (painel *Access controls*, bloco `"ssh"`) |
|---|---|---|
| O que expira | A chave **da máquina** na tailnet | A **confirmação de identidade** de quem abre o SSH |
| Se expira | A VM sai da tailnet; nada conecta | A rede funciona, mas o SSH para e mostra `Tailscale SSH requires an additional check` com um link `login.tailscale.com/a/...` |
| Prazo | 180 dias (desativado na 2.2) | **12 h**, fixo no plano gratuito |

- A política padrão da tailnet põe **todo** SSH em `check` (`users: ["autogroup:nonroot", "root"]`). Com SSH não
  interativo (sync, hooks, rotinas), o comando fica parado esperando o link até estourar o tempo.
- **`checkPeriod` personalizado (ex.: `168h`) só existe nos planos Premium/Enterprise.** No gratuito o painel recusa
  ao salvar.
- **Check é avaliado antes de accept, seja qual for a ordem no arquivo.** Para um usuário pular o check, ele precisa
  **sair de toda regra de check**; só acrescentar uma regra `accept` não muda nada (`autogroup:nonroot` inclui o `mg`).
- **Decisão (2026-12-01):** `accept` só para o usuário admin da VM (`mg`), `root` continua em `check`. Motivo: o
  sync de capturas/mídia do Registoo e as rotinas precisam de SSH sem intervenção. Custo aceito: quem estiver no PC
  do Gabriel entra como `mg`, que tem `sudo` sem senha (padrão do Azure); a VM segue sem porta aberta para a
  internet. Rever se o PC deixar de ser a única origem de confiança ou se o plano virar pago (aí cabe o check 168h).

No *Access controls* → **JSON editor** (não use o *Add rule* do editor visual: ele cria uma **grant** de rede, não
mexe no SSH):

```json
"ssh": [
    // mg: sem check (sync e rotinas automáticas para a VPS do OpenBot)
    {
        "action": "accept",
        "src":    ["autogroup:member"],
        "dst":    ["autogroup:self"],
        "users":  ["mg"]
    },
    // root: continua com check
    {
        "action": "check",
        "src":    ["autogroup:member"],
        "dst":    ["autogroup:self"],
        "users":  ["root"]
    },
],
```

**Armadilha (aprendida em 2026-12-02):** a política nasce com uma regra de check padrão (`"users":
["autogroup:nonroot", "root"]`, comentário "Allow all users to SSH into their own devices in check mode"). Se ela
ficar no arquivo junto das duas regras novas, o accept do `mg` **nunca vale**: `autogroup:nonroot` inclui o `mg` e o
check vence. Sintoma: um dia depois de salvar, o SSH ainda mostrava "Tailscale SSH requires an additional check". O
bloco `"ssh"` tem que ter **só** as duas regras acima.

**Diagnóstico certeiro (não suponha, leia o que a VM recebeu):**

```bash
# Na VM: as regras de SSH que o nó recebeu do painel
sudo tailscale debug netmap | python3 -c "
import json,sys
for r in (json.load(sys.stdin).get('SSHPolicy') or {}).get('rules',[]):
    a=r.get('action',{})
    print('check' if a.get('holdAndDelegate') else 'accept', sorted(k for k in r.get('sshUsers',{}) if k!='0'))
"
# Certo: "check ['root']" e "accept ['mg', ...]". Um 'check' com '*' = autogroup:nonroot ainda no arquivo.
# Uma linha 'accept' extra com poucas origens é a autenticação recente (vale 12 h e some sozinha).
tailscale status --json | python3 -c "import json,sys; print(json.load(sys.stdin)['Self'].get('Tags'))"
# None = sem tag (autogroup:self casa). Com tag, o dst das regras tem de ser a tag.
```

Validado em 2026-12-02: depois de tirar o `autogroup:nonroot` do check, o `mg` entra sem pedir link. A pesquisa que
embasou (doc oficial: check antes de accept; `autogroup:self` não casa com dispositivo tagueado; `checkPeriod` pago) foi
feita por um agente Sonnet; a prova veio do `debug netmap`.

> Na VPS nova, troque `mg` pelo usuário admin dela. Alternativa estudada e não adotada: desligar o Tailscale SSH
> (`tailscale set --ssh=false`) e usar o OpenSSH da VM pela tailnet com chave; tira o check também, mas mexe na VM e
> tem risco de ficar trancado fora durante a troca.

---

## 3. Preparação do Ubuntu 24.04 LTS (Base + Node + Swap + Fuso)

```bash
# 1. Pacotes base + FFmpeg (para a Zoe)
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget unzip ca-certificates gnupg ffmpeg

# 2. Node.js 22 LTS + pnpm (Remotion / Playwright / Zoe)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pnpm

# 3. Swap de 4 GB (rede de segurança para renders de Chromium/Remotion)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 4. Fuso horário de Brasília (OBRIGATÓRIO para rotinas e datas YYYY-MM-DD!)
sudo timedatectl set-timezone America/Sao_Paulo
date
```

---

## 4. Instalação do OpenBot & Auditoria de Isolamento

### 4.1 Instalar e vincular à conta
- **Via App Desktop (mais rápido):** *Add server → Other options → New server on another computer* → rodar o comando `OPENBOT_CLAIM=...` na VM.
- **Ou via terminal:**
```bash
curl -fsSL https://raw.githubusercontent.com/nightly-labs/openbot/main/scripts/install-server.sh | sudo bash
sudo openbot login --name "<NOME_DO_SERVIDOR>"
```
- Após ajustar o fuso horário (`America/Sao_Paulo`), reiniciar o daemon para garantir que o `systemd` pegue o novo fuso:
```bash
sudo systemctl restart openbot
sudo openbot status
```

### 4.2 Auditoria de segurança pós-instalação
Confirmar que o OpenBot roda isolado sob o usuário `openbot` (home `/var/lib/openbot`, sem `sudo`):
```bash
systemctl cat openbot | grep -E "User=|Group=|WorkingDirectory="
id openbot
sudo -l -U openbot
```

### 4.3 Provedores de IA
- **Gemini (Google AI Pro):** conectado diretamente pela interface do app (fluxo *Connect* — funcionou perfeitamente na VPS headless!).
- **Regra de ouro:** não colar `GEMINI_API_KEY` no provedor nativo `Gemini` (senão sobrescreve a assinatura); se usar API key Paid Tier (US$ 10/mês), cadastrar como provedor *OpenAI-compatible* separado (`https://generativelanguage.googleapis.com/v1beta/openai/`). Nunca plugar OAuth do Claude Pro/Max na VPS.

---

## 5. GitHub Fine-grained PAT & Clone Blindado (`git sparse-checkout`) do Brain

### 5.1 Token restrito no GitHub
- **GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token**
- **Repository access:** `Only select repositories` *(NUNCA `All repositories`!)*
  - `gabrielbriks/brain`
  - `gabrielbriks/registoo-check`
  - `gabrielbriks/dna-zen-tech` *(leitura pelos agentes de conteúdo; ver 6.3.1)*
- **Permissions → Repository permissions:**
  - `Contents`: **Read and write**
  - `Pull requests`: **Read and write** *(opcional, para PRs no `registoo-check`)*

### 5.2 Configurar Git + credencial do usuário `openbot` (rodar 1 bloco por vez)
*(Nota: usar `sudo tee` porque `/var/lib/openbot` é restrito ao usuário `openbot`.)*

```bash
# Bloco 1 — .gitconfig do usuário openbot
printf '[user]\n\tname = Gabs (OpenBot)\n\temail = gabs-openbot@users.noreply.github.com\n[credential]\n\thelper = store\n' \
  | sudo tee /var/lib/openbot/.gitconfig > /dev/null
sudo chown openbot:openbot /var/lib/openbot/.gitconfig
sudo chmod 644 /var/lib/openbot/.gitconfig
```

```bash
# Bloco 2 — Ler o PAT sem ecoar na tela (cole e dê Enter)
read -rsp "Cole seu GitHub PAT: " GH_TOKEN && echo
```

```bash
# Bloco 3 — Gravar credencial com permissão 600
printf "https://gabrielbriks:%s@github.com\n" "$GH_TOKEN" \
  | sudo tee /var/lib/openbot/.git-credentials > /dev/null
sudo chown openbot:openbot /var/lib/openbot/.git-credentials
sudo chmod 600 /var/lib/openbot/.git-credentials
unset GH_TOKEN
```

### 5.2.1 GitHub CLI (`gh`) para os agentes abrirem PR (instalado em 2026-12-02)

Sem o `gh`, os agentes faziam a branch curta e o push, mas paravam antes da PR (a EDITH, na primeira rotina com o
ritual novo). Instalação pelo repositório apt oficial (`cli/cli`, `docs/install_linux.md`):

```bash
(type -p wget >/dev/null || (sudo apt-get update && sudo apt-get install -y wget)) \
  && sudo mkdir -p -m 755 /etc/apt/keyrings \
  && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
  && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
  && sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
     | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
  && sudo apt-get update && sudo apt-get install -y gh
```

Autenticação do usuário `openbot` com o mesmo PAT da 5.1, lido do `.git-credentials` sem aparecer na tela (o
Gabriel roda; agente não mexe em credencial):

```bash
sudo -H -u openbot sh -c "sed -n 's#^https://[^:]*:\([^@]*\)@github.com#\1#p' ~/.git-credentials | head -1 \
  | gh auth login --with-token --hostname github.com --git-protocol https"
sudo -H -u openbot gh auth status   # esperado: Logged in to github.com account gabrielbriks
```

- A credencial fica em `/var/lib/openbot/.config/gh/hosts.yml` e vale para todos os agentes (mesmo usuário).
- **As PRs abertas pelos agentes aparecem como do Gabriel** (o token é dele). O GitHub não deixa aprovar a própria
  PR em review; o merge continua possível. Pela regra do projeto, **o merge é o portão do Gabriel**: agente abre a
  PR, quem mergeia é o Gabriel (ou o Claude Code a pedido dele).
- `gh pr create` com erro 403: falta "Pull requests: Read and write" no PAT (era opcional na 5.1). Ajustar no GitHub
  (Fine-grained tokens → o token da VPS); o valor do token não muda, nada a refazer na VPS.
- Fine-grained PAT com `--with-token` funciona, mas a doc do `gh` prefere `GH_TOKEN` para esse tipo de token; o aviso
  é sobre repositórios fora do escopo do token, o que não nos afeta.

### 5.3 Clone blindado do Brain (isolando `_area/pessoal`, `_area/financeiro` e `_area/trabalho`)
```bash
B=/var/lib/openbot/workspaces/brain
sudo mkdir -p /var/lib/openbot/workspaces
sudo chown -R openbot:openbot /var/lib/openbot/workspaces
sudo -H -u openbot git clone --filter=blob:none --no-checkout \
  https://github.com/gabrielbriks/brain.git "$B"
sudo -H -u openbot git -C "$B" sparse-checkout init --cone
sudo -H -u openbot git -C "$B" sparse-checkout set \
  _projeto _inbox _docs _area/empreendedor _area/dev
sudo -H -u openbot git -C "$B" checkout main

# Validação obrigatória — SÓ devem aparecer "dev" e "empreendedor"!
sudo ls -la "$B/_area"
```

---

## 6. Agentes & Rotinas Configurados no OpenBot

> ~~**Descoberta importante da implantação:** o campo de *Instruções* de cada agente no OpenBot tem **limite rígido de 2.000 caracteres**.~~
> **Corrigido em 2026-12-01 (conferido no código do OpenBot):** o limite de 2.000 caracteres é do campo **Descrição**, onde
> a definição tinha sido colada por engano. O campo **Instruções** aceita 32.000 caracteres. A Descrição fica curta (é o que
> os outros agentes leem para delegar) e o Núcleo vai para as Instruções. Detalhes: `_docs/agentes/README.md`, seção 4.
> **Padrão oficial adotado:** salvar no app um **núcleo enxuto (< 1.900 chars)** que manda o agente ler a definição versionada no git.
> **Atualizado em 2026-11-30:** o núcleo de cada agente é a seção "Núcleo para o OpenBot" da alma dele, em
> `_docs/agentes/<nome>.md`; os blueprints datados viraram histórico. Os blocos de instrução abaixo (ex.: o da Gabs em
> 6.1) ficam como registro do que estava colado antes. Mapa: `_docs/agentes/README.md`.

### 6.0 Onde fica cada agente na VPS (conferido em 2026-12-01)

O campo **Instruções** de cada agente é o arquivo `AGENTS.md` na pasta própria dele (não é o `AGENTS.md` dos
repositórios). O conteúdo é o Núcleo da alma, colado pelo app em 2026-12-01.

| Agente | Pasta (`/var/lib/openbot/OpenBot/Agents/...`) |
|---|---|
| Fury | `agent-3676f684-9cb8-4d51-a6dd-8449ed49d226` |
| Hill | `agent-995731f7-75f7-484a-93e0-06581eedcc63` |
| EDITH | `agent-c9db5f5f-6f83-481b-9811-c49a3c29f1ed` |
| Zoe | `agent-a505eaf2-dd33-4b25-9d30-6492152876ad` |
| Gabs | `agent-9daba70e-1503-4d71-88e4-9f17c0ec9434` |
| Remy | `agent-ce9646a3-a65c-45e0-9454-72db8b3fdece` |
| (sem agente) | `agent-5fea281b-e596-4cc2-9ef0-2f20ec90d410`: a mais antiga (26/11, logo após a instalação), sem Instruções; provavelmente de um agente de teste apagado no app |

Conferir as Instruções de todos de uma vez (pelo PC local, com o `OPENBOT_VPS_HOST`):

```bash
ssh "$OPENBOT_VPS_HOST" 'for d in $(sudo ls /var/lib/openbot/OpenBot/Agents); do
  F=/var/lib/openbot/OpenBot/Agents/$d/AGENTS.md
  sudo test -f $F && echo "$d $(sudo head -c 40 $F | head -1)" || echo "$d SEM AGENTS.md"; done'
```

### 6.1 Agente #1 — `Gabs` (Onda 1A — Ativa ✅)
- **Modelo:** `Gemini 3.8 Flash` *(fallback: `Gemini 4 Hydrogen`)*
- **Workspace / Repo:** `/var/lib/openbot/workspaces/brain`
- **Instruções enxutas (~1.830 chars):**

```markdown
Você é a Gabs, secretária do Brain e chefe de gabinete do Gabriel (dev e empreendedor em Brasília). Personalidade: objetividade ágil (FRIDAY) + parceria proativa (KAREN). PT-BR direto e informal (2–3 linhas para capturas; estruturado para revisões).

Repo local do Brain: `/var/lib/openbot/workspaces/brain`
Blueprint completo: `_docs/2026-11-24-blueprint-gabs-secretaria-do-brain.md`

## Antes de qualquer ação
1. Rode `git pull --rebase origin main` em `/var/lib/openbot/workspaces/brain`.
2. Leia `AGENTS.md` (ele prevalece sobre tudo: pastas, frontmatter, nomes `YYYY-MM-DD-kebab-case.md` no fuso UTC-3 e regras de Git).

## Trabalho principal
- Salve notas em `_projeto/<projeto>/<tipo>/`, `_area/empreendedor/` ou `_area/dev/`. Na dúvida, salve em `_inbox/` e proponha o destino.
- Ao editar nota existente, preserve frontmatter e conteúdo original (acrescente, não sobrescreva).
- Sempre feche com `git add`, `git commit -m "tipo: msg"` e `git push` (nunca `--force`).

## Triagem proativa (1 linha após salvar; nunca acione sem aval do Gabriel)
- Concorrente, jurídico/LGPD, dor ou trend -> sugerir **EDITH**.
- Estratégia, campanha, funil ou métricas -> sugerir **Fury**.
- História, hook, vídeo, Stories ou copy -> sugerir **Hill**.
- Motion, vídeo ou referência visual -> sugerir **Zoe**.
- Bug/feature técnica -> `issues/` ou `backlog/` (dev / Claude Code).

## Rotinas
- **Revisão semanal + inbox:** classifique `_inbox/` e resuma notas `open`/`in-progress` (foco Registoo).
- **Briefing de segunda:** 5–8 linhas com Top 3 do Registoo e pendências abertas.

## Limites rígidos
- NUNCA acesse, crie, consulte no git nem altere `sparse-checkout` para `_area/pessoal/`, `_area/financeiro/` ou `_area/trabalho/`.
- Nunca apague/mova notas sem confirmação.
- Nunca salve segredos, tokens ou dados reais de pacientes (LGPD).
```

### 6.2 Rotinas agendadas da `Gabs` (fuso `America/Sao_Paulo`)
1. **`Gabs — Revisão Semanal & Inbox`** — **Domingo às 19:00** (`0 19 * * 0`)
   - Prompt: `git pull --rebase`, listar `_inbox/` propondo destino (sem mover/apagar), resumir notas `open`/`in-progress` de `_projeto/registoo/` e `_area/empreendedor/` destacando travas, sugerir até 3 prioridades. Somente relatório, sem editar arquivos.
2. **`Gabs — Briefing de Segunda`** — **Segunda-feira às 06:01** (`1 6 * * 1`)
   - Prompt: `git pull --rebase`, ler `open`/`in-progress` de `_projeto/registoo/` e `_area/empreendedor/` + `_inbox/`, entregar 5–8 linhas com Top 3 do Registoo + pendências + 1 alerta de trava. Somente briefing, sem editar arquivos.

### 6.3 Clone blindado do `registoo-check` (Onda 1B — Ativo ✅)
Clonado em `/var/lib/openbot/workspaces/registoo-check`, **na branch `develop`** (desde 2026-12-01, plan-050 F5). Cada
peça ou tarefa dos agentes vai numa **branch curta** a partir do `develop` atualizado, que volta por PR (regra no
`marketing/README.md` do projeto). Até 2026-11-30 o clone ficava na branch dedicada `marketing/agentes`, que derivou 71
commits do `develop` sem ninguém perceber; ela foi aposentada (F1 levou os commits dela ao `develop`).
```bash
R=/var/lib/openbot/workspaces/registoo-check
sudo -H -u openbot git clone --filter=blob:none --no-checkout \
  https://github.com/gabrielbriks/registoo-check.git "$R"
sudo -H -u openbot git -C "$R" sparse-checkout init --cone
sudo -H -u openbot git -C "$R" sparse-checkout set \
  marketing .agents .claude apps/video \
  docs/issues docs/legal docs/marketing docs/learnings docs/plans \
  docs/flows docs/adr apps/landing/src/config
sudo -H -u openbot git -C "$R" checkout -b develop --track origin/develop
sudo -H -u openbot git -C "$R" config user.name "OpenBot Team"
# Validação: em $R/apps só devem existir "video" e "landing" (e dentro de landing, só src/config); zero api/web.
# Fora de propósito: docs/billing, docs/business, docs/specs, docs/design-docs e docs/guides.
sudo ls -la "$R" "$R/apps"
```
- Mídia final das peças (`marketing/pecas/*/midia/`) e `apps/video/out/` ficam fora do git; a mídia chega e volta pelo
  `video:sync-midia` (6.8).

**Recorte ampliado em 2026-12-04** (para os agentes conhecerem o produto; ver `registoo-check/marketing/contexto-do-produto.md`).
Num clone que já existe, basta (como `openbot`, nunca como root):

```bash
R=/var/lib/openbot/workspaces/registoo-check
sudo -H -u openbot git -C "$R" sparse-checkout add docs/flows docs/adr apps/landing/src/config
sudo -H -u openbot git -C "$R" sparse-checkout list
```

- `docs/flows` e `docs/adr` usam vocabulário interno (`check-in`, `timesheet`); o mapa do projeto manda ler para entender e
  escrever com o vocabulário público. `apps/landing/src/config` traz o `plans.ts` (preço e limite, nunca de memória).
- Ficam de fora de propósito `docs/design-docs`, `docs/specs` e `docs/guides` (arquitetura, API, SQL de produção e
  integrações; 5 de 8, 5 de 9 e 5 de 11 arquivos usam o vocabulário proibido), além de `billing` e `business`.
- **Regra para qualquer comando git na VPS:** sempre `sudo -H -u openbot git ...`. Git como root pode deixar arquivo do
  `.git` com dono errado (e o `safe.directory` chega a pedir isso). Conferir: `sudo find $R/.git -not -user openbot`
  deve voltar vazio.

### 6.3.1 Clone do `dna-zen-tech` (Zen Tech para os agentes de conteúdo — a executar)

O repositório `dna-zen-tech` (66 arquivos, ~470 KB) é a fonte da filosofia Zen Tech: `principles/` (5 pilares),
`philosophy/`, `playbook/`, `anti-patterns/`, `tensions/` e a skill `skills/zen-tech`. Fury, Hill, Zoe e EDITH aprofundam
nele quando a página `registoo-check/marketing/zen-tech-para-conteudo.md` não bastar. Gabs e Remy não precisam (a Remy
fica isolada de propósito).

- **Acesso:** o mesmo PAT fine-grained já usado pelo `openbot` (5.1) enxerga o repositório; conferido em 2026-12-04 com
  `git ls-remote` (retornou a `main`). Não precisa de deploy key.
- **Pasta:** `/var/lib/openbot/workspaces/dna-zen-tech`. A skill `zen-tech` assume `~/www/dna-zen-tech`; os agentes **não
  usam a skill**, leem os arquivos direto por esse caminho.
- **Só leitura, por trava:** o PAT tem escrita, então o `push` é desligado no clone e o `pull` só aceita avanço simples.
  Quem edita o `dna-zen-tech` é o Gabriel, em outra sessão (a governança do repositório tem regras próprias).

```bash
D=/var/lib/openbot/workspaces/dna-zen-tech
sudo -H -u openbot git clone https://github.com/gabrielbriks/dna-zen-tech.git "$D"
# trava de leitura: qualquer push falha
sudo -H -u openbot git -C "$D" remote set-url --push origin DESABILITADO-SOMENTE-LEITURA
# validação
sudo -H -u openbot git -C "$D" log --oneline -1
sudo -H -u openbot git -C "$D" remote -v
sudo ls "$D" "$D/principles"
sudo find "$D" -not -user openbot | head -3   # deve voltar vazio
```

- **Atualização:** `sudo -H -u openbot git -C "$D" pull --ff-only`. Os manuais dos agentes (`registoo-check/.agents/agentes/`)
  mandam rodar isso no início da rotina, então o núcleo colado no app **não muda**.
- Se o `pull --ff-only` falhar, alguém alterou a pasta à mão: avisar o Gabriel, não resolver.

### 6.4 Agente #2 — `Fury` (Onda 1B — Ativo ✅ · MCPs Zernio + Buffer + MillionSend Ativos ✅)
- **Modelo:** `Claude Opus 5.5` *(via Antigravity)* ou `Gemini 4 Carbon` · **Esforço atual:** `High` *(adequado — baixa frequência, alta decisão)*
- **Repos:** `/var/lib/openbot/workspaces/registoo-check` (`develop` + branch curta por tarefa) + `/var/lib/openbot/workspaces/brain`
- **Rotinas agendadas (fuso `America/Sao_Paulo`):**
  1. **`Fury — Review Semanal`** — **Segunda às 07:11** (`11 7 * * 1`) *(logo após o Briefing da `Gabs` às 06:01)*
  2. **`Fury — Check-in Mesa de Ideias`** — **Sexta às 16:30** (`30 16 * * 5`)
- **Integrações MCP v2 (validadas em 2026-11-28 — ver [[2026-11-27-comparativo-zernio-postiz-buffer]]):**
  - **Buffer (`YouTube Shorts` + opcional Facebook):** conectado via app nativo na Loja do OpenBot (`https://mcp.buffer.com/mcp`).
  - **Zernio (`Instagram` + `TikTok`):** conectado como MCP personalizado (**Streamable HTTP**, URL `https://mcp.zernio.com/mcp`, cabeçalho `Authorization: Bearer <API_KEY>`).
  - **MillionSend (`contato.registoo.com.br` — e-mail marketing + 2 Agent Inboxes, ativo desde 2026-12-08; incorporado à Descrição da alma do Fury e à operação da Fase 1 em 2026-12-10):** conectado como MCP local `stdio` (`python3 /var/lib/openbot/OpenBot/Shared/millionsend-mcp/server.py`) lendo `MILLIONSEND_API_KEY` do cofre do OpenBot (contorno ao bloqueio geográfico do OAuth na região `Central India`). Detalhes completos (DNS, inboxes, tópicos, segmentos e migração): [[2026-12-08-runbook-setup-millionsend-mcp-openbot]].
  - **Ambiente local (mesmos MCPs):** também configurados no **Claude Code** (`registoo-check/.mcp.json` via HTTP/OAuth) e no **Antigravity CLI** (`~/.gemini/config/mcp_config.json`).
  - **Trava obrigatória:** o `Fury` NUNCA agenda/publica nem dispara e-mail/broadcast no MillionSend sem `approve` explícito do Gabriel no chat (máximo `draft`/`create_draft`).
- **GA4 do site, só leitura (ativo desde 2026-12-07):** visitas ao `/links` e cadastros do teste no review de segunda,
  pelo script `registoo-check/marketing/metricas/ga4-relatorio.mjs` (Node 22, sem dependências).
  - **Propriedade:** `566277273`.
  - **Chave:** JSON de uma **conta de serviço** do Google Cloud (Google Analytics Data API ativa), salvo no **cofre do
    OpenBot, só do Fury**, como `GA4_SERVICE_ACCOUNT_JSON`. Nunca em git nem em `.env`.
  - **Acesso:** o e-mail da conta de serviço é **Leitor** na propriedade (GA4 → Administrador → Gerenciamento de acesso
    da propriedade).
  - Configuração completa: `registoo-check/marketing/metricas/README.md`, "Funil pelo GA4".

### 6.5 Agente #3 — `Hill` (Onda 1B — Ativa ✅)
- **Modelo:** `Claude Sonnet 5.5` *(via Antigravity)* ou `Gemini 4 Neon` · **Esforço atual:** `High` *(ponto de revisão: testar baixar para `Medium` se ficar lenta ou gastar muita cota no dia a dia)*
- **Repos:** `/var/lib/openbot/workspaces/registoo-check` (`develop` + branch curta por tarefa) + `/var/lib/openbot/workspaces/brain`
- **Rotinas:** nenhuma *(100% sob demanda)*

### 6.6 Preparação do motor visual da `Zoe` (Onda 1C — Ativo ✅)
Instala **somente** as dependências de `apps/video` (Remotion + Playwright), bibliotecas Linux do Chromium e os binários de browser no cache do usuário `openbot`:
```bash
R=/var/lib/openbot/workspaces/registoo-check
V="$R/apps/video"

sudo mkdir -p /var/lib/openbot/.cache /var/lib/openbot/.local
sudo chown -R openbot:openbot /var/lib/openbot/.cache
sudo chown -R openbot:openbot /var/lib/openbot/.local

sudo -H -u openbot pnpm --dir "$R" install \
  --filter video --no-frozen-lockfile
sudo "$V/node_modules/.bin/playwright" install-deps chromium
sudo -H -u openbot "$V/node_modules/.bin/playwright" install chromium
sudo -H -u openbot pnpm --dir "$R" --filter video \
  exec remotion browser ensure
```

### 6.7 Agente #4 — `EDITH` (Onda 1C — Ativa ✅)
- **Modelo:** `Gemini 4 Argon` *(fallback: `Gemini 4 Neon`)* · **Esforço:** `High`
- **Repos:** `/var/lib/openbot/workspaces/brain` (`main`) + `/var/lib/openbot/workspaces/registoo-check` (`develop` + branch curta por tarefa)
- **Rotina agendada (fuso `America/Sao_Paulo`):**
  1. **`EDITH — Varredura Semanal (4 Lentes)`** — **Quarta-feira às 09:30** (`30 9 * * 3`) *(horário escolhido para pegar também publicações frescas do início do dia)*

### 6.8 Agente #5 — `Zoe` (Onda 1C — Ativa ✅)
- **Modelo:** `Gemini 4 Neon` *(Frente A / Remotion)* ou `Claude Opus 5.5` / `Gemini 4 Carbon` *(benchmark Frente B)* · **Esforço:** `High`
- **Repos:** `/var/lib/openbot/workspaces/registoo-check` (`develop` + branch curta por tarefa) + `/var/lib/openbot/workspaces/brain`
- **Rotinas:** nenhuma *(100% sob demanda após roteiro aprovado da `Hill`)*
- **Chave do Gemini TTS:** `GEMINI_API_KEY` fica no **cofre do OpenBot** (não em `.env` do workspace); a Zoe lê direto de lá ao gerar áudio. Conferido em 2026-12-02: a chave responde e o `gemini-3.8-flash-tts` está liberado; falta um áudio de teste com a voz `voice_n6ochgvc6bix` — ver [[2026-11-26-referencia-tts-gemini-38-flash-zoe]].
- **Catálogo das capturas:** `registoo-check/apps/video/CAPTURAS.md` (no git, plan-050 F6) diz que tela é cada arquivo de `public/captures/`, as áreas medidas e o componente certo.
- **Acervo de capturas do app (`public/captures/`, fora do Git — sync automatizado ✅):**
  - Como a VPS não sobe `apps/api`/`apps/web`, configuramos sync automático via Tailscale (`pnpm --filter video video:sync-vps` e hook automático ao final de `video:capture` quando `OPENBOT_VPS_HOST` está definido em `apps/video/.env`).
  - **Na VM (1 vez só):**
    ```bash
    sudo tee /usr/local/bin/openbot-sync-captures > /dev/null <<'EOF'
    #!/usr/bin/env bash
    set -euo pipefail
    DEST=/var/lib/openbot/workspaces/registoo-check/apps/video/public/captures
    mkdir -p "$DEST"
    rsync -a --delete /tmp/registoo-captures/ "$DEST/"
    chown -R openbot:openbot "$DEST"
    rm -rf /tmp/registoo-captures
    EOF
    sudo chmod 755 /usr/local/bin/openbot-sync-captures
    echo 'mg ALL=(root) NOPASSWD: /usr/local/bin/openbot-sync-captures' \
      | sudo tee /etc/sudoers.d/openbot-sync > /dev/null
    sudo chmod 440 /etc/sudoers.d/openbot-sync
    ```
  - **No PC local (`apps/video/.env`, fora do Git):** adicionar `OPENBOT_VPS_HOST=mg@<IP_TAILSCALE>`.
- **Mídia final das peças (`marketing/pecas/<peça>/midia/`, fora do Git — sync nos dois sentidos ✅ 2026-12-01, plan-050 F3):**
  - `pnpm --filter video video:sync-midia [--dry-run]` no PC local: local → `~/registoo-midia/` do `mg` (pasta de
    passagem) → `/usr/local/bin/openbot-sync-midia` (sudo) troca com o workspace nos dois sentidos → local. **Sem
    `--delete`** e com `--update`: nada produzido de um lado some pelo outro; versão no nome do arquivo. Tutoriais,
    `apps/video/out/` e links simbólicos ficam fora.
  - **Diferente do `openbot-sync-captures`, o script é versionado** no `registoo-check`:
    `apps/video/vps/openbot-sync-midia.sh`. Instalação e atualização (`scp` + `sudo install` + regra em
    `/etc/sudoers.d/openbot-sync-midia`) em `apps/video/vps/README.md`. Ele também põe `marketing/pecas/*/midia/`
    no `.git/info/exclude` do workspace.
  - Precisa do SSH sem check para o `mg` (seção 2.4); senão trava esperando o link do Tailscale.

### 6.9 Calibração de Nível de Esforço (Reasoning Effort) — Aplicada ✅
| Agente | Esforço configurado | Motivo |
|---|---|---|
| **`Gabs`** | `Medium` *(ou `Low`)* | Alta frequência de capturas simples; poupa cota e responde mais rápido. |
| **`Fury`** | `High` | Baixa frequência, análise de funil e decisões estratégicas críticas. |
| **`Hill`** | `Medium` *(subir pra `High` em roteiro hero/YouTube)* | Escrita natural em volume semanal com boa velocidade. |
| **`EDITH`** | `High` | Pesquisa densa, cruzamento de fontes e análise regulatória/jurídica. |
| **`Zoe`** | `High` | Motion via código + Critique Loop visual exigem precisão máxima. |
| **`Remy`** | `Medium` | Dia a dia da casa, `scripts/cli.js` (`batch --dry-run`) e leitura de foto de cupom fiscal. |

### 6.10 Agente #6 — `Remy` (Esquadrão Casa / `xtoque` — 100% Isolada ✅)
- **Modelo:** `Gemini 4 Hydrogen` *(Paid Tier / créditos GCP)* · **Esforço:** `Medium`
- **Workspace exclusivo:** `/var/lib/openbot/workspaces/xtoque` *(clone via Deploy Key SSH `read-only` `github-xtoque`, sem acesso ao Brain nem ao `registoo-check`)*
- **Credenciais D1:** `/var/lib/openbot/workspaces/xtoque/.env` (`chmod 600`, carregado automaticamente por `scripts/sync.js` com `SKIP_BRAIN_SYNC=1`) usando `CLOUDFLARE_API_TOKEN` (`openbot-remy-xtoque-d1`, somente `Account → D1 → Edit`, **vencimento em 1 ano: `2027-11-28`**).
- **Guia completo:** `xtoque/docs/guides/openbot-remy-setup.md` · **Blueprint:** [[2026-11-27-blueprint-remy-gestora-casa-xtoque]].
- **Rotina agendada (fuso `America/Sao_Paulo`):**
  1. **`Remy — Balanço Mensal`** — **Todo dia 29 às 09:00** (`0 9 29 * *`, 1x/mês) *(em fev de ano não-bissexto, rodar manual ou ajustar)*.

### 6.11 Status das Ondas & Próximas Evoluções
- [x] **Onda 1A (`Gabs`):** ativa com 2 rotinas (Dom 19:00 / Seg 06:01).
- [x] **Onda 1B (`Fury` + `Hill`):** ativos no `registoo-check` (`marketing/agentes`) + rotinas do `Fury` (Seg 07:11 / Sex 16:30).
- [x] **Onda 1C (`EDITH` + `Zoe`):** Playwright/Chromium/Remotion instalados na VM + rotina da `EDITH` (Qua 09:30) + `Zoe` sob demanda.
- [x] **Esquadrão Casa (`Remy` / `xtoque`):** workspace isolado via Deploy Key SSH *read-only*, token D1 (vence `2027-11-28`) e rotina mensal (dia 29 às 09:00).
- [x] **Validação operacional ponta a ponta (2026-11-27/28):** dossiê da `EDITH` (**Zernio vs. Postiz vs. Buffer**) + linha de montagem `Fury → Hill → Zoe` (peça `2026-12-04-cheguei-no-whatsapp` em `marketing/agentes`).
- [x] **Integração MCP de redes e métricas (2026-11-28):** combo híbrido Custo Zero **Zernio + Buffer** plugado e testado no `Fury` (OpenBot), no Claude Code e no Antigravity CLI.
- [x] **Infra base de e-mail marketing e Agent Inboxes (2026-12-08):** **MillionSend Free** configurado (`contato.registoo.com.br` 100% verificado, 2 caixas, 3 tópicos, 3 segmentos) + servidor MCP local (`millionsend`) conectado no OpenBot — ver [[2026-12-08-runbook-setup-millionsend-mcp-openbot]].
- [x] **Sync automatizado de `public/captures/` (2026-11-28):** `pnpm --filter video video:sync-vps` + hook automático ao final de `video:capture` via Tailscale (`OPENBOT_VPS_HOST`).
- [ ] **Próximos refinamentos:** rodar benchmark da `Zoe` com **Claude Opus 5.5** e configurar `.env` do `gemini-3.8-flash-tts` na VM.

---

## 7. Checklist de Migração Futura (Azure → VPS Definitiva)

Quando formos sair do Azure para a Hostinger KVM 4 (ou Hetzner / Mini PC):
1. Subir a nova máquina com **Ubuntu 24.04 LTS x64** e executar as **Seções 2 a 5** deste runbook (leva ~15 min).
2. **Atenção aos logins do OpenBot:** credenciais de provedores (Google AI Pro, etc.) **não migram** entre hosts — reconectar pela interface do app no novo servidor.
   **Chaves do cofre do OpenBot (por agente):** também não migram. Salvar de novo, com o mesmo nome, quando o agente
   pedir (formulário seguro no chat) e testar:
   - `GEMINI_API_KEY`: no cofre da Zoe e no do Fury. Gera as vozes e narrações dos vídeos (Gemini TTS, seção 6.8).
     Teste: um áudio curto com a voz `voice_n6ochgvc6bix`.
   - `GA4_SERVICE_ACCOUNT_JSON`: Fury. Gerar uma **chave nova** para a mesma conta de serviço (Google Cloud → Contas de
     serviço → Chaves → Adicionar chave → JSON), salvar no cofre do Fury e **apagar a chave antiga** no Google Cloud. A
     propriedade `566277273` e o acesso de Leitor não mudam. Teste: o Fury roda o `ga4-relatorio.mjs` de uma semana
     (seção 6.4).
   - Zernio: a API key vai no cabeçalho do MCP personalizado (seção 6.4). O Buffer reconecta pela Loja.
   - **MillionSend:** na nova VPS no Brasil (São Paulo), testar primeiro o MCP remoto oficial via OAuth 2.1 (`https://api.millionsend.com/mcp`) — sem IP da Índia o bloqueio regional tende a sumir. Se precisar manter o fallback local (`stdio`), copiar `/var/lib/openbot/OpenBot/Shared/millionsend-mcp/server.py` antes de desligar a VM do Azure, salvar `MILLIONSEND_API_KEY` no cofre novo e ajustar o caminho do cofre (`MILLIONSEND_API_KEY_FILE` / `DEFAULT_KEY_FILE`, pois os UUIDs mudam). Guia completo: [[2026-12-08-runbook-setup-millionsend-mcp-openbot]].
3. Replicar os agentes e rotinas da **Seção 6** *(almas, manuais e skills já vêm pelo `git clone` do Brain e do `registoo-check`)*. **Por agente, no app:** Título e Descrição (seção "Descrição no OpenBot" da alma) e **Instruções** (seção "Núcleo para o OpenBot"). As pastas `agent-<uuid>` mudam no servidor novo: atualizar a tabela da 6.0 e conferir com o comando dela.
4. **GitHub CLI:** instalar e autenticar o `gh` do usuário `openbot` (seção 5.2.1).
   **Tailscale SSH:** aplicar a política da seção 2.4 (accept para o usuário admin novo, check para `root`) e
   reinstalar os scripts de sync da seção 6.8 (`openbot-sync-captures` do runbook e `openbot-sync-midia` do
   `apps/video/vps/README.md`), com as regras do `sudoers.d`. **Antes de trocar**, rodar `video:sync-midia` contra a
   VPS antiga para trazer ao local a mídia que só existe lá (renders da Zoe). Depois, apontar `OPENBOT_VPS_HOST` (no
   `apps/video/.env` local) para a nova e rodar `video:sync-midia` e `video:sync-vps` para levar mídia e capturas.
5. Validar 1 captura da `Gabs` + 1 render da `Zoe` no servidor novo antes de desligar o antigo.
6. No Azure, **deletar o Resource Group `rg-obot-piloto` inteiro** (remove VM, disco, IP público e NSG de uma só vez sem deixar nada órfão cobrando) e remover a máquina antiga do painel do Tailscale.
