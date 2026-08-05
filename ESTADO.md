# ESTADO

**Última atualização:** 2026-07-29

Este arquivo é o **livro-razão** do repositório. Quatro documentos o referenciam como o único
lugar onde uma decisão conta; ele não existia até hoje.

Regra de uso, curta e sem exceção:

> **Uma decisão só existe se estiver aqui, com data, dono e veículo.**
> Recomendação escrita por um documento não é decisão. Análise não é decisão. Entender melhor
> não é decisão. Se não está nesta tabela, não aconteceu.

---

## 1. Decisões registradas

| Data | Decisão | Veículo | Dono | Consequência aplicada |
|---|---|---|---|---|
| — | *nenhuma* | — | — | — |

**A tabela está vazia, e isso é o dado mais importante do repositório.** Desde 2026-06-15 foram
produzidas ~7.000 linhas de análise e zero decisões registradas. O teste de 2026-08-27
(`AUDITORIA-2026-07.md` §8) lê exatamente esta tabela.

---

## 2. Gates

| Gate | Enunciado (doc 05) | Estado | Fato que falta |
|---|---|---|---|
| **(a)** | Módulo de oportunidades da Massa Hub **em beta** | **NÃO atingido** | Execução. O repo `massahub2.0` não foi auditado nesta sessão; a exposição de API key em `massa-oportunidade.jsx` continua aberta |
| **(b)** | Engajamento de consultoria **pago** que **exija o pipeline** | **PARCIAL** — B1, B3 e B4 satisfeitos em 2026-07-29; **B2 aberto** | A estrutura comercial do engajamento OCCA: prestação, sociedade ou licença (`planos/02` §2.4) |

**Enquanto (b) não fechar, o pipeline automatizado do Identity OS não é autorizado.**
Isto não impede diagnóstico manual nem entrega de arquitetura — impede construir o motor
como software.

---

## 3. Artefatos e dívida pré-existente

Os seis arquivos abaixo nasceram em 2026-07-28, antes de o item 6 do horizonte 1 entrar em
vigor. São **dívida pré-existente** declarada (`planos/02` §6.1 item 6) e não contam para o
critério de "zero artefatos conceituais novos". Todos vencem em **2026-08-27**.

| Arquivo | O que decide | Estado |
|---|---|---|
| `VSM-IDENTITY-OS.md` | Se a tese Identity OS = S5 se sustenta | Vigente. Veredito: homologia estrutural, não isomorfismo. C4 corrigida em 29/07 |
| `planos/01-diagnostico-organizacional.md` | Como rodar o motor sobre uma organização | Vigente. Suspensão levantada em 29/07 |
| `planos/02-motor-veiculos-e-gates.md` | Alocação e autorização — **vence em conflito** | Vigente. §1 **revogada** em 29/07; §2.4 acrescentada |
| `prompts/00-ARQUITETURA-DE-PROMPTS.md` | Como fazer modelo pequeno operar com rigor | Vigente |
| `prompts/01-BIBLIOTECA.md` | Os 26 prompts | Vigente como **especificação pré-gate**. C4 e C5 aplicadas por inteiro em 29/07 (a primeira passada corrigiu só metade de cada uma) |
| `veiculos/occa.md` | O engajamento OCCA, a estrutura de propriedade e o caminho a produto | Vigente desde 29/07. Autorizado pelo item 6 |
| `ESTADO.md` | O livro-razão | Este arquivo. Autorizado pelo item 6 |
| `AUDITORIA-2026-07.md` | O que fica, o que se poda | Vigente. §9 (correção de proveniência) revoga o eixo B |

Arquivos autorizados a nascer depois de 29/07: **este** e `veiculos/occa.md`. Nenhum outro.

---

## 4. Correções de premissa

| Data | O que se acreditava | O que é verdade | Origem do erro |
|---|---|---|---|
| 2026-07-29 | O VSM era a **nona reancoragem conceitual** de Gabriel; a OCCA era uma tentação a resistir | O VSM veio de **Victor, da OCCA**, como diretriz de projeto; Gabriel foi **convidado a desenhar a arquitetura** e já entregou | O corpus não carrega a **proveniência** dos conceitos que contém. Nove "sinais" mediam coincidência temporal, compatível tanto com reancoragem quanto com "atendeu a um cliente" |

**Lição de método, vinculante para as próximas rodadas:** proveniência é dado de entrada
obrigatório — quem trouxe cada conceito, quando, e a pedido de quem. Sem ela, o A3 (extração de
padrões) não distingue **padrão do sujeito** de **padrão do ambiente do sujeito**, e essa
distinção é a diferença entre um mapa de identidade e uma projeção.

---

## 5. Perguntas abertas, com dono e prazo

| # | Pergunta | Dono | Prazo | Estado |
|---|---|---|---|---|
| 1 | **De quem é o motor?** Prestação, sociedade ou licença — definido por escrito com Victor **antes da próxima entrega de arquitetura** | Gabriel + Victor | antes da próxima entrega | **ABERTA — prioridade máxima**, tem relógio comercial |
| 2 | H3 (reancoragem) vira anti-padrão 5? E com que limiar? | Gabriel | 2026-08-11 | ABERTA desde 15/06 |
| 3 | Qual veículo recebe a primeira instalação do motor? | Gabriel | 2026-08-11 | ABERTA desde 15/06 |
| 4 | Legibilidade **refina** ou **substitui** "LinkedIn da Creator Economy"? | Gabriel | 2026-08-11 | ABERTA desde 15/06. O material responde *refina*; falta ratificar |
| 5 | H2 (validação externa) calibra ou adia? | Gabriel | 2026-08-11 | ABERTA desde 15/06 |
| 6 | **T9** — se o que se preserva é continuidade e não identidade, o nome e o escopo do motor mudam? | Gabriel | — | ABERTA. Renomear antes de executar é sinal de alerta |
| 7 | **T10** — quem exerce a validação humana (A5) dentro de uma organização? | Gabriel + OCCA | antes de instalar | ABERTA. Bloqueia a instalação organizacional |
| 8 | **T11** — o anti-padrão 1 é falta de disciplina ou ausência de contabilidade de capacidade? | Gabriel | 2026-08-11 | ABERTA. Fecha com **um número**: horas disponíveis/semana contra veículos ativos |

As perguntas 2 a 5 são a **validação humana da Rodada 01**, pausada há 44 dias. Enquanto não
forem respondidas, P1–P6 e H1–H3 são **candidatos**, não fatos — e toda análise apoiada neles
está apoiada em não-ratificado.

---

## 6. Guardrail que sobrevive à correção de proveniência

A revogação do veredito de reancoragem **não** revoga o padrão-meta. Ele foi confirmado em
junho (`PARECER-2026-06.md` §2), de forma independente e antes de a OCCA aparecer no material:

> *"Gabriel expande a tese mais rápido do que executa. Identificado, nomeado, confirmado.
> É a constante a vigiar."*

O que caiu foi a **atribuição do episódio VSM** a esse padrão. O padrão continua de pé, e o
placar que o sustenta também: 0 de 5 ações do parecer de junho concluídas, tabela de decisões
vazia, e a Rodada 01 pausada há 44 dias.
