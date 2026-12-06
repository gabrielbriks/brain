---
date: 2026-12-06
projeto: registoo
type: research
status: done
tags: [relatorios, repasse, auditoria, convenio, tiss, glosa, painel-assistencial, ux, concorrentes]
---

# Relatórios de repasse e de auditoria de sessões (base para os relatórios do Painel Assistencial)

Pesquisa feita pelo Claude (Opus) com o Gabriel em 2026-12-06 para desenhar os primeiros relatórios do Registoo:
(1) **fechamento do mês**, que o gestor manda ao RH/financeiro para gerar os repasses, e (2) **sessões do paciente**
(profissional + paciente + período), para auditoria de convênio e de atendimento particular. São 10 buscas na web, sem
clínica real consultada (não há cliente que possa ceder a planilha de repasse nem o pedido da operadora). Serve de base
para a v1 e para relatórios futuros. As fontes são, em boa parte, manuais de operadora e conteúdo de fornecedor de
software. A força de cada achado está marcada.

## 1. Como o mercado faz o repasse

- Em terapias, o modelo mais comum é pagar **por sessão realizada** (R$ 40 a R$ 120 conforme especialidade e região) ou
  um **fixo mensal** que corresponde a um mínimo de sessões semanais. A dor recorrente é controlar as sessões realizadas
  para calcular o pagamento e conferir a NFS-e mensal de cada terapeuta PJ. `[SEM FONTE — REVISAR ANTES DE CITAR]`
  (blog de fornecedor: [Managefy](https://managefy.com.br/blog/gestao-pj-clinicas-terapia-reabilitacao/))
- Os sistemas de clínica calculam o repasse por **regra**: valor fixo ou percentual, por profissional, convênio, item
  faturável ou data. Com base nos atendimentos, geram um relatório de repasse por profissional.
  `[FONTE VERIFICADA]` [Contabilizei](https://www.contabilizei.com.br/contabilidade-online/gestao-financeira-de-clinicas/),
  [Feegow: regras de repasse](https://helpdeskfeegow.freshdesk.com/support/solutions/articles/67000202643-11-configure-as-regras-de-repasse)
- O financeiro pensa em **competência**: o mês de referência, as notas fiscais e os comprovantes do convênio agrupados.
  `[FONTE VERIFICADA]` [Agilize](https://agilize.com.br/artigos/relatorios-financeiros-para-psicologos)
- No convênio, o dinheiro chega num depósito único que agrupa vários procedimentos, com glosa e atraso no meio. Por isso,
  o valor efetivamente pago ao profissional pode ser diferente do previsto. `[FONTE VERIFICADA]`
  [Contabilizei](https://www.contabilizei.com.br/contabilidade-online/gestao-financeira-de-clinicas/), Sebrae PE
  (relacionamento com operadoras)

### Concorrentes (como apresentam)

- **Feegow:** o relatório de repasses sai depois de "consolidar" os valores no financeiro, com filtro de unidade,
  período e profissional. O relatório de atendimentos mostra agendados × atendidos por profissional e, conforme as
  colunas, o valor do repasse. `[FONTE VERIFICADA]`
  [Feegow: relatório de repasses](https://ajuda.feegow.com/support/solutions/articles/67000655258-como-gerar-relat%C3%B3rio-de-repasses-),
  [relatório de atendimento](https://ajuda.feegow.com/support/solutions/articles/67000674946-como-gerar-relat%C3%B3rio-de-atendimento-)
- **Ninsaúde:** tem uma visão **resumida** (total por profissional) e uma **detalhada** (os agendamentos que geraram cada
  valor), com exportação para Excel. `[SEM FONTE — REVISAR ANTES DE CITAR]` (resumo do buscador, sem página aberta)
- **Amplimed:** relatório de repasse por profissional, com um campo de "% Profissional" sobre o valor dos agendamentos, e
  um relatório de tempo médio de atendimento. `[FONTE VERIFICADA]`
  [Amplimed: repasse médico](https://www.amplimed.com.br/blog/repasse-medico-passo-a-passo/)
- **Achado:** nenhum dos três mostra uma **contagem de sessões por terapeuta** como relatório pronto. Todos partem do
  dinheiro. A v1 do Registoo parte da **sessão comprovada**, e esse é um espaço que eles não ocupam.

## 2. O que a operadora pede para comprovar uma sessão de terapia

- **Guia SP/SADT:** é a guia em que se faturam fono, psicologia, TO e fisio. Ela tem campos separados para a assinatura
  do responsável pela autorização, a **do beneficiário ou responsável** e a do contratado. `[FONTE VERIFICADA]`
  [Guia SP/SADT (TRF1)](https://trf1.jus.br/trf1/conteudo/files/GuiadeservioprofissionalServioauxiliardediagnsticoeterapia-SPSADT-Frente.pdf),
  [Unimed](https://www.unimed.coop.br/site/documents/20553837/20609700/Guia-de-SP-SADT.pdf)
- **Folha de frequência assinada:** a Unimed Cuiabá pede, para terapias, uma folha de frequência assinada **a cada dia**.
  A folha traz a data do atendimento, a assinatura do paciente ou responsável e a do profissional, junto com o pedido
  médico, o relatório do profissional e a nota fiscal. A Unimed tem um modelo de "Ficha de controle de frequência".
  `[FONTE VERIFICADA]` [Manual do Cliente Unimed Cuiabá](https://www.unimed.coop.br/site/web/cuiaba/manual-do-cliente-unimed),
  [Ficha de controle de frequência (Unimed)](https://www.unimed.coop.br/site/documents/4261684/7861643/Ficha+de+controle+de+frequ%C3%AAncia+(1).pdf/82bd41ce-ca9f-4808-e2ee-5f1a29553ed3?t=1676490974766&download=true)
- A Unimed Curitiba cita uma regra da ANS que torna obrigatória a assinatura do beneficiário ou do responsável.
  `[FONTE VERIFICADA]` [Manual do prestador Unimed Curitiba (2019)](https://www.unimedcuritiba.com.br/sites/default/files/public/2023-04/manual-do-prestador-07a-edicao-outubro-2019.pdf)
- **Contrato de terapias da Unimed Belém** (minuta de credenciamento, 35 páginas). O PDF responde 403 à leitura
  automática; o Gabriel baixou o arquivo e ele foi lido no original em 2026-12-06. `[FONTE VERIFICADA]`
  - **7.1:** paga mensalmente pelos serviços **efetivamente prestados**.
  - **7.1.2:** **tempo mínimo de 40 minutos por sessão individual, sob pena de glosa** (salvo laudo com mínimo
    maior). A duração da sessão vira prova de faturamento.
  - **8.1:** as contas fechadas são apresentadas mensalmente, **discriminando o profissional que realizou**, em
    documentos assinados e carimbados. O prazo é de 30 dias (intercâmbio) ou 60 dias (cliente Unimed Belém) da execução;
    perdido o prazo, a operadora não paga.
  - **8.1.2 e 8.8:** auditoria das contas na sede do prestador, com livre acesso aos registros.
  - **8.2.1 e 8.2.2:** a cada **6 meses**, um relatório técnico evolutivo com identificação do cliente, demanda,
    intervenção, protocolo, **frequência de atendimentos (em dias e carga horária) e o total de sessões realizadas
    nos últimos seis meses**, resultados, representação visual de progresso e assinatura do profissional.
  - **8.3:** os **registros dos atendimentos realizados** acompanham as contas enviadas.
  - **8.4 e 8.6:** "a competência de pagamento mensal inicia-se no dia 01 até o dia 20 de cada mês". O 8.6 esclarece
    que o dia 20 é a **data final de envio da produção**, e o pagamento sai em até 60 dias depois dela. **Leitura:** o
    01 a 20 é a **janela para entregar a cobrança** (em XML, 8.4.1), não um período de atendimentos. A competência dos
    atendimentos continua sendo o mês.
  - **8.7:** os documentos que comprovam os atendimentos ficam guardados por **no mínimo 5 anos**, e os prontuários
    por **20 anos** (Lei 13.787/2018), à disposição da auditoria.
  - **8.18:** teto mensal de faturamento; o que passar dele é pago na competência seguinte.
  - **Anexo III:** o relatório devolutivo traz o autor com a **inscrição no conselho de classe** e a frequência em dias
    e carga horária.
  - É um contrato de uma Unimed regional, não um padrão nacional. Serve de exemplo concreto do que uma operadora pede.
  [Minuta do contrato (Unimed Belém)](https://arquivos.unimedbelem.com.br/mkt/EDITAIS/Terapias/07_Minuta_do_Contrato.pdf)
- **Token e elegibilidade:** as operadoras pedem o token do beneficiário (ou o motivo da falta) na autorização, e a
  elegibilidade é validada on-line, às vezes por biometria. `[FONTE VERIFICADA]` [TOTVS](https://tdn.totvs.com/x/ze0aLg),
  [Manual do credenciado do Senado](https://www12.senado.leg.br/institucional/sis/area-do-credenciado/principal/manual-do-credenciado)
- **Motivos de glosa que conversam com o Registoo:**
  - **3169**: assinatura do beneficiário ou responsável inexistente ou divergente;
  - **3226**: data do atendimento não informada;
  - **3227**: data da guia diferente da data de realização.

  Sem evolução, a operadora entende que a sessão não foi comprovada. A orientação é coletar a assinatura e registrar a
  evolução no mesmo dia. `[SEM FONTE — REVISAR ANTES DE CITAR]` (códigos vindos de fornecedor; conferir na Tabela 38
  TUSS oficial) [Clínica Ágil: códigos de glosa](https://www.clinicaagil.com.br/site/codigos-de-glosa/),
  [OnDoctor: guia SADT](https://www.ondoctor.app/blog/guia-sadt)
- **Prontuário obrigatório:** a COFFITO 414/2012 (fisio) e a 415/2012 (TO) obrigam o registro em prontuário, com guarda
  e descarte regulados. `[FONTE VERIFICADA]` [COFFITO 414](https://www.normasbrasil.com.br/norma/resolucao-414-2012_240928.html),
  [COFFITO 415](https://www.normasbrasil.com.br/norma/resolucao-415-2012_240931.html). Não achei a norma equivalente
  do CFFa (fono) nesta rodada.
- **TEA:** a operadora pode pedir relatórios periódicos (a cada 8 a 12 semanas) com metas, evolução e indicadores, e o
  prestador mantém os registros de presença. `[SEM FONTE — REVISAR ANTES DE CITAR]` (blog jurídico)
  [Âmbito Jurídico](https://ambitojuridico.com.br/cid-f84-autismo-o-plano-de-saude-pode-limitar-terapias/)
- **Lacuna:** não existe uma regra única nacional de "assinatura por sessão". Ela varia por operadora e por contrato. A
  pesquisa 13 do repositório (`docs/marketing/adv/13-pesquisa-real-glosa-clinicas-terapeuticas.md`) já tinha mostrado
  que **GPS não é critério formal de glosa**: a prova aceita é a evolução assinada.

## 3. Como desenhar um relatório para quem não opera o sistema

- **Resumo primeiro:** muitas vezes é a única parte que o leitor lê. `[FONTE VERIFICADA]`
  [AHRQ: comunicar o essencial no início](https://www.ahrq.gov/talkingquality/explain/communicate/index.html)
- **Sem jargão:** o texto usa a linguagem do leitor. `[FONTE VERIFICADA]`
  [Bold Reports](https://www.boldreports.com/learn/10-best-practices-for-creating-reports/)
- **Cor com parcimônia:** cada cor guarda o mesmo significado no relatório inteiro. `[FONTE VERIFICADA]`
  [AHRQ: dicas de design](https://www.ahrq.gov/talkingquality/resources/design/general-tips/index.html)
- **PDF para ler, planilha para calcular:** o mesmo padrão dos concorrentes (Ninsaúde exporta para Excel).
- **Zen Tech, "leitor final de artefatos gerados":** quem emite (gestor) não é quem lê (RH, auditor). O piso de clareza e
  de honestidade de estado vale para quem lê (`~/www/dna-zen-tech/playbook/leitor-final-de-artefatos-gerados.md`).

## 3b. O fechamento real de uma cliente (exemplo anônimo, 2026-12-06)

Uma cliente que usa o Registoo monta o fechamento à mão, a partir do Painel Assistencial, e manda pelo WhatsApp para
quem faz os repasses de acompanhantes terapêuticas. Os nomes de profissionais e pacientes não foram guardados aqui de
propósito. O padrão `[FONTE VERIFICADA]` (uso real, uma cliente):

- **Estrutura:**
  - uma frase de abertura ("para conferência e realização dos pagamentos, com base nos registros do Registoo");
  - o título "FECHAMENTO MENSAL | NOVEMBRO/2026";
  - um bloco por profissional, com uma linha por paciente: "X/Y sessões registradas";
  - uma **observação** por profissional, com ✅ ou ⚠️;
  - uma frase de fecho ("as divergências estão sendo verificadas individualmente").
- **A observação é a decisão de pagamento:** "esqueceu de registrar duas, pagamento integral", "realizou só seis,
  pagamento proporcional" ou "aguardando confirmação sobre reposições". Essa camada humana não existia no sistema.
- **"Esqueceu de registrar"** apareceu em 2 de 5 profissionais. É o caso mais comum de divergência.
- **Erro manual:** um "8/6" quando eram 6 de 8. O texto gerado pelo sistema elimina esse tipo de erro.
- **Vocabulário dela:** "sessões registradas", "previsão mensal", "reposição". Nunca horas.
- **Consequência no desenho (plan-053):**
  - a conferência (Conferido / Aguardando confirmação + observação) passa a ser guardada no banco;
  - o resumo para WhatsApp e e-mail sai dela, com o paciente em nome curto ("Pedro A.");
  - a reposição virou a issue 145 do repositório.

## 4. Decisões que saíram desta pesquisa (Gabriel, 2026-12-06)

- **v1 sem valor em R$.** O relatório 1 traz quantidades (sessões e tempo), e o financeiro aplica o valor fora do
  Registoo. O cadastro do valor da sessão por profissional fica para a v2, que agrega muito para clínicas com muitos
  profissionais.
- **A unidade principal é a sessão.** O tempo de atendimento é dado secundário (pagar por tempo soa a controle de
  jornada).
- **Conta como realizada a sessão com início e término registrados.** As encerradas pela gestão e as sem evolução contam,
  mas aparecem sinalizadas. O relatório nunca desconta nada sozinho: quem decide é o gestor.
- **Novo campo "registro no conselho"** no profissional (CREFITO, CRFa, CRP), exigido nos relatórios de convênio.
- **Folha de assinatura opcional** no relatório 2: é a ponte com a folha de frequência que a operadora pede.
- **Texto das evoluções desligado por padrão** no relatório 2, com escolha explícita para incluir (dado de saúde, LGPD).
- **Planilha (`.xlsx`) no lugar do CSV**, com uma linha por sessão, incluindo profissional e paciente.
- **Inverter o destaque dos cards do Painel Assistencial:** sessões previstas e realizadas no lugar das horas. Isso
  obriga a refazer prints, tutoriais e o manifesto, para que os materiais seguintes usem a tela nova.
- **Candidata a 3ª via:** um **fechamento mensal resumido**, em texto, para copiar ou compartilhar por WhatsApp ou
  e-mail, inspirado num exemplo real de cliente. Será avaliada com esse exemplo.
- **Tier T2**, com o plan-053 do repositório absorvendo a issue 109 (visão "Todos os profissionais").

## Munição de Marketing

- "Do registro ao repasse sem planilha": o fechamento do mês sai pronto para o financeiro, contado em sessões
  comprovadas. Só usar depois que o recurso estiver em produção.
- Para convênio, posicionar como **prova complementar** (horário, local e evolução de cada sessão num documento só). Não
  prometer que "evita glosa" e não citar número de glosa: não há dado do nicho, como a pesquisa 13 já mostrou.

## Oportunidades de Produto

- **Período livre**, além do mês cheio: só com pedido real de cliente. A pista da Unimed Belém ("01 a 20") era o
  prazo de envio da cobrança, não um período de atendimentos.
- **Duração mínima contratual da sessão** (ex.: 40 minutos, sob pena de glosa): sinalizar nos relatórios a sessão
  registrada abaixo do mínimo configurado pela clínica.
- **Total de sessões dos últimos 6 meses** por paciente, que entra no relatório evolutivo semestral da operadora.
- **Guarda de 5 anos da prova de atendimento:** conferir se o limite de histórico por plano deixa a clínica sem
  acesso a registros que ela precisa apresentar numa auditoria.
- **Valor da sessão por profissional e por convênio** (v2 do relatório 1), o que aproxima o Registoo do repasse completo.
- **Assinatura digital do responsável na sessão** (no aparelho do profissional ao Finalizar Atendimento). Fecharia a
  glosa 3169 sem papel. É candidata forte e precisa de pesquisa de validade jurídica.
- **Fechar a competência**, com uma versão emitida e um código de verificação, para responder a "o dado mudou depois
  que eu paguei".
- **Relatório periódico de TEA** (metas e evolução a cada 8 a 12 semanas), se um cliente de ABA pedir.
