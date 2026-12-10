---
date: 2026-12-02
projeto: registoo
type: backlog
status: open
priority: medium
tags: [registoo, produto, backlog, evolucao, privacidade, offline, ux, lente-1, edith]
---

# Melhorias de Produto Levantadas na Lente 1 (Voz Real do Cliente)

Oportunidades de produto destiladas pela **EDITH** a partir das queixas literais mais recorrentes em reviews 1–3★ (Google Play Store BR e Apple App Store BR) de plataformas ABA e apps brasileiros de home care.

- **Fonte primária:** [[2026-12-02-varredura-lente-1-voz-real-do-cliente-e-pulso-trends]]
- **Discussão conjunta (Marketing + Produto):** [[2026-12-02-mesa-de-ideias-w49-lente-1-conteudo-e-melhorias]]
- **Contexto complementar de produto:** [[2026-11-29-alinhamento-socia-programas-e-produto]]

> **Nota de fronteira:** itens candidatos a backlog para avaliação do Gabriel (e futura implementação no `registoo-check` via Claude Code). **Não são funcionalidades existentes** e não devem ser anunciados pelo marketing antes de irem a produção.

---

## 1. Selo visual explícito de privacidade na tela de atendimento *(Quick Win · Prioridade Alta)*

- **Dor real verificada (`[FONTE VERIFICADA]`):** relato grave (jun/2026, App Store BR, 1★ em app ABA) de IA gravando conversas pessoais sem consentimento e anexando a uma sessão aberta horas depois; somado à ansiedade constante de profissionais PJ sobre monitoramento contínuo.
- **Proposta:** incluir um micro-aviso discreto, legível e permanente na tela de iniciar/finalizar atendimento (e no onboarding do profissional): *"Nenhum áudio é gravado · Localização lida apenas no instante do QR Code."*
- **Valor esperado:** baixo custo de implementação, alto ganho de confiança para o profissional (vetor de indicação), reforça o posicionamento jurídico contra subordinação/vigilância contínua e vira tela real demonstrável em peças de marketing.

---

## 2. Rascunho automático local da evolução clínica + resiliência a 4G instável *(Prioridade Alta · Retenção · Em produção em 2026-12-10)*

- **Dor real verificada (`[FONTE VERIFICADA]`):** queixa mais repetida em campo (nov/2026 e histórico 2021–2026 em apps de home care e ABA): o app fecha, recarrega ou trava no 4G lento dentro da casa do paciente e **apaga todo o texto da evolução já digitado**, obrigando o terapeuta a refazer tudo à noite no computador.
- **Proposta:**
  - Salvar rascunho automático localmente (`localStorage` ou `IndexedDB`) a cada alteração do campo de evolução, indexado por `(organizationId, sessionId/checkInId, userId)`.
  - Se a página recarregar ou a requisição falhar por oscilação de 4G, restaurar o texto automaticamente com indicação clara de *"Rascunho salvo no aparelho — toque para enviar novamente"*.
- **Cuidados obrigatórios (LGPD / multi-tenant):**
  - Limpar o rascunho local imediatamente após confirmação `2xx` do servidor.
  - Limpar rascunhos locais no logout ou troca de organização ativa, e considerar expiração curta (TTL) para não manter texto clínico sensível parado indefinidamente no dispositivo.

---

## 3. Janela curta de retificação de evolução com trilha de auditoria *(Prioridade Média-Alta)*

- **Dor real verificada (`[FONTE VERIFICADA]`):** profissionais de home care reclamam com frequência de travar/perder o controle após um erro de digitação imediato ao enviar a evolução (ou não conseguir corrigir nada depois de clicar em salvar).
- **Proposta:** avaliar uma janela controlada de retificação (ou adendo versionado) na evolução clínica, preservando **sempre** o registro original, autor e timestamp na trilha de auditoria — sem apagar histórico.
- **Cuidados obrigatórios (jurídico/assistencial):** manter integridade de auditoria (nunca sobrescrever silenciosamente uma evolução finalizada; registrar versão/retificação de forma transparente).

---

## 4. Exportação limpa de histórico e evoluções fora do app (PDF/CSV) *(Já no roadmap — prioridade reforçada)*

- **Dor real verificada (`[FONTE VERIFICADA]`):** review de família/usuário de app ABA reclamando da impossibilidade de exportar ou imprimir o histórico fora do aplicativo; converge diretamente com a demanda registrada em `.agents/product-marketing.md` e em [[2026-11-29-alinhamento-socia-programas-e-produto]] (relatórios de evoluções para convênio/auditoria e conferência de sessões).
- **Proposta:** manter prioridade no roadmap já previsto (exportação limpa e auditável com dados da clínica, sessões e evoluções, sem vazar dados entre organizações).

---

## 5. Observabilidade e resiliência de login/convite da equipe *(Manutenção Preventiva)*

- **Dor real verificada (`[FONTE VERIFICADA]`):** relatos recorrentes (2025–2026) de gestores de home care e clínicas vendo parte dos profissionais travada na tela de login/senha, ou apps nativos falhando onde o navegador funciona.
- **Proposta:** manter acompanhamento proativo dos erros de convite/magic link/login (Sentry + alertas) e garantir mensagens de erro claras para o profissional na rua, preservando na prática a promessa *"a maioria das equipes opera no mesmo dia"*.
