---
date: 2026-12-11
projeto: registoo
type: issue
status: open
priority: high
tags: [onboarding, ativacao, ux, stitch, trafego-pago]
---

# Onboarding até o primeiro valor, sem treinamento

## Problema

Quem entra pela primeira vez precisa entender e usar a plataforma sozinho, sem treinamento. Isso pesa mais com o tráfego
pago: o usuário que chega por anúncio não terá ninguém explicando. Um onboarding bom é diferencial.

## Visão inicial do Gabriel ("marco zero")

Depois de entrar na plataforma, conduzir o usuário por:

1. **Criar o paciente.**
2. **Montar o time** (convidar quem atende).
3. **Registrar o primeiro atendimento.**

Dentro do fluxo do paciente, já pedir **endereço, localização e QR Code**. Assim, quando chegar ao registro do
atendimento, ele tem base para explicar ao profissional como o registro acontece com a leitura do QR Code.

## Pontos a definir

- Qual é o **primeiro valor**: primeiro paciente cadastrado, ou primeiro atendimento registrado? Isso vira a métrica de
  ativação (tempo até o primeiro valor). O GA4 já tem o evento de cadastro (plan-049).
- Como Programas entra no onboarding. O fluxo de Programas está em desenho (frente C). O esqueleto do onboarding pode
  nascer agora, e os passos de Programas fecham depois que o fluxo estiver validado.
- Vocabulário jurídico: o texto do onboarding também segue a regra do projeto (sem linguagem de controle de jornada).

## Como conduzir

- Pesquisa prévia pelos agentes do OpenBot: boas práticas de onboarding em SaaS de saúde e de agenda, ativação e
  checklist de primeiro valor. O resultado vai para `pesquisas/`.
- Desenho no projeto `[B] Onboarding` do Stitch, validado com a sócia.
- Depois, Plan (T2) e implementação.

## Relação com outras notas

- [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]]
- Issue gêmea no repositório do Registoo: `docs/issues/150-onboarding-ate-o-primeiro-valor.md`
