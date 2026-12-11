---
date: 2026-12-11
projeto: registoo
type: insight
status: in-progress
priority: high
tags: [programas, glossario, dominio, stitch, validar-com-socia]
---

# Glossário de domínio de Programas (rascunho v0)

Primeira passada, extraída do laboratório *Interface Replication Screen* (e do design system, que traz o tom de voz
clínico). **Nada aqui está validado.** A coluna "Confiança" diz de onde veio cada termo. Quem valida é a sócia, que tem o
domínio clínico. Contexto e decisões: [[2026-12-11-stitch-como-laboratorio-de-ux-e-programas]].

Fonte lida: 4 das 20 telas do laboratório (e, depois, as etapas 1, 2 e 3 web, ver 4b) (Banco de Programas web, Detalhes PWA, Opção C gaveta, Perfil do paciente,
aba Programas PWA). As outras 16 ainda não foram lidas.

Legenda de confiança: **Tela** = aparece escrito no laboratório. **Comum** = definição corrente na área, a confirmar
como a clínica usa. **Desconhecido** = não sei o significado, preciso perguntar.

## 1. Estrutura do banco

| Termo | O que é | Confiança |
|---|---|---|
| Banco de Programas | Catálogo de programas, navegável em 4 etapas: Áreas, Subáreas, Programas, Detalhes | Tela |
| Área clínica | Primeiro nível. No laboratório: Linguagem e comunicação, Habilidades sociais, motoras grossas e finas, cognitivas, funções executivas, atenção e engajamento, socioemocionais, autorregulação e tolerância, brincar e lazer, imitação, percepção visual, AVDs (atividades de vida diária), acadêmicas, psicomotoras (14 áreas) | Tela. Lista de exemplo, não necessariamente a oficial |
| Subárea | Segundo nível dentro da área. Em Linguagem: expressiva, receptiva, habilidades verbais, pragmática, CAA, pré-linguísticas | Tela |
| Programa | Terceiro nível: o protocolo de ensino de uma habilidade. Ex.: "Realizar tato com CAA", "Solicitar ajuda com CAA", "Aguardar a vez em jogo" | Tela |
| Programa pré-definido | Programa que já vem pronto no catálogo, para ajudar clínicas, profissionais e gestores | Dito pelo Gabriel |

## 2. O protocolo de um programa

| Campo | Conteúdo no exemplo "Realizar tato com CAA" | Confiança |
|---|---|---|
| Objetivo geral | O que se quer alcançar. "Aumentar a emissão de tatos (nomear pessoas, objetos, ações, locais e eventos) por meio do sistema de CAA" | Tela |
| Instrução inicial | O que o profissional diz ou faz para começar. "O que é isso?" ou "O que ele está fazendo?" | Tela |
| Correção | O que fazer após resposta certa (reforço específico e imediato) e errada ou ausente (ajuda prevista e nova tentativa) | Tela |
| Exemplos | Casos práticos por tipo: objetos, ações, pessoas, locais | Tela |
| Critério de domínio | Quando o programa está dominado. Padrão no exemplo: 80% de acertos independentes em 3 sessões consecutivas | Tela. O padrão é inventado pelo Stitch? Confirmar |
| Hierarquia de dicas | Ordem de ajuda: física, gestual, independente | Tela. Confirmar a ordem e se varia por programa |

## 3. Termos clínicos usados nas telas

| Termo | Significado provável | Confiança |
|---|---|---|
| CAA | Comunicação alternativa e aumentativa | Tela (escrito por extenso) |
| PEI | Plano Educacional Individualizado. O laboratório usa "Planejamento (PEI)" no menu | Tela |
| Tato | Nomear algo que a pessoa vê ou percebe | Tela (definido no objetivo) |
| Mando | Pedir algo de que precisa ou quer (ex.: "Solicitar ajuda") | Comum. Confirmar |
| Reforço | Consequência que aumenta a chance de a resposta se repetir | Comum. Confirmar |
| Dica, ajuda | Apoio para a resposta correta. Níveis vistos: física, gestual, "independente" (sem dica) | Tela |
| Linha de base | Fase inicial em que se mede o desempenho antes de ensinar | Tela (status). Confirmar |
| Em aquisição | Fase em que a habilidade está sendo ensinada | Tela (status) |
| Em manutenção | Fase em que a habilidade já foi dominada e se confere se permanece | Tela (status) |
| DG, DVM | **Desconhecido.** Aparecem no card de programa como "75% · DG" e "88% · DVM". DG é provavelmente dica gestual; DVM não sei | Desconhecido. Perguntar |

## 4. Registro durante o atendimento

| Termo | O que é | Confiança |
|---|---|---|
| Sessão | No contexto de Programas, o momento em que o profissional faz as coletas. O resto do Registoo usa "atendimento". Aceito como válido por decisão do Gabriel | Dito pelo Gabriel |
| Coleta | Registro do desempenho do paciente num programa durante a sessão | Dito pelo Gabriel |
| Tentativa | Cada oportunidade de resposta dentro de uma sessão. Não aparece no laboratório; é a unidade que alimenta o percentual | Hipótese. Confirmar |
| Percentual | Acertos sobre tentativas, acompanhado da meta (ex.: "75% · meta 80%") | Tela |
| Atribuir ao paciente | Ação de colocar um programa do banco no plano do paciente, escolhendo o critério de domínio | Tela |

## 4b. Descobertas das etapas 1 a 3 da web (lidas em 2026-12-11)

- **Operante verbal** é um atributo do programa e um eixo de busca: o texto da busca diz "pelo nome do programa ou operante
  verbal" e o exemplo é "tato, mando, CAA". Valores vistos: tato, mando, mando funcional, tato de eventos privados,
  intraverbal. Cada programa na lista mostra `operante · descrição curta` (ex.: "Tato · Nomear objetos, ações, pessoas e
  locais", "Mando funcional · Pedir auxílio diante de barreiras").
- A **área** tem ícone próprio e a **subárea** também; o laboratório mostra 14 áreas (o comentário do código diz 15) e 6
  subáreas em Linguagem e comunicação: expressiva, receptiva, habilidades verbais, pragmática da linguagem, CAA e
  habilidades pré-linguísticas. Quantas áreas e subáreas é o conjunto oficial? Perguntar à sócia.
- A lista de programas oferecia **adicionar ao paciente direto da linha** (botão "+"). Decisão de UX já tomada: sem "+"
  por linha; toca na linha, abre o protocolo e atribui de lá.
- As telas web do laboratório usavam uma sidebar inventada (Início, Pacientes, Planejamento, Banco de Programas, Registros,
  Relatórios, Equipe, Configurações). A **navegação real** da web (`components/layout/sidebar.tsx`) é: Início,
  Agendamentos, Pacientes, Painel Assistencial (só ADMIN/MANAGER/dono), Histórico de Sessões, Evoluções Assistenciais e
  Configurações (só ADMIN/MANAGER/dono). Programas ainda não tem lugar nela.
- O produto **já usa "sessão"** no menu ("Histórico de Sessões"), então "Registrar sessão" em Programas não destoa.
- Depois que o Gabriel aplicou o design system novo pelo site, o HTML das telas do `[C-hist]` já vem com os tokens
  Emerald, mas a estrutura segue a antiga (pastas, "+" por linha). Classes de cor de pasta ficaram sem definição.

## 5. Quem faz o quê (dito pelo Gabriel)

- **Profissional:** executa o programa e registra as coletas durante a sessão.
- **Gestor/admin (a clínica):** cria e mantém programas, incluindo os pré-definidos.
- **Família:** sem acesso por enquanto. Não há login para a família.

## Perguntas para a sócia

1. O que significam **DG** e **DVM**? Existe um conjunto fechado de siglas de ajuda?
2. A **hierarquia de dicas** é fixa (física, gestual, independente) ou muda por programa? Há outros níveis (verbal, modelagem, visual)?
3. O **critério de domínio** é por programa, ou o profissional define por paciente? Quais valores são comuns?
4. Qual é a **unidade de registro**: tentativa a tentativa, ou só o percentual da sessão? O profissional marca cada resposta certa e errada na hora?
5. Quais são todos os **status** de um programa do paciente? Linha de base, em aquisição e em manutenção são todos? Existe "dominado", "pausado", "descontinuado"?
6. Um **programa pré-definido** pode ser editado pela clínica sem perder a origem? "Duplicar" serve para isso?
7. Um programa pode ter **etapas ou alvos** (ex.: tato de objetos, de ações, de pessoas), cada um com seu percentual?
8. Há **regras de transição** entre status (ex.: ao bater o critério, o programa vai sozinho para manutenção, ou o profissional decide)?
9. Quem pode **atribuir** o programa ao paciente: só o gestor, ou o profissional também?

## Próximos passos

- Gabriel leva as perguntas para a sócia e traz as respostas, ou ela responde direto no canvas do Stitch.
- Claude lê as 16 telas que faltam no laboratório e completa este glossário.
- Com o glossário validado, entra o desenho do modelo de dados e o Plan de Programas (T2).
