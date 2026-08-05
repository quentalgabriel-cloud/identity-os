# Plano 02 — Motor, veículos e gates

**Data:** 2026-07-28 · **Sujeito:** Gabriel Quental · **Estado do repo:** 3 arquivos originais +
`VSM-IDENTITY-OS.md` (jul/2026) + este plano.

**Convenção de lastro** (a mesma de `VSM-IDENTITY-OS.md`):

| Marca | Significado |
|---|---|
| `[R]` | Lastreado nos arquivos do repo (`PARECER-2026-06.md`, `rodadas/2026-06-15-rodada-01.md`, `README.md`). |
| `[M]` | Lastreado no material novo de jul/2026 (conversa `ChatGPT-VSM em IA.md`, artefatos da OCCA). |
| `[H]` | Hipótese deste documento. Não é corpus, não é estado-base. |
| `[?]` | **Fato desconhecido.** Marcado explicitamente porque decisões dependem dele. |

Este plano não é análise. É alocação. Se ele não mudar o que Gabriel faz nas próximas duas
semanas, ele é mais uma entrada que viola o anti-padrão 3 e deve ser deletado (§7.4).

---

## 1. A pergunta de abertura: nona reancoragem ou primeira travessia de gate?

> ## ⚠ VEREDITO REVOGADO — correção de proveniência, 2026-07-29
>
> **O veredito abaixo está errado, e o erro é de premissa, não de raciocínio.**
>
> Este plano concluiu "nona reancoragem conceitual (H3)" a partir de um corpus que **não continha
> o dado decisivo**: quem trouxe o VSM. Gabriel informou em 2026-07-29 que **Victor, da OCCA,
> o convidou para desenhar a arquitetura**, e que **o VSM veio de Victor como diretriz do
> projeto**. Os artefatos HTML do material minerado não são estudo — são **entrega já feita**.
>
> H3 está definida como *conceito novo forte → Gabriel reposiciona a tese inteira*. É expansão
> empurrada de dentro. O que ocorreu é o inverso: **demanda externa puxando**, com contraparte,
> escopo e entregável. Os nove "sinais" da §1.1 medem coincidência temporal entre o VSM e a
> escrita de documentos — o que é igualmente compatível com "atendeu a um cliente". A evidência
> não distinguia as duas hipóteses; este plano escolheu uma e a apresentou como veredito.
>
> A citação-âncora de B1 (*"projeto dele, não tem nada a ver com o Massa Hub"*, l.176, de 07/07)
> registra que o **projeto** é de Victor. Não registra que Gabriel não seja o fornecedor — e ele é.
>
> **Consequência, delimitada** (escopo reduzido em 2026-07-29 após auditoria — a redação anterior
> revogava demais): caem a §1 inteira e a linha correspondente do resumo executivo (§9). A §2
> (teste do gate) sobrevive com os predicados corrigidos abaixo.
>
> **O veredito de T4 em §8 NÃO cai.** Ele é derivado de uma comparação de acumulação entre dois
> mercados em oito dimensões (pipeline, grafo, rede, ciclo de venda, comprador, preço, regime do
> motor, pressuposto de design), e **nenhuma delas usa proveniência**. O que cai é apenas a frase
> de atribuição em §8.3 — *"a OCCA é a instância mais recente do loop"*. A configuração de vender
> produto institucional continua sendo o **teste** da condição 3, não a dispensa dela.
>
> **O padrão-meta também não cai.** *"Gabriel expande a tese mais rápido do que executa"* foi
> confirmado no PARECER de junho, de forma independente e antes de a OCCA existir no material.
> O que caiu foi a **atribuição do episódio VSM** a esse padrão. Ver `ESTADO.md` §6.
> O erro cometido aqui é exatamente o que a auditoria classificou como o mais caro:
> **inferência apresentada como fato.**
>
> **A pergunta que substitui esta seção não é "isto é distração?". É "de quem é o motor?"** —
> ver §2.4, escrita na mesma correção.

### 1.1 A evidência de que é reancoragem (H3) — REVOGADA, ver caixa acima

H3 está definida `[R]` como: *"diante de um conceito novo forte, o reflexo é reposicionar a tese
inteira em torno dele — 8 vezes em ~3 semanas"*. O teste não é se o conceito é bom. É se a tese
inteira foi reposicionada em torno dele.

| # | Sinal | Evidência | Fonte |
|---|---|---|---|
| 1 | A tese inteira foi reposicionada | "O Identity OS é o S5+S4 reflexivo de um sistema viável; o VSM é a forma que o Identity OS assume quando o sujeito é uma organização". Isto é literalmente o enunciado de H3 | contexto canônico |
| 2 | O conceito é forte e externo | VSM/Beer + Cybersyn/OGAS + ViableOS + Wardley + Gorelkin — erudito, denso, sedutor | `[M]` l.1500-1598 |
| 3 | Subiu de abstração sem entregar a camada anterior | O delta do A6 em junho já dizia "a tese subiu de abstração **sem** que a camada anterior tenha sido entregue". Entre jun e jul o módulo de oportunidades continuou não entregue e a abstração subiu **mais um nível** — de pessoa para instituição | `[R]` §6 |
| 4 | A instrução explícita do pipeline foi contornada | PLAYBOOK: *"começar a próxima rodada pela checagem das 4 perguntas de validação humana, antes de qualquer nova extração"*. O que veio foi nova extração, sobre um sujeito novo, com as 4 perguntas abertas | `[R]` |
| 5 | T7 piorou em vez de fechar | A pergunta era escolher entre 3 veículos. Apareceu um quarto | `[R]` T7 + `[M]` |
| 6 | Placar de execução inalterado | Das 5 ações prescritas no parecer: 1 iniciada, 0 concluídas. A única parcialmente feita é a mais barata — escrever um documento analítico | `[R]` §10 |
| 7 | O material de origem comete o próprio anti-padrão | A conversa produz 20 críticas afiadas e termina em **prompts de imagem** — ~30% do documento em paletas hex e "engrenagens luminosas". Anti-padrão 1 + anti-padrão 4 dentro de uma única sessão | `[M]` F4 |
| 8 | O produto final foram artefatos, não decisões | Três HTMLs de navegação, um diagrama-mãe, zero contato com a operação real da OCCA. A aba "Métricas" existe e está vazia; "312 nós · 48 lições" são placeholders hardcoded | `[M]` §8, §10.9 |
| 9 | A autocrítica é desligável | A camada de leitura crítica dos artefatos é controlada pela prop `mostrarAnalise` (default `true`) — a crítica foi construída como **feature que se desliga antes de mostrar à instituição** | `[M]` apêndice |

Nove sinais, nenhum ambíguo. Contra isso não há nenhuma evidência de execução no período.

### 1.2 A assimetria que é real (e por que não basta)

Há uma diferença objetiva entre esta reancoragem e as oito anteriores, e ela precisa ser dita
para o veredito não ser preguiçoso:

> As oito anteriores (SiaS → Reputation Economy → BaaS → Graph of Self → Harness Engineering →
> 12 modos → Titans/5 memórias → Motor vs Veículo) `[R]` eram **conceitos**. Esta vem com um
> **endereço**: a OCCA é uma instituição real, com editais reais, operação real e um construtor
> real já em movimento `[M]`.

Um endereço é a única coisa capaz de converter um conceito em travessia de gate — porque o gate
do doc 05 é sobre um cliente pagante, e conceito nenhum tem CNPJ. É a primeira reancoragem
**elegível**.

Elegível não é aprovado. Três fatos rebaixam a assimetria:

1. **O endereço não é de Gabriel.** Literal, l.176 `[M]`: *"To com Victor aqui. Estamos discutindo
   sobre um projeto **dele**. Não tem nada a ver com o Massa Hub."* O projeto é do Victor; o
   documento criticado é do Victor; quem "está desenvolvendo um produto" é o Victor (l.1781).
2. **O que foi pedido não exigia o motor.** O pedido foi *"analise o documento anexo e traga uma
   devolutiva inteligente"* (l.180). Foi entregue — sem pipeline, sem grafo, sem rodada. Um
   engajamento cujo entregável já foi produzido à mão não é um engajamento que "exige o pipeline".
3. **O gate exige dinheiro e não há evidência de nenhum.** §2.

**Formulação final da resposta à pergunta 1** — ~~REVOGADA em 2026-07-29, ver caixa em §1~~:
~~este material é a nona reancoragem conceitual, pelo
comportamento e pela forma. É também a primeira que tem uma porta possível para o gate (b) — e
essa porta está fechada por um fato comercial que ninguém verificou. Enquanto o fato não for
verificado, tratar a OCCA como travessia de gate é reancoragem se disfarçando de execução, que é
a forma mais cara do anti-padrão 1 porque parece rigor `[R]` §9.2(5).~~

**O fato comercial foi verificado em 2026-07-29 e a resposta inverte a conclusão acima:** o
engajamento existe, Gabriel é o prestador, e o VSM veio do cliente. Ver §2.2 e §2.4.

---

## 2. O teste do gate

### 2.1 O enunciado, literal

> **Gate de reativação do Identity OS automatizado** (doc 05, "não negociável") `[R]`:
> "(1) módulo de oportunidades da Massa Hub em beta, **OU** (2) engajamento de consultoria **pago**
> que **exija o pipeline**."

Porta (b) tem três predicados independentes, todos necessários: **engajamento** (existe relação
contratada), **pago** (dinheiro), **que exija o pipeline** (o entregável é impossível sem rodar o
motor). Falhar em um reprova.

### 2.2 O que precisaria ser verdade — item a item

| # | Condição necessária | O que sabemos | Lastro |
|---|---|---|---|
| **B1** | Existe um engajamento em que **Gabriel é o prestador** | ~~NÃO~~ → **SIM.** Victor convidou Gabriel para **desenhar a arquitetura**; os artefatos do material são entrega feita, não estudo | `[G]` 2026-07-29 |
| **B2** | Há **contraprestação financeira** — valor e data | `[?]` **Ainda desconhecido.** Continua sendo o fato que falta — mas agora é pergunta sobre a **estrutura** (prestação, sociedade ou licença), não sobre a existência do engajamento. Ver §2.4 | `[G]` |
| **B3** | O entregável **exige o pipeline** (6 agentes sobre corpus real) | ~~NÃO~~ → **PROVÁVEL SIM.** O objetivo declarado é implementar e validar na OCCA um sistema de memória de negócio e apoio à decisão, e depois vendê-lo. Isso é o motor, não uma devolutiva | `[G]` 2026-07-29 |
| **B4** | O cliente é identificável: OCCA (instituição) ou Victor (pessoa/empresa) | ~~Desconhecido~~ → **OCCA**, com Victor como contraparte | `[G]` 2026-07-29 |
| **B5** | Há **acesso ao corpus real** — atas, editais, decisões, prestações de contas | **NÃO.** Zero contato com a operação. As 20 críticas foram emitidas a partir de um único PDF, violando o próprio critério do material ("você descobre observando seis meses de operação") | `[M]` F7, l.2041 |
| **B6** | Existe **autoridade declarada para exercer o A5** dentro da OCCA | **NÃO.** Lacuna 10: quem pode alterar a Constituição, quem aprova recomendação do S4, quem responde por decisão sobre lição emergente errada — sem resposta | `[M]` §10.10; T10 |
| **B7** | O A5 organizacional tem **prazo, quorum e default** | **NÃO.** Nem a OCCA nem o motor têm. Transposto como está, produz deadlock institucional — o pessoal já está parado há 6 semanas | `[R]` A5 + `[H]` |
| **B8** | O escopo cabe na capacidade de **um executor** que já tem 4 tracks abertos | `[?]` Desconhecido — não existe contabilidade de horas. É a lacuna S3 do regime pessoal | T11 |

**Placar: 0 de 8 confirmados. 4 negados por evidência, 3 desconhecidos, 1 negado por lacuna
estrutural (B6/B7).**

### 2.3 Veredito e bloqueio

**A OCCA não passa pela porta (b) hoje.** Não é caso de dúvida: B1, B3 e B5 estão negados por
evidência positiva, não por ausência dela. B3 é o mais grave — o valor já foi entregue sem o
motor, o que é a demonstração empírica de que o engajamento, como existe, **não exige o pipeline**.

**A decisão está bloqueada em B2 + B3 conjuntamente.** Saber apenas "é pago" não desbloqueia:
uma consultoria paga que não exija o pipeline continua reprovando o gate (e passa a ser T4 —
"foco vs. o que paga" — na sua forma clássica: receita que não constrói o ativo).

**A pergunta única que desbloqueia** — uma mensagem, cinco minutos, resposta binária:

> **"Victor: existe um escopo pago em que eu entrego a constituição observada e a memória de
> precedente da OCCA — extraídas do corpus real dela (atas, editais, decisões) — com valor, prazo
> e acesso aos dados? Sim ou não?"**

Três propriedades desta pergunta, que a tornam a certa:
- Ela testa B1, B2, B3, B4 e B5 num único enunciado, porque "extraídas do corpus real" é
  exatamente o que só o pipeline faz.
- A resposta **não** pode ser satisfeita por mais uma devolutiva, mais um diagrama ou mais uma
  conversa — as três coisas que já foram entregues de graça.
- Um "não" é tão valioso quanto um "sim": encerra a OCCA como candidata a gate e libera 100% da
  capacidade para a porta (a).

Enquanto essa pergunta não for feita **e respondida por escrito**, nenhuma linha do pipeline
automatizado é autorizada, ~~e nenhuma hora deve ser alocada à OCCA~~ (esta última oração foi
**revogada em 2026-07-29** — ver caixa abaixo; está restaurada e riscada porque `planos/01` e
`AUDITORIA-2026-07.md` CV1 a citam entre aspas como literal desta seção). Fazer a pergunta é o
item 2 do horizonte de 2 semanas (§6).

> **Norma de correção, adotada em 2026-07-29 e vinculante daqui em diante:** texto revogado é
> **riscado, nunca removido**. A versão anterior desta linha apagou a oração acima sem registro,
> deixando duas citações do repositório apontando para um texto inexistente. Numa correção cuja
> lição declarada é *"proveniência é dado de entrada obrigatório"*, apagar a fonte é o defeito
> mais irônico possível — e foi cometido.

> **Correção 2026-07-29.** O bloqueio acima cai em parte: B1, B3 e B4 estão agora satisfeitos
> (§2.2). Cai também a proibição de alocar horas à OCCA — o trabalho **já começou** e a arquitetura
> já foi entregue; proibir o que já aconteceu não é guardrail, é ficção. O que permanece é B2, e
> ele mudou de natureza: não é mais "é pago?", é **"qual a estrutura?"** — ver §2.4.

### 2.4 A pergunta que substitui todas as outras: de quem é o motor?

`[G]` 2026-07-29 — o objetivo declarado do engajamento é **implementar e validar na OCCA um
sistema de memória de negócio e apoio à decisão, e depois vendê-lo como produto/serviço da OCCA**.

Isso viola, por desenho e não por descuido, a condição 4 de §8 deste plano — *"Gabriel retém o
aprendizado do motor; o cliente retém o output sobre si"*. Não é erro: é uma decisão comercial
diferente, que ainda **não foi tomada explicitamente**. Três estruturas incompatíveis cabem no
mesmo enunciado, e a diferença entre elas não é percentual — é quem detém o motor em dois anos:

| Estrutura | O que Gabriel entrega | O que Gabriel retém | Risco dominante |
|---|---|---|---|
| **Prestador** | Arquitetura e implementação, por projeto ou hora | Aprendizado tácito. Nada mais | O motor vira feature do produto da OCCA. **Expropriação silenciosa** |
| **Sócio de produto** | O mesmo, mais continuidade | Equity ou revenue share sobre o que for vendido | Diluição de foco; governança compartilhada de um ativo que era solo (tensiona H1) |
| **Licenciador** | Licença do motor + implementação | Propriedade do motor; OCCA é primeiro cliente e caso de validação | Exige o motor existir como produto **antes** da venda — hoje não existe |

**O risco real não é colapso de tracks (P1). É expropriação.** Cada entrega de arquitetura feita
antes de a estrutura estar definida aumenta o valor de um ativo que está sendo construído dentro
do veículo comercial de outra pessoa. Depois da validação, a estrutura já terá sido decidida
pelos fatos — e a favor de quem detém o cliente.

**Novo item bloqueante, precede tudo:** definir a estrutura por escrito com Victor **antes** da
próxima entrega de arquitetura. Substitui a pergunta de §2.3 como ação prioritária.

---

## 3. Tabela de veículos

Cinco veículos, um executor. Colunas escolhidas para tornar o custo de oportunidade visível.

| Veículo | O que o motor entrega | Quem paga | Prazo até 1º valor | Risco de colapso de track (P1) | O que a instalação ensina que nenhuma outra ensina |
|---|---|---|---|---|---|
| **Gabriel (pessoal)** | Constituição pessoal ratificada; P1–P6/H1–H3 promovidos ou rejeitados; interceptação de H3 no ato `[R]` | **Ninguém.** Custo puro. Uma sessão de trabalho | **Dias.** A instalação já existe e está pausada no A5 desde 2026-06-15 — o que falta é responder 4 perguntas, não construir | **Baixo, com ressalva alta.** Não cria track novo. Mas é o veículo com maior risco de virar *atividade substituta*: analisar a si mesmo é confortável e conta como trabalho | Se o A5 é operável por um sujeito trivial. Se não for aqui, não será numa organização com política interna. **É o único que testa o gate humano em condição fácil** |
| **Massa Hub — módulo de oportunidades** | Pouco. O beta não precisa do motor: precisa de rota de servidor, ingestão e 20–50 oportunidades reais `[R]` | Mercado (creators/marcas), futuro. Hoje: ninguém | **Semanas a meses.** Protótipo existe; bloqueio não negociável aberto (API key exposta no cliente) | **Baixo.** É o track declarado como prioritário; trabalhar nele é o oposto de dispersão | Se a cadeia Identidade→Legibilidade→…→Oportunidade sobrevive ao contato com usuários reais. **É o único veículo que pode abrir a porta (a) do gate** — e o único que gera receita própria |
| **OCCA (institucional)** | Constituição **observada** (grafo de 2ª ordem sobre o log de decisões); Radar S4; memória de precedente para editais — as três lacunas maiores do material `[M]` | `[?]` **Desconhecido.** O projeto é do Victor; não há evidência de contrato | **Meses**, e só depois de B5 (acesso ao corpus real). Antes disso, zero | **Alto.** É um quinto track, num mercado distinto, com um cliente que não é de Gabriel e uma governança que não é dele. T4 em estado puro | Se o motor funciona em **regime organizacional**: múltiplas fontes, A5 com dono, identidade declarada × vivida × percebida. **É o único que testa a tese central**. E o único que pode abrir a porta (b) |
| **Track Eric** | `[?]` Depende de escopo. Nada documentado no material minerado | `[?]` Presumivelmente o cliente — não verificável | `[?]` | **Médio a alto.** Consultoria genérica é o vetor histórico de T4 | `[não lastreado]` — não há material para afirmar nada. Registrar como não-avaliável é mais honesto do que estimar |
| **Casarão** | `[?]` Nada documentado | `[?]` | `[?]` | `[?]` | `[não lastreado]`. Aparece apenas como nome numa lista de tracks separados `[R]` |

**Três leituras que a tabela força:**

1. **O veículo que pode pagar não precisa do motor; o veículo que precisa do motor não paga.**
   Massa Hub abre o gate sem usar o pipeline. A OCCA usaria o pipeline mas não é engajamento.
   Gabriel usa o pipeline e não paga. Esta é a estrutura real do problema — e é por isso que
   "instalar o motor" e "cruzar um gate" são duas tarefas diferentes que o plano precisa separar.
2. **Dois dos cinco veículos não têm nenhum lastro.** Eric e Casarão estão na lista de tracks
   `[R]` e em nenhum outro lugar do material. Manter veículos não documentados numa lista de
   alocação é como manter abas abertas: custa atenção e não produz decisão. Ou entram no
   horizonte com um fato verificável, ou saem da lista.
3. **Nenhum veículo tem contabilidade de capacidade.** A coluna que falta na tabela é
   "horas/semana disponíveis". Ela não existe porque o dado não existe (T11). Um plano de
   alocação sem denominador é uma lista de desejos ordenada.

---

## 4. Recomendação única

### 4.1 A escolha

> **A primeira instalação do motor vai para Gabriel (pessoal): fechar a Rodada 01 respondendo às
> 4 perguntas de validação humana, até 2026-08-11. E é a única instalação autorizada até que um
> gate abra.**

Não é "continuar o Identity OS pessoal". É um ato específico, pequeno, com estado binário:
o A5 sai de PAUSADO e vira RATIFICADO/REJEITADO por pergunta, e o resultado vira estado-base.

### 4.2 Argumentos contra a minha própria escolha — os quatro melhores

**Contra-1: é exatamente a atividade substituta.** O diagnóstico mais duro do corpus é que
"escrever guardrails virou a atividade substituta de obedecê-los" `[R]` §9.2(6) e que um sistema
que diagnostica corretamente sem alterar a ação funciona como **legitimação**. Recomendar mais
trabalho introspectivo, num sujeito cujo anti-padrão é expandir a tese em vez de executar, é
prescrever a doença como remédio. Este é o argumento mais forte contra e não tem refutação
elegante — só contenção (§4.3).

**Contra-2: não paga e não abre gate nenhum.** Nem a porta (a) nem a porta (b). Do ponto de vista
de caixa e de gate, é o veículo de menor retorno da tabela. Massa Hub é objetivamente o único
caminho para "gate atingido" que depende só de Gabriel.

**Contra-3: adia o único teste da tese.** A tese central (Identity OS = S5+S4 de um sistema
viável) só é falseável em regime organizacional. Escolher o veículo pessoal é escolher o único
que **não pode** testá-la — e o material da conversa declarava a OCCA como campo de testes
justamente para *quebrar* as próprias hipóteses `[M]` l.1491.

**Contra-4: a Rodada 01 pode ser respondida em 20 minutos e não muda nada material.** Se as 4
perguntas são baratas assim, elevá-las a "primeira instalação" é inflacionar um item de
checklist para parecer decisão estratégica.

### 4.3 Por que sustento assim mesmo

**Razão 1 — dependência, não preferência.** A pergunta "qual veículo recebe a primeira instalação"
**é a pergunta 2 do A5** `[R]`. Escolher qualquer outro veículo agora é responder à pergunta 2 por
fora do gate que existe para respondê-la — ou seja, contornar o A5 pela segunda vez em dois meses
(a primeira foi produzir o material do VSM sem checar as 4 perguntas). Um motor cujo gate é
contornado sempre que dá trabalho não é um motor; é um enfeite. **A instalação pessoal é a cabeça
da fila porque a fila é output dela.**

**Razão 2 — é o único item cujo custo é conhecido e cujo bloqueio é decisão, não construção.**
Massa Hub depende de código, ingestão e usuários. OCCA depende de um fato comercial que não está
na mão de Gabriel. A Rodada 01 depende de uma sessão. Num sujeito com histórico de 0/5 ações
concluídas, o primeiro item tem que ser aquele em que a única variável é a vontade.

**Razão 3 — responde a Contra-1 por desenho, não por promessa.** A escolha só é defensável com
teto: nenhuma nova extração, nenhum documento novo, nenhum diagrama, prazo de 14 dias, saída em
formato de veredito por pergunta. Se produzir mais de um arquivo, falhou. O guardrail contra
Contra-1 está em §7.

**Razão 4 — responde a Contra-2 e Contra-3 sem gastar a mesma hora.** As duas coisas que abrem
gates não competem com esta instalação, porque **nenhuma das duas é uma instalação do motor**:
- Porta (a) é execução de produto (rota de servidor + beta). Continua sendo o destino da maior
  parte das horas, e está no horizonte de 90 dias (§6).
- Porta (b) é uma pergunta ao Victor. Custa uma mensagem, não uma instalação (§2.3).

Ou seja: a escolha do veículo de instalação é deliberadamente feita **pequena** para que a
capacidade fique com Massa Hub. Quem lê "escolhi o Gabriel" como "vou passar o trimestre me
analisando" leu errado — a escolha existe para encerrar o tema em duas semanas.

**Razão 5 — contra Contra-4:** se responder as 4 perguntas custa 20 minutos, então o fato de
estarem abertas há 6 semanas é o dado mais importante do corpus. Uma tarefa de 20 minutos que
não é feita há 44 dias não é barata: é evitada. O que ela custa não é tempo, é fechar T7 — e
fechar T7 elimina três veículos. **É a decisão mais cara do repositório disfarçada de formulário.**

---

## 5. O que acontece com a Rodada 01 pessoal

O material do VSM não substitui o A5. Ratificação é ato do sujeito. Mas ele **muda o custo** de
três das quatro perguntas, porque traz evidência nova. Abaixo, o que o material permite responder
por tabela e o que continua sendo exclusivamente decisão de Gabriel.

### 5.1 Pergunta 1 — promover H3 (reancoragem) a anti-padrão 5?

| | |
|---|---|
| **O que o material adiciona** | (i) Um **nono caso**, com todas as marcas do padrão (§1.1). (ii) Um **mecanismo de contenção pronto**, que antes não existia: no VSM, `S4 → S5` é o único caminho legítimo de alteração da identidade, e ele exige **persistência do sinal ambiental**, não um sinal isolado `[M]` §6. (iii) Um critério de falseamento: *"uma organização cuja identidade muda toda semana não tem identidade"* `[M]` l.2219 — aplicado ao regime pessoal, 8 reancoragens em 3 semanas reprova o teste de estratificação temporal. |
| **O que o material permite concluir** | A promoção deixa de ser um rótulo e passa a ter forma operante: não "H3 é ruim", mas **"nenhum conceito novo altera a tese antes de sobreviver a duas rodadas e a uma decisão executada"**. Isso é interceptável, que é o critério declarado do A3 (*"nomeá-lo torna-o interceptável"*) `[R]`. |
| **Decisão exclusiva de Gabriel** | Ratificar ou recusar a promoção; fixar o limiar (duas rodadas? um trimestre? uma entrega?). O limiar é constituição, não análise. |

### 5.2 Pergunta 2 — qual veículo recebe a primeira instalação do motor?

**O material NÃO responde. Ele piorou a pergunta**: o conjunto de candidatos foi de três para
quatro `[R]` T7 + `[M]`. É T4 ("foco vs. o que paga, ampliada") operando literalmente como descrita.

O que o material permite fazer é **eliminação, não seleção**:

| Candidato | O que o material estabelece |
|---|---|
| OCCA | ~~Inelegível hoje, 0/8~~ → **Elegível e parcial desde 2026-07-29** (B1/B3/B4 satisfeitos, §2.2). O que falta é a **estrutura de propriedade** (§2.4), não a existência do engajamento |
| Track Eric | **Não avaliável.** Zero lastro no material minerado |
| Casarão | **Não avaliável.** Zero lastro |
| Massa Hub | Não precisa do motor para atingir o próprio gate. Continua sendo o destino de capacidade, não de instalação |
| Gabriel | Única instalação já existente; único bloqueio que é decisão e não construção |

A escolha entre os que sobram é ato do sujeito. Este plano recomenda (§4) e não ratifica.

### 5.3 Pergunta 3 — a tese de legibilidade **refina** ou **substitui** "LinkedIn da Creator Economy"?

**Esta é a única das quatro que o material responde por tabela.** A resposta é **REFINA**, e a
evidência é da transposição organizacional, não da pessoal:

| Evidência | Leitura |
|---|---|
| A cadeia `Identidade → Legibilidade → Reputação → Confiança → Oportunidade → Patrimônio` transpõe inteira para o regime institucional, com "edital" no lugar de "módulo de oportunidades" e "prestou contas no prazo?" no lugar de "entregou? pagou?" `[M]`/`[H]` | Legibilidade é uma **camada de mecanismo**, que atravessa sujeitos. "LinkedIn da Creator Economy" é o **enunciado de mercado de um veículo**. Camadas de mecanismo não substituem posicionamentos de mercado — elas os explicam |
| A cadeia é **ordenada e não pulável**; o diagnóstico de junho foi literalmente uma violação de ordem `[R]` §7 | Substituir o posicionamento pela camada é pular da Legibilidade para a tese geral sem entregar Oportunidade — repetir a inversão diagnosticada |
| Regra negativa explícita: *"plataforma SiaS genérica / Agentic OS horizontal — o caminho mais sedutor e o mais mortal para um solo. **Verticalizar**"* `[R]` §9 | "Infraestrutura de legibilidade" como tese principal **é** o horizontal. O vertical é o LinkedIn da Creator Economy. Substituir seria escolher o caminho nomeado como mortal |
| A OCCA fornece a prova de generalidade: legibilidade institucional tem duas direções (interna: "por que recusamos aquele edital em 2024?"; externa: o financiador consegue ler a instituição) | Generalidade confirmada **é razão para manter a camada implícita**, não para promovê-la a posicionamento. Uma tese que serve a creators e a terceiro setor não vende para nenhum dos dois |

**Formulação recomendada:** legibilidade é o **princípio gerador** (P5), o LinkedIn da Creator
Economy é o **artefato vertical**. P5 diz para estudar o princípio e não copiar o artefato — não
diz para vender o princípio.

**Decisão exclusiva de Gabriel:** aceitar "refina" e escrevê-lo na constituição, ou recusar. A
recusa tem consequência explícita e deve ser assumida: substituir significa reposicionar a Massa
Hub, e reposicionar a Massa Hub antes do beta seria reancoragem consumada em cima do único
[a numeração "nona" foi revogada em 2026-07-29, ver §1; o risco descrito permanece] 
track que pode abrir um gate.

### 5.4 Pergunta 4 — H2 (validação externa) está calibrando ou adiando?

| | |
|---|---|
| **O que o material adiciona** | Praticamente todo o pensamento denso da conversa é **do ChatGPT em primeira pessoa** — Gabriel entra com 5 prompts curtos e 1 colagem `[M]` F7. As críticas foram emitidas a partir de um único PDF, sem contato com a operação, violando o próprio critério declarado (l.2041). Casos importados como lastro (ViableOS, Lumen/Strix, Salford, Cybersyn) não foram verificados `[M]` F6. Os artefatos foram construídos para que **a liderança da OCCA decida** — "escolha a estrutura que melhor apoia a tomada de decisão da liderança" `[M]` §8 |
| **O que o material permite concluir** | Neste episódio, H2 operou na sua **forma de risco** (*"terceiriza convicção"* `[R]`): o validador externo era um modelo sem exposição a consequência, e a decisão final foi delegada a terceiros. Também é evidência contra H1 (single-player by design): o primeiro artefato do corpus feito para outros decidirem `[M]` §8.4 |
| **Critério novo proposto** `[H]` | Validação externa conta como calibração quando **o validador tem exposição à consequência** (paga, executa, ou perde algo se estiver errado). Um modelo de linguagem, um documento e um diagrama não têm. Um "sim" do Victor com valor e data tem |
| **Decisão exclusiva de Gabriel** | Ratificar T8. Adotar ou não o critério de exposição à consequência. |

### 5.5 Consequência formal

Enquanto o A5 não fechar, **nada disto é estado-base** — nem P1–P6, nem H1–H3, nem T7/T8, nem o
Ato 5, nem a tese central deste material `[R]`. Este plano cita todos como candidatos pendentes,
nunca como fatos consolidados.

---

## 6. Sequência de execução — três horizontes

Regra de redação: nenhum item contém "explorar", "estudar", "aprofundar", "mapear" ou "avaliar".
Todo item tem um artefato e um estado binário verificável por terceiro.

### 6.1 Horizonte 1 — até **2026-08-11** (14 dias)

| # | Entregável | Critério de pronto (binário) |
|---|---|---|
| 1 | **Rodada 01 fechada.** As 4 perguntas respondidas dentro de `rodadas/2026-06-15-rodada-01.md`, com veredito por pergunta: RATIFICADO / REJEITADO / ADIADO-COM-DATA | O arquivo contém 4 vereditos e a seção 5 deixa de se chamar "PAUSA". Commit datado |
| 2 | **`ESTADO.md` criado.** Cada item de P1–P6, H1–H3, T1/T3/T4/T7/T8 e Ato 5 marcado com um dos três estados acima | Arquivo existe e a contagem de itens sem estado é **zero** |
| 3 | **Pergunta comercial enviada ao Victor** (texto literal em §2.3) e **respondida por escrito** | A resposta (sim/não + valor + prazo + acesso a dados, ou a recusa) está colada em `veiculos/occa.md`. "Ainda não respondeu" em 2026-08-11 conta como **não** |
| 4 | **API key fora do cliente** no `massa-oportunidade`: chamada à API passa por rota de servidor | A chave não aparece no bundle servido; verificado por inspeção da aba de rede. Screenshot ou log anexado ao commit |
| 5 | **Contagem de horas por veículo**, 14 dias, granularidade diária | Tabela com 14 linhas e 5 colunas em `ESTADO.md`. Sem estimativa retroativa: se não foi registrado no dia, entra como 0 |
| 6 | **A partir de 2026-07-29, zero artefatos conceituais novos.** Nenhum documento, diagrama, deck ou mockup sobre VSM, OCCA, Identity OS ou qualquer conceito novo. Os seis arquivos de 2026-07-28 (`VSM-IDENTITY-OS.md`, `planos/01`, `planos/02`, `prompts/00`, `prompts/01`, `AUDITORIA-2026-07.md`) são **dívida pré-existente**: recebem uma linha de estado cada em `ESTADO.md` e não contam para este critério | `git log` a partir de 2026-07-29 não contém arquivo novo além de `ESTADO.md` e `veiculos/occa.md`; edições nos existentes são permitidas apenas na classe §7.3 (remover e subordinar, nunca ampliar escopo) |

### 6.2 Horizonte 2 — até **2026-10-26** (90 dias)

Nenhum item deste horizonte inicia antes de os itens 1–4 do horizonte 1 estarem concluídos.

| # | Entregável | Critério de pronto (binário) |
|---|---|---|
| 7 | **Módulo de oportunidades em beta com 20–50 oportunidades reais** (gate-#1, critério go/no-go do doc 04) | Contagem de oportunidades reais ≥ 20, com fonte verificável, acessível a pelo menos 1 usuário externo. Registrado em `ESTADO.md` com data |
| 8 | **Decisão OCCA registrada e encerrada.** Se item 3 = "sim": contrato/proposta aceita com escopo, valor, prazo e acesso a dados. Se "não": OCCA marcada ARQUIVADA-ATÉ-NOVO-FATO | `veiculos/occa.md` termina com uma das duas linhas. Estado "em conversa" não é um estado permitido |
| 9 | **Teste de existência do `VSM-IDENTITY-OS.md` executado em 2026-08-27** conforme o critério que o próprio documento fixou | Ou o documento foi consultado para decidir a pergunta 2 (com a decisão citada e datada), ou foi **deletado** e a deleção registrada em `ESTADO.md` como evidência a favor do anti-padrão 1 |
| 10 | **Eric e Casarão resolvidos.** Cada um recebe uma linha com fato verificável (escopo + pagante + data) ou sai da lista de veículos | `ESTADO.md` tem 3 ou 5 veículos, nunca 5 com 2 vazios |
| 11 | **Rodada 02**, iniciada **somente após** o item 7 ou o item 8="sim", e começando pela checagem das 4 perguntas | `rodadas/2026-XX-rodada-02.md` existe, sua seção 1 é a checagem do A5 anterior, e sua seção 6 traz o delta do A6 |
| 12 | **Zero linhas do pipeline automatizado** enquanto nenhum gate estiver atingido | `git log` sem código de pipeline. Verificação: `grep` por chamadas de LLM no repo retorna vazio |

### 6.3 Horizonte 3 — depois, e **só** com um gate declarado atingido

Nenhum item abaixo é autorizado por este plano. Ficam registrados para que a ordem exista quando
a autorização vier.

| # | Entregável | Pré-condição dura | Critério de pronto |
|---|---|---|---|
| 13 | Pipeline mínimo: A1+A2+A3 sobre corpus bruto, A4 em Postgres. Sem UI, sem agentes decorativos | Gate do doc 05 atingido por (a) ou (b), declarado em `ESTADO.md` | **Uma decisão real** tomada a partir de um output do pipeline, com data, veículo e o output citado |
| 14 | A5 organizacional especificado: dono, prazo, quorum e default de silêncio | Item 8 = "sim" | As 4 propriedades estão escritas antes de qualquer extração institucional. Sem elas, instalação organizacional é proibida (T10) |
| 15 | A6 institucional: versionamento de crença — a instituição registra que pensava X e passou a pensar Y | Item 13 concluído | Existe pelo menos 1 delta institucional registrado. É a lacuna 5 da OCCA e o resíduo mais importante do motor |
| 16 | Radar S4 (a maior lacuna declarada da OCCA) | Itens 13 e 14 | Um edital real classificado pelo radar e a classificação confrontada com o resultado |

**Não estão no plano, em nenhum horizonte:** os 10 agentes de IA da OCCA, o Sistema de Atenção
codificado, tela de Constituição/Missão/Valores, esquema de dados único pessoa+organização,
qualquer novo diagrama. Motivos em `VSM-IDENTITY-OS.md` §9.1.

---

## 7. A contenção (P6)

P6 — guardrails contra si mesmo — está **escrito e não operado** `[R]`. Escrever mais um guardrail
sem gatilho e sem consequência é continuar não operando. Portanto, cada item abaixo tem gatilho
observável e consequência automática.

### 7.1 Condições sob as quais este plano deve ser ABANDONADO

| # | Gatilho (observável) | Consequência automática |
|---|---|---|
| A1 | Em **2026-08-11**, os itens 1–4 do horizonte 1 não estão concluídos | O plano é declarado falho em `ESTADO.md`. Nenhum item do horizonte 2 é iniciado. Os horizontes 2 e 3 são deletados deste arquivo |
| A2 | Qualquer item do horizonte 3 é iniciado sem gate declarado | Abandono imediato. O código é revertido. É a violação do único gate não negociável do corpus |
| A3 | Aparece um **décimo conceito forte** e produz artefato antes de o horizonte 1 fechar | Abandono. O plano falhou no que ele existia para conter |
| A4 | A resposta do Victor é "não" e a OCCA continua consumindo horas depois de 2026-10-26 | Abandono e registro: T4 venceu; o problema não é falta de plano, é falta de recusa |
| A5 | Este plano completa 30 dias sem ter sido citado numa decisão datada | Deleção, pelo anti-padrão 3, junto com `VSM-IDENTITY-OS.md` (§7.4) |

### 7.2 Sinais de que a reancoragem venceu de novo

Sinais precoces, ordenados do mais barato de detectar ao mais tardio. Qualquer um deles ligado
por 7 dias consecutivos exige parar e reler §1.

| # | Sinal | Por que é diagnóstico |
|---|---|---|
| S1 | Um documento novo aparece no repo que não é `ESTADO.md`, `veiculos/*.md` ou uma rodada | O corpus tem 0/5 ações executadas e N documentos. A razão documento:execução é a métrica do anti-padrão 1 |
| S2 | A frase "isso reposiciona a tese" (ou variação) aparece por escrito | É a assinatura literal de H3 |
| S3 | Um diagrama, deck, mockup ou paleta é produzido | F4: a conversa de origem produziu 20 críticas e terminou em prompt de imagem. É o desfecho característico |
| S4 | Surge proposta de **renomear** o Identity OS (para "Continuity OS", "Sistema Cognitivo", etc.) | T9 é real, mas renomear antes de executar é reancoragem sobre o nome — a forma mais barata de sentir progresso |
| S5 | Aparece uma lista de leituras (Beer, Ashby, Wardley, Gorelkin) como próximo passo | Erudição é o combustível de H3. O material já importou 5 autores sem verificar nenhum caso `[M]` F6 |
| S6 | Um quinto/sexto candidato a veículo entra na conversa | T4 ampliada. Cada nova tese gera um novo candidato a receita, que gera mais dispersão — o loop nomeado `[R]` |
| S7 | A resposta a "o que você fez esta semana?" é um insight | Insight não é estado binário. O plano inteiro existe para que a resposta seja um item de §6 |

### 7.3 Assimetria deliberada

Este plano permite **remover** itens (arquivar veículo, deletar documento, encerrar track) sem
autorização, e **proíbe adicionar** qualquer item conceitual sem gate. A assimetria é
intencional: o sujeito tem histórico comprovado de adição e histórico nulo de subtração. Um
guardrail simétrico seria neutro, e neutro é o que não funcionou nas últimas 8 vezes.

### 7.4 O teste de uma pergunta — a executar em 2026-08-27

> **"Desde 2026-07-28, qual decisão concreta foi tomada de forma diferente por causa deste plano?
> Nomeie a decisão, a data e o veículo."**

Regras de correção, sem apelação:

- **Passa** se a resposta for uma decisão com nome, data e veículo — inclusive uma decisão
  negativa (arquivar a OCCA, encerrar o Casarão, recusar a substituição da tese).
- **Falha** se a resposta for um documento, um diagrama, um entendimento, um esclarecimento, uma
  arquitetura ou "ficou mais claro".
- **Falha** se a resposta citar este plano como a própria decisão. Escrever o plano não é decidir.
- Em caso de falha: este arquivo e o `VSM-IDENTITY-OS.md` são deletados no mesmo commit, e a
  deleção é registrada em `ESTADO.md` como a evidência mais forte já produzida a favor do
  anti-padrão 1. A deleção **é** o resultado do experimento, não um fracasso dele.

---

## 8. Risco de posicionamento: dois mercados, um fundador solo

**Pergunta:** Massa Hub (creator economy) + consultoria institucional (VSM/OCCA/terceiro setor)
para um fundador solo — isso é **P3** (commodity vs. moat: um motor, dois mercados, ativo
compartilhado) ou **T4** (foco vs. o que paga: receita que dispersa)?

### 8.1 O argumento P3, na sua versão mais forte

O motor é o ativo; os mercados são canais. Consultoria institucional paga hoje e financia o
produto; o produto escala depois. Cada instalação organizacional endurece o motor com dados
reais, o que o produto sozinho demoraria anos para conseguir. Isto é exatamente o que "Motor vs.
Veículo" autoriza (R8) — e o material do VSM é bom o bastante para sustentar uma oferta.

### 8.2 O teste que o argumento não passa

Moat exige **acumulação no mesmo ativo**. Testando dimensão por dimensão:

| Dimensão | Acumula entre os dois mercados? | Detalhe |
|---|---|---|
| Pipeline (6 agentes) | **Sim** | É o único item que acumula de verdade |
| Grafo / dados | **Não** | Grafo de creators e grafo institucional não se somam. Nenhum output de um melhora o outro |
| Rede / distribuição | **Não** | Creators e marcas não indicam OSCs; OSCs não indicam creators |
| Ciclo de venda | **Não** | Produto self-serve × relacionamento B2B/terceiro setor com calendário de editais |
| Comprador | **Não** | Creator/marca × liderança institucional |
| Preço e forma de receita | **Não** | Assinatura/take rate × projeto |
| Regime do motor | **Não** | Pessoa × organização: fontes múltiplas, A5 com dono, identidade em 3 camadas. Configurações diferentes do mesmo motor |
| Pressuposto de design | **Conflitante** | H1 (single-player by design) sobrevive no regime pessoal e **quebra** no institucional: os artefatos da OCCA são explicitamente multi-ator, para "apoiar a tomada de decisão da liderança" `[M]` §8.4 |

**1 de 8.** E a única dimensão que acumula é o **método** — precisamente a camada que P3 classifica
como **commodity**: pipelines de extração serão infraestrutura banal em poucos trimestres. O que é
defensável é o grafo e a rede numa vertical. Os dois mercados não compartilham nem grafo nem rede.

### 8.3 Veredito

**É T4, não P3.** Sem eufemismo: dois mercados com um solo founder, compartilhando apenas a camada
commodity, é a definição operacional de "plataforma horizontal" — o caminho que o próprio corpus
nomeia como *"o mais sedutor e o mais mortal para um solo. Verticalizar"* `[R]` §9. O fato de o
compartilhamento ser um motor elegante em vez de um framework genérico não muda a economia; muda
só o quanto a decisão parece justificada por dentro. É a mesma armadilha com melhor argumentação.

Reforço empírico: T4 já está registrada como **ATIVA, ampliada** — *"cada nova tese gera um novo
candidato a fonte de receita, que gera mais dispersão. Loop."* `[R]`. A OCCA é a instância mais
recente do loop, e é a mais convincente justamente porque é a mais bem fundamentada.

### 8.4 A única configuração em que os dois coexistem sem ser T4

Existe uma, estreita, e ela precisa ser dita para o veredito não ser dogmático `[H]`:

> Consultoria institucional como **financiamento de P&D do mesmo ativo** — não como segunda linha
> de produto.

Quatro condições, todas necessárias, todas verificáveis:

| # | Condição | Verificação |
|---|---|---|
| 1 | **Um cliente por vez.** Nunca dois engajamentos institucionais simultâneos | Contagem em `ESTADO.md` |
| 2 | **Teto de horas declarado antes de assinar** (proposta: ≤ 30% das horas semanais registradas) | Tabela de horas do item 5 do horizonte 1 |
| 3 | **O entregável ao cliente é um output do motor**, não um relatório artesanal. Se der para entregar sem o pipeline, não é P&D — é serviço | O entregável é reproduzível rodando o pipeline sobre o corpus do cliente |
| 4 | ~~**Gabriel retém o aprendizado do motor**; o cliente retém o output sobre si~~ → **SUPERADA em 2026-07-29.** O plano acordado é vender o próprio sistema como produto/serviço da OCCA, o que rompe esta condição por desenho. Ela é substituída pela escolha de estrutura em §2.4, que precisa ser feita explicitamente | Estrutura definida por escrito antes da próxima entrega de arquitetura |

Fora dessas quatro, é T4. E note que a **condição 3 é exatamente o predicado B3 do gate do
doc 05** — o que significa que o gate já continha esta análise inteira, escrito em uma linha, em
junho. Este plano não descobriu nada aqui: apenas verificou que a regra existente estava certa.
O que faltava não era a regra. Era obedecê-la.

---

## 9. Resumo executivo

| Pergunta | Resposta |
|---|---|
| Este material é a nona reancoragem ou uma travessia de gate? | ~~Nona reancoragem~~ → **REVOGADO em 2026-07-29** (ver caixa em §1). O VSM veio de Victor como diretriz de um projeto real; Gabriel foi convidado a desenhar a arquitetura. Não é expansão empurrada de dentro, é demanda puxando de fora. O veredito original inferiu proveniência a partir de coincidência temporal |
| A OCCA passa pela porta (b)? | ~~Não hoje, 0/8 condições~~ → **PARCIAL desde 2026-07-29.** B1, B3 e B4 satisfeitos (§2.2); **B2 aberto** e transformado em pergunta de **estrutura**, não de existência. Desbloqueio = estrutura de propriedade escrita (§2.4), não a pergunta de §2.3 |
| Qual veículo recebe a primeira instalação? | **Gabriel (pessoal)**: fechar a Rodada 01 até 2026-08-11. Escolha deliberadamente pequena, para que a capacidade fique com Massa Hub |
| O material fecha alguma das 4 perguntas? | Só a **pergunta 3**, por tabela: legibilidade **refina**, não substitui. As outras três ganham evidência; a ratificação é do sujeito |
| Dois mercados = P3 ou T4? | **T4.** Acumulam em 1 de 8 dimensões, e a única que acumula é a camada commodity |
| Qual o teste de 30 dias? | "Qual decisão concreta foi tomada de forma diferente por causa deste plano — nome, data, veículo?" Falha ⇒ este arquivo e o `VSM-IDENTITY-OS.md` são deletados (§7.4) |
