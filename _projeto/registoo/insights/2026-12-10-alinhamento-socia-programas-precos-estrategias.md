---
date: 2026-12-10
projeto: registoo
type: insight
status: open
tags: [registoo, alinhamento-socia, programas-aba, precificacao, estrategia, empreendedorismo, historuja]
---

# Alinhamento com a Sócia (09/12/2026) — Programas ABA, Preços, Estratégias e Tarefas

Resumo estruturado da reunião de **09/12/2026** (transcrição completa de ~100 min), abstraindo decisões de produto, precificação, empreendedorismo e próximos passos para o ecossistema **Registoo** e **Historuja**.

---

## 1. Resumo da Reunião

A conversa passou por quatro grandes blocos:

1. **Realidade comercial e posicionamento da sócia:** ficou visível que a sócia já atrai clínicas e supervisões organicamente pela autoridade técnica (ABA, JASP, Denver/ESDM), mas subprecifica os atendimentos atuais e carrega sobrecarga operacional (materiais, visitas a escolas, coordenação). Alinharam reajustes para novos pacotes particulares e o modelo comercial sem dar preço na primeira fala (anamnese gratuita + fechamento por pacotes).
2. **Evoluções do produto Registoo (Relatórios + Plano Basic):** validaram a inversão do Painel Assistencial (sessões em destaque acima das horas), o novo relatório/folha de assinaturas com prova de perímetro e QR Code (para reembolso/auditoria), e decidiram **liberar a Evolução Clínica já no plano Basic** para atender também profissionais autônomas que atuam sozinhas, deixando o futuro módulo de **Programas ABA** como diferencial dos planos acima.
3. **Desenho do Módulo de Programas ABA:** definiram a arquitetura em árvore (**Área → Subáreas → Lista de Programas com botão `+` → Edição/Duplicação/Salvar direto no paciente**) e o ajuste de UX mobile dividindo a navegação em **2 telas** separadas.
4. **Estratégia de Faturamento (100k em 6 meses) e Tráfego:** reconheceram que a página de vendas ainda não foi validada por falta de volume (será preciso injetar tráfego pago) e mapearam 3 vias combinando know-how clínico + software (**Registoo** e **Historuja**).

---

## 2. Pontos Relevantes: Empreendedorismo, Registoo e Correlacionadas

### 2.1. Empreendedorismo, Precificação e Operação Clínica
- **Subprecificação e "deixar dinheiro na mesa":** nos casos antigos, após repassar à equipe, sobrava muito pouco para a sócia (~R$ 100/caso) frente ao esforço de supervisão, criação de materiais e visitas escolares.
- **Nova tabela de pacotes particulares (novos clientes):** referência discutida na call para atendimento domiciliar com equipe — 3x/semana (2h): **R$ 2.750**; 3x/semana (3h): **R$ 4.122**; 5x/semana (3h): **R$ 6.875** (permitindo remuneração justa de supervisão + ATs).
- **Funil comercial de alta conversão (sem falar preço de cara):** oferecer anamnese gratuita para ouvir a dor da família e entregar pequenas soluções práticas na conversa; só depois enviar os pacotes de horas e contrato por uma segunda pessoa/atendimento (Raíssa).
- **Filtro de clientes e gestão de expectativa:** casos em que a família tenta ditar regras ou espera "milagre" sem aderência geram desgaste alto; manter critério claro de entrada e encerrar com devolução/relatório quando não houver alinhamento.
- **Diferencial competitivo raro da sócia:** combinação de fisioterapia + neuropediatria + ABA + JASP + Denver/ESDM resolve as duas maiores travas atuais do Registoo (porta-voz clínico de peso e prova social).

### 2.2. Produto Registoo, Planos e Estratégias de Preço
- **Painel Assistencial:** prioridade visual para **número de sessões** acima da quantidade de horas (alinhado ao modelo real de fechamento e repasse PJ por sessão).
- **Folha de Assinaturas e Prova de Sessão:** relatório mensal por paciente mostrando composição do registro (QR Code, horário do servidor, localização/perímetro) + assinaturas do profissional/supervisor (com CRP/carimbo) e responsável — útil para pedidos de reembolso em planos particulares e auditoria de convênios (que estão mais rígidos, usando até token por sessão).
- **Mudança no Plano Basic (abertura de Evoluções):**
  - *Público novo identificado:* profissionais autônomas que atendem sozinhas 10–20 pacientes (ex.: fonoaudióloga) e não precisam de gestão de equipe nem de Programas ABA no primeiro momento, mas **precisam de registro de sessões + evolução clínica**.
  - *Decisão:* liberar evolução no Basic (com teto folgado, ex.: ~100 evoluções/mês ou ilimitada com eventual ajuste de preço futuro conforme escala de custos) e posicionar **Programas ABA** como gatilho de upgrade.
- **Módulo de Programas ABA (Chave de Ouro do Produto):**
  - Fluxo em árvore: **Banco de Programas → Área (ex.: Linguagem e Comunicação) → Subáreas (ex.: CAA, Linguagem Expressiva) → Programas com `+` → Editar/Duplicar/Salvar no perfil do paciente**.
  - Coletas estruturadas dentro do programa alimentam os **gráficos de evolução** do paciente.
  - No celular, dividir seleção de área/programa e edição/detalhe em **2 telas** para manter fluidez (DNA Zen Tech / fricção zero).
  - Paciente já fica vinculado diretamente ao terapeuta.

### 2.3. Estratégias de Crescimento, Tráfego e Vias de 100k em 6 Meses
- **Diagnóstico de validação:** ainda não há dados para validar a promessa da landing page porque o tráfego era praticamente zero; além de eventual mentoria/consultoria externa, será necessário prever **orçamento para tráfego pago** (para gerar dados reais de conversão).
- **Matemática do MRR puro vs. Alavancas de Caixa:** bater R$ 100k em 6 meses só com assinatura de R$ 159 exigiria ~625 mensalidades acumuladas. Para acelerar, mapearam 3 vias complementares de *know-how + software*:
  1. **Via B2B High-Ticket (Clínicas):** implantação + playbook/POP + treinamento de ATs em 4 encontros (R$ 3.500) + 12 meses de Registoo pré-pago (R$ 1.500) = **R$ 5.000/clínica** (~20 clínicas / 3–4 vendas/mês).
  2. **Via Formação Prática & Comunidade (Terapeutas/ATs):** imersão paga ao vivo (R$ 97–197) → formação/comunidade de prática clínica domiciliar em ABA/JASP/Denver (R$ 1.497–2.497 ou R$ 297/mês) conectando a licença do Registoo para clínicas (~35 alunos em 2 turmas).
  3. **Via B2C Parental (Coaching + Historuja):** programa de 8 semanas para pais (aplicação prática de JASP/Denver em casa) + encontros quinzenais + assinatura do **Historuja** versão família para histórias sociais de rotina, com ticket de R$ 497–997 (~150 famílias a R$ 697).
- **Atenção na captação orgânica de profissionais:** quem busca supervisão/ajuda técnica geralmente é **funcionário/terapeuta da clínica**, não o dono pagante — importante desenhar a ponte para chegar no gestor.

---

## 3. Checklist de Pontos Importantes (Candidatos a Tarefa)

### Produto & UX (`Registoo`)
- [ ] **Definir regra oficial do plano Basic e Trial para Evoluções:** atualizar `apps/landing/src/config/plans.ts` e regras do app caso confirmem a liberação de evoluções no Basic (ex.: teto de 100/mês ou ilimitado) e no Trial de 30 dias.
- [ ] **Especificar e validar o fluxo do Módulo de Programas ABA:** documentar a árvore `Área → Subárea → Lista de Programas (+) → Edição/Duplicação → Vínculo no Paciente` + telas separadas no mobile (2 telas) + conexão com gráficos de coleta.
- [ ] **Enviar o layout/design system oficial do Registoo** para o fluxo de prototipação/IA respeitar cores e padrões do app.
- [ ] **Revisar o novo Relatório / Folha de Assinaturas:** validar campos de carimbo/conselho (CRP/CREFITO etc.), assinatura do responsável e texto explicativo de perímetro/QR Code para casos de reembolso particular e auditoria.
- [ ] **Ajustar copy da landing page após decisão do Basic:** se Evolução entrar no Basic/Trial e o foco incluir profissionais solo (autônomas), refletir isso na promessa e nos cards de planos.

### Marketing, Funil & Validação
- [ ] **Decidir a sequência de curto prazo com Fury/Hill:** confirmar se a régua de e-mails da Fase 1 (MillionSend) já nasce citando Evolução liberada no Trial/Basic ou mantém foco exclusivo em QR Code + Painel Assistencial.
- [ ] **Planejar teste inicial de tráfego pago:** definir verba mínima de teste para enviar público frio à página de vendas e medir conversão real (`visitas → sign_up → ativação`).
- [ ] **Estruturar funil de captação para autônomas (solo):** testar abordagem direcionada a profissionais que atendem sozinhas 10+ pacientes (ex.: fonoaudiólogas, TOs, psicólogas) que hoje controlam tudo no Google Agenda/WhatsApp.
- [ ] **Avaliar qual das 3 vias de 100k testar primeiro após estabilizar o funil base:** (1) Implantação B2B R$ 5k, (2) Imersão/Formação ATs ou (3) Coaching Parental + Historuja.

### Operação Clínica & Sócia (Negócio Paralelo)
- [ ] **Aplicar a nova tabela de pacotes particulares** para os próximos orçamentos de atendimento domiciliar (sem baixar o preço dos casos novos).
- [ ] **Padronizar o script de anamnese gratuita + envio de pacotes/contrato** (separando quem faz o acolhimento técnico de quem envia os valores).
- [ ] **Testar oferta de triagem + 30 min gratuitos** para captar novos clientes de supervisão/consultoria clínica (com critério para não lotar a agenda com tickets baixos).
