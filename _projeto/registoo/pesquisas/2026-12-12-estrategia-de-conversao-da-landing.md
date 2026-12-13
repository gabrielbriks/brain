---
date: 2026-12-12
projeto: registoo
type: research
status: open
priority: high
tags: [registoo, estrategia, landing, conversao, planos, oferta, plan-054, fury]
---

# Estratégia de Conversão da Landing e da Oferta (`plan-054`, F6, fase 2)

- **Data da auditoria e da proposta:** `2026-12-12`
- **Autor:** Fury (Estrategista de Marketing e Growth)
- **Status:** **PROPOSTA para decisão do Gabriel** (nenhuma edição feita na landing, em `plans.ts`, na Central de Ajuda ou no código).
- **Base obrigatória lida antes desta proposta:**
  - Dossiê da EDITH: `brain/_projeto/registoo/pesquisas/2026-12-12-planos-preco-e-custos.md`
  - Leitura direta ao vivo em `2026-12-12`: `https://registoo.com.br`, `https://registoo.com.br/links`, `https://registoo.com.br/support` (6 tópicos e 14 artigos)
  - Fonte de verdade do produto e do posicionamento: `apps/landing/src/config/plans.ts`, `.agents/product-marketing.md`, `.agents/MUDANCAS.md` (até `2026-12-11`), `marketing/estrategia.md`, `marketing/contexto-do-produto.md` e `marketing/zen-tech-para-conteudo.md`.
- **Dependência central:** a grade final de planos, os limites de profissionais/pacientes, os preços de `Plus` e `Pro`, a entrada de Anual/Pix e o tratamento de Programas estão **em reavaliação pelo Gabriel a partir do dossiê da EDITH**. Toda recomendação abaixo sinaliza explicitamente o que pode entrar já (higiene objetiva e arquitetura de narrativa) e o que depende da decisão de preço/empacotamento.

---

## Resumo Executivo (leitura em 1 minuto)

A landing atual (`https://registoo.com.br`) acerta no **posicionamento de entrada** (*"Prova clínica. Não controle de jornada"*, preço aberto, 30 dias sem cartão e honestidade radical sobre o estágio do produto), mas hoje **vende apenas metade do Registoo** e **trava a própria conversão para o plano Plus**:

1. **A evolução clínica é invisível na história da página:** a palavra `"evolução"` aparece **zero vezes** no Hero, nas Dores, nos 3 passos, na Jornada de 6 passos, nos cards de Persona e no Comparativo. Só surge como bullet seca dentro dos cards de preço.
2. **Os relatórios prontos estão escondidos ou marcados ao contrário:** *Fechamento do mês* e *Sessões do paciente* já existem na Central de Ajuda desde `2026-12-08`, mas na home o `Plus` nem menciona relatórios e o `Pro` ainda exibe `"Relatórios assistenciais (em breve)"`.
3. **A vitrine tem 4 correções de higiene urgentes** (independentes de preço): promessa de `"12 meses"` de retenção após pausa (2× na home, conflitando com a issue 152), número `"até R$10.000"` sem fonte (`[SEM FONTE — REVISAR ANTES DE CITAR]`, issue 116), promessas absolutas de `"glosa evitada"` / `"elimina contestações"`, e **2 artigos da Central de Ajuda** ainda dizendo que evolução *"depende do plano da clínica"* (desatualizados após `plan-054`).
4. **Arquitetura recomendada:** manter a **Camada 1 (Prova Assistencial no local sem vínculo)** como gancho do Hero (o que traz a clínica e diferencia de prontuários genéricos) e trazer a **Camada 2 (Evolução ilimitada + Painel Assistencial + Fechamento do mês e PDF para auditoria)** para o centro da demonstração e do card do **Plus**, sem anunciar **Programas e Coletas** como disponível enquanto estiver atrás de feature flag.

---

## 0. Linha de Base: Retrato Real da Landing no Ar (`2026-12-12`)

Leitura direta de `https://registoo.com.br`, `https://registoo.com.br/links` e `https://registoo.com.br/support` (6 tópicos, 14 artigos) em `2026-12-12`, cruzada com `apps/landing/src/config/plans.ts`.

### 0.1 Inventário da Home (`https://registoo.com.br`) na ordem exata de leitura

| Ordem | Seção | O que promete e exibe hoje (`2026-12-12`) |
|---|---|---|
| **Nav** | Cabeçalho | Logo `Registoo`, links `Funcionalidades`, `Planos` (âncora `#planos`; `/planos` retorna `404`), `Como Funciona`, `Blog`, tema, `Entrar`, `Começar Agora`. |
| **1** | **Hero** | Eyebrow: *"Protocolo de Sessão Assistencial"*. H1: *"Sua clínica sabe que o atendimento aconteceu. Mas consegue provar?"*. Subtítulo: *"O Registoo registra a sessão do paciente — com QR Code físico no local, GPS capturado no momento da leitura e histórico auditável. Prova clínica. Não controle de jornada."* CTAs: **Testar Grátis por 30 Dias** (`Sem cartão de crédito · Sem fidelidade`) + `Ver como funciona` + vídeo (`Veja como comprovar cada sessão · 1min43`). Selos visuais: `Sessão: Prova Validada ✓`, `Local: GPS Capturado`. |
| **2** | **Especialidades** | *"Feito para quem atende fora do consultório"*: `ABA & Autismo`, `Psicologia`, `Fisioterapia`, `TO & Fono`. Frase: *"Segurança e fidelidade assistencial, onde quer que o atendimento aconteça."* |
| **3** | **Dores** | *"O padrão que nenhuma clínica deveria aceitar"*. 3 cards: (1) WhatsApp não é prova; (2) Google Forms/apps de ponto/planilhas de check-in criam evidência de vínculo empregatício; (3) *"Convênio glosa sessão sem prova auditável — até R$10.000 por mês em receita perdida"* + contestação da família particular. |
| **4** | **Como funciona (3 passos)** | *"Do atendimento à prova — em 30 segundos"*: `1. Acesso Sem Fricção` (PWA), `2. Prova no Local` (QR Code com a família + GPS no momento), `3. Histórico Auditável` (data, horário, local, profissional e duração). |
| **5** | **Experiência Registoo (6 passos)** | *"Do atendimento ao registro confiável"*: `01 Planejamento Assistencial`, `02 Chegada ao Local`, `03 Leitura do QR Code`, `04 Foco no Cuidado`, `05 Encerramento em uma leitura`, `06 Registro e Governança`. *(Repete quase todo o fluxo da Seção 4 sem mencionar evolução clínica nem relatórios de fechamento.)* |
| **6** | **Bloco técnico + 3 Personas** | *"Cada leitura gera um registro auditável"* (4 selos: Horários, GPS, QR Code, Profissional) + 3 cards: **Para Gestores e Coordenadores** (cita *"Fim do fechamento de mês em planilha"* numa linha final), **Para Terapeutas em Campo** (protege o trabalho também), **Para Famílias** (QR Code como rigor e transparência). |
| **7** | **Prova** | *"Prova real, não forjada"*: assume não ter vitrine de depoimentos; informa operação real com *"uma clínica parceira usando o fluxo completo hoje"*. 3 cards: *Quem responde é quem constrói*, *O que você pede molda o que vem a seguir*, *Nasceu de um problema real*. CTA: `Testar Grátis por 30 Dias`. |
| **8** | **Tabela Comparativa** | *"O novo padrão assistencial: Não é só melhor que papel e WhatsApp. É a camada que o seu prontuário eletrônico não entrega."* Compara `Métodos Manuais × PEP Genérico × Registoo` em 6 linhas (Comprovação, Âncora no Local, Validação GPS, Prova Auditável, Risco Trabalhista, Curva de Aprendizado). Fecha com: *"Encaixe direto. Sem migração."* |
| **9** | **Âncora de Preço** | *"Uma glosa evitada. Meses de Registoo."* 2 blocos: *Para clínicas com convênio* (*"A maioria dessas glosas é evitável..."*) e *Para clínicas particulares* (*"Uma contestação de família evitada... Tudo isso por menos de R$6 por dia."*). CTA: `Começar Grátis por 30 Dias`. |
| **10** | **Planos (`#planos`)** | Eyebrow: *"Registro Assistencial — não controle de jornada"*. H2: *"Comece hoje. Sem compromisso."* Aviso: *"Se precisar pausar, seus registros ficam intactos por 12 meses — retome exatamente de onde parou, sem perder nada."* Banner **Grátis por 30 Dias** + 4 cards lado a lado (`Basic`, `Plus`, `Pro`, `Enterprise`). Detalhe completo na tabela abaixo. |
| **11** | **FAQ (8 perguntas)** | (1) Controle de ponto/vigilância; (2) Preciso baixar app?; (3) Como ajuda contra glosas? *(cita "timestamp auditável" e não cita evolução)*; (4) Já uso prontuário, preciso migrar?; (5) Família precisa usar sistema?; (6) Sou terapeuta autônomo (PJ), posso usar?; (7) Privacidade/LGPD; (8) Clínica particular sem convênio? *(diz "elimina contestações")*. |
| **12** | **CTA Final + Rodapé** | *"30 dias para provar que funciona."* Repete *"seus registros ficam intactos por 12 meses"*. CTA: `Começar Grátis por 30 Dias`. Rodapé com selos de segurança/LGPD, aviso de que não é controle de jornada, CNPJ e links `Termos`, `Privacidade`, `Blog`, `Suporte`. |

### 0.2 Cards de Planos no Ar (`2026-12-12`) × `apps/landing/src/config/plans.ts`

Os **preços e limites numéricos batem 100%** entre a landing ao vivo e `apps/landing/src/config/plans.ts`, mas há **divergências de texto, completude e hierarquia**:

| Plano | Preço e limites (`plans.ts` = ao vivo) | Itens na ordem exata exibida na landing (`2026-12-12`) | Achados vs. `plans.ts` e produto atual |
|---|---|---|---|
| **Banner Trial** | `R$ 0,00` · 30 dias · `2 prof / 10 pac` | Texto resumido: `Até 2 profissionais · 10 pacientes · QR Code + GPS · Sem cartão de crédito` | **Divergência com `plans.ts`:** o arquivo inclui 6 itens no Trial (incluindo evolução e histórico ilimitado), mas o banner da home esconde 4 deles. |
| **Basic** | `R$ 89,00/mês` · `5 prof / 10 pac` | Subtítulo extra: *"Para autônomos e clínicas individuais"* + *"Ideal para profissionais autônomos e duplas."* Itens: 1. Até 5 prof e 10 pac; 2. QR Code + GPS; 3. Agendamentos; 4. Painel de consolidação assistencial; 5. Registro de evolução da terapia; 6. Histórico de sessões (Ilimitado). CTA: `Começar Agora`. | Subtítulo redundante e incoerente com `"5 profissionais"`. Não lista `"Convite e gestão de equipe"` apesar de aceitar 5 profissionais. |
| **Plus** *(destaque)* | `R$ 159,00/mês` · `10 prof / 20 pac` | Selo `Mais Popular` + *"O mais escolhido por clínicas em crescimento"*. Itens: 1. Até 10 prof e 20 pac; 2. QR Code + GPS; 3. Agendamentos; 4. Histórico (Ilimitado); 5. Convite e gestão de equipe; 6. Painel de Consolidação Assistencial; 7. Registro de Evolução da Terapia. CTA: `Escolher Plus`. | **Ordem e capitalização diferentes do Basic** (dificulta comparar). **Zero menção** a Fechamento do mês ou Relatórios PDF. Selo *"O mais escolhido"* contradiz a Seção 7 (*"Prova real, não forjada"*). |
| **Pro** | `R$ 249,00/mês` · `25 prof / 50 pac` | Subtítulo: *"Para clínicas com múltiplas equipes em campo"*. Mesmos 7 itens do Plus + 8. Acesso antecipado; 9. Suporte Premium prioritário; 10. **Relatórios assistenciais (em breve)**. CTA: `Escolher Pro`. | Item 10 contradiz o produto atual (relatórios já estão prontos desde `08/12/2026` na Central de Ajuda!). |
| **Enterprise** | `Sob Consulta` · customizado | 6 itens resumidos (junta evolução e histórico numa linha). CTA: `Fale com a gente`. | Ocupa a 4ª coluna de igual largura no grid, apertando os 3 planos self-serve. |

*(Achado adicional de catálogo: os add-ons de capacidade existentes no billing, mapeados no dossiê da EDITH, não aparecem na landing nem em `plans.ts`.)*

### 0.3 Central de Ajuda (`/support`) e `/links` (`2026-12-12`)

- **`/links`:** página limpa, coerente com o posicionamento (*"A plataforma de registro assistencial para clínicas e home care. Cada sessão, comprovada."*), com botões diretos para Trial, vídeo de 1 min, contato, Blog e Central de Ajuda. Sem divergências graves.
- **`/support`:** 6 tópicos e 14 artigos publicados, com vídeos tutoriais curtos e ótima didática. Porém, **3 artigos ao vivo têm textos desatualizados ou fora da regra**:
  1. **`/support/atendimento-qr-code-e-evolucao`:** afirma *"O registro de evoluções depende do plano da clínica."* (desatualizado após `plan-054` em `2026-12-11`).
  2. **`/support/balanco-assistencial-relatorios`:** afirma *"Esse card [Status de Evoluções] depende do módulo de evoluções do plano da clínica."* (desatualizado após `plan-054` em `2026-12-11`).
  3. **`/support/fechamento-do-mes-e-sessoes-do-paciente` (`08/12/2026`):** diz *"mandar ao RH ou ao financeiro"* (vocabulário de RH remete a vínculo CLT; melhor *"ao financeiro ou à contabilidade"*).

### 0.4 Diagnóstico Sintético da Linha de Base

| Classificação | Achados concretos em `https://registoo.com.br` (`2026-12-12`) |
|---|---|
| **Já está certo (MANTER)** | 1. Tese de entrada (*"Prova clínica. Não controle de jornada"*).<br>2. Honestidade radical na Seção 7 (*"Prova real, não forjada"*).<br>3. Posicionamento complementar ao prontuário (*"Encaixe direto. Sem migração"*).<br>4. Oferta sem fricção: PWA sem loja + 30 dias grátis sem cartão e sem fidelidade + preço aberto.<br>5. Central de Ajuda estruturada com tutoriais em vídeo curto (inclusive os 2 novos de relatórios). |
| **Desatualizado após `plan-054` e entregas de dez/2026** | 1. `Evolução clínica` ausente de toda a narrativa da home (Hero, Dores, Fluxo, Personas, Comparativo e banner do Trial).<br>2. `Fechamento do mês` e `Sessões do paciente` já prontos, mas ausentes no `Plus` e marcados como `"em breve"` no `Pro`.<br>3. Dois artigos da Central de Ajuda (`/support/atendimento-qr-code-e-evolucao` e `/support/balanco-assistencial-relatorios`) ainda afirmando que evolução depende do plano.<br>4. Cards `Basic` e `Plus` quase indistinguíveis na vitrine, com ordem de bullets trocada.<br>5. Seção Prova ainda cita *"uma clínica parceira"* (hoje já são 2 em operação real, conforme dossiê da EDITH). |
| **Promete errado, sem fonte ou viola regra vigente** | 1. **Retenção de 12 meses (2× na home):** *"seus registros ficam intactos por 12 meses"* conflita com a decisão interna de 90 dias pós-cancelamento e com a regra de não prometer prazo de retenção antes da issue 152 (Política de Privacidade).<br>2. **Número inventado na seção de Dores:** *"até R$10.000 por mês em receita perdida"* (`[SEM FONTE — REVISAR ANTES DE CITAR]`, vetado pela issue 116).<br>3. **Promessa absoluta sobre glosa e contestação:** *"Uma glosa evitada"*, *"A maioria dessas glosas é evitável"* e *"elimina contestações de família"* (FAQ 8). Regra: *"ajuda a prevenir glosas"* sempre com evolução + localização.<br>4. **FAQ 3 (glosas):** cita *"timestamp auditável"* (jargão técnico) e reduz a prevenção de glosa apenas a QR+GPS, omitindo evolução clínica e folha de assinaturas.<br>5. **Selo do Plus:** *"O mais escolhido por clínicas em crescimento"* contradiz a Seção 7 (*"ainda não temos vitrine..."*).<br>6. **"RH"** no artigo de fechamento da Ajuda. *(Nota: `/privacy` e `/terms` não foram usados como fonte de funcionamento do produto atual, conforme instrução e issue 152.)* |

---

## 1. Arquitetura da Promessa em Duas Camadas

### 1.1 O princípio estratégico: não troque o gancho, complete a história

O erro mais comum quando um SaaS ganha novos módulos (evolução, fechamento, relatórios, e futuramente Programas) é jogar tudo no H1 e virar *"o sistema completo de gestão para clínicas"*. Para o Registoo, isso seria suicídio de posicionamento: nessa prateleira genérica existem dezenas de prontuários consolidados com mais tempo de mercado.

A conversão mais forte nasce de uma **arquitetura em duas camadas** que respeita a sequência mental de quem compra:

```mermaid
flowchart LR
    A["Camada 1: O que TRAZ (Dor urgente)"] --> B["Camada 2: O que FAZ FICAR (Rotina mensal)"]
    B --> C["Camada 3: Expansão futura (Pós-alpha)"]
    A1["Comprovar o atendimento no local<br/>QR Code + GPS só na leitura<br/>Sem risco de ponto/vínculo"] --- A
    B1["Evolução clínica na hora (ilimitada)<br/>Painel Assistencial previsto × realizado<br/>Fechamento do mês + PDF para auditoria"] --- B
    C1["Programas e Coletas com gráficos<br/>(em validação; fora da promessa<br/>ativa até sair da alpha)"] --- C
```

- **Camada 1 (Aquisição, 0 a 5 segundos na página):** entra pela dor aguda que ninguém resolve bem no mercado hoje. *"Sua clínica sabe que o atendimento aconteceu. Mas consegue provar?"* O visitante para porque o prontuário dele não tem QR Code físico com a família nem localização auditável sem cara de ponto.
- **Camada 2 (Retenção e Upgrade, do meio da página até os Planos):** responde *"e depois que o terapeuta lê o QR Code, o que eu ganho no mês?"*. A sessão já nasce pronta para a **evolução clínica no mesmo fluxo** (sem limite mensal, histórico ilimitado), alimenta o **Painel Assistencial** e termina no **Fechamento do mês** (conferência por profissional, resumo para o financeiro, PDF e planilha) e no relatório **Sessões do paciente** (com registro de conselho e folha de assinaturas opcional para auditoria ou reembolso).
- **Por que isso fecha o funil inteiro:** a Camada 1 explica por que testar **hoje**; a Camada 2 explica por que pagar o **Plus** todo mês (e não cancelar no dia 29 do trial).

### 1.2 O que muda no Hero

- **MANTER o H1 forte de Camada 1** (ou testar variação mínima no futuro): *"Sua clínica sabe que o atendimento aconteceu. Mas consegue provar?"*
- **ATUALIZAR o subtítulo para conectar Camada 1 → Camada 2** sem jargão e sem lista inflada.
  - **Proposta de subtítulo (exemplo para revisão):**
    > *"O Registoo registra cada sessão no QR Code do paciente, com localização só no momento da leitura e evolução clínica feita na hora. No fim do mês, o fechamento da equipe e o relatório de auditoria já estão prontos. Prova clínica. Não controle de jornada."*
- **Badges visuais ao lado do Hero:** além de `Prova Validada` e `GPS na leitura`, adicionar um 3º selo discreto de Camada 2 (`Evolução e Fechamento prontos`) ou mostrar uma prévia real do Painel Assistencial novo (sessões previstas × registradas + evoluções em dia).

### 1.3 Nova Ordem Recomendada das Seções (enxugando redundância e dando palco à Camada 2)

Hoje as seções **4 (3 passos)** e **5 (Experiência Registoo, 6 passos)** contam quase a mesma história duas vezes seguidas e deixam **evolução** e **fechamento** de fora. A reorganização abaixo reduz atrito de leitura e conduz o olho até o card do Plus:

| Nova ordem | Seção | Mudança em relação à landing atual |
|---|---|---|
| **1** | **Hero + Especialidades** | Mantém H1 da Camada 1; subtítulo já conecta evolução clínica e fechamento do mês; mantém CTA de 30 dias sem cartão + vídeo. |
| **2** | **As 3 dores da rotina real** | **Cortar** `"até R$10.000"` (`[SEM FONTE]`). Reformular os 3 cards para cobrir as duas camadas: (1) WhatsApp/papel não provam presença nem protegem em auditoria ou contestação da família; (2) Apps de ponto e check-in criam risco de vínculo trabalhista; (3) Evoluções atrasadas no fim de semana e fechamento de repasse na planilha travam a gestão todo fim de mês. |
| **3** | **Da sessão ao fechamento (fluxo unificado em 4 passos + telas reais)** | **Fundir** as seções antigas 4 e 5 (elimina repetição!) num único percurso visual com capturas reais da org demo: **1. Agenda e QR Code da família** → **2. Atendimento + Evolução clínica na hora** (PWA leve, localização só na leitura) → **3. Painel Assistencial** (previsto × realizado e evoluções em dia) → **4. Fechamento do mês e Sessões do paciente** (PDF/planilha com folha de assinaturas e conselho). |
| **4** | **Os 3 olhares (Gestor · Terapeuta · Família)** | Atualizar o card **Gestor** para destacar *Fechamento do mês* e *Relatório para auditoria/reembolso*; atualizar o card **Terapeuta** para destacar *evolução feita enquanto a sessão está fresca* (sem levar trabalho pro domingo) + proteção do próprio trabalho. |
| **5** | **Comparativo (`Manual × Prontuário × Registoo`)** | Manter *"Encaixe direto. Sem migração."* Adicionar 1 linha clara sobre **Fechamento por atendimento e relatório de auditoria** (onde papel = manual/propenso a erro, PEP = foco em prontuário sem prova no local, Registoo = sessões validadas + evolução + PDF pronto). |
| **6** | **Prova real, não forjada** | Manter a transparência radical (um dos ativos mais fortes da página!). Atualizar `"uma clínica parceira"` conforme confirmação do Gabriel (hoje são 2 clínicas). |
| **7** | **Âncora de valor + Seção de Planos (`#planos` e rota `/planos`)** | Âncora sem promessa absoluta de glosa + tabela redesenhada (ver Seção 2 abaixo). **Remover** o texto de `"12 meses"` de retenção! |
| **8** | **FAQ atualizado (8–9 perguntas)** | Corrigir FAQ 3 (glosa com evolução + localização + folha de assinaturas, sem `"timestamp"`), FAQ 4 (complementa PEP e já traz evolução ilimitada + fechamento), FAQ 6 (autônomo PJ com copy própria) e FAQ 8 (trocar `"elimina contestações"` por *"ajuda a prevenir e resolver contestações com transparência"*). Adicionar 1 pergunta sobre **o que entra no Fechamento do mês**. |
| **9** | **CTA Final + Rodapé** | Manter CTA limpo (`Começar Grátis por 30 Dias · Sem cartão · Sem fidelidade`) e **remover** o trecho `"intactos por 12 meses"`. |

### 1.4 Auditoria da Âncora de Preço (`"menos de R$ 6 por dia"`)

A âncora atual diz: *"Uma glosa evitada. Meses de Registoo. ... Tudo isso por menos de R$6 por dia."* Há **dois ajustes necessários**:

1. **Corrigir a formulação jurídica/editorial:** trocar *"Uma glosa evitada"* / *"A maioria dessas glosas é evitável"* por uma **conta ilustrativa declarada** (permitida em `.agents/product-marketing.md`), sem prometer garantia de glosa:
   - *Exemplo de copy:* **"Uma única sessão de R$ 150 que deixa de se perder numa contestação já cobre quase um mês inteiro de assinatura."** *(conta ilustrativa declarada; sem estatística inventada).*
2. **Checar a matemática do `"menos de R$ 6 por dia"` conforme a grade que o Gabriel aprovar:**

| Plano / Cenário | Valor mensal | Valor por dia (`÷ 30`) | A âncora `"menos de R$ 6/dia"` ainda vale? |
|---|---:|---:|---|
| **Basic atual ou recomendado (EDITH)** | `R$ 89,00` (`R$ 74,17` anual) | `R$ 2,97/dia` (`R$ 2,47` anual) | Sim: para o autônomo, fica ainda mais forte como **"menos de R$ 3 por dia"**. |
| **Plus atual (`plans.ts`)** | `R$ 159,00` | `R$ 5,30/dia` | **Sim** (`< R$ 6/dia`). |
| **Plus recomendado pela EDITH (mensal)** | `R$ 179,00` | `R$ 5,97/dia` | **Sim, no limite exato** (`< R$ 6/dia`). No anual (`R$ 149,17`), cai para **`R$ 4,97/dia`** (*"menos de R$ 5 por dia"*). |
| **Plus acima de `R$ 180` ou âncora no Pro (`R$ 249–349`)** | `≥ R$ 180` | `≥ R$ 6,00/dia` | **NÃO vale.** Exigiria recalibrar o número ou ancorar explicitamente *"a partir de menos de R$ 3 por dia (ou menos de R$ X/dia para clínicas)"*. |

- **Dependência:** o número exato dessa frase só fecha depois que o Gabriel decidir o preço do `Plus` e se entra o plano anual.

---

## 2. A Página / Seção de Planos

### 2.1 Arquitetura visual e de acesso

- **Rota `/planos`:** hoje `https://registoo.com.br/planos` retorna `404`. Recomendo que `/planos` passe a redirecionar para `/#planos` (ou exibir a mesma seção dedicada com FAQ de cobrança) para suportar links diretos de e-mail, redes sociais e busca no Google.
- **Layout dos cards (fim do aperto de 4 colunas):**
  1. **Faixa superior (Trial):** **Grátis por 30 dias**, deixando visível que o teste inclui **QR Code + localização, evolução clínica e histórico ilimitados** (e, se o Gabriel aprovar a recomendação da EDITH, **3 prof / 15 pac + prévia do Fechamento do mês**), sem cartão e sem fidelidade.
  2. **Toggle de ciclo (condicional à decisão sobre Anual):** se o Gabriel aprovar o plano anual com ~16,7% de desconto recomendado pela EDITH, colocar seletor **`Mensal | Anual (2 meses grátis)`** no topo da grade, mostrando o equivalente mensal em destaque e o valor anual embaixo (Zen Tech Pilar 5: zero custo camuflado). Se ativar Pix Automático na Stripe, incluir linha discreta de apoio: *"Pagamento via cartão ou Pix Automático (sem comprometer o limite do cartão)."*
  3. **Grid principal com 3 cards lado a lado:** **`Basic`** → **`Plus`** *(destaque visual)* → **`Pro`**.
  4. **Faixa horizontal abaixo do grid para `Enterprise`:** *"Mais de [25] profissionais ou várias unidades? Monte um plano sob medida"* + botão `Fale com a gente`. Dá respiro visual para os 3 planos self-serve e aumenta a leitura das diferenças.
  5. **Linha transparente de add-ons abaixo dos cards (condicional à decisão da EDITH):** uma nota enxuta e legível (*"Precisa de mais pacientes ou profissionais sem trocar de plano agora? Add-ons avulsos a partir de R$ [X]/mês"*) resolve a invisibilidade atual e evita surpresa no checkout.

### 2.2 Ordem, nomes e hierarquia das features (fim do "jogo dos 7 erros")

**Regra de ouro de conversão:** nunca repetir os mesmos 6 itens em ordens diferentes entre os cards. Cada card superior abre com **"Tudo do plano anterior, mais:"** e lista **só o que entra de novo** (máximo de 4 a 5 bullets escaneáveis).

> **Atenção (dependência explícita da decisão do Gabriel sobre o dossiê da EDITH):**
> A tabela abaixo usa a estrutura de diferenciação funcional (`Basic` = operação individual/dupla · `Plus` = gestão de equipe, Fechamento e Relatórios · `Pro` = escala multiequipes + futuro Programas). Os números entre colchetes `[...]` dependem da grade que o Gabriel aprovar após ler o dossiê da EDITH. **Se o Fechamento do mês e os Relatórios continuarem liberados no Basic, eles NÃO podem aparecer como diferencial exclusivo do Plus.**

| Plano | Rótulo / Subtítulo sugerido | Capacidade (Linha 1) | Ordem exata das features no card | CTA |
|---|---|---|---|---|
| **Basic** | **Para autônomo (PJ) e dupla**<br>*(substitui o subtítulo duplo redundante de hoje)* | `Até [2] profissionais e [20] pacientes ativos` *(grade EDITH; hoje em `plans.ts`: 5 prof / 10 pac)* | 1. Registro de sessões por QR Code e localização no atendimento<br>2. Evolução clínica ilimitada, feita logo após a sessão<br>3. Histórico ilimitado de sessões e evoluções<br>4. Agendamentos recorrentes e avulsos<br>5. Painel Assistencial do seu dia a dia | `Começar Grátis por 30 Dias` *(ou `Escolher Basic`)* |
| **Plus** *(Destaque)* | Selo: **`Recomendado para clínicas`** *(troca "Mais Popular / O mais escolhido"!)*<br>Subtítulo: **Para clínicas com equipe em campo e fechamento mensal** | `Até [10] profissionais e [35] pacientes ativos` *(grade EDITH; hoje em `plans.ts`: 10 prof / 20 pac)* | **Tudo do Basic, mais:**<br>1. **Convite e gestão de equipe** (perfis de administrador, gerente e profissional)<br>2. **Fechamento do mês por profissional** (conferência, resumo no WhatsApp/e-mail, PDF e planilha para o financeiro)<br>3. **Relatório "Sessões do paciente" em PDF e planilha** (com registro de conselho e folha de assinaturas opcional)<br>4. **Homologação de exceções** (Encerramento Assistido e trilha de auditoria) | `Escolher Plus` |
| **Pro** | **Para clínicas médias com múltiplas equipes** | `Até [25] profissionais e [70] pacientes ativos` *(grade EDITH; hoje em `plans.ts`: 25 prof / 50 pac)* | **Tudo do Plus, mais:**<br>1. Maior capacidade de equipe e pacientes em campo<br>2. **Suporte prioritário** direto com o time<br>3. **Acompanhamento de implantação** (onboarding assistido da equipe)<br>4. **Acesso antecipado** a novos recursos em lançamento<br>*(Remover `"Relatórios assistenciais (em breve)"` imediatamente!)* | `Escolher Pro` |
| **Enterprise** *(faixa abaixo)* | **Para redes, franquias e operações maiores** | `Profissionais e pacientes sob medida` | Limites e configurações modelados à operação · Multi-unidades (quando aplicável) · SLA dedicado e suporte prioritário | `Fale com a gente` |

### 2.3 Por que destacar o Plus assim funciona (e o que destrava o upgrade)

1. **Troca de selo por coerência:** `"O mais escolhido por clínicas em crescimento"` colide com *"ainda não temos uma vitrine de depoimentos"*. **`Recomendado para clínicas`** comunica indicação técnica honesta, sem inventar volume.
2. **O Plus passa a vender tempo de gestão devolvido:** em vez de parecer *"o Basic mais caro com 10 profissionais"*, o Plus entrega dois artefatos prontos que o gestor enxerga imediatamente: o **Fechamento do mês** (fim da sexta-feira na planilha) e o **PDF de Sessões do paciente** (pronto para auditoria ou reembolso).
3. **Trava de canibalização (dependência da EDITH):** como provado no dossiê da EDITH, esse destaque do Plus só fecha a conta se (a) o `Basic` cair para **2 profissionais** (impedindo clínica de 5 terapeutas de estacionar no Basic) e (b) os add-ons forem recalibrados para não criar arbitragem contra o Plus.

### 2.4 Como mostrar **Programas e Coletas com gráficos** sem anunciá-lo como disponível

Programas está em **alpha, atrás de feature flag, ainda não disponível**. Regra dura: nunca prometer como entregue hoje. Há **3 caminhos claros** para o Gabriel escolher:

| Opção | Como aparece na landing | Prós | Riscos | Recomendação do Fury |
|---|---|---|---|---|
| **Opção A: Fora dos cards de planos; faixa curta "Em validação"** | Não entra nos cards pagos ainda. Abaixo da seção de planos (ou na Seção *"Prova real, não forjada"*), entra uma nota de 2 linhas: *"Em validação com clínicas parceiras: módulo de Programas e Coletas clínicos com gráficos. Quer acompanhar o lançamento? Fale com a gente."* | 100% honesto (Zen Tech Pilar 5); não gera frustração em clínica ABA que assine o `Pro` hoje esperando Programas; captura leads interessados para testar. | Menos visível para quem só escaneia a tabela de preços. | **RECOMENDADA enquanto estiver em alpha.** |
| **Opção B: Precedente `"em breve"` dentro do card `Pro`** | Última bullet do `Pro` em estilo secundário (cinza, não verde): *"Programas e Coletas com gráficos (em validação, ainda não disponível)"*, sem cobrar o reajuste do `Pro` antes do lançamento. | Sinaliza visão de futuro na própria tabela para clínicas ABA. | Se a alpha demorar > 60 dias, vira o mesmo ruído que `"Relatórios assistenciais (em breve)"` virou hoje; risco de comprador não ler o parêntese. | Só usar se o Gabriel quiser o precedente `"em breve"` **e** houver janela curta de lançamento. |
| **Opção C: Pós-alpha (quando sair da feature flag)** | Entra como **Add-on no Plus/Basic** (`R$ [99]/mês`, conforme decisão EDITH) + **Incluso no Pro** (`R$ [329–349]/mês`) + bloco dedicado na home para clínicas ABA. | Monetização alinhada ao valor real sem encarecer o produto para fisio/fono/home care. | Exige validação prévia de adesão dos ATs na alpha. | **Planejar desde já para a Fase 3 (pós-alpha).** |

---

## 3. Perfis: Autônomo (PJ) × Clínica (o texto é o mesmo?)

**Não.** Embora o produto central (QR Code + localização na leitura + evolução clínica ilimitada) seja o mesmo, **a dor que abre a conversa, a objeção que trava o cadastro e o vocabulário que acolhe são opostos**:

| Dimensão | Gestor / Dono de Clínica (`Plus` / `Pro`) | Profissional Autônomo PJ (`Basic`) |
|---|---|---|
| **Dor nº 1** | Fechar o repasse da equipe sem caçar "cheguei" no WhatsApp, prevenir glosas/contestações e não criar prova de vínculo trabalhista. | Provar profissionalismo para famílias particulares, organizar histórico para reembolso de plano e **não passar o domingo escrevendo evolução atrasada**. |
| **Medo que trava o cadastro** | *"Minha equipe não vai aderir"* · *"Mais um sistema complexo para migrar"* · *"Vai parecer controle de ponto?"* | *"Isso é grande e caro demais para mim"* · *"Vou ter que configurar coisa de clínica inteira?"* |
| **Palavras que afastam** | *"Controle de jornada"*, *"monitorar equipe"*, *"RH"*, *"migração completa"*. | *"Sua clínica"*, *"sua equipe"*, *"coordenação"*, *"fechamento de equipe"*, *"governança"*. |
| **O que faz ficar pagando** | Painel Assistencial em tempo real + Fechamento do mês + PDF auditável para convênio/família. | Evolução rápida no celular logo após a sessão + histórico organizado por paciente + credibilidade tangível com a família. |
| **Âncora de preço natural** | `Plus`: *"menos de R$ 6/dia"* (se `≤ R$ 179`) ou *"uma sessão contestada paga o mês"*. | `Basic` (`R$ 89`): *"menos de R$ 3/dia"* (ou `R$ 2,47/dia` no anual) para organizar até `[20]` pacientes. |

### Como aplicar na landing sem duplicar o site agora

Com o volume atual de tráfego, **não vale criar dois sites paralelos**. A estratégia mais enxuta e de maior retorno é:
1. **Manter a home ancorada em Clínicas** (maior ARPU, menor risco de suporte caro e menor churn, como mostrou o Bloco D da EDITH).
2. **Inserir 3 pontos dedicados ao Autônomo PJ com a linguagem dele** (para ele não achar que entrou no site errado!):
   - **Na seção de Personas (ou num mini-bloco de ramificação antes dos planos):** além de *Gestores*, *Terapeutas em Campo* e *Famílias*, deixar explícito no card do profissional: *"Atende de forma independente (PJ)? Você usa o Registoo sozinho, sem precisar de estrutura de clínica."*
   - **No card do `Basic`:** título/subtítulo voltado exclusivamente a **"Para profissional autônomo (PJ) e duplas"**, removendo termos de gestão de equipe e destacando `evolução na hora`, `histórico ilimitado` e `menos de R$ 3 por dia`.
   - **No FAQ #6 (*"Sou terapeuta autônomo (PJ). Posso usar?"*):** trocar a resposta genérica atual por uma variação orientada à rotina dele.

#### Exemplo de variação de copy lado a lado (pronto para revisão da Hill/Gabriel)

- **Para a Clínica (Hero / Card Plus):**
  > *"Cada sessão registrada no QR Code do paciente, com localização só no momento da leitura e evolução clínica feita na hora. No fim do mês, o Fechamento da equipe e o relatório de cada paciente já saem prontos em PDF e planilha, sem caçar mensagem no grupo e sem cara de controle de ponto."*
- **Para o Autônomo PJ (Card Basic + FAQ #6):**
  > *"Atende sozinho em domicílio ou consultório? O Registoo organiza seus pacientes, registra cada sessão no QR Code da família e deixa você escrever a evolução ali mesmo no celular, enquanto o atendimento ainda está fresco. Sem loja de apps, sem limite de evoluções e sem levar papelada para o fim de semana, por menos de R$ 3 por dia."*

*(Futuro, só quando houver tráfego pago ou SEO dedicado: criar a rota `/autonomos` com a mesma estrutura enxuta usando o ângulo acima, apontando direto para o plano `Basic` / Trial.)*

---

## 4. Hipóteses de Teste (`MANTER / CORTAR / TESTAR`)

> **Transparência sobre dados (pré-requisito):** hoje o Registoo ainda está em estágio inicial de tráfego orgânico e **não tem volume estatístico para teste A/B simultâneo**, nem eventos granulares de funil na landing além de visitas ao `/links` e cadastros básicos. Por isso:
> - Tudo o que está em **CORTAR** é **higiene imediata** (erro factual, dado sem fonte ou risco jurídico/editorial), sem esperar teste.
> - Tudo o que está em **TESTAR** roda de forma **sequencial (antes × depois)** somente após instrumentar **5 eventos mínimos no GA4** da landing (`cta_hero_click`, `video_play`, `plan_card_click` por slug, `pricing_toggle_annual`, `trial_signup_complete`) e acumular massa crítica mínima (**≥ 200 sessões qualificadas na landing** ou **≥ 30 trials iniciados**).

### 4.1 MANTER (o que já funciona como diferencial real)

| # | Elemento | Hipótese | Critério de leitura |
|---|---|---|---|
| **M1** | **H1 da Camada 1 + contraste *"Prova clínica. Não controle de jornada"*** | É o principal diferenciador que tira o Registoo da briga genérica de prontuários eletrônicos e gera reconhecimento imediato na dor. | Manter se taxa de rolagem após o Hero (`> 50%`) e clique no CTA/vídeo se mantiverem saudáveis após a entrada da Camada 2 no subtítulo. *(Depende de eventos de scroll/CTA no GA4, que ainda não existem.)* |
| **M2** | **Seção *"Prova real, não forjada"*** | A honestidade radical gera mais confiança em gestores céticos de saúde do que depoimentos genéricos ou inflados. | Manter enquanto não houver ≥ 3 clientes pagantes autorizando depoimento nominal com foto/clínica; acompanhar taxa de clique no CTA logo abaixo da seção. |
| **M3** | **Oferta de entrada: 30 dias grátis sem cartão e sem fidelidade + preço aberto** | Remove o principal atrito de sistemas consultivos (demo obrigatória e fidelidade de 12 meses), acelerando cadastros self-serve. | Manter se a conversão `visita → cadastro de trial` ficar `≥ 3%` e `trial → pago` ficar dentro do benchmark PLG (`8% a 15%`, em ≥ 30 trials encerrados). *(Dado ainda não existe.)* |
| **M4** | **Posicionamento complementar (*"Encaixe direto. Sem migração"*)** | Elimina o medo de abandonar o prontuário atual antes de testar o Registoo. | Manter enquanto o Registoo não for prontuário completo; validar em entrevistas de onboarding se a objeção de migração caiu. |

### 4.2 CORTAR (higiene imediata, sem depender de teste)

| # | Elemento a cortar agora | Por quê cortar (base factual) | Substituição imediata |
|---|---|---|---|
| **C1** | **Promessa `"intactos por 12 meses"` (2× na home)** | Diverge da decisão interna de 90 dias (issue 152 pendente) e viola a regra de não prometer prazo numérico de retenção antes da Política de Privacidade ser atualizada. | Remover qualquer prazo em meses/dias; usar apenas *"Sem fidelidade. Cancele quando quiser."* |
| **C2** | **`"até R$10.000 por mês em receita perdida"` (Seção Dores)** | Dado `[SEM FONTE — REVISAR ANTES DE CITAR]`, já vetado nas redes pela issue 116 e por `.agents/product-marketing.md`. | Trocar por dor concreta sem estatística inventada ou conta ilustrativa declarada (*"uma sessão de R$ 150 por semana são R$ 600 por mês"*). |
| **C3** | **`"Relatórios assistenciais (em breve)"` no card `Pro`** | Desatualizado: *Fechamento do mês* e *Sessões do paciente* já estão em produção e documentados na Central de Ajuda desde `08/12/2026`. | Remover do `Pro` e posicionar os dois relatórios prontos no **Plus** (se o Gabriel confirmar o gating). |
| **C4** | **Selo `"Mais Popular / O mais escolhido por clínicas em crescimento"` no `Plus`** | Contradiz frontalmente a Seção 7 (*"Prova real, não forjada"*) e fere o Pilar 5 do Zen Tech. | Trocar por **`Recomendado para clínicas`**. |
| **C5** | **Promessas absolutas (`"Uma glosa evitada"`, `"A maioria dessas glosas é evitável"`, `"elimina contestações"`) e jargão `"timestamp auditável"`** | Fere `.agents/product-marketing.md` (proibido prometer evitar glosa; glosa sempre com evolução + localização) e Zen Tech Pilar 4 (sem jargão técnico). | Reescrever com *"ajuda a prevenir glosas"* (unindo evolução + localização + folha de assinaturas) e *"data e horário auditáveis"*. |
| **C6** | **Redundância entre Seção 4 (3 passos) e Seção 5 (6 passos) repetindo só QR Code** | Alonga a dobra intermediária sem mostrar evolução clínica, Painel Assistencial nem Fechamento do mês. | Fundir num único fluxo de **4 momentos** cobrindo Camada 1 + Camada 2 com telas reais. |
| **C7** | **3 textos desatualizados na Central de Ajuda (`/support`)** | Dois artigos ainda dizem que evolução *"depende do plano"* (errado após `plan-054`) e o artigo de fechamento cita *"RH"* (vocabulário CLT). | Atualizar os 2 artigos de evolução/painel para refletir inclusão em todos os planos e trocar `"RH"` por *"financeiro ou contabilidade"*. |

### 4.3 TESTAR (hipóteses priorizadas após instrumentação mínima)

| # | O que testar | Hipótese | Critério de leitura (sinal verde vs. vermelho) | Dado que falta hoje |
|---|---|---|---|---|
| **T1** | **Subtítulo do Hero com Camada 2 (Evolução + Fechamento) vs. Hero atual focado só em prova** | Trazer evolução clínica e fechamento do mês já no subtítulo e no bloco de 4 passos aumenta o cadastro de clínicas com equipe sem derrubar o clique do gancho de prova. | **Verde:** taxa `visita → cadastro trial` sobe ou se mantém (`≥ 3%`) **e** ativação de `≥ 3 evoluções` em 14 dias chega a `≥ 35%`.<br>**Vermelho:** queda `> 20%` no clique do CTA do Hero (sinal de que o subtítulo ficou longo/genérico). | Eventos `cta_hero_click` + `trial_signup_complete` no GA4 + coorte mínima de 30 trials. |
| **T2** | **Hierarquia `"Tudo do anterior, mais:"` destacando Fechamento + Relatórios no `Plus`** | Deixar o salto `Basic → Plus` visualmente óbvio (capacidade + gestão + Fechamento/PDF) aumenta o percentual de clínicas que entram direto pelo botão do `Plus` e reduz canibalização no `Basic`. | **Verde:** `≥ 45%` dos cliques em cards pagos vão para `Plus` ou `Pro` (e `< 15%` de clínicas com `3+ prof` param no `Basic`).<br>**Vermelho:** `> 60%` dos cliques seguem concentrados no `Basic` mesmo entre clínicas. | Evento `plan_card_click` por slug + dados de mix de assinatura no billing (Stripe) após 60 dias. |
| **T3** | **Toggle `Mensal | Anual (2 meses grátis)` + selo de Pix Automático** *(só se o Gabriel aprovar a recomendação da EDITH)* | Exibir o desconto anual ("2 meses grátis") e o Pix Automático aumenta o LTV e reduz churn sem reduzir a taxa total de cadastro no trial. | **Verde:** `≥ 20%` dos novos pagantes escolhem o ciclo Anual (ou `≥ 30%` escolhem Pix Automático no mensal) sem queda na conversão `trial → pago`.<br>**Vermelho:** queda na conversão por excesso de escolha ou atrito de pagamento. | Evento `pricing_toggle_annual` + split de faturas Anual/Pix na Stripe em 60–90 dias. |
| **T4** | **Bloco/FAQ dedicado ao Autônomo PJ (`Basic` a `< R$ 3/dia`)** | Copy específica para o autônomo PJ (evolução na hora + até `[20]` pacientes) converte profissionais individuais que hoje abandonam a página achando que o produto é só para clínica grande, além de ativar indicação para as clínicas onde eles atuam. | **Verde:** conversão de autônomos no `Basic` sem elevar tickets de suporte acima de `1h/cliente/mês` (limite de margem do Bloco D da EDITH) + origem de indicações para clínicas.<br>**Vermelho:** alta demanda de suporte manual no `Basic` corroendo margem. | Pergunta simples de perfil no onboarding (`"Atende sozinho ou tem equipe?"`) + log de chamados de suporte por plano. |
| **T5** | **Faixa discreta `"Em validação: Programas e Coletas"` (Opção A)** | Mede demanda real por Programas ABA na landing **sem** prometer entrega antes da hora e gera lista quente de clínicas ABA para o pós-alpha. | **Verde:** clínicas ABA clicam no link *"Fale com a gente"* citando Programas (gera fila de early adopters).<br>**Vermelho:** zero interesse em 30 dias (sinal de que o tráfego atual ainda não está trazendo clínicas ABA ou o posicionamento não chamou atenção desse perfil). | Evento de clique específico na faixa + tags de origem no formulário de contato (issue 115). |

---

## 5. O que Preciso do Gabriel para Decidir

Para destravar a execução (Hill escreve a copy definitiva dos blocos + implementação na landing/`plans.ts` e atualização da Central de Ajuda), preciso das suas decisões nestes **6 pontos**:

1. **Grade de planos, limites e preços (a partir do dossiê da EDITH):** você vai adotar já a grade recomendada pela EDITH (`Basic 2 prof / 20 pac R$ 89`, `Plus 10 prof / 35 pac R$ 159 → R$ 179`, `Pro 25 prof / 70 pac`, add-ons corrigidos) ou prefere atualizar primeiro a narrativa/higiene mantendo temporariamente os números atuais de `plans.ts`? *(Isso define a âncora diária `"menos de R$ 6/dia"` e o subtítulo do Basic.)*
2. **Recorte do Plus (gating real):** confirma que **Fechamento do mês** e **Sessões do paciente** passam a ser exclusivos do **Plus** (e fora do Basic) para sustentar o destaque do card, ou eles continuam liberados no Basic por enquanto?
3. **Plano Anual ("2 meses grátis") e Pix Automático na Stripe:** entram já nesta atualização da seção de planos ou ficam para uma segunda onda após o teste técnico na Stripe?
4. **Como tratar Programas e Coletas (alpha) na landing:** prefere a **Opção A** (recomendada: fora dos cards pagos, apenas uma faixa discreta *"em validação com clínicas parceiras"*) ou a **Opção B** (usar o precedente `"em breve"` dentro do card `Pro`)?
5. **Seção *"Prova real, não forjada"*:** podemos atualizar `"uma clínica parceira"` para `"duas clínicas parceiras"` (ou `"clínicas parceiras"`)?
6. **Higiene imediata (pode liberar independente do preço):** confirma autorizar já a limpeza das 4 pendências objetivas de hoje: remover `"12 meses"` de retenção (issue 152), remover `"até R$10.000"` (issue 116), tirar `"em breve"` dos relatórios já prontos e corrigir os 3 artigos desatualizados da Central de Ajuda (`/support/atendimento-qr-code-e-evolucao`, `/support/balanco-assistencial-relatorios` e `"RH"` em `/support/fechamento-do-mes-e-sessoes-do-paciente`)?
