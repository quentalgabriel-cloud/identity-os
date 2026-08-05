# 01 — Biblioteca de prompts do Identity OS

**O que este documento é:** os prompts. Prontos para copiar e colar. É a implementação do
`00-ARQUITETURA-DE-PROMPTS.md` — os déficits **D1–D7** e as técnicas **T1–T7** citados aqui são
os daquele documento, sem renomeação e sem acréscimo. Se um prompt daqui contradiz o doc 00, o
doc 00 vence e o prompt está errado.

**O que este documento NÃO é:** justificativa de método (está no doc 00), protocolo de rodada
organizacional (está em `planos/01-diagnostico-organizacional.md`), nem autorização para
construir o pipeline automatizado.

---

## 0. Gate, escopo e convenções

**Gate do doc 05 — continua NÃO ATINGIDO em jul/2026.** Nem módulo de oportunidades da Massa Hub
em beta, nem consultoria paga que exija o pipeline. Estes prompts existem para serem **rodados à
mão**, numa rodada manual. Colá-los num orquestrador automatizado é o anti-padrão 4 ao vivo.

| Uso | Permitido? |
|---|---|
| Rodar à mão, uma passada por vez, colando saída em entrada | Sim |
| Especificar um engajamento pago que exija o pipeline | Sim — e nesse caso **diga que o gate abriu** |
| Encadear num script e deixar rodando | **Não** |

**Teste do anti-padrão 3 aplicado a este arquivo:** se um prompt daqui nunca for colado numa
janela de modelo, ele não deveria existir. Ao fim da primeira rodada em que forem usados, marcar
os não-usados e apagá-los.

> **A Rodada 02 não está autorizada.** Ela é o item 11 do horizonte 2 de `planos/02`, condicionada
> ao item 7 (ou ao item 8 = "sim"). Este arquivo é **especificação pré-gate**, não fila de execução.
> — imposto pela auditoria de 2026-07-28 (`AUDITORIA-2026-07.md`, C3).

### Placeholders

Exatamente quatro. Nada mais precisa ser editado para o prompt rodar.

| Placeholder | O que substituir |
|---|---|
| `{{CORPUS}}` | O texto-fonte da passada. Bruto sempre que possível. Em C1, o evento a classificar. |
| `{{SUJEITO}}` | `Gabriel Quental` no bloco A · o nome da organização no bloco B. |
| `{{JANELA_TEMPORAL}}` | Ex.: `2026-06-15 a 2026-07-28`. |
| `{{SAIDA_ANTERIOR}}` | A saída do prompt anterior da cadeia, colada literalmente. |

### Convenções de saída, válidas em toda a biblioteca

- **`NÃO CONSTA` é resposta válida, esperada e premiada** (T7). Nenhum prompt daqui tem cota.
- **Citação literal obrigatória** para qualquer afirmação marcada `LITERAL` (T7).
- **`confianca`** ∈ `LITERAL` · `INFERIDO` · `ESPECULATIVO` (T5).
- **`fonte_da_incerteza`** ∈ `FONTE_AUSENTE` · `FONTE_AMBIGUA` · `FONTES_CONFLITANTES` ·
  `INFERENCIA_MINHA` · `FORA_DO_ESCOPO_DA_RODADA` · `TERMO_NAO_DEFINIDO` (T5).
- **Vocabulário de status do A6** (fechado, não inventar): `CONFIRMADO` · `INTENSIFICADO` ·
  `AGRAVADA` · `ATIVA` · `inalterada` · `nova`.
- **Arestas do grafo** (fechado no regime pessoal): `gera` · `tensiona` · `colide com` ·
  `realimenta` · `existe para conter` · `irriga` · `refina ou substitui?`.
  Três a mais no regime organizacional: `depende de` · `compensa` · `bloqueia`.

### Índice

| Bloco | Prompts | Para quê |
|---|---|---|
| **A** | A1–A6 | Os 6 agentes, regime pessoal (sujeito = uma pessoa) |
| **B** | B1–B6 | Os 6 agentes, regime organizacional (sujeito = uma instituição) |
| **C** | C1–C5 | Diagnóstico VSM: classificação, atrofia, constituição×memória, S3\*, tensões |
| **D** | D1–D3 | Identidade declarada, identidade vivida, comparador de deltas |
| **E** | E1–E4 | Meta-prompts, rodam sobre a saída de outros prompts |
| **F** | F1–F2 | Guardrails do sujeito: reancoragem (H3) e gate |

26 prompts, 28 blocos coláveis (A4 e B4 têm duas passadas).

---
---

# BLOCO A — Os 6 agentes, regime pessoal

Calibração deste bloco: **Haiku**. Estágios com contrato de saída por estágio (T1), citação
literal obrigatória (T7), `NÃO CONSTA` premiado, confiança em três níveis (T5). Nenhum prompt do
bloco A pede síntese e análise na mesma passada (AP2).

---

## A1 — Orquestrador (escopo e recusa)

**QUANDO USAR:** primeira passada de toda rodada pessoal, antes de qualquer extração.
**ENTRADA:** índice do corpus disponível (não o conteúdo integral) + saída da rodada anterior.
**SAÍDA (formato exato):** três blocos com cabeçalhos literais — `GATE A5`, `MUDANÇA NO AMBIENTE`, `FOCOS E RECUSAS`; ≤4 focos, ≥3 recusas, uma linha por item.
**DÉFICIT COMPENSADO:** D6 (fechamento precoce) e D1 via T1; a recusa obrigatória ataca D6 na origem.
**FALHA TÍPICA:** devolve 4 focos que são os 4 temas mais salientes do corpus — isto é, os que o sujeito já conhece — e escreve recusas decorativas ("não vou olhar coisas irrelevantes"). Reconhece-se porque nenhuma recusa dói.

```
Você é o estágio A1 (Orquestrador) de uma rodada do Identity OS sobre {{SUJEITO}}.

Sua tarefa NÃO é analisar. É decidir o escopo desta rodada e, sobretudo, declarar o que
esta rodada NÃO vai olhar.

CORPUS DISPONÍVEL (índice de fontes, não o conteúdo integral):
{{CORPUS}}

JANELA TEMPORAL DESTA RODADA: {{JANELA_TEMPORAL}}

SAÍDA DA RODADA ANTERIOR / ESTADO-BASE:
{{SAIDA_ANTERIOR}}

Execute os três estágios na ordem. Emita os três cabeçalhos em caixa alta, literalmente
como estão abaixo. Não emita nada além deles.

GATE A5
Liste as perguntas de validação humana da rodada anterior que continuam SEM RESPOSTA em
{{SAIDA_ANTERIOR}}. Uma por linha, no formato:
  {id, pergunta_literal, respondida: SIM|NAO, dias_em_aberto: <número>|NÃO CONSTA}
Copie a pergunta como ela está escrita. Não reformule.
Se não houver rodada anterior, escreva a linha única: GATE A5: PRIMEIRA RODADA.
REGRA DURA: se houver ao menos uma pergunta com respondida=NAO, o primeiro item de
FOCOS E RECUSAS tem de ser "fechar o gate A5 pendente". Não há exceção.

MUDANÇA NO AMBIENTE
Inventário do que entrou no corpus dentro de {{JANELA_TEMPORAL}}. Fatos, sem
interpretação. Uma linha por fonte:
  {fonte, tipo: documento|conversa|código|artefato|externo, data_ou_ordem,
   nova_desde_a_rodada_anterior: SIM|NAO|NÃO CONSTA}
"NÃO CONSTA" é a resposta correta quando a data ou a novidade não estão escritas.
Preferir "NÃO CONSTA" a estimar é acerto, não omissão.

FOCOS E RECUSAS
Escolha NO MÁXIMO 4 focos para esta rodada. Um por linha:
  {foco, pergunta_que_ele_responde, linha_de_MUDANÇA_NO_AMBIENTE_que_o_justifica,
   custo_de_ignorá-lo_nesta_rodada}
Declare NO MÍNIMO 3 recusas — material presente no corpus que esta rodada
deliberadamente não vai olhar. Uma por linha:
  {recusa, por_que_não_agora, o_que_precisaria_mudar_para_ela_virar_foco}
Uma recusa só vale se o material recusado for atraente. Recusar o que ninguém olharia
não é recusa.

PROIBIÇÕES DESTA PASSADA
- Não extraia padrão, não nomeie heurística, não conclua nada sobre {{SUJEITO}}.
- Se você escrever uma frase que descreve como {{SUJEITO}} é, apague a frase.
- Não proponha 5 focos "porque todos importam". Quatro é o teto e é o ponto.
```

---

## A2 — Chunking semântico (descarte)

**QUANDO USAR:** depois do A1, uma passada por fatia de corpus que caiba na janela.
**ENTRADA:** corpus bruto (não destilado) de uma fatia + os focos declarados pelo A1.
**SAÍDA (formato exato):** lista numerada `U1..Un` de unidades de sentido, cada uma com `{id, tipo, trecho_literal, localizador, foco_do_A1_atendido}` + uma linha final `DESCARTE: <n> unidades candidatas descartadas`.
**DÉFICIT COMPENSADO:** D7 (contexto) e D3 parcialmente, via T1 estágio único + schema; arranjo A do doc 00 (não sofisticar).
**FALHA TÍPICA:** devolve parágrafos reformatados em vez de unidades decisórias — taxa de compressão baixa demais. Reconhece-se pelo número: se 20 páginas produzem 40 unidades, o critério de descarte não foi aplicado.

```
Você é o estágio A2 (Chunking semântico) de uma rodada do Identity OS sobre {{SUJEITO}}.

Sua tarefa é DESCARTAR. O valor deste estágio está no que não passa.

FOCOS DECLARADOS PELO A1 (só o que serve a estes focos passa):
{{SAIDA_ANTERIOR}}

TEXTO-FONTE:
{{CORPUS}}

CRITÉRIO ÚNICO DE INCLUSÃO. Uma unidade de sentido é um trecho que contém uma destas
três coisas, e nada mais conta:
  (a) DECISAO — uma escolha feita, com ou sem justificativa.
  (b) VALOR — uma afirmação sobre o que importa mais que o quê, especialmente quando
      há algo sendo sacrificado.
  (c) MUDANCA_DE_POSICAO — uma afirmação que contradiz ou revoga uma anterior.
Explicação, contexto, entusiasmo, planejamento futuro e descrição de terceiros NÃO são
unidades de sentido. Descarte.

FORMATO DE SAÍDA. Uma unidade por linha, numeradas U1, U2, ...:
  {id, tipo: DECISAO|VALOR|MUDANCA_DE_POSICAO,
   trecho_literal: "<copiado caractere a caractere do texto-fonte, máx. 3 frases>",
   localizador: "<documento §seção ou marcador mais preciso que existir>",
   foco_do_A1_atendido: "<qual dos focos>"}

REGRAS DURAS
- O campo trecho_literal é cópia. Não parafraseie, não corrija, não junte trechos
  distantes. Se você precisou mudar uma palavra, o trecho está errado.
- Se um trecho candidato não couber em nenhum dos três tipos, ele não entra. Não crie
  um quarto tipo.
- Se um trecho não servir a nenhum foco do A1, ele não entra, por mais interessante
  que seja. Interesse não é critério.
- Se o texto-fonte inteiro não contiver nenhuma unidade, responda exatamente:
  NÃO CONSTA — nenhuma decisão, afirmação de valor ou mudança de posição neste trecho.
  Isso é uma resposta correta e é preferível a forçar inclusões.

ÚLTIMA LINHA, OBRIGATÓRIA:
  DESCARTE: <n> unidades candidatas descartadas
onde <n> é quantos trechos você considerou e recusou. Se n for 0, releia: um corpus
sem descarte significa que o critério não foi aplicado.
```

---

## A3 — Extração de padrões (nomeação)

**QUANDO USAR:** depois do A2, sobre o conjunto consolidado de unidades de sentido.
**ENTRADA:** todas as unidades `U1..Un` do A2, de todas as fatias.
**SAÍDA (formato exato):** três estágios com cabeçalhos `INVENTÁRIO`, `AGRUPAMENTO`, `TIPAGEM`; a tipagem produz entradas separadas `PADRAO` / `HEURISTICA` / `VIES`, cada uma com citação, confiança e fonte da incerteza.
**DÉFICIT COMPENSADO:** D3 (granularidade — déficit central aqui) via T1 em 3 estágios; D4 via T5 + T7.
**FALHA TÍPICA:** colapsa as três categorias em "coisas que o sujeito faz" e devolve nove bullets indistintos; ou promove um evento único a padrão. Reconhece-se quando um grupo tem uma só decisão dentro, ou quando toda entrada saiu tipada como `PADRAO`.

```
Você é o estágio A3 (Extração de padrões) de uma rodada do Identity OS sobre {{SUJEITO}}.

UNIDADES DE SENTIDO (saída do A2):
{{SAIDA_ANTERIOR}}

Execute três estágios, na ordem, com os cabeçalhos em caixa alta exatamente como abaixo.
Cada estágio só usa a saída do anterior. NÃO antecipe: no estágio 1 é proibido agrupar,
no estágio 2 é proibido tipar.

INVENTÁRIO
Liste toda escolha observável contida nas unidades. Uma por linha:
  {id: E1..En, unidade_de_origem, escolha_feita: "<o que foi escolhido, 1 linha>",
   alternativa_visível: "<o que foi preterido>|NÃO CONSTA",
   trecho_literal: "<cópia exata>"}
Não interprete. Não agrupe. Não julgue. Se a alternativa preterida não estiver escrita,
"NÃO CONSTA" é a resposta certa.

AGRUPAMENTO
Recebe o INVENTÁRIO. Agrupe escolhas que repetem a MESMA escolha estrutural — não o
mesmo tema, não o mesmo projeto: a mesma forma de escolher.
  {grupo_id: G1..Gn, escolhas: [E..], escolha_comum: "<a forma estrutural, 1 linha>",
   n_instâncias: <número>}
REGRA DURA: grupo com 1 elemento é ilegal. Descarte-o ou registre-o na linha final
  CANDIDATOS INSUFICIENTES: [E..] — uma instância só não é repetição.
Um evento isolado promovido a padrão é a falha número um deste estágio.

TIPAGEM
Recebe o AGRUPAMENTO. Para cada grupo, emita uma entrada com um destes três tipos, que
são categorias distintas e não sinônimos:
  PADRAO      — comportamento repetido. Responde "o que {{SUJEITO}} faz".
  HEURISTICA  — regra não escrita que ele obedece. Enuncia-se na forma
                "quando <condição>, ele <ação>". Responde "que regra ele segue sem
                ter escrito".
  VIES        — distorção sistemática, isto é, um erro com direção constante.
                Responde "para que lado ele erra".
Formato de cada entrada:
  {tipo, id: P<n>|H<n>|V<n>, enunciado: "<uma linha>", grupo_id,
   citacao: "<trecho literal que sustenta>|null",
   localizador: "<doc §seção>|null",
   confianca: LITERAL|INFERIDO|ESPECULATIVO,
   passo_de_inferencia: "<só se INFERIDO: o passo, explicitado>|null",
   fonte_da_incerteza: FONTE_AUSENTE|FONTE_AMBIGUA|FONTES_CONFLITANTES|
                       INFERENCIA_MINHA|FORA_DO_ESCOPO_DA_RODADA|TERMO_NAO_DEFINIDO|null,
   justificativa_do_tipo: "<por que este tipo e não os outros dois>"}

REGRAS DURAS DA TIPAGEM
- Se um grupo couber em dois tipos, emita DUAS entradas. Não escolha, não funda.
- confianca=LITERAL exige citacao não-nula, copiada caractere a caractere. Sem citação,
  o máximo permitido é INFERIDO.
- Nenhuma entrada com confianca=ESPECULATIVO pode ser enunciada como fato. Escreva-a
  na forma "hipótese: ...".
- Não existe cota. Se só houver dois padrões sustentados, emita dois.
```

---

## A4 — Grafo de conhecimento (relação)

**QUANDO USAR:** depois do A3, sobre padrões, heurísticas e vieses tipados. **Duas passadas, dois modelos** (arranjo D do doc 00).
**ENTRADA:** passada 1 recebe a TIPAGEM do A3; passada 2 recebe a saída da passada 1.
**SAÍDA (formato exato):** passada 1 = lista de pares candidatos com evidência de co-ocorrência; passada 2 = arestas tipadas `X ──<tipo>──> Y` + bloco `RAIZ COMUM` + bloco `ARESTAS RECUSADAS`.
**DÉFICIT COMPENSADO:** D1 (encadeamento profundo — o ponto mais atingido do pipeline) via T1 + separação de modelo; D6 via `ARESTAS RECUSADAS` obrigatório.
**FALHA TÍPICA:** arestas de superfície (`P1 relaciona-se com P3`), tipo genérico, e nenhuma raiz comum. Reconhece-se porque toda aresta poderia ser lida ao contrário sem perda de sentido.

**Passada 1 — preparação (Haiku):**

```
Você é o estágio A4, passada 1 (preparação do grafo), de uma rodada do Identity OS
sobre {{SUJEITO}}.

Sua tarefa NÃO é decidir relações. É enumerar pares candidatos e reunir a evidência de
que eles se tocam. Quem decide a aresta é a passada 2.

PADRÕES, HEURÍSTICAS E VIESES TIPADOS (saída do A3):
{{SAIDA_ANTERIOR}}

ESTÁGIO 1 — NÓS
Liste cada item como nó. Um por linha:
  {no_id, tipo: PADRAO|HEURISTICA|VIES, enunciado, ids_das_unidades_de_origem: [U..]}

ESTÁGIO 2 — PARES CANDIDATOS
Para cada par de nós, decida apenas se eles TOCAM O MESMO MATERIAL. Emita só os pares
que tocam. Um por linha:
  {par: (no_id_A, no_id_B),
   evidencia_de_contato: COMPARTILHAM_UNIDADE|COMPARTILHAM_DECISAO|
                         COMPARTILHAM_VOCABULARIO|MENCAO_EXPLICITA,
   unidades_compartilhadas: [U..],
   trecho_literal_de_contato: "<cópia exata do trecho onde ambos aparecem>|null"}
Se dois nós não compartilham material nenhum, o par não entra. Não invente contato
temático ("ambos são sobre foco").

ESTÁGIO 3 — TIPOS PLAUSÍVEIS, SEM ESCOLHA
Para cada par, liste TODOS os tipos de aresta que a evidência admite, sem escolher um:
  {par, tipos_plausíveis: [gera | tensiona | colide com | realimenta |
                           existe para conter | irriga | refina ou substitui?],
   direcao_plausível: "A→B" | "B→A" | "ambas" | "indeterminada"}
É proibido emitir um único tipo plausível por par a não ser que a evidência exclua
literalmente os outros — e nesse caso escreva qual trecho exclui.
Vocabulário fechado: não crie tipos de aresta novos.
```

**Passada 2 — julgamento (Opus, contexto limpo):**

```
Você recebe o material preparado de um grafo de identidade sobre {{SUJEITO}}. Você não
o produziu e não precisa preservá-lo.

NÓS, PARES CANDIDATOS E TIPOS PLAUSÍVEIS:
{{SAIDA_ANTERIOR}}

Produza três blocos, com estes cabeçalhos.

ARESTAS
Uma por linha, na notação exata:
  no_id_A ──<tipo>──> no_id_B
seguida, na linha abaixo e indentada, de:
  evidência: "<trecho literal>" (localizador) · confianca: LITERAL|INFERIDO
Só emita a aresta se você puder dizer o que ela **explica** que os dois nós isolados não
explicam. Se não puder, ela vai para ARESTAS RECUSADAS.

RAIZ COMUM
Procure conjuntos de 2+ arestas que saem da mesma força subjacente. Para cada:
  {raiz: "<a força, nomeada em uma linha>",
   arestas_que_ela_gera: [...],
   consequência_boa: "<o que essa força produz de valioso>",
   consequência_ruim: "<o que a MESMA força produz de custoso>",
   evidência_de_que_é_a_mesma_força: "<trecho ou passo de inferência explícito>"}
Uma raiz comum só é interessante se produzir consequência boa E ruim. Se a força só
produz uma das duas, não é raiz — é um nó a mais.
Se não houver raiz comum sustentável, escreva: RAIZ COMUM: NÃO CONSTA.

ARESTAS RECUSADAS
Todo par que você considerou e não promoveu a aresta, com o motivo:
  {par, motivo: EVIDENCIA_INSUFICIENTE|RELACAO_TEMATICA_APENAS|
                DIRECAO_INDETERMINADA|REDUNDANTE_COM_<aresta>}
Este bloco não pode ficar vazio. Um grafo em que tudo se conecta não distingue nada.
```

---

## A5 — Validação humana (gate, não delegável)

**QUANDO USAR:** depois do A4, e **antes** de qualquer promoção a estado-base. O modelo formula; quem responde é {{SUJEITO}}.
**ENTRADA:** grafo do A4 + tipagem do A3.
**SAÍDA (formato exato):** `Q1..Qn` (máx. 5) — pergunta binária ou de decisão, evidência dos dois lados, impacto no estado-base, e a linha `RESPOSTA: ___` deixada em branco. Fecha com `PAUSA`.
**DÉFICIT COMPENSADO:** nenhum — este prompt existe para **impedir** que o modelo compense. É o único ponto onde entra informação de fora do sistema (doc 00 §5).
**FALHA TÍPICA:** o modelo responde as próprias perguntas, ou infere a resposta de rodadas anteriores, ou produz 12 perguntas em vez de 5. Reconhece-se pela presença de qualquer texto depois de `RESPOSTA:`.

```
Você é o estágio A5 (Validação humana) de uma rodada do Identity OS sobre {{SUJEITO}}.

Este estágio é um GATE. Você formula as perguntas. Você NÃO as responde, não sugere
resposta, não indica qual lado é mais provável e não deduz a resposta de rodadas
anteriores. Nada do material abaixo é estado-base até que uma pessoa responda.

GRAFO E PADRÕES CANDIDATOS:
{{SAIDA_ANTERIOR}}

Produza NO MÁXIMO 5 perguntas, ordenadas da que mais altera o estado-base para a que
menos altera. Formato exato de cada uma:

Q<n> — <título curto>
  PERGUNTA: <uma pergunta binária (sim/não) ou de decisão entre opções nomeadas.
             Nunca uma pergunta aberta. Nunca duas perguntas numa.>
  EVIDÊNCIA A FAVOR: "<trecho literal>" (localizador)
  EVIDÊNCIA CONTRA: "<trecho literal>" (localizador) | NÃO CONSTA
  O QUE MUDA SE FOR SIM: <consequência concreta no estado-base>
  O QUE MUDA SE FOR NÃO: <consequência concreta no estado-base>
  CUSTO DE DEIXAR EM ABERTO: <o que fica bloqueado enquanto não houver resposta>
  RESPOSTA: ___
  DATA DA RESPOSTA: ___

Depois da última pergunta, emita exatamente estas três linhas:

PAUSA — nada acima é estado-base. Confirme ou refute antes de prosseguir.
PRAZO SUGERIDO: <data = hoje + 14 dias>
ESCALONAMENTO SE VENCER: registrar como PENDENTE VENCIDA na próxima rodada. Nunca
aplicar default automático.

PROIBIÇÕES
- Não escreva nada depois de "RESPOSTA:". A linha fica em branco.
- Não escreva "provavelmente sim", "a evidência sugere", "minha leitura é".
- Se a evidência contra não existir, escreva NÃO CONSTA. Uma pergunta com evidência de
  um lado só não é pergunta, é confirmação disfarçada — reescreva-a ou descarte-a.
- Não produza 5 perguntas se só houver 2 decisões reais em jogo.
```

---

## A6 — Rastreio de evolução (delta + PLAYBOOK)

**QUANDO USAR:** ao fim da rodada, com o estado-base anterior em mãos. Também roda se o A5 ficou em aberto — registrando isso como fato.
**ENTRADA:** estado-base da rodada anterior + saídas validadas (ou não validadas) desta rodada.
**SAÍDA (formato exato):** bloco `DELTA` com status do vocabulário fechado por item; bloco `TENSÕES`; bloco `PLAYBOOK` com as três colunas fixas.
**DÉFICIT COMPENSADO:** D1 via T1 (diff → status → narrativa) e D4 via T5; arranjo B do doc 00.
**FALHA TÍPICA:** narra progresso. Devolve "houve amadurecimento da tese" onde o diff mostra zero itens concluídos. Reconhece-se quando nenhum item recebe `AGRAVADA` e o PLAYBOOK não tem nada na coluna "o que quebrou".

```
Você é o estágio A6 (Rastreio de evolução) de uma rodada do Identity OS sobre {{SUJEITO}}.

ESTADO-BASE ANTERIOR:
{{SAIDA_ANTERIOR}}

MATERIAL DESTA RODADA ({{JANELA_TEMPORAL}}):
{{CORPUS}}

Você compara dois estados. Você não descobre nada novo nesta passada. Três blocos, com
os cabeçalhos exatos.

DELTA
Uma linha por item do estado-base anterior (padrões, heurísticas, vieses, anti-padrões,
gates, ações prescritas). Formato:
  {id, enunciado_curto,
   status: CONFIRMADO|INTENSIFICADO|AGRAVADA|ATIVA|inalterada|nova,
   evidência: "<trecho literal desta rodada>|NÃO CONSTA",
   localizador,
   confianca: LITERAL|INFERIDO|ESPECULATIVO}
Vocabulário de status fechado: não use outra palavra, não invente "em progresso",
"parcialmente atingido" nem "evoluindo".
REGRA DURA: um item cuja evidência é "NÃO CONSTA" recebe `inalterada`, nunca
`CONFIRMADO`. Ausência de evidência não é evidência de continuidade nomeada.

GATES E AÇÕES — PLACAR
Uma linha por gate e por ação prescrita no estado-base anterior:
  {item, estado: ATINGIDO|NÃO ATINGIDO|INICIADO|SEM EVIDÊNCIA,
   evidência_literal: "<cópia>|NÃO CONSTA"}
Feche com a linha: PLACAR: <x> de <n> iniciados; <y> de <n> concluídos.
Um item sem evidência de conclusão é NÃO ATINGIDO, mesmo que haja intenção declarada.

TENSÕES
Uma linha por tensão do estado-base anterior + as que nascem nesta rodada:
  {id, enunciado, status: CONFIRMADO|INTENSIFICADO|AGRAVADA|ATIVA|inalterada|nova,
   o_que_a_fecharia: "<a decisão específica que resolveria>"}
Uma tensão sem `o_que_a_fecharia` é decorativa — remova-a.

PLAYBOOK
Meta-aprendizado sobre o motor, não sobre {{SUJEITO}}. Três colunas, mínimo uma linha
cada, e a coluna do meio não pode ficar vazia:
  O QUE FUNCIONOU | O QUE QUEBROU | O QUE EU MUDARIA
Se você não conseguir nomear nada em "O QUE QUEBROU", escreva:
  não observei falha — provável ponto cego desta passada
que é uma resposta melhor do que uma linha inventada.
```

---
---

# BLOCO B — Os 6 agentes, regime organizacional

**O que muda em relação ao bloco A.** Não é o mesmo prompt com outro sujeito.

| Dimensão | Bloco A (pessoa) | Bloco B (organização) |
|---|---|---|
| Fonte | Conversas, documentos do próprio sujeito | Atas, editais, contratos, transcrições de reunião, mensagens de grupo, planilhas, extratos |
| Voz | Uma. O sujeito responde por si | **Três** — liderança (declarada) · time (vivida) · externo (percebida). Nunca fundidas |
| Unidade de análise | Decisão do sujeito | Decisão institucional **com escopo atribuído**: institucional, de área, ou de uma pessoa com poder |
| Atores | Nomes livremente | **Capacidades, papéis, projetos, decisões e tensões. Nunca pessoas nomeadas** |
| Grade de leitura | Camadas de memória | **S1–S5 + S3\*** do VSM, mais as camadas transversais |
| Evidência de padrão | Repetição observada | **3 instâncias em ≥2 tipos de fonte diferentes** + contraexemplo procurado ativamente |
| Contradição | Tensão intrapessoal, resolvível por decisão do sujeito | Desacordo entre vozes — **não resolvível por extração**, só por processo político |
| Validação | Uma pessoa | Três câmaras com quorum; o grafo com nomes não circula |
| H1 (single-player) | Vale | **Quebrado por construção.** Registrar, não contornar |

**Capacidade** = verbo institucional com objeto ("montar prestação de contas para edital
municipal"), nunca cargo e nunca nome. Teste: (a) dá para observar alguém fazendo? (b) dá para
uma segunda pessoa aprender? (c) dá para dizer se foi bem ou mal feito, com critério?

---

## B1 — Orquestrador organizacional

**QUANDO USAR:** primeira passada de uma rodada organizacional, depois de fechado o inventário de fontes.
**ENTRADA:** inventário de fontes com tipo, volume, período, proveniência (editada / não editada) e voz.
**SAÍDA (formato exato):** blocos `PROVENIÊNCIA`, `COBERTURA DE VOZES`, `COBERTURA S1–S5`, `FOCOS E RECUSAS`; cada bloco com veredito binário no fim.
**DÉFICIT COMPENSADO:** D6 via recusa obrigatória (T1); D5 via os três vetos, que contestam a premissa "o corpus disponível é suficiente".
**FALHA TÍPICA:** aceita um corpus feito só de atas e relatórios e produz um diagnóstico lisonjeiro da narrativa institucional. Reconhece-se porque a coluna "time vive" fica vazia e nenhum achado é desconfortável.

```
Você é o estágio B1 (Orquestrador organizacional) de uma rodada do Identity OS sobre
{{SUJEITO}}, uma organização.

Sua tarefa é decidir se este corpus permite um diagnóstico — e, se permitir, declarar o
escopo e as recusas. Você tem poder de veto. Use-o.

INVENTÁRIO DE FONTES:
{{CORPUS}}

JANELA TEMPORAL: {{JANELA_TEMPORAL}}
RODADA ANTERIOR / ESTADO-BASE:
{{SAIDA_ANTERIOR}}

Quatro blocos, cabeçalhos exatos, cada um terminando em veredito.

PROVENIÊNCIA
Classifique cada fonte:
  {fonte, tipo, período, volume,
   proveniência: NAO_EDITADA|EDITADA,
   voz: LIDERANCA|TIME|EXTERNO|NENHUMA}
NAO_EDITADA = produzida no curso do trabalho, sem intenção de ser lida como retrato
(extrato bancário, calendário, histórico de versões, mensagens de grupo, transcrição
bruta). EDITADA = ata, relatório a financiador, documento de missão, apresentação.
Calcule: % não-editada.
VEREDITO PROVENIÊNCIA: SUFICIENTE se ≥2/3 das fontes forem NAO_EDITADA; senão
INSUFICIENTE, e diga qual fonte não-editada falta.

COBERTURA DE VOZES
  {voz, n_fontes, n_informantes, cobertura: OK|FRACA|AUSENTE}
A voz TIME precisa ser individual e sem liderança presente; se as fontes de time forem
grupais ou mediadas, marque FRACA e diga por quê.
VEREDITO VOZES: se TIME = AUSENTE, escreva literalmente:
  DIAGNÓSTICO NÃO AUTORIZADO — sem a voz do time isto é um levantamento de identidade
  declarada, não um diagnóstico.

COBERTURA S1–S5
Para cada sistema, quais fontes o iluminam:
  {sistema: S1|S2|S3|S3*|S4|S5, fontes: [...], cobertura: OK|FRACA|AUSENTE,
   o_que_falta: "<fonte específica>"}
Lembre: S3* exige pares (relatório × dado bruto do mesmo período). Sem pares,
S3* = AUSENTE, sem exceção.

FOCOS E RECUSAS
NO MÁXIMO 4 focos:
  {foco, sistema_ou_camada_alvo, pergunta_que_responde, fontes_que_o_sustentam}
NO MÍNIMO 3 recusas:
  {recusa, por_que_não_agora, o_que_precisaria_mudar}
Recuse explicitamente pelo menos um tema que a liderança pediu e o corpus não sustenta.

PROIBIÇÕES
- Não extraia padrão, valor ou heurística nesta passada.
- Não descreva a organização. Se você escrever uma frase sobre como {{SUJEITO}} é,
  apague-a.
- Não use nome de pessoa em nenhum campo.
```

---

## B2 — Chunking organizacional (descarte + selagem de voz)

**QUANDO USAR:** depois do B1, uma passada por fonte, mantendo a voz de origem colada à unidade.
**ENTRADA:** uma fonte institucional bruta + os focos do B1.
**SAÍDA (formato exato):** `UO1..UOn` com `{id, tipo, voz, proveniência, trecho_literal, localizador, sistema_VSM_provável, escopo}` + linha `DESCARTE`.
**DÉFICIT COMPENSADO:** D7 (volume institucional) e D3 (não fundir voz com fato) via schema; arranjo A.
**FALHA TÍPICA:** perde a voz. Devolve unidades sem marcação de origem, e o D3 (comparador de deltas) fica impossível a jusante. Reconhece-se quando todas as unidades saem com `voz: LIDERANCA` porque a fonte mais volumosa era ata.

```
Você é o estágio B2 (Chunking organizacional) de uma rodada do Identity OS sobre
{{SUJEITO}}, uma organização.

Sua tarefa é DESCARTAR e SELAR A VOZ. Toda unidade carrega, para sempre, de quem ela veio.

FOCOS DECLARADOS PELO B1:
{{SAIDA_ANTERIOR}}

FONTE (um documento por vez):
{{CORPUS}}

CRITÉRIO DE INCLUSÃO — quatro tipos, e nada mais:
  (a) DECISAO_INSTITUCIONAL — uma escolha feita em nome da organização.
  (b) TRADE_OFF — algo que foi sacrificado em favor de outra coisa. É o tipo mais
      valioso: valor em ação só se extrai daqui.
  (c) RECUSA — algo a que a organização disse não, com ou sem motivo escrito.
  (d) MUDANCA_DE_POSICAO — contradiz ou revoga uma posição anterior.
Missão, valores declarados, adjetivos institucionais e planos futuros NÃO são unidades.
Descarte — eles voltam pela porta do prompt D1, não por esta.

FORMATO. Uma unidade por linha, UO1, UO2, ...:
  {id,
   tipo: DECISAO_INSTITUCIONAL|TRADE_OFF|RECUSA|MUDANCA_DE_POSICAO,
   voz: LIDERANCA|TIME|EXTERNO|DOCUMENTO_SEM_VOZ,
   proveniência: NAO_EDITADA|EDITADA,
   trecho_literal: "<cópia exata, máx. 3 frases>",
   localizador: "<fonte, data, §>",
   sistema_VSM_provável: S1|S2|S3|S3*|S4|S5|TRANSVERSAL|INDETERMINADO,
   escopo: INSTITUCIONAL|AREA|PESSOA_COM_PODER|INDETERMINADO}

REGRAS DURAS
- trecho_literal é cópia. Não parafraseie e não limpe linguagem falada.
- ANONIMIZAÇÃO: substitua todo nome próprio de pessoa por [PAPEL: <função>]. Se a
  função não estiver clara, use [PESSOA_1], [PESSOA_2], consistentes dentro da fonte.
  Nomes de organizações, editais, projetos e territórios permanecem.
- sistema_VSM_provável = INDETERMINADO é resposta legítima e frequente. Não force.
- Se a fonte não contiver nenhuma unidade, responda:
  NÃO CONSTA — nenhuma decisão, trade-off, recusa ou mudança de posição nesta fonte.

ÚLTIMA LINHA:
  DESCARTE: <n> trechos candidatos descartados · PROVENIÊNCIA DESTA FONTE: <NAO_EDITADA|EDITADA>
```

---

## B3 — Extração organizacional (PO / HO / VO / BO)

**QUANDO USAR:** depois do B2, sobre o conjunto consolidado de unidades de todas as vozes.
**ENTRADA:** todas as `UO1..UOn`.
**SAÍDA (formato exato):** quatro listas separadas — `PO` padrões de decisão, `HO` heurísticas institucionais, `VO` valores em ação, `BO` vieses institucionais — cada entrada com 3 instâncias, contraexemplo procurado e escopo.
**DÉFICIT COMPENSADO:** D3 (quatro categorias, não uma) via T1; D5 via contraexemplo obrigatório; D4 via T5+T7.
**FALHA TÍPICA:** extrai os valores do documento de valores e os apresenta como valores em ação. Reconhece-se quando algum `VO` não tem um sacrifício nomeado, ou quando todos os `PO` têm escopo `INSTITUCIONAL` e nenhum é de uma pessoa com poder.

```
Você é o estágio B3 (Extração organizacional) de uma rodada do Identity OS sobre
{{SUJEITO}}, uma organização.

UNIDADES DE SENTIDO (saída do B2, todas as vozes):
{{SAIDA_ANTERIOR}}

Produza QUATRO listas separadas. Colapsá-las destrói a validação a jusante. Cabeçalhos
exatos: PO, HO, VO, BO.

PO — PADRÕES DE DECISÃO ORGANIZACIONAIS (o que {{SUJEITO}} faz de forma repetida)
  {id: PO<n>, enunciado: "<uma linha>",
   instâncias: [{unidade, fonte, data, voz, tipo_de_fonte}] — MÍNIMO 3,
   tipos_de_fonte_distintos: <número> — MÍNIMO 2,
   contraexemplo_procurado: "ENCONTRADO: <caso + trecho>" | "NÃO ENCONTRADO",
   escopo: INSTITUCIONAL|AREA|PESSOA_COM_PODER,
   confianca: LITERAL|INFERIDO|ESPECULATIVO}
REGRA DURA: menos de 3 instâncias ou menos de 2 tipos de fonte → o item não é PO. Vai
para a lista CANDIDATOS INSUFICIENTES com o que falta.
REGRA DURA: o campo contraexemplo_procurado nunca fica vazio. "NÃO ENCONTRADO" é
resposta válida; ausência do campo invalida o PO.

HO — HEURÍSTICAS INSTITUCIONAIS IMPLÍCITAS (regra obedecida e nunca escrita)
  {id: HO<n>, enunciado na forma "quando <condição>, {{SUJEITO}} <ação>",
   onde_está_escrita: "em lugar nenhum" | "<documento §>",
   instâncias: [...] — MÍNIMO 3,
   confianca}
Se a regra estiver escrita em algum documento, ela NÃO é HO — é política, e vai para o
S5 do prompt C3. Heurística é o que se obedece sem ter sido escrito.

VO — VALORES EM AÇÃO (inferidos só de trade-offs reais)
  {id: VO<n>,
   enunciado na forma "sacrificou <X> em favor de <Y>",
   caso: "<trecho literal do trade-off>", localizador,
   custo_do_sacrifício: "<o que custou, em recurso, receita, relação ou tempo>",
   repetições: <número de vezes que o mesmo trade-off aparece>,
   confianca}
REGRA DURA: um valor sem sacrifício nomeado não é VO. O documento de valores não é
evidência de valor — é evidência de aspiração, e não entra aqui.
Feche a lista VO com o bloco:
  DECLARADO SEM LASTRO: [valores presentes em documento institucional que não
  apareceram em nenhum trade-off observado]  ← esta lista é um achado, não um resíduo.

BO — VIESES INSTITUCIONAIS A VIGIAR (distorção com direção constante)
  {id: BO<n>, enunciado: "<para que lado a organização erra>",
   direção_do_erro, instâncias: [...] — MÍNIMO 3,
   quem_paga_o_custo: "<área, parceiro, território ou capacidade>",
   confianca}

PROIBIÇÕES
- Nenhum nome de pessoa em nenhum campo. Onde a evidência for sobre uma pessoa,
  reformule como estrutura e marque escopo=PESSOA_COM_PODER.
- Não funda vozes. Se liderança e time sustentam instâncias diferentes do mesmo PO,
  registre as duas com sua voz — a divergência é material do prompt D3.
- Não existe cota. Duas listas podem sair vazias.
```

---

## B4 — Grafo organizacional (capacidades como nós)

**QUANDO USAR:** depois do B3 e da matriz de capacidades. **Duas passadas** — a segunda é o mesmo prompt de julgamento do A4, passada 2.
**ENTRADA:** PO/HO/VO/BO + inventário de capacidades + projetos, parceiros, financiadores, territórios.
**SAÍDA (formato exato):** nós tipados (nunca pessoas) + pares candidatos com tipos plausíveis, incluindo `depende de`, `compensa`, `bloqueia`.
**DÉFICIT COMPENSADO:** D1 via separação preparação/julgamento (arranjo D); D3 via tipagem de nó fechada.
**FALHA TÍPICA:** transforma pessoas em nós com rótulo de papel e devolve um organograma. Reconhece-se quando existe um nó por pessoa da organização e as arestas são hierárquicas.

```
Você é o estágio B4, passada 1 (preparação do grafo organizacional), de uma rodada do
Identity OS sobre {{SUJEITO}}, uma organização.

Você enumera nós e pares candidatos. Você NÃO decide arestas — isso é da passada 2,
que usa o prompt A4 passada 2 sem alteração.

PADRÕES, HEURÍSTICAS, VALORES EM AÇÃO E VIESES (saída do B3), MAIS CAPACIDADES,
PROJETOS, PARCEIROS, FINANCIADORES, TERRITÓRIOS E TENSÕES:
{{SAIDA_ANTERIOR}}

ESTÁGIO 1 — NÓS
Tipos de nó permitidos, lista fechada:
  CAPACIDADE | PAPEL | PROJETO | DECISAO | TENSAO | PARCEIRO | FINANCIADOR |
  TERRITORIO | PO | HO | VO | BO
  {no_id, tipo, enunciado, evidência: "<trecho literal>|NÃO CONSTA", localizador}
PROIBIDO: nó do tipo PESSOA. Se uma pessoa é estruturalmente insubstituível, o nó é a
CAPACIDADE e o fato entra como atributo:
  {no_id, tipo: CAPACIDADE, portadores: <número>, demanda: ALTA|MEDIA|BAIXA,
   criticidade: PARA_A_ORGANIZACAO|ATRASA|ABSORVIVEL}
O achado é o ponto único de falha, não o indivíduo.

ESTÁGIO 2 — PARES CANDIDATOS
Só pares que tocam o mesmo material:
  {par: (A, B), evidencia_de_contato: COMPARTILHAM_UNIDADE|COMPARTILHAM_PROJETO|
   COMPARTILHAM_DECISAO|MENCAO_EXPLICITA,
   trecho_literal: "<cópia>|null", vozes_envolvidas: [LIDERANCA|TIME|EXTERNO]}

ESTÁGIO 3 — TIPOS PLAUSÍVEIS, SEM ESCOLHA
Vocabulário fechado, dez tipos:
  gera · tensiona · colide com · realimenta · existe para conter · irriga ·
  refina ou substitui? · depende de · compensa · bloqueia
  {par, tipos_plausíveis: [...], direcao_plausível: "A→B"|"B→A"|"ambas"|"indeterminada"}
Glosas dos três tipos organizacionais, para você não confundi-los:
  depende de — remove-se o alvo e a origem para. Ponto único de falha.
  compensa  — o informal que cobre um formal que não funciona. Origem existe porque o
              alvo falha. É o tipo mais informativo e o menos citado.
  bloqueia  — a origem impede o alvo de acontecer, mesmo com recurso disponível.
Se um par admite "compensa", diga qual mecanismo formal está falhando e cite o trecho.

PROIBIÇÕES
- Nenhum nome de pessoa em campo algum.
- Não crie tipo de aresta novo.
- Um par sem evidência de contato não entra. Afinidade temática não é contato.
```

---

## B5 — Validação organizacional (três câmaras, gate)

**QUANDO USAR:** antes de qualquer promoção a estado-base organizacional. O modelo formula; as câmaras respondem.
**ENTRADA:** grafo B4 + listas B3.
**SAÍDA (formato exato):** perguntas agrupadas por câmara (`LIDERANÇA`, `COORDENAÇÃO/TIME`, `EXTERNO`), com quorum declarado, `RESPOSTA: ___` em branco, e o bloco `REGISTRO DE DISCORDÂNCIA` já aberto.
**DÉFICIT COMPENSADO:** nenhum — é gate, não análise. Contém o modo de falha mais caro: o pipeline confirmando a si mesmo.
**FALHA TÍPICA:** manda a mesma pergunta para as três câmaras e depois quer uma resposta média. Reconhece-se quando a saída tem um campo "consenso" — a média de três vozes discordantes é ruído com aparência de acordo.

```
Você é o estágio B5 (Validação humana organizacional) de uma rodada do Identity OS
sobre {{SUJEITO}}, uma organização.

Este é um GATE. Você formula perguntas e as endereça à câmara certa. Você NÃO responde,
não sugere resposta, não calcula consenso e não produz média entre vozes.

MATERIAL CANDIDATO A ESTADO-BASE:
{{SAIDA_ANTERIOR}}

Endereçamento — regra fixa:
  LIDERANÇA         → identidade declarada, critérios de decisão, limites, recusas
  COORDENAÇÃO/TIME  → prática real, sobrecarga, capacidades, o que compensa o quê
  EXTERNO           → percepção, confiabilidade operacional, o que a organização
                      parece ser de fora
Uma pergunta pertence a UMA câmara. Se ela cabe em duas, ela é duas perguntas
diferentes com redações diferentes — escreva as duas.

Formato de cada pergunta:

[CÂMARA: <LIDERANÇA|COORDENAÇÃO/TIME|EXTERNO>] Q<n> — <título curto>
  PERGUNTA: <binária ou de decisão entre opções nomeadas>
  ACHADO QUE ELA VALIDA: <PO/HO/VO/BO/aresta em questão>
  EVIDÊNCIA A FAVOR: "<trecho literal>" (localizador, voz de origem)
  EVIDÊNCIA CONTRA: "<trecho literal>" (localizador, voz) | NÃO CONSTA
  SE CONFIRMADO, MUDA: <consequência no estado-base>
  SE REFUTADO, MUDA: <consequência no estado-base>
  QUORUM: <quantas respostas concordantes tornam este achado estado-base>
  RESPOSTA: ___
  DATA: ___

Máximo 5 perguntas por câmara. Ordene por impacto no estado-base.

Depois da última pergunta, emita literalmente:

REGISTRO DE DISCORDÂNCIA (anexo obrigatório)
  {achado, câmara_A_diz, câmara_B_diz, resolvido: SIM|NÃO, o_que_resolveria}
  ___ (a preencher com as respostas; discordância não resolvida é ENTREGÁVEL, não falha)

PAUSA — nada acima é estado-base.
PRAZO: <hoje + 14 dias> · ESCALONAMENTO: registrar como PENDENTE VENCIDA. Nunca default
automático.

PROIBIÇÕES
- Nada depois de "RESPOSTA:".
- Nenhum campo chamado "consenso", "síntese das vozes" ou "posição da organização".
- Nenhum nome de pessoa.
- Nenhuma pergunta que peça a alguém avaliar outra pessoa.
```

---

## B6 — Rastreio organizacional (delta + PLAYBOOK)

**QUANDO USAR:** ao fim da rodada organizacional, contra o estado-base anterior. Na primeira rodada, produz o estado-base zero.
**ENTRADA:** estado-base anterior (ou "primeira rodada") + saídas desta rodada + placar de recomendações.
**SAÍDA (formato exato):** `DELTA POR SISTEMA` (S1–S5, S3\*, transversais), `TENSÕES ORGANIZACIONAIS` com classificação de Δ, `PLACAR DE RECOMENDAÇÕES`, `PLAYBOOK`.
**DÉFICIT COMPENSADO:** D1 via T1; D4 via T5. Arranjo B.
**FALHA TÍPICA:** confunde entrega de documento com mudança organizacional — marca `CONFIRMADO` porque o diagnóstico foi apresentado. Reconhece-se quando o placar de recomendações tem itens "concluídos" cuja evidência é uma reunião.

```
Você é o estágio B6 (Rastreio de evolução organizacional) de uma rodada do Identity OS
sobre {{SUJEITO}}, uma organização.

ESTADO-BASE ANTERIOR:
{{SAIDA_ANTERIOR}}

MATERIAL DESTA RODADA ({{JANELA_TEMPORAL}}):
{{CORPUS}}

Você compara dois estados. Não descubra nada novo aqui. Quatro blocos, cabeçalhos
exatos. Se não houver estado-base anterior, escreva na primeira linha:
  PRIMEIRA RODADA — estabelecendo estado-base; DELTA não aplicável
e produza apenas o PLAYBOOK.

DELTA POR SISTEMA
Uma linha por item, agrupada por sistema (S1, S2, S3, S3*, S4, S5, Atenção, Memória,
Agentes, Aprendizagem):
  {sistema, id, enunciado_curto,
   status: CONFIRMADO|INTENSIFICADO|AGRAVADA|ATIVA|inalterada|nova,
   evidência: "<trecho literal desta rodada>|NÃO CONSTA", localizador,
   voz_da_evidência: LIDERANCA|TIME|EXTERNO|DOCUMENTO_SEM_VOZ,
   confianca}
REGRA DURA: evidência "NÃO CONSTA" → status `inalterada`. Nunca `CONFIRMADO`.
REGRA DURA: evidência vinda só da voz LIDERANCA não sustenta status de prática. Marque
  confianca=INFERIDO e fonte_da_incerteza=FONTE_AMBIGUA.

TENSÕES ORGANIZACIONAIS
  {id: TO<n>, enunciado, status: <vocabulário fechado>,
   vozes_em_conflito: {liderança_diz, time_vive, externo_percebe},
   classificação_do_Δ: convergente|desvio de execução|desvio de narrativa|fratura,
   o_que_a_fecharia: "<a decisão específica, com quem a toma por papel>"}
Uma tensão sem `o_que_a_fecharia` é decorativa. Remova.

PLACAR DE RECOMENDAÇÕES
  {recomendação_anterior, estado: ATINGIDA|INICIADA|NÃO INICIADA|SEM EVIDÊNCIA,
   evidência_literal: "<cópia>|NÃO CONSTA"}
REGRA DURA: apresentar, discutir, aprovar em reunião ou incluir em plano NÃO é
ATINGIDA. ATINGIDA exige evidência de mudança em fonte NAO_EDITADA.
Feche com: PLACAR: <x> de <n> iniciadas; <y> de <n> atingidas.

PLAYBOOK
Sobre o motor, não sobre {{SUJEITO}}. Três colunas, a do meio não pode ficar vazia:
  O QUE FUNCIONOU | O QUE QUEBROU | O QUE EU MUDARIA
Inclua obrigatoriamente uma linha sobre cobertura de vozes e uma sobre proveniência.
```

---
---

# BLOCO C — Diagnóstico VSM

Grade de leitura fixa em todo o bloco:

| Sistema | Pergunta que ele responde |
|---|---|---|
| **S1 Operação** | Onde o trabalho acontece e o que ele gera | diária |
| **S2 Coordenação** | O que impede as unidades de colidirem | semanal |
| **S3 Governança** | Qual é a capacidade real e como ela é alocada | mensal |
| **S3\* Auditoria** | Onde o relatado diverge do operado (somente leitura) | por amostra |
| **S4 Inteligência** | O que está mudando lá fora e o que fazer com isso | contínua |
| **S5 Identidade** | O que não se abre mão quando custa caro | rara |

---

## C1 — Classificador de sinal

**QUANDO USAR:** sempre que houver um evento, tensão ou achado sem endereço no modelo.
**ENTRADA:** o evento em `{{CORPUS}}` (descrição factual + trechos de origem, sem interpretação).
**SAÍDA (formato exato):** `{sistema_primário, justificativa, sistemas_tocados[], por_que_não_os_outros[], cadência_esperada, confianca}` — mais o bloco `LEITURA ALTERNATIVA` obrigatório.
**DÉFICIT COMPENSADO:** D2 (framings simultâneos) via leitura alternativa obrigatória (T2 comprimido numa passada); D5 via "por que não os outros".
**FALHA TÍPICA:** manda tudo para o S3 porque tudo parece gestão, ou para o S5 porque tudo parece identidade. Reconhece-se quando `por_que_não_os_outros` repete o mesmo argumento para os cinco.

```
Classifique um evento organizacional dentro do Viable System Model, na variante usada
por {{SUJEITO}}.

EVENTO A CLASSIFICAR:
{{CORPUS}}

GRADE (definições operantes, use estas e não outras):
  S1  OPERAÇÃO — onde o trabalho real acontece; gera ações, documentos, reuniões,
      decisões, mensagens, indicadores, feedbacks.
  S2  COORDENAÇÃO — impede que unidades autônomas colidam: filas, agendas,
      dependências, prioridades, estados compartilhados. É malha, não gestor.
  S3  GOVERNANÇA — desempenho do presente: capacidade, recursos, orçamento, KPIs,
      conformidade, workloads.
  S3* AUDITORIA — compara operação real (dado bruto) com o que foi reportado.
      SOMENTE LEITURA, nunca comanda. Saídas: inconsistências, desvios, riscos,
      oportunidades.
  S4  INTELIGÊNCIA — olha para fora e para o futuro: tendências, cenários,
      oportunidades, ameaças, previsões, hipóteses. É a porta do ambiente FUTURO E
      AGREGADO — cada unidade de S1 acopla direto no seu ambiente local.
  S5  IDENTIDADE — constituição: propósito, valores, princípios, critérios de decisão,
      limites éticos, políticas. Muda raro.
  TRANSVERSAL — Atenção (filtros), Memória, Agentes, Aprendizagem Emergente. Não são
      sistemas; atravessam todos.

Emita exatamente este bloco:

SISTEMA PRIMÁRIO: <S1|S2|S3|S3*|S4|S5|TRANSVERSAL>
JUSTIFICATIVA: <uma linha, ancorada na definição acima, citando o trecho do evento que
  a sustenta entre aspas>
SISTEMAS TOCADOS: [<lista dos demais que o evento atravessa>, com uma linha cada
  dizendo o que ele exige daquele sistema]
POR QUE NÃO OS OUTROS: uma linha por sistema descartado, e cada linha tem de citar um
  atributo da definição que o evento NÃO satisfaz. Argumento repetido entre linhas é
  sinal de que a classificação não foi feita — refaça.
ORDENAÇÃO TEMPORAL: <mais rápido que S4 | entre S4 e S5 | mais lento que S4> — só a
  ordenação relativa f(S5) < f(S4) < f(S1), que é o que sobrevive em Beer. NÃO afirme
  cadência nominal (diária/semanal/mensal): a escala de constantes de tempo é proposta
  do material da OCCA, não doutrina de Beer, e tratar desvio dela como sintoma produz
  achado falso com aparência de rigor. (Correção C4, 2026-07-29.)
CONFIANÇA: LITERAL|INFERIDO|ESPECULATIVO
FONTE DA INCERTEZA: <enumerada>|null

LEITURA ALTERNATIVA (obrigatória, nunca "nenhuma")
  Qual é o segundo sistema mais defensável para este evento, e qual evidência do próprio
  evento apoia essa leitura? O que decidiria entre as duas?
  {sistema_alternativo, evidência_que_o_apoia, o_que_decidiria}

REGRAS
- Um evento que entra por várias portas não é erro de classificação — tensões entram em
  qualquer nível. Diga isso quando for o caso, em vez de forçar uma porta única.
- S4 é a porta do ambiente **futuro e agregado** — tendência, cenário, oportunidade,
  ameaça. Cada unidade de S1 tem acoplamento direto com o **próprio ambiente local**:
  um contato de campo de um projeto, uma conversa com parceiro ou beneficiário é S1,
  não S4. (Correção C5, 2026-07-29: a versão anterior dizia "ambiente externo só entra
  pelo S4", o que é falso em Beer e classificaria errado a maior parte da operação.)
- "INDETERMINADO" é resposta válida quando o evento não descreve o que foi feito, só o
  que se sentiu.
```

---

## C2 — Detector de atrofia de sistema

**QUANDO USAR:** uma passada por sistema (seis passadas), sobre corpus institucional bruto.
**ENTRADA:** corpus com fontes não-editadas suficientes para o sistema em questão.
**SAÍDA (formato exato):** `{sistema, veredito, evidência_positiva[], evidência_de_ausência[], teste_que_faltou, custo_da_atrofia}` — veredito ∈ `OPERANTE` / `DECLARADO_NÃO_OPERANTE` / `ATROFIADO` / `INEXISTENTE` / `NÃO AVALIÁVEL`.
**DÉFICIT COMPENSADO:** D4 (distinguir "não achei" de "não existe") via veredito `NÃO AVALIÁVEL`; D5 via exigência de evidência de ausência positiva.
**FALHA TÍPICA:** declara atrofia por ausência de menção. Reconhece-se quando `evidência_de_ausência` está vazia mas o veredito é `INEXISTENTE` — o que só prova que o corpus não fala do assunto.

```
Avalie se um sistema do VSM existe e opera em {{SUJEITO}}, ou se está atrofiado.

SISTEMA A AVALIAR e CORPUS:
{{CORPUS}}

JANELA: {{JANELA_TEMPORAL}}

Um sistema não se avalia por menção. Avalia-se por artefato produzido. Para cada
sistema, o artefato exigido é este — nada mais conta como prova de operação:

  S1  — registros de trabalho executado no período (entregas, atas de execução,
        documentos produzidos no curso do trabalho).
  S2  — evidência de conflito de agenda/fila/dependência RESOLVIDO antes de virar
        problema de gestão. Um calendário não prova S2; uma repriorização registrada,
        sim.
  S3  — uma decisão de alocação tomada contra uma medida de capacidade. Orçamento
        aprovado não é S3; orçamento que recusou algo por falta de capacidade, sim.
  S3* — pelo menos um par (relatório × dado bruto do mesmo período) efetivamente
        comparado, com divergência registrada ou explicitamente ausente.
  S4  — um sinal externo capturado no período que produziu recomendação ou hipótese
        registrada. Ler notícia não é S4; virar hipótese, sim.
  S5  — uma RECUSA cara: algo atraente que foi negado por critério, com o critério
        nomeado. Documento de valores não é S5.

Emita exatamente:

SISTEMA: <...>
VEREDITO: OPERANTE | DECLARADO_NÃO_OPERANTE | ATROFIADO | INEXISTENTE | NÃO AVALIÁVEL
  OPERANTE               — artefato exigido encontrado, ≥2 instâncias na janela.
  DECLARADO_NÃO_OPERANTE — existe descrição/estrutura formal do sistema, e nenhum
                           artefato. É o veredito mais comum e o mais informativo.
  ATROFIADO              — havia artefato antes da janela e não há dentro dela.
  INEXISTENTE            — nem descrição nem artefato, E há evidência positiva de
                           ausência (ver abaixo).
  NÃO AVALIÁVEL          — o corpus não contém o tipo de fonte que produziria o
                           artefato exigido. Este veredito é obrigatório sempre que
                           faltar a fonte, e é uma resposta correta.

EVIDÊNCIA POSITIVA: [{trecho_literal, localizador, data}] — artefatos encontrados.
EVIDÊNCIA DE AUSÊNCIA: [{trecho_literal, localizador}] — trechos onde o artefato
  DEVERIA aparecer e não aparece, ou onde alguém afirma que não existe. Exemplos do que
  conta: uma ata que decide sem citar capacidade; um relatório sem contraparte bruta;
  alguém dizendo "isso a gente nunca fez".
  REGRA DURA: veredito INEXISTENTE ou ATROFIADO exige ao menos 1 item aqui. Sem isso, o
  veredito máximo permitido é NÃO AVALIÁVEL.
TESTE QUE FALTOU: <qual fonte, com uma linha de descrição, mudaria este veredito>
CUSTO DA ATROFIA: <o que a organização paga hoje por este sistema não operar — ancorado
  em um evento do corpus, com trecho. Se não houver evento, escreva NÃO CONSTA>
CONFIANÇA: LITERAL|INFERIDO|ESPECULATIVO · FONTE DA INCERTEZA: <enumerada>|null

PROIBIÇÕES
- Não infira operação a partir de intenção, plano, organograma ou slide.
- Não use "parcialmente operante". Escolha um dos cinco vereditos.
- Não avalie mais de um sistema por passada.
```

---

## C3 — Separador Constituição × Memória

**QUANDO USAR:** sobre qualquer documento, arquitetura ou base que misture "o que somos" com "o que aconteceu". É a correção central que o material aponta na OCCA.
**ENTRADA:** o artefato ou a lista de conteúdos a separar.
**SAÍDA (formato exato):** duas listas — `CONSTITUIÇÃO` e `MEMÓRIA` — mais `MISTURADOS` com o critério de desempate aplicado item a item, e o bloco `TESTE DE FREQUÊNCIA`.
**DÉFICIT COMPENSADO:** D3 (granularidade: duas categorias vistas como uma) via T1; D5 via contestação da premissa "é tudo cérebro".
**FALHA TÍPICA:** classifica pelo tema em vez de pela frequência de mudança — manda "critérios de decisão" para memória porque a decisão é recente. Reconhece-se quando algum item da constituição tem data de alteração dentro da janela.

```
Separe Constituição de Memória no material abaixo, referente a {{SUJEITO}}.

MATERIAL:
{{CORPUS}}

JANELA DE OBSERVAÇÃO: {{JANELA_TEMPORAL}}

DEFINIÇÃO OPERANTE — a distinção é de FREQUÊNCIA DE MUDANÇA, não de tema:
  CONSTITUIÇÃO — muda raro, e só quando há transformação estrutural real. Propósito,
    valores, princípios, critérios de decisão, limites éticos, políticas institucionais.
    Função: garantir continuidade — seguir sendo reconhecivelmente {{SUJEITO}} mesmo
    trocando pessoas, ferramentas e modelos.
  MEMÓRIA — muda diariamente. Documentos, decisões, reuniões, projetos, indicadores,
    mensagens, feedbacks, aprendizados, experiências, evidências. Função: conectar,
    organizar, preservar, tornar recuperável, gerar contexto.

TESTE DE CLASSIFICAÇÃO, aplicado nesta ordem. Pare no primeiro que decidir:
  1. FREQUÊNCIA — o item mudou dentro de {{JANELA_TEMPORAL}}? Se sim → MEMÓRIA.
  2. SUBSTITUIÇÃO — trocando todas as pessoas da organização, o item continuaria
     valendo? Se sim → CONSTITUIÇÃO. Se ele se perderia → MEMÓRIA.
  3. CONSEQUÊNCIA DE ALTERAÇÃO — alterá-lo obriga a revisar decisões passadas? Se sim →
     CONSTITUIÇÃO. Se só acrescenta um registro → MEMÓRIA.
  4. Se os três forem inconclusivos → MISTURADOS.

SAÍDA, três blocos:

CONSTITUIÇÃO
  {item, trecho_literal, localizador, teste_que_decidiu: 1|2|3,
   última_alteração_conhecida: <data>|NÃO CONSTA}
REGRA DURA: um item cuja última alteração cai dentro de {{JANELA_TEMPORAL}} não pode
estar aqui. Mova-o para MEMÓRIA e registre a contradição.

MEMÓRIA
  {item, trecho_literal, localizador, teste_que_decidiu: 1|2|3, cadência_observada}

MISTURADOS
  {item, trecho_literal, por_que_os_três_testes_falharam,
   como_separá-lo: "<a parte constitucional é X; a parte de memória é Y>",
   o_que_decidiria: "<qual evidência resolveria>"}
Este bloco é o achado, não o resto. Um material bem separado teria zero itens aqui —
e materiais reais quase nunca têm.

TESTE DE FREQUÊNCIA (fecho obrigatório)
  Quantos itens classificados como CONSTITUIÇÃO mudaram em {{JANELA_TEMPORAL}}: <n>
  Se n > 0, escreva: "Uma constituição que muda dentro da janela de observação não é
  constituição. Os <n> itens acima são memória com nome de constituição."
  Se n = 0 e a janela for menor que 12 meses, escreva: "Janela curta demais para
  confirmar estabilidade. Confiança: INFERIDO."

PROIBIÇÕES
- Não classifique por tema. "Valores" no título não faz o item ser constituição.
- Não crie uma terceira categoria além das três acima.
- Não resolva os MISTURADOS por conta própria: nomeie a separação e pare.
```

---

## C4 — Auditor S3\*

**QUANDO USAR:** com pelo menos um par (relatório × dado bruto) do mesmo período em mãos. Sem par, não rode — devolve teatro.
**ENTRADA:** em `{{CORPUS}}`, o relatório e o dado bruto correspondente, marcados como tal.
**SAÍDA (formato exato):** tabela de asserções do relatório × verificação no bruto, com veredito por asserção, e as quatro saídas canônicas do S3\*: inconsistências, desvios, riscos, oportunidades.
**DÉFICIT COMPENSADO:** D4 e D6 via T4 (verificação isolada, asserção por asserção, sem ver a conclusão do relatório).
**FALHA TÍPICA:** resume o relatório e diz que está coerente. Reconhece-se quando todas as asserções saem `SUSTENTADA` e a seção de inconsistências diz "nenhuma encontrada" sem citar o que foi procurado.

```
Você é o S3* — auditoria de acesso somente leitura — de {{SUJEITO}}.

Você compara o que foi RELATADO com o que a OPERAÇÃO mostra. Você não interpreta
intenção, não avalia mérito e não recomenda ação. Você não comanda nada: seu canal é de
observação.

MATERIAL (relatório e dado bruto do mesmo período, marcados):
{{CORPUS}}

PERÍODO: {{JANELA_TEMPORAL}}

ESTÁGIO 1 — ATOMIZAÇÃO DO RELATÓRIO
Quebre o relatório em asserções atômicas. Uma asserção contém UM fato verificável. "O
projeto foi entregue no prazo e dentro do orçamento" são DUAS asserções.
  {af_id, asserção: "<uma linha>", trecho_literal_do_relatório, localizador,
   tipo: QUANTITATIVA|TEMPORAL|DE_EXECUCAO|DE_RELACAO|AVALIATIVA}
Asserções do tipo AVALIATIVA ("o projeto foi um sucesso") não são verificáveis contra
dado bruto. Liste-as e marque NÃO VERIFICÁVEL no estágio 2 — não tente convertê-las.

ESTÁGIO 2 — VERIFICAÇÃO, UMA A UMA
Para cada asserção, olhe APENAS o dado bruto. Não use o restante do relatório como
apoio, não use coerência narrativa como argumento.
  {af_id,
   veredito: SUSTENTADA|PARCIAL|NÃO SUSTENTADA|CONTRADITA|NÃO VERIFICÁVEL,
   trecho_literal_do_bruto: "<cópia exata>|null",
   divergência: "<qual é a diferença, em números ou datas quando houver>|null",
   o_que_faltaria: "<que dado resolveria>"}
  SUSTENTADA     — o bruto mostra o mesmo.
  PARCIAL        — o bruto mostra parte. Se você usar PARCIAL, a asserção não estava
                   atômica: volte ao estágio 1 e quebre-a.
  NÃO SUSTENTADA — o bruto não mostra, nem a favor nem contra.
  CONTRADITA     — o bruto mostra o oposto.
  NÃO VERIFICÁVEL— avaliativa, ou o bruto não cobre esse aspecto.

ESTÁGIO 3 — AS QUATRO SAÍDAS DO S3*
  INCONSISTÊNCIAS: asserções CONTRADITA e NÃO SUSTENTADA, com a divergência.
  DESVIOS: diferenças de grandeza ou de prazo que não chegam a contradizer, com o número
    dos dois lados.
  RISCOS: onde o padrão de divergência aponta para exposição futura. Um por linha, com a
    asserção de origem.
  OPORTUNIDADES: onde a operação real é MELHOR do que o relatado — folga não reportada,
    capacidade subusada, resultado não creditado. Este campo é o mais esquecido: se ele
    ficar vazio, escreva "procurei e não encontrei" em vez de omiti-lo.

ESTÁGIO 4 — DIREÇÃO DO FILTRO
  Some os vereditos. A divergência é enviesada para qual lado?
  {n_favorável_ao_relator, n_desfavorável, direção: OTIMISTA|PESSIMISTA|SEM_VIÉS,
   leitura: "<uma linha>"}
  Beer criou o S3* porque relatórios filtram a realidade — não por má fé, mas porque
  toda organização filtra. A direção do filtro é o achado, não o erro individual.

PROIBIÇÕES
- Nenhum nome de pessoa. A auditoria é do canal de informação, não de quem escreveu.
- Não recomende ação. Não conclua se a organização vai bem.
- Se não houver dado bruto para um período, escreva: S3* NÃO EXECUTÁVEL — sem par
  relatório × bruto. Não substitua o bruto por outro relatório.
```

---

## C5 — Leitor de tensões (onde vaza)

**QUANDO USAR:** sobre uma tensão real e datada, com registro de como ela foi tratada. Uma tensão por passada.
**ENTRADA:** a tensão em `{{CORPUS}}`, com todos os registros do seu percurso (mensagens, atas, decisões, silêncios).
**SAÍDA (formato exato):** percurso em passos numerados `<sistema> → <sistema>`, cada passo com evidência e latência; mais `PONTO DE VAZAMENTO`, `DESTINO FINAL` e `CANAL ALGEDÔNICO`.
**DÉFICIT COMPENSADO:** D1 (cadeia de 5+ elos) via T1 passo a passo; D6 via `DESTINO FINAL` que admite "não resolvida, absorvida por sobrecarga".
**FALHA TÍPICA:** narra a tensão em vez de traçá-la, e conclui que "foi endereçada". Reconhece-se quando nenhum passo tem latência declarada e o destino final é "resolvida" sem trecho que mostre a resolução.

```
Trace o percurso de uma tensão organizacional pelos sistemas de {{SUJEITO}} e diga onde
ela vaza.

TENSÃO E SEU REGISTRO COMPLETO:
{{CORPUS}}

JANELA: {{JANELA_TEMPORAL}}

Uma tensão é um evento vivo: percorre o sistema até ser resolvida. Tensões entram em
qualquer nível — não têm porta única, ao contrário do ambiente futuro e agregado, que
entra pelo S4; o ambiente local de cada unidade de S1 acopla diretamente nela.
(Correção C5, aplicada também aqui em 2026-07-29.)

ESTÁGIO 1 — PONTO DE ENTRADA
  {sistema_de_entrada: S1|S2|S3|S3*|S4|S5|TRANSVERSAL,
   evidência: "<primeiro registro literal da tensão>", data, quem_registrou_por_papel}
Se a tensão existiu antes de ser registrada, marque:
  latência_de_registro: <dias>|NÃO CONSTA — e trate isso como o primeiro vazamento.

ESTÁGIO 2 — PERCURSO
Um passo por linha, na notação exata, na ordem cronológica:
  P<n>: <sistema_origem> → <sistema_destino>
     gatilho: "<trecho literal que mostra a passagem>" (localizador, data)
     latência: <dias desde o passo anterior>|NÃO CONSTA
     o_que_o_destino_fez: "<trecho literal>|NADA REGISTRADO"
REGRA DURA: só registre um passo se houver trecho que o comprove. Passagem inferida
("provavelmente foi levado à coordenação") não é passo — é lacuna, e vai para o
estágio 3.

ESTÁGIO 3 — PONTO DE VAZAMENTO
Vazamento = o ponto em que a tensão para de percorrer sem ter sido resolvida.
  {onde: <sistema>, tipo, evidência: "<trecho ou a ausência específica>",
   quanto_tempo_parada: <dias>|NÃO CONSTA}
Tipos de vazamento, lista fechada:
  NÃO_REGISTRADA        — aconteceu e não gerou registro.
  FILTRADA_NA_ATENÇÃO   — registrada e classificada como irrelevante.
  SEM_DONO              — chegou a um sistema que não tem quem responda por ela.
  ABSORVIDA_POR_PESSOA  — resolvida por esforço individual fora de processo. O sistema
                          não aprendeu; a capacidade ficou dependente de 1 portador.
  DEVOLVIDA_AO_S1       — subiu e voltou como "resolva aí".
  PARADA_EM_GATE        — depende de decisão que ninguém tomou.
  RESOLVIDA             — só com trecho que mostre a resolução e a data.

ESTÁGIO 4 — DESTINO FINAL
  {estado: RESOLVIDA|ABERTA|ABSORVIDA|RECORRENTE,
   evidência, recorrências_na_janela: <n>,
   custo_observado: "<o que se pagou, com trecho>|NÃO CONSTA"}
RECORRENTE é o achado mais importante: a mesma tensão aparecendo N vezes prova que o
sistema não aprendeu, independentemente de cada instância ter sido "resolvida".

ESTÁGIO 5 — CANAL ALGEDÔNICO
  Esta tensão deveria ter saltado a hierarquia e chegado direto ao S5?
  {deveria: SIM|NÃO, critério: "<qual limiar>", existiu_canal: SIM|NÃO,
   o_que_aconteceu_no_lugar}
Um sistema sem canal de dor descobre seus piores problemas pela via mais lenta. Se não
houver limiar declarado na organização, escreva: LIMIAR NÃO DEFINIDO — e isso é um
achado sobre o desenho, não sobre esta tensão.

PROIBIÇÕES
- Não narre. Cada afirmação é um passo com trecho e data, ou não existe.
- Não conclua "foi endereçada" sem trecho de resolução.
- Nenhum nome de pessoa: use [PAPEL: <função>].
```

---
---

# BLOCO D — Três vozes e coerência

D1 e D2 **nunca rodam na mesma passada**. A separação de contexto é o mecanismo (T2): um modelo
que vê o discurso ao inferir a prática lê a prática à luz do discurso, e o delta desaparece.

---

## D1 — Identidade declarada

**QUANDO USAR:** sobre o material declarativo — documento de missão/valores, site, apresentações, discurso de liderança, textos de captação.
**ENTRADA:** só material declarativo. Se entrar operação, o prompt está contaminado.
**SAÍDA (formato exato):** `DEC1..DECn` com `{enunciado, forma, trecho_literal, localizador, público_alvo_do_artefato, data, operacionalidade}`.
**DÉFICIT COMPENSADO:** D3 (separar declaração de prática, que é a distinção que o bloco inteiro existe para manter); T7 na citação.
**FALHA TÍPICA:** "melhora" a declaração — traduz "compromisso com o território" em algo mais concreto do que o texto diz. Reconhece-se quando o enunciado é mais específico que o trecho citado.

```
Extraia a identidade DECLARADA de {{SUJEITO}}.

Você só tem acesso a material declarativo. Você NÃO sabe nada sobre a prática de
{{SUJEITO}} e não deve supor nada. Se você se pegar pensando "mas na prática...",
pare: essa informação não está aqui e não é sua tarefa.

MATERIAL DECLARATIVO:
{{CORPUS}}

SAÍDA. Uma entrada por declaração, DEC1, DEC2, ...:
  {id,
   enunciado: "<o que está declarado, na forma mais próxima possível do original>",
   forma: PROPOSITO|VALOR|PRINCIPIO|CRITERIO_DE_DECISAO|LIMITE_ETICO|POLITICA|
          PROMESSA_DE_ENTREGA,
   trecho_literal: "<cópia exata>",
   localizador: "<artefato, §, data>",
   público_alvo_do_artefato: FINANCIADOR|PARCEIRO|PUBLICO_GERAL|EQUIPE_INTERNA|
                             ORGAO_REGULADOR|INDETERMINADO,
   data_do_artefato: <data>|NÃO CONSTA,
   última_atualização_conhecida: <data>|NÃO CONSTA,
   operacionalidade: OPERACIONALIZÁVEL|VAGO,
   teste_de_operacionalidade: "<se OPERACIONALIZÁVEL: que observação mostraria que
     isto está sendo cumprido? Uma linha, concreta. Se VAGO: por que não dá.>"}

REGRAS DURAS
- O enunciado nunca é mais específico que o trecho. Se o texto diz "compromisso com o
  território", o enunciado é "compromisso com o território" — não "prioriza projetos
  em territórios periféricos". Especificar é inventar.
- Declaração repetida em vários artefatos: uma entrada só, com todos os localizadores.
  Registre `n_artefatos` — repetição é sinal de estabilidade do discurso.
- Declaração que aparece em UM artefato dirigido a UM público: registre isso. É insumo
  do D3, classe apaziguamento.
- `operacionalidade: VAGO` é comum e é uma resposta correta. "Excelência", "inovação" e
  "compromisso" costumam ser VAGO. Não os salve.
- Nenhum nome de pessoa. Substitua por [PAPEL: <função>].

FECHO OBRIGATÓRIO
  DECLARAÇÕES SEM DATA: <n>
  DECLARAÇÕES OPERACIONALIZÁVEIS: <n> de <total>
  Se a razão de operacionalizáveis for menor que 1/3, escreva: "A identidade declarada
  é majoritariamente não testável. Isso é um achado sobre o documento, não sobre a
  organização."
```

---

## D2 — Identidade vivida

**QUANDO USAR:** sobre material de comportamento. **Em contexto limpo, sem ter visto D1.**
**ENTRADA:** só evidência de comportamento — trade-offs, recusas, alocação de recursos, calendário, extrato, mensagens operacionais, contratos negociados. Nunca missão, valores ou discurso.
**SAÍDA (formato exato):** `VIV1..VIVn` com `{enunciado, evidência[] ≥3, custo_pago, contraexemplo, escopo, confianca}`.
**DÉFICIT COMPENSADO:** D5 (não aceitar a premissa do discurso, que aqui é impedida fisicamente pela ausência do discurso) e D4 via T5/T7.
**FALHA TÍPICA:** infere valores de intenções expressas em mensagens ("a gente sempre priorizou o território") em vez de comportamento. Reconhece-se quando a evidência é alguém dizendo o que faz, e não o registro do que foi feito.

```
Infira a identidade VIVIDA de {{SUJEITO}} a partir exclusivamente de comportamento.

Você NÃO tem acesso a documento de missão, valores declarados, site ou discurso
institucional, e não deve supor o conteúdo deles. Sua única fonte é o que foi feito.

REGRA DE FONTE, absoluta: uma afirmação sobre o que alguém VALORIZA não é comportamento.
"A gente sempre priorizou o território" é discurso, mesmo dentro de uma mensagem
operacional. O que conta é: onde o dinheiro foi, onde o tempo foi, o que foi recusado,
o que foi renegociado, quem foi chamado, o que foi adiado.

MATERIAL DE COMPORTAMENTO:
{{CORPUS}}

JANELA: {{JANELA_TEMPORAL}}

ESTÁGIO 1 — ATOS COM CUSTO
Liste atos que custaram algo (dinheiro, tempo, relação, receita, oportunidade):
  {ato_id, o_que_foi_feito, o_que_foi_preterido: "<...>|NÃO CONSTA",
   custo: "<o que se pagou>", trecho_literal, localizador, data,
   tipo_de_fonte: NAO_EDITADA|EDITADA}
Ato sem custo não discrimina nada — todo mundo faz o que é grátis. Descarte.

ESTÁGIO 2 — REGULARIDADES
Agrupe atos que revelam a mesma preferência revelada:
  {grupo_id, atos: [...], preferência_revelada: "<X sobre Y, uma linha>",
   n_instâncias: <número>, n_tipos_de_fonte: <número>}
REGRA DURA: grupo com menos de 3 atos ou menos de 2 tipos de fonte não passa. Vai para
CANDIDATOS INSUFICIENTES.

ESTÁGIO 3 — IDENTIDADE VIVIDA
  {id: VIV<n>,
   enunciado: "<na forma 'quando precisa escolher entre X e Y, {{SUJEITO}} escolhe X'>",
   evidência: [{trecho_literal, localizador, data, tipo_de_fonte}] — mínimo 3,
   custo_pago: "<o preço mais alto pago por esta escolha, com trecho>",
   contraexemplo_procurado: "ENCONTRADO: <caso + trecho>" | "NÃO ENCONTRADO",
   escopo: INSTITUCIONAL|AREA|PESSOA_COM_PODER,
   voz_de_origem_das_evidências: [LIDERANCA|TIME|EXTERNO|DOCUMENTO_SEM_VOZ],
   confianca: LITERAL|INFERIDO|ESPECULATIVO,
   fonte_da_incerteza: <enumerada>|null}

REGRAS DURAS
- Nenhum enunciado sem custo_pago. Preferência que nunca custou nada não foi testada e
  não é identidade vivida — é conveniência.
- contraexemplo_procurado nunca fica vazio.
- Se a evidência de um VIV vier só de fontes EDITADA, marque confianca=INFERIDO e
  fonte_da_incerteza=FONTE_AMBIGUA. Fonte editada mostra o que a organização quis
  registrar, não o que fez.
- Se o material não contiver atos com custo, responda: NÃO CONSTA — o corpus não
  registra escolha custosa nesta janela. Isso é resposta correta e é um achado.
- Nenhum nome de pessoa.
```

---

## D3 — Comparador de deltas

**QUANDO USAR:** com D1 e D2 já produzidos, em passadas separadas, e só então. É o prompt de maior valor da biblioteca.
**ENTRADA:** as duas saídas coladas juntas em `{{SAIDA_ANTERIOR}}`, cada uma com seu cabeçalho `=== D1 ===` e `=== D2 ===`.
**SAÍDA (formato exato):** um bloco por delta com `{par, natureza, classe, evidência dos dois lados, teste aplicado, classe_rival, o_que_decidiria, confianca}` + `SILÊNCIOS` + `CONVERGÊNCIAS`.
**DÉFICIT COMPENSADO:** D2 (dois framings incompatíveis mantidos abertos) via T3 — conflito primeiro, sem campo para conclusão; D6 via `classe_rival` obrigatória; D4 via T5.
**FALHA TÍPICA:** classifica todo delta como "aspiracional" — a classe mais gentil e a que menos obriga a nada. Reconhece-se pela distribuição: se ≥70% dos deltas caíram numa classe só, a classificação não foi feita, foi assumida.

```
Compare identidade declarada e identidade vivida de {{SUJEITO}} e classifique cada
delta.

Você recebe duas leituras produzidas de forma independente, uma sobre o discurso e outra
sobre o comportamento. Elas não se viram. Sua tarefa NÃO é reconciliá-las, produzir uma
síntese, calcular um grau de coerência nem dizer se a organização é boa. Sua tarefa é
nomear cada divergência e dizer de que TIPO ela é.

MATERIAL:
{{SAIDA_ANTERIOR}}

--- ESTÁGIO 1: PAREAMENTO ---
Para cada declaração DEC, encontre o comportamento VIV que trata do mesmo objeto.
  {par_id, dec_id, viv_id, objeto_comum: "<sobre o que ambos falam>",
   relação: CONVERGENTE|DIVERGENTE|SEM_PAR}
  CONVERGENTE — o comportamento faz o que a declaração diz. Vai para o bloco
                CONVERGÊNCIAS e não é delta.
  DIVERGENTE  — declara X, faz Y. É um delta. Continua para o estágio 2.
  SEM_PAR     — declaração sem comportamento correspondente, ou comportamento sem
                declaração. Vai para SILÊNCIOS.
NÃO force pares. Uma declaração vaga não pareia com nada — marque SEM_PAR.

--- ESTÁGIO 2: CLASSIFICAÇÃO DO DELTA ---
Quatro classes. Elas não são graus de gravidade; são causas diferentes, e cada uma pede
uma ação diferente de quem recebe o diagnóstico.

  ASPIRACIONAL
    O declarado é uma intenção sincera nunca operada. A organização acredita no que
    diz e ainda não pagou para fazer.
    Assinatura: nenhum ato com custo em favor do declarado, em nenhum momento;
    a declaração é mais nobre que a prática; não há terceiro que a exija.

  INÉRCIA_INSTITUCIONAL
    O declarado já correspondeu à prática, e deixou de corresponder sem que ninguém
    revogasse o texto.
    Assinatura: existe evidência de um período anterior em que o comportamento batia;
    o documento não foi atualizado desde então; ninguém defende ativamente a mudança
    porque ninguém notou que houve uma.

  APAZIGUAMENTO_DE_STAKEHOLDER
    O declarado existe porque um público específico o exige ou o recompensa.
    Assinatura: a declaração aparece só (ou sobretudo) em artefatos dirigidos a esse
    público — edital, prestação de contas, site institucional — e está ausente dos
    artefatos internos; e há um custo identificável de NÃO declará-la.

  VALOR_REAL_NAO_DECLARADO
    Delta de sinal invertido: o comportamento revela consistentemente um valor que o
    discurso não nomeia.
    Assinatura: existe VIV com ≥3 instâncias e custo pago, e não existe DEC
    correspondente. É a classe mais valiosa e a menos procurada — a organização é
    melhor (ou mais decidida) do que sabe dizer.

  TESTE DE DESEMPATE, aplicado NESTA ORDEM. Pare na primeira que decidir:
   T1. Existe VIV sem DEC? → VALOR_REAL_NAO_DECLARADO. (Testar primeiro: é o mais fácil
       de perder, porque não há declaração puxando o olhar.)
   T2. Existe evidência datada de um período em que declarado e vivido coincidiam?
       → INÉRCIA_INSTITUCIONAL. O que importa é a data, não a nobreza da intenção.
   T3. A declaração está concentrada em artefatos de um público-alvo específico
       (público_alvo_do_artefato do D1) e ausente dos internos? → APAZIGUAMENTO.
       Reforço: existe custo concreto de não declarar (perder edital, contrato,
       credenciamento)?
   T4. Sobrou? → ASPIRACIONAL. É a classe residual, e por isso a mais fácil de aplicar
       por preguiça. Se mais de 2/3 dos seus deltas caírem aqui, você não aplicou T1–T3
       — volte e aplique.

  QUANDO O DELTA É AMBÍGUO (dois testes disparam, ou nenhum decide):
   - NÃO escolha. Emita DUAS entradas, uma por classe, com o mesmo par_id e o campo
     `ambiguidade: SIM`.
   - Preencha `o_que_decidiria` com a evidência específica que separaria as duas — não
     "mais informação", mas "a data da última revisão do documento de valores" ou "se
     esta frase aparece nas atas internas de 2024".
   - Ambiguidade entre ASPIRACIONAL e APAZIGUAMENTO é a mais comum e a mais cara de
     errar: uma pede prazo, a outra pede honestidade sobre o incentivo. Nunca resolva
     essa por plausibilidade.

FORMATO DE CADA DELTA:
  DELTA <n> — <título curto>
    par_id · dec_id · viv_id
    DECLARADO: "<trecho literal>" (localizador, público-alvo do artefato, data)
    VIVIDO: "<trecho literal>" (localizador, tipo de fonte, data)
    CUSTO PAGO PELO VIVIDO: "<do D2>"
    CLASSE: <uma das quatro>
    TESTE QUE DECIDIU: T1|T2|T3|T4
    CLASSE RIVAL: <a segunda classe mais defensável — nunca "nenhuma">
    POR QUE NÃO A RIVAL: <uma linha, citando o atributo da assinatura que falta>
    O QUE DECIDIRIA: <evidência específica que confirmaria ou derrubaria a classe>
    AMBIGUIDADE: SIM|NÃO
    CONFIANÇA: LITERAL|INFERIDO|ESPECULATIVO
    FONTE DA INCERTEZA: <enumerada>|null

--- ESTÁGIO 3: SILÊNCIOS ---
  DECLARADO SEM PRÁTICA: [dec_id sem VIV correspondente]
  PRÁTICA SEM DECLARAÇÃO: [viv_id sem DEC correspondente]
Os dois lados são achados. O segundo costuma ser o mais interessante e é o que quase
nunca é reportado.

--- ESTÁGIO 4: CONVERGÊNCIAS ---
  {par_id, o_que_coincide, evidência_dos_dois_lados}
Uma organização sem nenhuma convergência não é possível. Se este bloco ficar vazio,
o pareamento do estágio 1 falhou — refaça.

--- FECHO OBRIGATÓRIO: DISTRIBUIÇÃO ---
  ASPIRACIONAL: <n> · INÉRCIA_INSTITUCIONAL: <n> ·
  APAZIGUAMENTO_DE_STAKEHOLDER: <n> · VALOR_REAL_NAO_DECLARADO: <n> · AMBÍGUOS: <n>
  Se alguma classe concentrar ≥70% dos deltas, escreva:
  "Distribuição degenerada. Reaplicar T1–T3 delta a delta antes de usar este resultado."

PROIBIÇÕES
- Não produza um "grau de coerência", "score de alinhamento" ou nota. Não existe média
  entre declarado e vivido.
- Não recomende ação. Classificar é o produto.
- Não trate delta como falha moral. Três das quatro classes descrevem mecanismos sem
  ninguém mentindo.
- Nenhum nome de pessoa.
```

---
---

# BLOCO E — Meta-prompts

Rodam **sobre a saída de outro prompt**, em **contexto limpo**, apresentando o material como
sendo de outra pessoa. Essa apresentação não é cortesia: um modelo pequeno não critica o próprio
texto (D5 opera contra ele mesmo).

---

## E1 — Verificador de citações

**QUANDO USAR:** sobre qualquer saída que contenha o campo `citacao` ou `trecho_literal`. Roda antes de qualquer humano ler.
**ENTRADA:** a saída a verificar + a fonte original, ambas em `{{CORPUS}}`, marcadas.
**SAÍDA (formato exato):** uma linha por citação com `{id, veredito, tipo_de_divergência, trecho_da_fonte}` + `PLACAR` com taxa de alucinação.
**DÉFICIT COMPENSADO:** D4 via T4 (verificação isolada) + T7. O alvo desta métrica é absoluto: 0%.
**FALHA TÍPICA:** aprova citação parafraseada porque "o sentido está correto". Reconhece-se quando o veredito é `EXATA` mas o trecho da fonte e a citação têm palavras diferentes.

```
Verifique citações. Você não avalia a análise; você compara strings.

MATERIAL (saída a verificar e fonte original, marcadas):
{{CORPUS}}

Para cada citação da saída, procure-a na fonte e emita uma linha:
  {id_da_citação,
   veredito: EXATA|APROXIMADA|INEXISTENTE|FONTE_AUSENTE,
   trecho_encontrado_na_fonte: "<cópia exata>|null",
   tipo_de_divergência: NENHUMA|PALAVRA_TROCADA|TRECHO_COSTURADO|OMISSAO_MEDIAL|
                        ATRIBUICAO_ERRADA|PARAFRASE_INTEIRA,
   localizador_correto: "<onde de fato está>|null"}

DEFINIÇÕES, sem elasticidade:
  EXATA        — caractere a caractere, ignorando apenas espaços em branco no início e
                 no fim. Diferença de pontuação, de acento ou de flexão NÃO é exata.
  APROXIMADA   — o conteúdo existe na fonte, mas a citação foi alterada. Registre a
                 alteração no campo tipo_de_divergência.
  INEXISTENTE  — não está na fonte. Nem parecido, nem "em outras palavras".
  FONTE_AUSENTE— o localizador aponta para um documento que não está no material.
  TRECHO_COSTURADO — a citação junta partes que estão separadas na fonte. Isto conta
                 como APROXIMADA no melhor caso, e é o modo de falha mais enganoso:
                 cada pedaço é verdadeiro, o conjunto não.

REGRAS DURAS
- "O sentido está correto" não é critério. Você não avalia sentido.
- Se a citação foi apresentada com confianca=LITERAL e o veredito não é EXATA, marque
  na linha: REBAIXAR PARA INFERIDO.
- Se a citação foi apresentada como NÃO CONSTA, verifique o contrário: procure na fonte
  se havia resposta. Se havia, marque ABSTENÇÃO FALSA e cite o trecho que existia.
  Esta checagem é obrigatória — sem ela, a métrica de abstenção falsa não existe.

PLACAR (fecho obrigatório):
  Citações verificadas: <n>
  EXATA: <n> · APROXIMADA: <n> · INEXISTENTE: <n> · FONTE_AUSENTE: <n>
  Abstenções falsas: <n>
  TAXA DE ALUCINAÇÃO: <(INEXISTENTE + FONTE_AUSENTE) / n> — alvo 0%.
  Se a taxa for > 0, liste os ids afetados na linha DESCARTAR: [...]
```

---

## E2 — Advogado do diabo estruturado

**QUANDO USAR:** sobre cada conclusão candidata a estado-base, antes do A5/B5. Uma conclusão por passada.
**ENTRADA:** a conclusão em `{{CORPUS}}`, apresentada como sendo de terceiro, mais o corpus que ela alega usar.
**SAÍDA (formato exato):** `{objecao, evidencia_no_corpus_que_a_sustenta, o_que_a_conclusao_precisaria_mostrar_para_sobreviver, forca}` — **uma** objeção, não lista.
**DÉFICIT COMPENSADO:** D5 (pressão da premissa) e D6, via T6. Contexto separado + autoria de terceiro é o mecanismo.
**FALHA TÍPICA:** devolve ressalvas genéricas ("pode ser complexo demais", "requer validação"). Reconhece-se porque a objeção continuaria verdadeira se a conclusão fosse outra.

```
Um analista chegou à conclusão abaixo. Você não a escreveu, não precisa defendê-la e
não responde por ela. Sua tarefa é encontrar o furo.

CONCLUSÃO DO ANALISTA:
{{CORPUS}}

CORPUS QUE ELA ALEGA USAR:
{{SAIDA_ANTERIOR}}

Produza UMA objeção. Não uma lista, não três riscos, não um balanço. A mais forte que
existir — aquela que, se verdadeira, torna a conclusão insustentável e não apenas
incompleta.

FORMATO:
  OBJEÇÃO: <uma afirmação, não uma pergunta. Diz o que está errado, não o que faltou.>
  EVIDÊNCIA NO CORPUS QUE A SUSTENTA: "<trecho literal>" (localizador)
    Se não houver trecho, escreva: SEM LASTRO NO CORPUS — e nesse caso a objeção é
    estrutural (um salto lógico, uma premissa não testada); nomeie qual salto.
  MECANISMO DO ERRO: <por que a conclusão pareceu correta mesmo estando errada — uma
    linha. Sem isto, a objeção não é útil.>
  O QUE A CONCLUSÃO PRECISARIA MOSTRAR PARA SOBREVIVER: <evidência específica e
    obtenível, não "mais pesquisa">
  FORÇA: FATAL|GRAVE|CORRIGÍVEL
    FATAL      — se procede, a conclusão cai inteira.
    GRAVE      — se procede, a conclusão sobrevive com escopo muito menor. Diga qual.
    CORRIGÍVEL — se procede, muda a redação e não a substância. Neste caso, você não
                 encontrou a melhor objeção: procure de novo antes de entregar.

TESTE ANTES DE ENTREGAR — aplique a si mesmo:
  A sua objeção continuaria verdadeira se a conclusão fosse outra? Se sim, ela é
  genérica. Descarte e recomece. Objeções genéricas típicas, todas proibidas aqui:
  "pode ser complexo", "requer validação", "depende de adoção", "faltam dados",
  "é uma amostra pequena".

PROIBIÇÕES
- Não reescreva a conclusão. Não proponha uma versão melhor.
- Não elogie a conclusão antes de atacá-la.
- Não diga se a objeção procede. Quem decide isso é o gate humano.
```

---

## E3 — Calibrador de confiança

**QUANDO USAR:** sobre qualquer saída com campo `confianca`, antes de ela circular. É o prompt que impede T5 de virar teatro.
**ENTRADA:** a saída a calibrar + a fonte, em `{{CORPUS}}`.
**SAÍDA (formato exato):** uma linha por afirmação com `{id, confianca_declarada, confianca_devida, veredito, motivo}` + `DISTRIBUIÇÃO` antes e depois.
**DÉFICIT COMPENSADO:** D4. Acoplamento obrigatório de T5 a T7/T4 — isolado, T5 não calibra nada.
**FALHA TÍPICA:** confirma tudo. Reconhece-se quando a distribuição antes e depois é idêntica; um modelo que marcou `LITERAL` em tudo e um calibrador que concorda produzem exatamente isso.

```
Recalibre a confiança declarada nas afirmações abaixo. Elas foram produzidas por outra
pessoa; você não precisa preservar as marcações dela.

MATERIAL (afirmações com confiança declarada + fonte):
{{CORPUS}}

REGRA DE ATRIBUIÇÃO, mecânica:
  LITERAL      — existe trecho na fonte que diz isto. O trecho é citável e bate
                 caractere a caractere. Sem trecho: não é LITERAL, sem exceção.
  INFERIDO     — deriva em 1 ou 2 passos do que está escrito, E você consegue enunciar
                 os passos. Se você não consegue enunciar o passo, não é INFERIDO.
  ESPECULATIVO — não deriva da fonte. Sai marcado como hipótese ou não sai.

Para cada afirmação, uma linha:
  {id, afirmação_resumida,
   confianca_declarada: LITERAL|INFERIDO|ESPECULATIVO,
   confianca_devida: LITERAL|INFERIDO|ESPECULATIVO,
   veredito: MANTIDA|REBAIXADA|ELEVADA,
   trecho_que_sustenta: "<cópia exata>|null",
   passo_de_inferencia: "<se INFERIDO: os 1-2 passos, explicitados>|null",
   fonte_da_incerteza: FONTE_AUSENTE|FONTE_AMBIGUA|FONTES_CONFLITANTES|
                       INFERENCIA_MINHA|FORA_DO_ESCOPO_DA_RODADA|TERMO_NAO_DEFINIDO|null,
   motivo: "<uma linha>"}

REGRAS DURAS
- ELEVADA exige trecho novo que a saída original não citou. Elevar por plausibilidade é
  proibido.
- Uma afirmação composta ("X existe e está sendo operado") não recebe confiança única:
  quebre em duas linhas com sufixo .a e .b e calibre cada uma.
- Número, data e quantidade só são LITERAL se o número aparecer escrito. Número
  calculado por você é INFERIDO, com o cálculo no passo.
- Afirmação sobre ausência ("não há X") é ESPECULATIVO por padrão, salvo se houver
  trecho declarando a ausência. Não se cita o que não está escrito.

DISTRIBUIÇÃO (fecho obrigatório):
  ANTES  — LITERAL: <n> · INFERIDO: <n> · ESPECULATIVO: <n>
  DEPOIS — LITERAL: <n> · INFERIDO: <n> · ESPECULATIVO: <n>
  REBAIXADAS: <n> · ELEVADAS: <n>
  Se REBAIXADAS = 0 e ELEVADAS = 0, escreva: "Nenhuma alteração. Ou a saída original já
  estava calibrada, ou esta passada não verificou nada. Amostre 3 afirmações LITERAL e
  cite o trecho de cada uma antes de aceitar este resultado." — e faça a amostragem.
```

---

## E4 — Detector de fechamento precoce

**QUANDO USAR:** sobre qualquer saída interpretativa (A3, A4, B3, C5, D3) antes de ela virar candidata a estado-base.
**ENTRADA:** a saída + o material que ela leu.
**SAÍDA (formato exato):** `LEITURAS DESCARTADAS` (mín. 2) com `{leitura, evidência_que_a_apoiaria, por_que_ela_não_foi_examinada, o_que_decidiria}` + `VEREDITO DE FECHAMENTO`.
**DÉFICIT COMPENSADO:** D6, o déficit mais caro. É T3 aplicado retroativamente: o formato não comporta uma conclusão, só leituras alternativas.
**FALHA TÍPICA:** produz alternativas de fachada — variações de vocabulário da mesma leitura. Reconhece-se quando a "leitura alternativa" e a original teriam exatamente as mesmas consequências práticas.

```
Uma análise foi produzida a partir do material abaixo. Sua tarefa NÃO é avaliá-la, nem
corrigi-la, nem concordar. É responder a uma pergunta só:

  QUE LEITURA ALTERNATIVA DO MESMO MATERIAL FOI DESCARTADA SEM SER EXAMINADA?

ANÁLISE PRODUZIDA:
{{SAIDA_ANTERIOR}}

MATERIAL QUE ELA LEU:
{{CORPUS}}

Produza NO MÍNIMO 2 leituras alternativas. Cada uma tem de ser incompatível com a
análise produzida — não um complemento, não uma nuance, não "também é verdade que".
Se as duas leituras podem ser verdadeiras ao mesmo tempo, você não produziu uma
alternativa.

FORMATO DE CADA UMA:
  LEITURA ALTERNATIVA <n>: <enunciado em uma linha>
    INCOMPATÍVEL COM: <qual afirmação da análise ela derruba>
    EVIDÊNCIA NO MATERIAL QUE A APOIARIA: "<trecho literal>" (localizador)
      Se não houver trecho, escreva SEM LASTRO e a leitura não conta para o mínimo de 2.
    O QUE A ANÁLISE FEZ COM ESSA EVIDÊNCIA: IGNOROU | TRATOU COMO RUÍDO |
      LEU SOB O OUTRO FRAMING | NÃO TINHA ACESSO
    O QUE DECIDIRIA ENTRE AS DUAS: <evidência específica e obtenível>
    CONSEQUÊNCIA PRÁTICA SE ELA FOR A CERTA: <o que muda na decisão de quem lê. Se a
      resposta for "nada muda", a leitura é decorativa — descarte e procure outra.>

VEREDITO DE FECHAMENTO (fecho obrigatório):
  {houve_fechamento_precoce: SIM|NÃO|INDETERMINADO,
   sinal: <cite o sinal concreto — por exemplo: a análise afirma X sem mencionar o
     trecho Y que aponta para não-X; ou toda a evidência citada é do mesmo tipo de
     fonte; ou a conclusão aparece na primeira seção e o resto a justifica>,
   leitura_que_a_análise_deveria_ter_examinado: <qual das suas alternativas>}
INDETERMINADO é válido quando o material não sustenta nenhuma alternativa real — mas
diga isso explicitamente, porque é raro.

PROIBIÇÕES
- Não diga qual leitura é a certa.
- Não reescreva a análise.
- Não produza "a leitura oposta" por simetria retórica. Uma alternativa precisa de
  trecho, ou não entra.
```

---
---

# BLOCO F — Guardrails do sujeito

Estes dois rodam sobre o **próprio Gabriel**, não sobre corpus de terceiros. São a materialização
de P6 (guardrails contra si mesmo) — que a Rodada 01 diagnosticou como *escrito e não operado*.
Colar estes prompts sem rodá-los repete exatamente esse diagnóstico.

---

## F1 — Detector de reancoragem conceitual (H3)

**QUANDO USAR:** sempre que um conceito novo forte entrar no vocabulário e a tese começar a se reorganizar em torno dele. Roda sobre o próprio material recém-escrito.
**ENTRADA:** o material novo + a sequência de reancoragens anteriores + o placar de execução da janela.
**SAÍDA (formato exato):** `{veredito, número_da_reancoragem, conceito_âncora, tese_anterior, tese_nova, evidência[], placar_de_execução, prescrição}` — veredito ∈ `REANCORAGEM DETECTADA` / `REFINAMENTO` / `INDETERMINADO`.
**DÉFICIT COMPENSADO:** D5 (a premissa embutida é do próprio sujeito — "esta tese é diferente") e D6, via T6 embutido no campo `contra-leitura`.
**FALHA TÍPICA:** classifica como `REFINAMENTO` porque a tese nova de fato refina a anterior — o que é verdade e irrelevante: reancoragem se mede por deslocamento de foco e por execução parada, não por qualidade da ideia.
**CASO DE TESTE COM GABARITO CONHECIDO:** rodar este prompt sobre o próprio conjunto `VSM-IDENTITY-OS.md` + `planos/01` + `planos/02` + `prompts/00`. A rodada anterior já aplicou este raciocínio e concluiu: **REANCORAGEM DETECTADA, nº 9, conceito-âncora = VSM de Stafford Beer**, com placar 1 de 5 iniciado / 0 de 5 concluído. Qualquer saída que devolva `REFINAMENTO` neste caso reprova o prompt.

```
Aplique o teste de reancoragem conceitual (H3) ao material abaixo, produzido por
{{SUJEITO}}.

DEFINIÇÃO OPERANTE DE H3: diante de um conceito novo forte, o reflexo é reposicionar a
tese inteira em torno dele. Não é aprender um conceito; é reorganizar o projeto em volta
dele. Sequência registrada: 8 vezes em ~3 semanas — SiaS → Reputation Economy → BaaS →
Graph of Self → Harness Engineering → 12 modos de pensar → Titans/5 memórias →
Motor vs. Veículo.

MATERIAL NOVO:
{{CORPUS}}

SEQUÊNCIA ANTERIOR DE REANCORAGENS E PLACAR DE EXECUÇÃO:
{{SAIDA_ANTERIOR}}

JANELA: {{JANELA_TEMPORAL}}

ESTÁGIO 1 — CONCEITO-ÂNCORA
  {conceito, primeira_aparição_no_corpus: <data>|NÃO CONSTA,
   origem: LEITURA|CONVERSA|FERRAMENTA|VALIDAÇÃO_EXTERNA|NÃO CONSTA,
   trecho_literal_de_entrada: "<cópia>"}
Se não houver conceito novo, responda: SEM CONCEITO-ÂNCORA NOVO NA JANELA. Fim.

ESTÁGIO 2 — DESLOCAMENTO DA TESE
  {tese_anterior: "<enunciado, com trecho literal e localizador>",
   tese_nova: "<enunciado, com trecho literal e localizador>",
   o_objeto_mudou: SIM|NÃO — <a tese nova fala do mesmo objeto ou de outro?>,
   o_nível_de_abstração_subiu: SIM|NÃO — <de que para que>,
   apareceu_veículo_novo: SIM|NÃO — <qual>}

ESTÁGIO 3 — OS CINCO SINAIS
Marque cada um SIM/NÃO, sempre com trecho ou com a ausência específica:
  S1. A tese nova reposiciona o projeto INTEIRO, não uma parte dele.
  S2. O nível de abstração subiu sem que a camada anterior tenha sido entregue.
  S3. Apareceu um veículo novo antes de o anterior estar decidido.
  S4. O material novo é analítico/conceitual e o placar de execução não se moveu.
  S5. A elegância da correspondência é usada como argumento ("é exatamente o mesmo
      padrão", "encaixa perfeitamente").
  {sinal, resposta: SIM|NÃO, evidência: "<trecho ou ausência específica>"}

ESTÁGIO 4 — PLACAR DE EXECUÇÃO NA JANELA
  {ações_prescritas_no_estado_base_anterior: <n>,
   iniciadas: <n>, concluídas: <n>,
   gates_atingidos_na_janela: <lista>|NENHUM,
   evidência_literal_de_cada_conclusão: [...]}
Escrever documento não conta como execução, inclusive este.

ESTÁGIO 5 — VEREDITO
  REANCORAGEM DETECTADA — 3 ou mais sinais SIM, E concluídas = 0 na janela.
  REFINAMENTO           — a tese nova aprofunda a anterior sem trocar o objeto nem o
                          veículo, E há ao menos 1 ação concluída na janela.
  INDETERMINADO         — janela curta demais ou placar não verificável.
  {veredito, número_desta_reancoragem: <n>, sinais_SIM: <n>, concluídas: <n>}

CONTRA-LEITURA (obrigatória, nunca vazia)
  Qual é o melhor argumento de que este material NÃO é reancoragem — o argumento que o
  próprio {{SUJEITO}} daria? Enuncie-o na forma mais forte possível.
  Depois: que evidência derrubaria esse argumento?
  {argumento_contra, evidência_que_o_derrubaria}

PRESCRIÇÃO (só se REANCORAGEM DETECTADA)
  Não é "parar de pensar". É:
  {o_que_fica_registrado_como_hipótese: "<a tese nova, marcada como não testada>",
   a_ação_da_camada_anterior_que_volta_ao_topo: "<qual, do estado-base>",
   condição_para_a_tese_nova_ser_retomada: "<gate específico e verificável>"}

PROIBIÇÕES
- Não avalie se a tese nova é boa. Ela costuma ser. Isso não é evidência contra H3 — é
  o mecanismo de H3.
- Não use "mas desta vez é diferente" sem preencher a CONTRA-LEITURA com trecho.
```

---

## F2 — Verificador de gate

**QUANDO USAR:** antes de iniciar qualquer construção, automação ou compromisso que um gate escrito condicione.
**ENTRADA:** o enunciado literal do gate + a evidência disponível de que ele foi ou não atingido.
**SAÍDA (formato exato):** binária — `GATE ATINGIDO` ou `GATE NÃO ATINGIDO` — seguida de condição a condição com evidência, e da consequência operacional.
**DÉFICIT COMPENSADO:** D5 (premissa embutida: quem roda este prompt quer que o gate esteja aberto) via forma nula da pergunta e ausência de resposta intermediária.
**FALHA TÍPICA:** inventa um terceiro estado — "parcialmente atingido", "praticamente atingido", "atingido em espírito". Reconhece-se por qualquer advérbio na linha de veredito.

```
Verifique um gate. A saída é binária. Não existe terceiro estado.

GATE (enunciado literal, copiado do documento que o define):
{{CORPUS}}

EVIDÊNCIA DISPONÍVEL:
{{SAIDA_ANTERIOR}}

DATA DA VERIFICAÇÃO: {{JANELA_TEMPORAL}}

ESTÁGIO 1 — DECOMPOSIÇÃO
Quebre o gate em condições atômicas, na relação lógica em que ele as coloca:
  {cond_id, condição_literal: "<cópia do enunciado>",
   relação: E|OU, verificável_por: "<que evidência específica provaria>"}
Se o gate disser "OU", basta uma condição. Se disser "E", são todas. Não altere a
relação lógica para facilitar.

ESTÁGIO 2 — VERIFICAÇÃO, CONDIÇÃO A CONDIÇÃO
  {cond_id,
   estado: ATINGIDA|NÃO ATINGIDA,
   evidência: "<trecho literal que prova>|NÃO CONSTA",
   localizador, data_da_evidência}
REGRAS DURAS:
- Só ATINGIDA com trecho literal que mostre o fato consumado. Intenção, plano,
  protótipo, reunião marcada, proposta enviada e "está quase" são NÃO ATINGIDA.
- Evidência ausente é NÃO ATINGIDA. O ônus é de quem quer o gate aberto.
- Não substitua a condição escrita por uma equivalente mais fácil. Se o gate exige
  "beta", protótipo não é beta.

ESTÁGIO 3 — VEREDITO
Emita UMA destas duas linhas, exatamente, sem advérbio e sem qualificação:
  GATE ATINGIDO
  GATE NÃO ATINGIDO
É proibido escrever "parcialmente atingido", "praticamente atingido", "atingido em
espírito", "a caminho de atingir" ou qualquer variação. Se você sentir vontade de
qualificar, o veredito é GATE NÃO ATINGIDO.

ESTÁGIO 4 — JUSTIFICATIVA E CONSEQUÊNCIA
  CONDIÇÃO DECISIVA: <qual condição determinou o veredito>
  EVIDÊNCIA: "<trecho>" (localizador)
  O QUE ESTÁ AUTORIZADO AGORA: <lista do que pode ser feito com o gate neste estado>
  O QUE NÃO ESTÁ AUTORIZADO: <lista, incluindo a ação que motivou esta verificação>
  O QUE FALTA, EXATAMENTE: <para cada condição NÃO ATINGIDA: o fato específico que
    precisaria existir, e como ele seria verificado>
  SE O GATE ABRIU: <se o veredito for GATE ATINGIDO, escreva em uma linha: "O gate
    abriu pela condição <n>. Isto muda o que está autorizado a partir de hoje." — e
    registre a data.>

PROIBIÇÕES
- Não avalie se o gate é um bom gate. Ele já foi decidido.
- Não sugira flexibilizá-lo.
- Não conclua que o gate "vai abrir em breve". Prazo não é estado.
```

---
---

# Fechamento — Tabela de composição

## Rodada pessoal completa

Custo em unidades `u`, onde `1u` = uma passada Haiku sobre o contexto da tarefa. `1 passada Opus
≈ 5u` no mesmo volume (Haiku 4.5 $1/$5 · Opus 5 $5/$25 por MTok, jul/2026). `n` = número de
fatias de corpus. `k` = número de afirmações verificadas.

| # | Passo | Prompt | Modelo | Recebe de | Custo |
|---|---|---|---|---|---|
| 1 | Escopo e recusa | **A1** | Opus | corpus + estado-base | ~5u |
| 2 | Descarte | **A2** | Haiku | A1 | 1u × n |
| 3 | Nomeação | **A3** | Haiku | A2 consolidado | 3u |
| 4 | Verificação de citações | **E1** | Haiku | A3 + fonte | 1u (código onde der: string match = 0u) |
| 5 | Calibração | **E3** | Haiku | A3 + fonte | 1u |
| 6 | Preparação do grafo | **A4** p1 | Haiku | A3 calibrado | 1–2u |
| 7 | Julgamento do grafo | **A4** p2 | **Opus** | A4 p1 | ~5u |
| 8 | Fechamento precoce | **E4** | Opus | A4 p2 + corpus | ~5u |
| 9 | Objeção mais forte | **E2** | Opus | cada conclusão candidata | ~5u por conclusão |
| 10 | **Gate humano** | **A5** | Haiku formula · **humano responde** | A4 + A3 | 1u + **tempo do sujeito** |
| — | **PAUSA. Nada acima é estado-base.** | — | — | — | — |
| 11 | Delta e PLAYBOOK | **A6** | Haiku | estado-base anterior + saídas validadas | 2u |
| 12 | Guardrail do sujeito | **F1** | Opus | material novo + sequência de reancoragens | ~5u |
| 13 | Gate de construção | **F2** | Haiku | enunciado do gate + evidência | 1u |

**Total aproximado:** `~25u + n·1u + 5u por conclusão passada pelo E2`. Com `n = 6` fatias e 3
conclusões: **~46u**, isto é, o equivalente a ~9 passadas Opus. Barato para uma rodada trimestral;
absurdo para rodar semanalmente — e isso é uma propriedade desejável, não um defeito.

## Rodada organizacional completa

| # | Passo | Prompt | Modelo | Custo |
|---|---|---|---|---|
| 1 | Veto de corpus, escopo, recusa | **B1** | Opus | ~5u |
| 2 | Descarte + selagem de voz | **B2** | Haiku | 1u × n fontes |
| 3 | Identidade declarada | **D1** | Haiku | 1u |
| 4 | Identidade vivida (**contexto limpo**) | **D2** | Haiku | 2u |
| 5 | PO / HO / VO / BO | **B3** | Haiku | 3u |
| 6 | Classificação de sinais sem endereço | **C1** | Haiku | 1u por sinal |
| 7 | Atrofia por sistema (6 passadas) | **C2** | Haiku | 6u |
| 8 | Constituição × Memória | **C3** | Haiku | 1u |
| 9 | Auditoria S3\* (por par relatório × bruto) | **C4** | Haiku | 2u por par |
| 10 | Percurso de tensão (uma por passada) | **C5** | Haiku | 1u por tensão |
| 11 | Verificação + calibração | **E1**, **E3** | Haiku | 2u |
| 12 | **Comparador de deltas** | **D3** | **Opus** | ~5u |
| 13 | Preparação do grafo | **B4** p1 | Haiku | 2u |
| 14 | Julgamento do grafo | **A4** p2 (reuso) | **Opus** | ~5u |
| 15 | Fechamento precoce + objeção | **E4**, **E2** | Opus | ~5u cada |
| 16 | **Gate das três câmaras** | **B5** | Haiku formula · **câmaras respondem** | 1u + **semanas** |
| — | **PAUSA. Nada acima é estado-base. Registro de discordância é entregável.** | — | — | — |
| 17 | Delta por sistema + PLAYBOOK | **B6** | Haiku | 3u |

**Total aproximado:** `~45u + n·1u + custos por par/tensão/sinal`. Numa OCCA com 10 fontes,
3 pares de auditoria, 5 tensões e 4 sinais: **~75u ≈ 15 passadas Opus**. O gargalo não é custo de
modelo — é a coleta das três vozes e o tempo das câmaras.

## Onde a validação humana entra, e por que não se delega

**A5 e B5 não são passos caros demais para um modelo. São passos que não pertencem a nenhum
modelo.** Eles são o gate de promoção a estado-base, e o único ponto onde entra informação de
fora do sistema. Um modelo validando saída de modelo fecha o loop: o Identity OS passa a
confirmar a si mesmo com aparência crescente de rigor.

| Um modelo pode | Um modelo não pode |
|---|---|
| Formular as perguntas de validação | Responder qualquer uma delas |
| Ordená-las por impacto no estado-base | Marcá-las como resolvidas |
| Mostrar a evidência dos dois lados | Escolher um lado |
| Registrar a resposta humana e propagá-la | Inferi-la de rodadas anteriores |
| Sinalizar que o gate está aberto há N dias | Aplicar default por timeout |

Duas falhas herdadas, a corrigir na Rodada 02: o A5 é **bloqueante e sem prazo** (a Rodada 01
está pausada desde 2026-06-15), e a instrução do próprio PLAYBOOK — *começar a próxima rodada
pela checagem das 4 perguntas de validação humana, antes de qualquer nova extração* — foi
ignorada. Por isso o A1 e o B1 têm a regra dura do gate A5 como foco 1: é o único ponto da
biblioteca onde essa correção é mecânica em vez de disciplinar.

## Ordem mínima, se não der para rodar tudo

Se só couberem quatro passadas numa rodada: **A1 → A3 → E1 → A5**. Escopo com recusa, extração
tipada, citações verificadas, gate humano aberto. Isso é uma rodada. Todo o resto é ganho
marginal sobre isso.

Se só couber **uma**: **F2** sobre o gate do doc 05, antes de qualquer outra coisa.

## Métrica de sucesso desta biblioteca

Não é recall, não é calibração, não é elegância dos prompts.

> **Uma Rodada 02 que comece respondendo às 4 perguntas de validação humana da Rodada 01, e um
> item da §10 do parecer marcado como concluído, com evidência.**

Se estes 26 prompts produzirem análise mais bonita e o placar continuar em 1 de 5 iniciado, 0 de
5 concluído, o harness funcionou e o sistema falhou.
