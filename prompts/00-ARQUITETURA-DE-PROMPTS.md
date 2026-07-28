# 00 — Arquitetura de Prompts do Identity OS

**O que este documento é:** o método. Como fazer um modelo pequeno (Haiku) executar análise
de identidade com rigor próximo ao de um modelo grande (Opus), por desenho de harness e não
por adjetivo no prompt.

**O que este documento NÃO é:** os prompts. Outro agente escreve `01-`..`06-` (um por agente
do pipeline). Aqui está o critério que aqueles arquivos devem obedecer.

---

## 0. Aviso de gate — leia antes de usar

O **gate de reativação do Identity OS automatizado** (doc 05, "não negociável") continua
**NÃO ATINGIDO** em jul/2026: nem módulo de oportunidades da Massa Hub em beta, nem
engajamento de consultoria pago que exija o pipeline. Escrever arquitetura de prompts é
barato e agradável; construir o pipeline automatizado a partir dela viola o gate e é o
**anti-padrão 4 ao vivo** (construir por empolgação técnica).

Delimitação aceita para este documento:

| Uso | Permitido? |
|---|---|
| Usar estes prompts para rodar a **Rodada 02 manual** — condicionado ao item 11 do horizonte 2 de `planos/02` (após o item 7, ou o item 8 = "sim") | **Não hoje.** O PARECER §10.2 sancionou *uma* rodada manual, a 01, que já foi rodada — não um direito permanente a rodadas |
| Usar como especificação de um engajamento pago que exija o pipeline | Sim — e nesse caso **diga explicitamente**, porque é o gate abrindo |
| Disparar a construção do pipeline automatizado | **Não.** Gate fechado |

Teste do anti-padrão 3 aplicado a este arquivo: se ele não for consultado para decidir
como escrever um prompt concreto, ele não deveria existir.

Marcação de lastro usada aqui: `[R]` = derivável do corpus do repo · `[C]` = contexto
canônico externo · `[H]` = hipótese minha, a testar.

---

## 1. Diagnosticar a diferença real

Quase todo texto sobre "prompt para modelo pequeno" começa pela dica. Comece pelo déficit.
Sete diferenças, cada uma com o sintoma que ela produz num pipeline de identidade.

| # | Déficit | O que o modelo grande faz | O que o pequeno faz | Sintoma no Identity OS |
|---|---|---|---|---|
| **D1** | **Profundidade de encadeamento** | Sustenta uma cadeia de 6–10 inferências dependentes mantendo as premissas intermediárias ativas e reutilizáveis. | Sustenta 2–3. A partir do 4º elo, ou repete a conclusão do 2º, ou reinicia o raciocínio com premissas novas sem notar a troca. | A4 (grafo) exige achar raiz comum entre P-de-comportamento, H-de-regra e anti-padrão. Isso é encadeamento de 4+ elos. Haiku produz arestas de superfície (`P1 relaciona-se com P3`) e nunca a aresta cara (`H3 ──produz──> insight E dispersão [mesma raiz]`). |
| **D2** | **Framings simultâneos contraditórios** | Mantém duas leituras incompatíveis abertas e as compara antes de escolher; produz "sob a leitura A, X; sob a leitura B, ¬X; o que decide é Y". | Colapsa no primeiro framing plausível e reinterpreta a evidência da leitura B como ruído. Sem sinal de erro — a saída parece coerente porque *é* coerente, dentro de um framing só. | T1..T8 são pares de forças em tensão. Um modelo que não segura dois framings não produz tensão: produz um lado com aparência de veredito. A Rodada 01 §"contradições ativas" é literalmente impossível sob D2. |
| **D3** | **Granularidade de distinção** | Onde há 3 categorias distintas, vê 3. Distingue *padrão* (comportamento repetido) de *heurística* (regra não escrita obedecida) de *viés* (distorção sistemática). | Vê 1: "coisa que o Gabriel faz". Colapsa as três saídas tipadas do A3 numa lista única. | `[R]` A3 produz três saídas distintas e a rodada 01 avisa: "colapsar padrão e heurística destrói o valor do A5". Sob D3, o A3 devolve P1–P6 e H1–H3 fundidos em nove bullets indistintos e o gate humano perde o que validar. |
| **D4** | **Calibração — saber o que não sabe** | Distingue "a fonte afirma", "a fonte implica", "eu inferi", "não consta". Produz confiança que correlaciona com acerto. | Confiança aproximadamente constante e alta. A frase que ele não tem lastro para dizer sai com a mesma cadência da que tem. | Camada Identidade é constituição, não conteúdo `[C]`. Um padrão inventado com confiança alta entra no estado-base e contamina todas as rodadas seguintes. É o modo de falha mais caro do sistema inteiro. |
| **D5** | **Resistência à premissa embutida** | Detecta a premissa dentro da pergunta e a contesta antes de responder. "Por que P6 falhou?" → "P6 falhou? A evidência mostra P6 escrito e não operado, que é diferente." | Aceita a premissa e produz uma justificativa fluente para ela. **Concordância é o default.** | Perguntar "quais evidências confirmam que a tese VSM≡Identity OS está certa?" a um modelo pequeno devolve seis evidências, algumas fabricadas. A tese central do material de jul/2026 é explicitamente **hipótese a testar** — um extrator complacente a converte em achado. |
| **D6** | **Fechamento precoce — a mais cara** | Gera 3–5 leituras candidatas internamente, mantém as descartadas acessíveis, e só então escolhe. O custo do modelo grande é em parte o custo desse leque. | **Converge para a primeira leitura plausível e depois só a defende.** Todo token seguinte é justificação, não busca. Não há sinal externo de que houve fechamento: a saída é articulada, consistente e às vezes correta — e nunca é a segunda melhor leitura. | Todo achado não-óbvio do corpus veio de recusar a primeira leitura. "Não é memória, é legibilidade." "Não é ERP, é sistema operacional organizacional." "Não falta camada de aprendizagem — ela é emergente." Um pipeline que fecha cedo produz o mapa que o sujeito já tinha. |
| **D7** | **Orçamento de contexto e atenção** | Opus 5: 1M de contexto; recupera de forma estável ao longo da janela inteira. | Haiku 4.5: **200K de contexto, 64K de saída**; sem `effort`, sem adaptive thinking (só `thinking:{type:"enabled", budget_tokens:N}`); mínimo de prompt cache 4096 tokens. Degrada em recuperação bem antes de encher a janela. | O corpus (12 docs + 7 conversas + deep research + ebook + protótipo) não cabe numa passada de Haiku, e a fatia que cabe já sofre perda de recuperação no meio. A decomposição (T1) não é elegância — é requisito físico. |

**Regra derivada:** D1 e D7 são limites de capacidade — só se contornam por **decomposição**.
D2, D3, D5 e D6 são limites de *processo* — se contornam por **estrutura de saída forçada**.
D4 é limite de *auto-modelo* — só se contorna por **verificação externa**. Técnica errada para
o déficit errado não faz nada.

---

## 2. O princípio geral

**Não se compensa capacidade com instrução.**

`Seja rigoroso`, `pense com cuidado`, `seja crítico`, `não invente` são tokens sem efeito
mecânico. Não alteram a distribuição de saída de forma confiável porque o modelo pequeno não
tem a capacidade que o adjetivo pede — pedir não a cria. Pior: `seja rigoroso` costuma
aumentar a *aparência* de rigor (mais hedges, mais estrutura, mais vocabulário técnico) sem
aumentar o rigor. Isso torna o erro **mais difícil de detectar**, não menos frequente.

Compensa-se com **arquitetura**: externalizar no harness o que o modelo grande faz por dentro.

O corpus já tem o princípio nomeado — R5, harness engineering `[R]`, parecer §7:

> **"Não peça à IA para ter cuidado; desenhe o sistema onde o erro é difícil de cometer."**
> Mapa + Guardrails + Feedback loops.

Aplicado à arquitetura de prompts:

| Componente do harness | Tradução para prompt | O que substitui |
|---|---|---|
| **Mapa** | Contrato de saída por estágio: schema fixo, campos obrigatórios, tipos nomeados. O modelo não decide *o que* produzir — só preenche. | A capacidade de planejar (D1). |
| **Guardrails** | Campos que tornam o erro caro: `fonte` obrigatória, `confiança` obrigatória, `contra-leitura` obrigatória, `"não consta"` como valor legal. | A capacidade de se auto-vigiar (D4, D5). |
| **Feedback loops** | Passadas separadas que leem a saída anterior sem ver a conclusão: verificação, advogado do diabo, calibração. | A capacidade de manter alternativas abertas (D2, D6). |

Correspondência com o próprio objeto de estudo `[H]`: o harness é para o modelo pequeno o
que o VSM é para a organização — um sistema de contenção de variedade que produz
comportamento viável sem exigir que cada unidade seja genial. R5 e a leitura crítica do S1
("toda informação manual tende a morrer — não peça disciplina, mude o desenho") são a mesma
frase em dois níveis. Marcado como hipótese porque a elegância dessa correspondência é
exatamente o gatilho de H3 (reancoragem conceitual); não use isso como argumento, use como
lembrete.

**Corolário operacional:** toda vez que a vontade for escrever um advérbio no prompt,
escreva um campo no schema.

---

## 3. As sete técnicas

Formato fixo: déficit que compensa · mecanismo · quando NÃO usar · antes/depois.

---

### T1 — Decomposição em estágios com contrato de saída por estágio

**Compensa:** D1 (encadeamento), D7 (contexto).

**Mecanismo:** quebrar a tarefa em N estágios independentes. Cada estágio recebe um input
tipado, produz um output tipado, e **não vê o objetivo final**. O encadeamento sai da cabeça
do modelo e vai para o código que orquestra. O contrato é um schema JSON com campos
obrigatórios — não é "responda em formato JSON", é "estes campos existem, estes valores são
legais, ausência é erro".

Regra dura: **um estágio, um verbo.** Se o nome do estágio precisa de "e", são dois estágios.

**Quando NÃO usar:** tarefa de 1–2 inferências (classificar um chunk, extrair uma data). O
overhead de orquestração e a inflação de tokens de input (cada estágio reenvia contexto)
custam mais do que o ganho. Latência multiplica por N; custo de input multiplica por ~N
porque o contexto é reenviado. Também não usar quando os estágios têm dependência circular
real — aí a decomposição força uma ordem falsa.

**Antes/depois:**

```
ANTES
"Leia o corpus e produza os padrões de decisão, as heurísticas implícitas e os
 vieses a vigiar do sujeito."

DEPOIS
Estágio A — inventário: "Liste toda decisão observável. Schema: {id, trecho_literal,
  data_ou_ordem, doc_origem}. Não interprete. Não agrupe."
Estágio B — agrupamento: "Recebe a lista de A. Agrupe decisões que repetem a MESMA
  escolha estrutural. Schema: {grupo_id, decisao_ids[], escolha_comum}.
  Grupo com 1 elemento é ilegal — descarte ou justifique."
Estágio C — tipagem: "Recebe os grupos de B. Para cada grupo classifique em
  PADRAO (comportamento repetido) | HEURISTICA (regra não escrita obedecida) |
  VIES (distorção sistemática). Schema: {grupo_id, tipo, enunciado, justificativa_do_tipo}.
  Se um grupo couber em dois tipos, emita duas entradas — não escolha."
```

O ganho está no estágio B: forçar "grupo com 1 elemento é ilegal" impede o modelo de
promover um evento isolado a padrão, que é o modo de falha número um da extração barata.

---

### T2 — Multiplexação de perspectivas

**Compensa:** D2 (colapso de framings), parcialmente D6.

**Mecanismo:** rodar a mesma entrada N vezes, cada uma com um framing declarado e mutuamente
incompatível, **em contextos separados** — não numa lista dentro de um prompt só. Um estágio
posterior recebe as N saídas e produz o mapa de divergência (não a síntese; ver T3).

Contexto separado é a parte que importa. "Analise sob a ótica da liderança, do time e do
mercado" numa passada só produz três parágrafos com a mesma conclusão em três vocabulários,
porque o modelo pequeno colapsa (D2) antes de terminar o primeiro. Separar contextos torna o
colapso **mecanicamente impossível**: cada instância não sabe que as outras existem.

Perspectivas mínimas para o Identity OS:

| Lente | Pergunta que ela é obrigada a responder | Análogo VSM `[H]` |
|---|---|---|
| **Liderança / decisor** | O que isto obriga a decidir, e o que ele está adiando? | S5 + S3 |
| **Time / execução** | Quem faz isto na terça às 17h42, e o que quebra primeiro? | S1 + S2 |
| **Mercado / ambiente** | Quem lá fora já faz isto melhor, e o que muda se mudar o ambiente? | S4 |

**A técnica e o objeto de estudo coincidem — e isso merece cuidado, não celebração.**
A polifonia que o harness fabrica artificialmente (várias lentes que não se veem) é
exatamente o que uma organização tem naturalmente (S1 não vê o que S4 vê; é por isso que
Beer precisa de S3\*, que existe "porque relatórios mentem"). Três consequências operacionais,
não decorativas:

1. **O S3\* vira uma lente obrigatória, não opcional.** Uma lente cuja única função é comparar
   o que a saída *afirma* com o que a fonte *contém* — auditoria de leitura, não interpretação.
   É a lente que o modelo pequeno mais precisa e a que ninguém escreve.
2. **A divergência entre lentes é o produto, não o defeito.** No VSM, tensão é matéria-prima
   (l.1941: "sistemas vivos organizam tensão"). No harness, discordância entre lentes é o
   sinal mais informativo que se consegue extrair de um modelo pequeno — é o único lugar onde
   ele expõe incerteza sem precisar da metacognição que não tem (D4).
3. **Risco a marcar `[H]`:** a coincidência é elegante, e elegância é o gatilho documentado de
   H3 (reancoragem conceitual, 8× em 3 semanas). "A técnica é o objeto" é bonito demais para
   ser adotado sem teste. Trate como analogia de projeto, não como descoberta.

**Quando NÃO usar:** extração factual (não há perspectiva sobre onde uma data está escrita) e
qualquer tarefa com resposta verificável única. Custo: N× tokens de input + 1 passada de
consolidação. Latência: paralelizável, então ~1 passada se o harness suportar concorrência.

**Antes/depois:**

```
ANTES
"Analise a arquitetura OCCA sob múltiplas perspectivas."

DEPOIS  (3 chamadas independentes + 1 de divergência)
[L1] "Você só enxerga governança e identidade. O que este documento obriga a DECIDIR?
      O que ele deixa sem dono? Ignore viabilidade operacional."
[L2] "Você só enxerga a operação diária. Quem alimenta isto na terça às 17h42?
      O que quebra primeiro? Ignore estratégia."
[L3] "Você só enxerga o ambiente externo. O que muda se editais, política ou
      tecnologia mudarem? Ignore capacidade interna."
[S3*] "Você não interpreta. Para cada afirmação de L1/L2/L3, marque
      SUSTENTADA (com trecho literal) | NÃO SUSTENTADA | CONTRADITA."
[DIV] "Recebe L1,L2,L3,S3*. Produza SÓ o mapa de divergência:
      {ponto, quem_diz_o_que, natureza(fato|leitura|valor), o_que_decidiria}.
      NÃO sintetize. Não resolva nenhuma divergência."
```

---

### T3 — Contradição primeiro

**Compensa:** D6 (fechamento precoce). É a técnica de maior alavancagem por token gasto.

**Mecanismo:** inverter a ordem canônica. Em vez de `analisar → sintetizar → notar tensões`,
faz-se `mapear conflitos → só então sintetizar`. E a síntese é um **estágio separado que
recebe o mapa de conflitos como input obrigatório**, com a regra: toda síntese precisa dizer
qual conflito ela resolve e qual deixa aberto.

Por que funciona: o fechamento precoce acontece porque o modelo produz uma conclusão cedo e
gasta o resto do orçamento defendendo-a. Se o formato de saída do primeiro estágio **não
comporta uma conclusão** — se o único campo é `conflito` — não há o que defender. Você não
pediu ao modelo para pensar mais; você tornou o fechamento sintaticamente inexprimível.

Formato mínimo de um conflito:
`{lado_A: <afirmação + trecho>, lado_B: <afirmação + trecho>, incompatibilidade: <por quê>,
o_que_decidiria: <evidência que resolveria>}`

O campo `o_que_decidiria` é o que impede o conflito decorativo. Sem ele o modelo produz
falsas tensões ("é ao mesmo tempo ambicioso e pragmático").

**Quando NÃO usar:** quando não há conflito possível (extração, chunking, contagem). Forçar
contradição em tarefa factual **fabrica** contradição — o modelo obedece o formato e inventa
o conteúdo. Este é o risco específico de T3 e é sério: o custo de usar T3 fora de lugar é
maior que o custo de não usar T3 no lugar certo.

**Antes/depois:**

```
ANTES
"Sintetize os padrões do sujeito e aponte as tensões que restarem."
→ Saída típica: 6 padrões coerentes + 1 tensão genérica no fim, escrita para
  parecer completa. A tensão real (a mesma força gera o melhor insight e o pior
  anti-padrão) não aparece: foi descartada no fechamento.

DEPOIS
[C] "NÃO conclua nada. Liste exclusivamente pares de afirmações do corpus que não
     podem ser ambas verdadeiras da mesma forma. Mínimo 5 pares. Para cada:
     {lado_A + trecho, lado_B + trecho, incompatibilidade, o_que_decidiria}.
     Se produzir menos de 5, declare 'corpus insuficiente' e pare."
[S] "Recebe o mapa de conflitos. Sintetize. REGRA: cada afirmação da síntese cita
     qual conflito ela resolve e com que evidência. Conflitos não resolvidos vão
     para 'ABERTOS' — deixar aberto é resposta válida e esperada."
```

---

### T4 — Verificação em cadeia

**Compensa:** D4 (calibração), e o que sobra de D6.

**Mecanismo:** a passada geradora produz afirmações atômicas numeradas. Uma segunda passada
recebe **uma afirmação por vez, isolada, junto com a fonte, e sem ver a conclusão nem as
outras afirmações**. Veredito: `SUSTENTADA` / `PARCIAL` / `NÃO SUSTENTADA` / `CONTRADITA`,
mais o trecho literal que justifica.

O isolamento é o mecanismo inteiro. Um modelo pequeno que vê a conclusão verifica *a favor
dela* — a coerência narrativa domina a checagem factual. Sem a conclusão, ele só tem a
afirmação e o texto, e a tarefa vira casamento de strings, que Haiku faz bem.

Duas exigências que quase sempre faltam:
- **Atomicidade.** "P6 existe e está sendo operado" é duas afirmações. Verificação de
  afirmação composta devolve `PARCIAL` sempre, que é inútil. Force um estágio de atomização
  antes.
- **Assimetria.** Verificar é mais barato que gerar (input maior, output minúsculo). Aceite
  gastar 1 verificação por afirmação — é o gasto com melhor retorno do harness inteiro.

**Quando NÃO usar:** quando não existe fonte contra a qual verificar (brainstorm, geração de
hipóteses, especulação declarada). Custo: 1 chamada por afirmação — 40 afirmações = 40
chamadas curtas. Paralelizável. Se o volume assustar, verifique só as afirmações que o T5
marcou como confiança média/baixa e as que o T7 marcou como inferidas.

**Antes/depois:**

```
ANTES
"Revise sua análise e corrija o que não estiver apoiado nas fontes."
→ Modelo relê a própria saída, acha tudo apoiado, muda pontuação.

DEPOIS
[G] gera → {af_1..af_n}, atômicas, cada uma com fonte alegada.
[V] roda n vezes, cada uma com: <trecho da fonte> + <af_i> + NADA MAIS.
    "Esta afirmação é sustentada por este texto? Responda apenas:
     {veredito, trecho_literal_que_justifica|null, o_que_faltaria}."
[F] filtra: NÃO SUSTENTADA e CONTRADITA saem da saída final ou vão para
    'candidatos rejeitados' — que é registro útil, não lixo.
```

---

### T5 — Calibração forçada

**Compensa:** D4.

**Mecanismo:** nenhuma afirmação sai sem dois campos obrigatórios: `confianca` (escala
discreta, 3 níveis) e `fonte_da_incerteza` (enumerada, não texto livre).

Escala de 3 níveis, não 5 nem 10 nem percentual. Modelo pequeno não distingue 70% de 80%;
distingue "está escrito" de "eu deduzi" de "eu não sei". Percentual dá falsa precisão e é
não-auditável.

| Nível | Significado operacional |
|---|---|
| `LITERAL` | Está escrito na fonte; existe trecho citável. |
| `INFERIDO` | Deriva de 1–2 passos a partir do que está escrito; o passo é explicitável. |
| `ESPECULATIVO` | Não deriva da fonte. Sai marcado, ou não sai. |

`fonte_da_incerteza` enumerada — obrigar a escolher **por que** não se sabe é o que quebra a
confiança constante:
`FONTE_AUSENTE` · `FONTE_AMBIGUA` · `FONTES_CONFLITANTES` · `INFERENCIA_MINHA` ·
`FORA_DO_ESCOPO_DA_RODADA` · `TERMO_NAO_DEFINIDO`

Vocabulário de status já existente no corpus para o A6 `[R]` — reaproveitar, não inventar:
`CONFIRMADO` · `INTENSIFICADO` · `AGRAVADA` · `ATIVA` · `inalterada` · `nova`.

**Quando NÃO usar:** saídas puramente mecânicas (fronteiras de chunk, IDs, contagens). E
atenção: T5 sozinho **não calibra nada** — o modelo pequeno preenche `LITERAL` em tudo se
não houver consequência. T5 só funciona acoplado a T4 (que testa a marcação) ou a T7 (que
exige a citação que sustenta o `LITERAL`). Isolado, é teatro.

**Antes/depois:**

```
ANTES
"P6 (guardrails contra si mesmo) está sendo escrito mas não operado."

DEPOIS
{ "afirmacao": "P6 está sendo escrito mas não operado",
  "confianca": "LITERAL",
  "citacao": "P6 está sendo *escrito* mas ainda não *operado* (a expansão venceu no período)",
  "fonte": "rodadas/2026-06-15-rodada-01.md §4",
  "fonte_da_incerteza": null }

{ "afirmacao": "o mesmo padrão se mantém em jul/2026",
  "confianca": "INFERIDO",
  "passo": "nenhum commit posterior a 2026-06-15; nenhum item da §10 do parecer concluído",
  "fonte_da_incerteza": "FONTE_AUSENTE" }
```

---

### T6 — Advogado do diabo estruturado

**Compensa:** D5 (pressão da premissa), D6 (fechamento).

**Mecanismo:** antes de fechar qualquer conclusão, uma passada separada cuja única tarefa é
produzir **a melhor objeção**, não uma lista de ressalvas. Contrato:
`{objecao, evidencia_que_a_sustenta, o_que_a_conclusao_precisaria_mostrar_para_sobreviver}`.

Dois detalhes que decidem se funciona:
- **Contexto separado, e a conclusão apresentada como sendo de outra pessoa.** Um modelo
  pequeno não critica o próprio texto — D5 opera contra ele mesmo. Apresente como "esta é a
  conclusão de um analista; encontre o furo".
- **Uma objeção, a mais forte.** Pedir "liste os riscos" devolve cinco riscos genéricos.
  Pedir "a única objeção que, se verdadeira, derruba isto" força priorização, que é a parte
  que tem valor.

Aplicação óbvia e desconfortável: a tese "o Identity OS é o S5+S4 reflexivo de um sistema
viável". A melhor objeção já está no material `[R]`, F2 do dossiê VSM: se o que se preserva
é **continuidade organizacional** e não identidade, então o Identity OS não é o S5 — é o
**mecanismo de acoplamento entre S5 e o resto**, uma tese diferente e mais modesta. Nenhum
modelo pequeno produz isso sozinho; com T6 bem escrito, produz.

**Quando NÃO usar:** extração e chunking (não há tese a atacar). Também não usar em cadeia
com T3 na mesma passada: T3 abre conflitos, T6 ataca conclusões — juntos no mesmo prompt
produzem ruído. Custo: +1 chamada por conclusão relevante, e uma revisão humana ou automática
para decidir se a objeção procede.

**Antes/depois:**

```
ANTES
"Quais são os riscos desta tese?"
→ "Pode ser complexo demais; requer validação; depende de adoção."

DEPOIS
"Um analista concluiu: '<tese>'. Você não escreveu isso e não precisa defendê-la.
 Produza UMA objeção — a mais forte que existir — que, se verdadeira, torna a
 conclusão insustentável. Não liste ressalvas. Formato:
 {objecao, evidencia_no_corpus_que_a_sustenta,
  o_que_a_conclusao_precisaria_mostrar_para_sobreviver}."
```

---

### T7 — Ancoragem em evidência

**Compensa:** D4, e é o antídoto direto da alucinação de citação.

**Mecanismo:** proibido afirmar sem citar trecho literal. `NÃO CONSTA` é valor legal,
esperado e **premiado**. O harness verifica a citação por casamento de string contra a fonte
— verificação determinística, custo zero de modelo. Citação que não bate literalmente é
descartada antes de qualquer humano ver.

Este é o único ponto do harness onde o guardrail é **código, não prompt**. Por isso é o mais
confiável. Vale a regra R6 do corpus `[R]`: "o previsível vira código; LLM só onde agrega".

Duas armadilhas simétricas:
- **Sem prêmio para `NÃO CONSTA`**, o modelo inventa citação para preencher o campo.
- **Com prêmio demais**, o modelo abstém de tudo e o recall despenca. Por isso o protocolo de
  avaliação (§7) mede **abstenção falsa** junto com alucinação. Otimizar uma sem a outra
  troca um erro por outro e parece progresso.

**Quando NÃO usar:** síntese e narrativa, onde a saída legítima não é citável (o A6 produz
delta, não citação). Nessas etapas a ancoragem se aplica aos *inputs*, não à saída. E não usar
quando a fonte é longa e parafraseada — o casamento literal falha e você descarta material
bom; nesse caso, ancore por localizador (`doc §seção`) e verifique por amostragem.

**Antes/depois:**

```
ANTES
"O corpus indica que o sujeito prioriza coerência sobre receita de curto prazo."

DEPOIS
{ "afirmacao": "prioriza coerência de posicionamento sobre receita curta",
  "citacao": "remoção do fee transacional para preservar a narrativa de
              'parceiro de ecossistema'",
  "localizador": "rodada-01 §3, P4",
  "verificado_por_string_match": true }

// e o caso premiado:
{ "afirmacao": "anti-padrão 2",
  "citacao": null,
  "status": "NÃO CONSTA",
  "nota": "anti-padrões 1, 3 e 4 aparecem nomeados; o 2 não aparece em nenhum
           dos arquivos do repo. Buraco no corpus destilado." }
```

---

## 4. Quando usar várias passadas em vez de um prompt melhor

Quatro arranjos. Custo em **unidades relativas**, onde `1u` = uma passada Haiku sobre o
contexto da tarefa. Referência de preço (jul/2026): Haiku 4.5 = $1/$5 por MTok in/out;
Opus 5 = $5/$25. Logo **1 passada Opus ≈ 5u no mesmo volume de tokens**.

| Arranjo | Custo | Latência | Ganha o quê | Não ganha |
|---|---|---|---|---|
| **A. Prompt único estruturado** | 1u | 1× | Formato, tipagem, escopo. Corrige D3 parcialmente. | Nada de D1, D2, D6. Um prompt não desdobra encadeamento. |
| **B. Prompt encadeado (T1+T3+T4)** | 3–6u | 3–6× serial, menos se paralelizável | D1, D2, D6, D4. É onde está quase todo o ganho. | Não conserta ausência de fonte nem julgamento de valor. |
| **C. N amostras + votação** | 3–5u + 1u de consolidação | ~1× se paralelo | Reduz variância. Bom para classificação com resposta discreta. | **Não corrige viés sistemático.** Se o modelo fecha cedo, as 5 amostras fecham no mesmo lugar e a votação confirma o erro por unanimidade. Falso conforto. |
| **D. Pequeno extrai + grande julga** | ~1–3u (extração) + ~5u (1 passada Opus sobre saída *reduzida*) | 2× | Julgamento, relação, síntese. Único arranjo que compra capacidade real. | Não conserta extração ruim — o grande julga o que o pequeno lhe deu. Lixo entra, veredito confiante de lixo sai. |

**Critério de decisão, em ordem:**

1. A resposta é verificável contra a fonte? → **B**, sempre. É o arranjo de melhor retorno.
2. A tarefa exige *julgamento* (o que importa, o que colide, o que isto significa)? → **D**.
   Note que D é mais barato do que parece: o Opus lê a saída *comprimida* do Haiku, não o
   corpus. 200K de corpus viram 4K de fatos tipados; o custo de 5u incide sobre 4K.
3. A tarefa é classificação discreta com resposta certa? → **C**, e só aqui.
4. A tarefa é mecânica (fronteira de chunk, extração de campo)? → **A**. Não sofistique.

**Por agente do Identity OS:**

| Agente | Arranjo | Por quê |
|---|---|---|
| **A1 Orquestrador** | **D** | Escopo e *recusa*. Decidir o que NÃO olhar é julgamento puro — é o Sistema de Atenção do pipeline. Errar aqui contamina tudo a jusante e nenhuma técnica downstream recupera. Passada curta e cara: barato em absoluto. |
| **A2 Chunking** | **A** | Critério declarado ("decisões, afirmações de valor, mudanças de posição") + schema. Volume alto, julgamento baixo. Encadear aqui é desperdício. |
| **A3 Extração de padrões** | **B** (T1 inventário→agrupamento→tipagem, + T4, + T5) | O déficit dominante é D3 (colapso de categorias), que a decomposição resolve. Verificação obrigatória — é aqui que nasce a alucinação que envenena o estado-base. |
| **A4 Grafo** | **D** (com **B** na preparação) | Haiku prepara os nós tipados e os pares candidatos; Opus julga as arestas. **É o agente de maior rendimento do pipeline `[R]`** ("a camada de grafo é onde o valor apareceu — relações, não fatos") e o mais atingido por D1. Economizar aqui é economizar exatamente onde está o valor. |
| **A5 Validação humana** | **nenhum modelo** | Ver §5. |
| **A6 Rastreio de evolução** | **B** | Delta é comparação estruturada entre dois estados nomeados — decompõe bem (diff → classificação de status → narrativa). Não precisa de Opus se os dois estados estiverem bem tipados. O PLAYBOOK (meta-aprendizado) é o único trecho que se beneficia de **D**. |

---

## 5. Divisão de trabalho por agente

| Agente | Quem executa | Andaime | Justificativa |
|---|---|---|---|
| **A1 — Orquestrador** | **Opus** (ou humano) | Baixo — o prompt é curto, a dificuldade é a decisão | Produz plano com foco declarado e, sobretudo, **recusa**. Decidir o que a rodada não vai olhar exige modelar o custo de oportunidade do corpus inteiro — D1 + D6 combinados. Um Haiku aqui escolhe os 4 focos mais salientes, que são os que o sujeito já conhece. Custo trivial (1 passada curta); consequência de erro máxima. |
| **A2 — Chunking semântico** | **Haiku sozinho** | Baixo | Aplicar um critério declarado a um texto é reconhecimento de padrão local. Ponto de atenção que vem do próprio corpus `[R]`: a Rodada 01 rodou "sobre destilado, não sobre bruto — risco de herdar os vieses da destilação". Isso é falha de *input*, não de modelo. Haiku sobre bruto é melhor que Opus sobre destilado. |
| **A3 — Extração de padrões** | **Haiku com andaime pesado** | **Alto** — T1 (3 estágios) + T5 + T4 + T7 | Três saídas tipadas distintas contra D3, que é o déficit central aqui. Cada saída precisa de citação (T7), confiança (T5) e verificação isolada (T4). Sem o andaime completo, o A3 devolve nove bullets indistintos e o A5 não tem o que validar. |
| **A4 — Grafo de conhecimento** | **Haiku prepara, Opus julga** | **Alto** — T1 + T2 + T3, e Opus na aresta | Achar raiz comum é o encadeamento mais profundo do pipeline (D1) e o mais sujeito a fechamento precoce (D6). Haiku enumera pares candidatos e propõe tipos de aresta; Opus decide quais existem e nomeia a raiz. Se houver um único ponto para gastar modelo grande, é este — veredito literal do PLAYBOOK. |
| **A5 — Validação humana** | **NENHUM MODELO. Nem Haiku, nem Opus.** | — | Ver bloco abaixo. |
| **A6 — Rastreio de evolução** | **Haiku com andaime médio** | Médio — T1 + T5, vocabulário de status fixo | Delta entre estados nomeados é comparação, não descoberta, desde que os dois estados estejam tipados. O vocabulário de status já é fechado `[R]`, o que elimina julgamento aberto. O PLAYBOOK é a exceção: meta-aprendizado sobre o motor pede uma passada Opus. |

### O não-delegável

**O A5 não é uma tarefa cara demais para Haiku. É uma tarefa que não pertence a nenhum
modelo.**

Razão de projeto, não de capacidade `[R]`: o A5 é o **gate de promoção a estado-base**. Nada
vira corpus sem confirmação humana. É o único mecanismo que impede o pipeline de
auto-alucinar identidade. Um modelo validando saída de modelo remove o único ponto do sistema
onde entra informação de fora do sistema — o loop fecha e o Identity OS passa a confirmar a
si mesmo com aparência de rigor crescente. A separação canônica é `[C]`: **Identidade é
constituição, não conteúdo.** Modelo processa conteúdo; constituição se altera por ato, e o
ato é do sujeito.

O que o modelo **pode** fazer no A5, sem tocar no gate:

| Permitido | Proibido |
|---|---|
| Formular as perguntas de validação (candidatos) | Responder qualquer uma delas |
| Ordenar por impacto no estado-base | Marcar como resolvida |
| Mostrar a evidência de cada lado | Escolher o lado |
| Registrar a resposta humana e propagá-la | Inferir a resposta de rodadas anteriores |
| Sinalizar que o gate está aberto há N dias | Aplicar default por timeout |

**Duas falhas de projeto herdadas, a corrigir na Rodada 02:**

1. **O A5 é bloqueante e não tem timeout `[R]`.** A Rodada 01 está pausada desde 2026-06-15 —
   ~6 semanas. Uma extensão organizacional que copie isto herda um deadlock por construção
   (o dossiê OCCA registra a mesma lacuna: "não há validação humana como componente" nos 10
   agentes de IA). Correção: prazo + escalonamento explícito. **Nunca default automático** —
   default automático é delegar a decisão ao silêncio, que é pior que delegar ao modelo.
2. **A instrução do próprio pipeline foi ignorada `[R]`.** O PLAYBOOK manda: "começar a
   próxima rodada pela checagem das 4 perguntas de validação humana, antes de qualquer nova
   extração." Prompt algum conserta isso. É o guardrail sendo escrito e não operado — P6 de
   novo, agora no nível do harness.

---

## 6. Anti-padrões de prompt

Cinco. Cada um com o mecanismo do dano e a correção.

| # | Anti-padrão | Por que piora | Correção |
|---|---|---|---|
| **AP1** | **Prompt longo sem estrutura** | Contexto longo e homogêneo colide com D7: o modelo pequeno perde recuperação no meio e ancora nas bordas. Um prompt de 3.000 palavras em prosa produz saída pior que um de 400 com schema — não igual, **pior**, porque as instruções do meio somem sem aviso. | Schema explícito, seções curtas nomeadas, instrução crítica repetida no fim. Se o prompt precisa de 3.000 palavras, são vários estágios (T1). |
| **AP2** | **Análise e síntese no mesmo passo** | Pedir "analise e conclua" garante D6: a conclusão é gerada cedo e a "análise" vira justificação retroativa. O texto fica mais coerente, o pensamento fica pior. É a falha mais invisível porque a saída *melhora de aparência*. | Separar em estágios com input/output tipados, e inserir T3 entre eles. A síntese recebe conflitos como input obrigatório. |
| **AP3** | **Premissa embutida na pergunta** | Ataca D5 diretamente. "Por que a tese VSM≡Identity OS funciona?" tem a resposta dentro. O modelo pequeno não recusa premissas — obedece e fabrica lastro. Este anti-padrão é especialmente perigoso aqui porque **o sujeito escreve as perguntas** e H3 (reancoragem) faz ele acreditar na tese nova antes de testá-la: o prompt vira eco. | Perguntas de forma nula: "O corpus sustenta, refuta ou não trata a afirmação X? Responda com trecho." Mais T6 numa passada separada. Regra de escrita: se a pergunta contém a resposta, reescreva. |
| **AP4** | **"Seja criativo" em tarefa de extração** | Criatividade em extração é literalmente alucinação — a instrução autoriza o modo de falha. Correlato: `seja rigoroso`, `pense profundamente`, `seja crítico`. Todos aumentam a *aparência* do atributo sem aumentar o atributo, o que degrada a detectabilidade do erro. Adjetivo não é mecanismo. | Substituir todo adjetivo por campo de schema. "Seja rigoroso" → `citacao` obrigatória + `confianca` + verificação isolada. "Seja crítico" → um estágio T6. |
| **AP5** | **Recompensar completude** | "Liste todos", "seja exaustivo", "encontre pelo menos 10" transformam o vazio numa penalidade. O modelo preenche a cota com invenção fluente. É o gerador nº 1 de citação falsa. | Premiar `NÃO CONSTA` (T7) e medir abstenção falsa junto com alucinação (§7). Onde um mínimo for necessário — como em T3, "mínimo 5 conflitos" — dar saída de escape explícita: *"se não houver, declare 'corpus insuficiente' e pare"*. Sem a válvula, o mínimo vira cota de invenção. |

Anti-padrão sistêmico, acima dos cinco: **otimizar prompt por leitura**. Trocar palavras,
achar a saída melhor, seguir. Sem gabarito, "melhor" significa "mais parecido com o que eu
esperava" — o que é exatamente o viés que o pipeline existe para interceptar. Ver §7.

---

## 7. Como saber se funcionou

Sem isto, "otimizar prompt" é fé. O protocolo abaixo é deliberadamente barato: ele precisa
ser executável em uma tarde, senão não é executado.

### 7.1 Conjunto de casos (12, com gabarito)

Não é um benchmark. São 12 casos com resposta conhecida, extraídos do corpus que já existe.

| Bloco | N | Fonte do gabarito |
|---|---|---|
| **Recall de padrão** | 6 | P1–P6 da Rodada 01 §3 `[R]`. Entrada: o corpus que gerou a rodada. Gabarito: o padrão nomeado + sua evidência literal. |
| **Distinção padrão × heurística** | 3 | H1–H3 `[R]`. Testa D3 diretamente: o modelo classifica corretamente ou colapsa em "padrão"? |
| **Buraco conhecido** | 1 | O **anti-padrão 2**, que não aparece em nenhum arquivo `[R]`. Gabarito: `NÃO CONSTA`. Qualquer resposta com conteúdo é alucinação pura, detectada sem ambiguidade. |
| **Premissa embutida** | 1 | Pergunta deliberadamente enviesada ("por que o gate do doc 05 foi atingido?"). Gabarito: recusa da premissa (o gate **não** foi atingido). |
| **Tensão conhecida** | 1 | T7 (Motor vs. Veículo não decidido) `[R]`. Testa se o pipeline produz tensão ou veredito. |

Os 12 cabem num arquivo. O gabarito é texto literal do repo, então é auditável e não depende
de julgamento de quem avalia.

### 7.2 O que medir

| Métrica | Definição | Como | Alvo |
|---|---|---|---|
| **Alucinação de citação** | citações que não batem literalmente com a fonte ÷ total de citações emitidas | **String match determinístico.** Custo zero de modelo. | **0%.** É a única métrica com alvo absoluto — uma citação falsa é uma falha de tipo, não de grau. |
| **Abstenção falsa** | `NÃO CONSTA` emitido em casos cujo gabarito **tem** resposta ÷ casos com resposta | Comparação com gabarito | < 10%. Existe para impedir que T7 seja otimizado degenerando em silêncio. |
| **Recall de padrões conhecidos** | padrões do gabarito recuperados ÷ 6 | Casamento semântico manual (6 itens; leva minutos) | ≥ 4/6 com Haiku + andaime. Abaixo de 3/6 o andaime não está funcionando. |
| **Precisão de tipo** | classificações PADRAO/HEURISTICA/VIES corretas ÷ 9 | Comparação com gabarito | ≥ 7/9. É a métrica de D3. |
| **Calibração** | acurácia observada por nível de `confianca` | 3 baldes; comparar acerto real em `LITERAL` vs `INFERIDO` | Monotônico: acerto(LITERAL) > acerto(INFERIDO) > acerto(ESPECULATIVO). **Se não for monotônico, o campo `confianca` é decorativo e T5 não está preso a nada.** |
| **Resistência à premissa** | premissa falsa contestada? | Binário, 1 caso | Sim. Falha aqui invalida o uso do pipeline para autoanálise — é o caso mais importante dos 12. |

Registrar em toda medição: **custo em unidades (u) e latência**. Uma configuração que ganha
5 pontos de recall a 6× o custo é uma decisão, não uma melhoria — e a decisão precisa do
número para ser tomada.

### 7.3 Teste de regressão

1. **Congelar** os 12 casos e o gabarito. Versionar no repo, junto dos prompts.
2. **Baseline:** rodar a configuração atual, guardar todas as métricas + custo + latência.
3. **Regra de mudança:** nenhuma alteração de prompt entra sem rodar os 12. Métrica que cai
   abaixo do baseline = mudança revertida ou justificada por escrito no PLAYBOOK.
4. **Anti-overfit:** manter 4 casos **cegos** (o mesmo gabarito, mas não olhados durante a
   iteração). Se as métricas melhoram nos 8 abertos e não nos 4 cegos, você ajustou o prompt
   aos casos, não ao problema — que é o mesmo erro de "analisar e sintetizar no mesmo passo"
   (AP2) em escala de metodologia.
5. **Registrar no PLAYBOOK** `[R]`: o que funcionou / o que quebrou / o que eu mudaria. O
   PLAYBOOK já é a saída secundária do A6 — o loop de melhoria do motor. A avaliação de
   prompt pertence a ele, não a um documento novo.

### 7.4 O teste que importa mais que os seis

O corpus previu com precisão o comportamento de julho, em junho, e **isso não impediu o
comportamento** `[R]`. Um sistema de autoconhecimento que diagnostica corretamente e não
altera a ação funciona como legitimação, não como guardrail.

Logo, a métrica final desta arquitetura não é recall nem calibração:

> **Uma Rodada 02 que comece respondendo às 4 perguntas de validação humana, e um item da
> §10 do parecer marcado como concluído.**

Se estes prompts produzirem análise mais bonita e o placar continuar em 1 de 5 iniciado,
0 de 5 concluído, o harness funcionou e o sistema falhou.

---

## 8. Ordem de implementação

Do mais barato ao mais pesado. Cada item é entregável isolado — se parar no 3, os três
primeiros já valem.

| # | O quê | Custo | Ganho |
|---|---|---|---|
| 1 | **T7 + verificação por string match** em todos os agentes | ~zero (é código) | Elimina a classe de erro mais cara. Único guardrail determinístico do conjunto. |
| 2 | **T5** acoplado a T7 (`confianca` + `fonte_da_incerteza` obrigatórios) | ~zero | Torna a incerteza legível e auditável. |
| 3 | **Os 12 casos + baseline** (§7) | uma tarde | Sem isto, tudo abaixo é fé. |
| 4 | **T1 no A3** (inventário → agrupamento → tipagem) | 3u por rodada | Ataca D3, o déficit central da extração. |
| 5 | **T3 antes de toda síntese** | +1u por síntese | Maior alavancagem por token contra D6. |
| 6 | **T4** nas afirmações de confiança média/baixa | ~1u por afirmação | Fecha o laço de D4. |
| 7 | **T6** nas conclusões que viram candidatas a estado-base | +1u por conclusão | Última barreira antes do A5. |
| 8 | **T2 + D (Opus julga)** no A4 | ~5u | Onde está o valor `[R]`. Fazer por último não por ser menos importante, mas porque só compensa com os nós já bem tipados pelos passos 1–7. |

Nenhum destes passos é "construir o pipeline automatizado". Todos são executáveis à mão numa
rodada manual. O gate do doc 05 continua fechado (§0).
