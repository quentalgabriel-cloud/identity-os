# Plano 01 — Diagnóstico Organizacional: rodar o Identity OS sobre uma organização

> **SUSPENSÃO LEVANTADA — 2026-07-29.** A suspensão imposta pela auditoria (C2) apoiava-se em
> `planos/02` §2.3, *"nenhuma hora deve ser alocada à OCCA"*, que por sua vez apoiava-se na
> premissa de que a OCCA era uma tentação a resistir. **Falso:** Victor convidou Gabriel para
> desenhar a arquitetura, o VSM veio como diretriz do projeto, e a entrega já ocorreu. Proibir
> horas num trabalho que já começou não é guardrail, é ficção.
>
> **O que permanece bloqueante** não é a alocação de horas — é a **estrutura de propriedade**
> (`planos/02` §2.4). O objetivo acordado é validar o sistema na OCCA e vendê-lo como
> produto/serviço da OCCA; enquanto prestação, sociedade ou licença não estiver escolhida por
> escrito, cada entrega aumenta o valor de um ativo dentro do veículo comercial de outra pessoa.
> **Executar o diagnóstico é permitido. Entregar mais arquitetura antes da estrutura, não.**

**Caso:** OCCA
**Data:** 2026-07-28 · **Corrigido:** 2026-07-29
**Status:** protocolo **executável**, condicionado à estrutura de §2.4 do `planos/02`.
**Não autorizado a virar software.**
**Autor do motor:** Gabriel Quental (Identity OS, 6 agentes / 5 memórias / Graph of Self)

---

## 0. Preâmbulo obrigatório — leia antes de executar qualquer coisa

### 0.1 Convenção de lastro

| Marca | Significado |
|---|---|
| `[LIT]` | Literal no material (HTMLs da OCCA, diagrama-mãe, conversa VSM, repo Identity OS). |
| `[INF]` | Inferência minha a partir do material. Plausível, não verificada. |
| `[?]` | Não sabemos. Só a OCCA responde. |
| `[HIP]` | Hipótese de desenho deste plano. Existe para ser falseada na execução. |

Regra: nenhuma frase deste plano sobre a OCCA real é `[LIT]` a menos que esteja marcada.
**Tudo que o material contém é uma modelagem da OCCA feita a partir de um documento de
requisitos — não a partir da operação.** Ver 0.3.

### 0.2 A tese que este plano testa (não assume)

> O Identity OS é o S5+S4 reflexivo de um sistema viável. O VSM é a forma que o Identity OS
> assume quando o sujeito é uma organização em vez de uma pessoa.

Status: **hipótese não testada, zero casos executados.** Este plano é o desenho do primeiro
teste. Três resultados possíveis, todos aceitáveis:

- **Confirmação:** os 6 agentes rodam sobre a OCCA e produzem um mapa operacional com a mesma
  estrutura da Rodada 01 pessoal, e o mapa é usado para decidir algo.
- **Refutação parcial:** o motor roda mas o produto não é S5+S4 — é outra coisa (ex.: um
  instrumento de S3\*, auditoria da distância entre relatório e realidade). Isso seria um
  resultado *melhor* que a tese original, porque mais modesto e verificável.
- **Refutação total:** o motor não transpõe. Numa pessoa, sujeito = validador = beneficiário.
  Numa organização os três se separam, e o gate A5 (validação humana) não tem dono legítimo.
  Se a seção 8 deste plano não convencer, a tese cai aqui.

Falseador declarado, no espírito de `[LIT]` "minha intenção não será provar que as nossas ideias
estão certas. Será exatamente o contrário" (conversa VSM, l.1489-1491).

### 0.3 O defeito que este plano existe para corrigir

O material da OCCA emite ~20 diagnósticos sobre a organização a partir de **um único PDF de
requisitos**, sem contato com a operação. Ele viola o próprio critério que enuncia:

> `[LIT]` "Você não descobre quais são os verdadeiros S2 ou S3 numa sala de reunião. Você
> descobre observando seis meses de operação." (l.2041-2043)

Consequência prática: **quase tudo que "sabemos" sobre a OCCA é diagnóstico de documento, não
de organização.** Este plano separa as duas coisas de forma rígida (seção 1) e desenha a coleta
que falta (seções 3-4).

### 0.4 Pré-condições de execução — não negociáveis

| # | Pré-condição | Fonte | Estado em 2026-07-28 |
|---|---|---|---|
| PC1 | As **4 perguntas de validação humana da Rodada 01 pessoal** respondidas. O PLAYBOOK manda literalmente: *"começar a próxima rodada pela checagem das 4 perguntas de validação humana acima, antes de qualquer nova extração."* | rodada 01, PLAYBOOK | **ABERTO desde 2026-06-15.** Rodar a organizacional antes disso é contornar o A5 pela segunda vez. |
| PC2 | A OCCA é um **engajamento de consultoria pago que exige o pipeline** — ou este plano executa apenas em modo Rodada 00 (seção 10.1), manual, sem construir nada. | doc 05, gate de reativação | `[?]` Não declarado no material. **Declare explicitamente antes de executar a Rodada 01.** |
| PC3 | Existe uma **decisão concreta** que o diagnóstico vai informar (um edital, um processo, uma contratação, um desenho de ERP). Se não existe, anti-padrão 3 reprova o plano inteiro: *"se não vai ser consultado para decidir, não entra."* | README, anti-padrão 3 | `[?]` |
| PC4 | Consentimento informado por escrito de todos os entrevistados e autorização formal para acessar arquivo, financeiro e (se aplicável) mensageria. | seção 9 | `[?]` |

**PC1 e PC3 são bloqueantes para a Rodada 00.** PC2 e PC4 são bloqueantes adicionais para a
Rodada 01. Sem PC2, nada de automação, nada de agente em produção, nada de ERP — o gate do
doc 05 continua fechado e é "não negociável".

### 0.5 O que este plano não é

- **Não é a construção do Sistema Cognitivo Institucional.** O diagrama-mãe da OCCA descreve um
  alvo; este documento descreve um **diagnóstico** que deve preceder qualquer construção.
  `[LIT]` "Construiria primeiro algo extremamente simples. Quase decepcionantemente simples."
- **Não é um ERP, nem requisitos de ERP.**
- **Não autoriza o pipeline automatizado do Identity OS.** Os 6 agentes rodam **manualmente**,
  por um humano com LLM de apoio, exatamente como a Rodada 01 pessoal.

---

## 1. O SUJEITO — o que a OCCA é, o que inferimos, e o que só ela responde

### 1.1 O que o material efetivamente afirma `[LIT]`

Tudo abaixo vem do diagrama-mãe, dos dois HTMLs e da conversa VSM. **Nada vem da OCCA falando
sobre si mesma na operação.**

| Domínio | Conteúdo literal | Onde aparece |
|---|---|---|
| Unidades operacionais (S1) | Projetos · Pessoas & Times · Financeiro · Comunicação · Educação · CRM & Parceiros · Eventos · Jurídico · Outros Processos | diagrama, faixa 5 |
| Glosas das unidades | Projetos "ações, entregas" · Pessoas "alocação, papéis" · Financeiro "orçamento, fluxo" · Comunicação "mensagens" · Educação "formação" · CRM "relacionamento" · Eventos "agenda" · Jurídico "contratos, risco" | Cockpit 1B |
| O que a operação gera | ações · documentos · reuniões · decisões · mensagens · indicadores · feedbacks | diagrama, faixa 5 |
| Ambiente externo relevante | Mercado · Legislação · Parceiros · Editais/Oportunidades · Universidades/Pesquisa · Notícias/Mídia · Redes Sociais · Mudanças Tecnológicas · Usuários/Comunidade · Concorrentes | diagrama, cartão 1 |
| Tensões nomeadas | Prazo Crítico · Parceiro Inativo · Novo Edital · Conflito de Agenda · Fluxo de Caixa · Risco Jurídico · Sobrecarga · Mudança Política | diagrama, cartão 2 |
| Modo de vida declarado | "a própria OCCA trabalha justamente olhando oportunidades" / "vive de editais/oportunidades" | conversa VSM, l.371-377 |
| Território como eixo | "aderência ao território" aparece como critério de avaliação de edital | percurso, passo 4 |
| Frase-alvo do doc original | "A OCCA quer escalar mantendo a equipe enxuta" | conversa VSM, l.909 |
| Existe um doc de requisitos | `OCCA-ERP-Requisitos-Negocio-v3.md` | conversa VSM |
| Existe um interlocutor | Victor — "Victor está desenvolvendo um produto" | conversa VSM, l.176, 1758-1783 |

Um nome próprio aparece num exemplo de sobrecarga ("Vitória fica sobrecarregada", l.219 da
mina-vsm). **Não tratar como pessoa real da OCCA** — o contexto é ilustrativo e não verificado.

### 1.2 O que estamos inferindo `[INF]`

Marcado porque este é o ponto onde um diagnóstico ruim nasce.

| # | Inferência | Base | Força |
|---|---|---|---|
| I1 | A OCCA é uma organização do terceiro setor / instituição cultural-educacional que capta via editais públicos e privados | "editais", "captação", "territórios", "educação", "Causa Justa", "prefeitura em troca de gestão" | alta |
| I2 | A receita é predominantemente por projeto, não recorrente | modo de vida via editais + tensão "Fluxo de Caixa" | média-alta |
| I3 | A equipe é pequena e sobrecarregada | "escalar mantendo a equipe enxuta" + tensão "Sobrecarga" | média |
| I4 | A coordenação real acontece em canais informais (mensageria), não no sistema | S1 lista "Comunicação — mensagens" e a Memória lista "Mensagens" como tipo de nó | média |
| I5 | Há dependência de relação com poder público (prefeituras) | "Mudança Política" como tensão + exemplo da "prefeitura em troca de gestão" | média-alta |
| I6 | Não existe hoje nenhum sistema que faça o papel de S4 | `[LIT]` "o S4 quase não existe" — mas isso é diagnóstico do *documento*, não da *prática*. Pode haver S4 informal na cabeça de uma pessoa | **baixa — é a inferência mais perigosa do conjunto** |
| I7 | A "Causa Justa" é um artefato institucional existente e nomeado | citada como algo que "o sistema guarda" | média |

**I6 merece destaque.** O material trata "o S4 quase não existe" como achado sobre a OCCA. É um
achado sobre um documento de requisitos de ERP — documentos de ERP raramente têm módulo de
inteligência ambiental, e isso não implica que a organização não faça inteligência ambiental.
`[HIP]` A previsão mais provável é a oposta: a OCCA tem um S4 **hiperativo e não formalizado**,
concentrado em 1-2 pessoas, invisível ao sistema. Essa distinção muda completamente a
recomendação: não é "construir um Radar Estratégico", é "tornar legível o radar que já existe
numa cabeça só" — o que é P2 (organizar o que já existe), não construção nova.

### 1.3 O que só a OCCA pode responder `[?]`

Ordenadas por impacto no diagnóstico. As 12 primeiras são bloqueantes: sem elas, a Rodada 01
não sai do lugar.

**Bloco A — identidade jurídica e escala (bloqueantes)**
1. Qual a forma jurídica, o ano de fundação e o número de pessoas (CLT, PJ, bolsistas, voluntários)?
2. Qual o orçamento anual dos últimos 3 anos, e a proporção entre editais públicos, privados, doação e receita própria?
3. Quantos projetos ativos simultâneos, hoje? E o pico dos últimos 24 meses?
4. Quantos editais foram submetidos nos últimos 24 meses, e quantos aprovados?

**Bloco B — decisão (bloqueantes)**
5. Quem pode dizer "sim" a um edital sem consultar mais ninguém? E "não"?
6. Qual foi a **última oportunidade recusada** e por quê? Onde esse "não" está registrado?
7. Qual foi a última decisão que a organização revisou — pensava X, passou a pensar Y?
8. Existe algum documento que a organização de fato consulta antes de decidir? Qual? Quando foi aberto pela última vez?

**Bloco C — operação real (bloqueantes)**
9. Onde a coordenação realmente acontece: reunião, WhatsApp, planilha, e-mail, presencial?
10. Quais reuniões são recorrentes, com que frequência, quem participa, e são gravadas?
11. Que sistemas existem hoje (planilhas, Drive, CRM, financeiro, gestão de projetos) e quais estão de fato em uso diário?
12. O que já morreu? Que ferramenta/processo/planilha foi adotado e abandonado nos últimos 3 anos, e por quê?

**Bloco D — território, parceiros, jurídico, financeiro**
13. Quais territórios, e o que define um território como "da OCCA"?
14. Quem são os 10 parceiros mais relevantes e o que cada um efetivamente entrega?
15. Já houve conflito jurídico, glosa de prestação de contas ou inadimplência de repasse? Como foi resolvido?
16. Qual o horizonte de caixa hoje, em meses, sem nova captação?
17. Existe um documento de Missão/Visão/Valores/Causa Justa? Quem o escreveu, quando, e quem participou?
18. Que dados a OCCA é obrigada a produzir para financiadores (prestação de contas, indicadores, relatórios)?

**Bloco E — sobre o próprio projeto de sistema**
19. Quem é o cliente do ERP: a liderança, a coordenação de projetos, ou o financiador?
20. Qual decisão concreta este diagnóstico precisa informar? (= PC3)
21. Este é um engajamento pago que exige o pipeline? (= PC2)

**Regra:** perguntas 1-12 vão para uma sessão única de 90 minutos com quem tem acesso aos
números, **antes** de qualquer entrevista qualitativa. Elas são fatos, não opinião — e coletá-las
junto com opinião contamina as duas coisas.

---

## 2. OS 6 AGENTES EM REGIME ORGANIZACIONAL

Cada agente muda de natureza ao passar de pessoa para organização. A tabela por agente traz
**entrada · saída · quem valida · risco específico do regime organizacional**. O risco é a coluna
que não existe no regime pessoal.

### A1 — Orquestrador (escopo e recusa)

| | |
|---|---|
| **Entrada** | Respostas ao bloco A-E da seção 1.3 + inventário de fontes (seção 3) + a decisão concreta de PC3. |
| **Saída** | **Plano de extração com foco declarado e recusa declarada**: 3-5 focos, e uma lista explícita do que esta rodada **não** vai olhar. |
| **Quem valida** | O contratante do diagnóstico + um segundo ator com interesse divergente (ver seção 8). Duas assinaturas, não uma. |
| **Risco do regime org** | **Captura do escopo.** Numa pessoa, o sujeito não tem incentivo para excluir o que o incomoda. Numa organização, quem paga define o foco — e o foco tende a excluir precisamente a disfunção da própria liderança. Sintoma: o plano de extração não contém nenhum foco que possa produzir um achado desconfortável para quem o aprovou. |
| **Guardrail** | Regra da **recusa simétrica**: para cada foco escolhido, escrever qual achado incômodo ele poderia produzir. Se nenhum dos focos pode incomodar o contratante, o plano é reprovado e refeito. |
| **Análogo VSM** | Sistema de Atenção (7 filtros). `[HIP]` A1 é o filtro humano; o Sistema de Atenção é a versão automatizada — e a automação só é legítima depois que o A1 manual rodou pelo menos duas vezes e se sabe o que ele descarta. |

### A2 — Chunking semântico (descarte)

| | |
|---|---|
| **Entrada** | Corpus bruto organizacional: atas, propostas de edital submetidas, pareceres de aprovação/reprovação, contratos, transcrições de reunião, planilhas de orçamento, exports de grupos de mensageria (se autorizado), calendário, histórico de versões do Drive. |
| **Saída** | **Unidades de sentido organizacionais** — não parágrafos. Critério transposto da Rodada 01 ("decisões, afirmações de valor, mudanças de posição") para: <br>(a) **decisão com consequência** (alguém escolheu A e não B, e algo aconteceu depois); <br>(b) **recusa** (alguém disse não); <br>(c) **exceção** (a regra foi quebrada e ninguém registrou por quê); <br>(d) **mudança de posição** (a organização pensava X, passou a pensar Y); <br>(e) **atrito recorrente** (a mesma fricção aparece em 3+ registros distintos). |
| **Quem valida** | Ninguém valida o chunking. Ele é auditável: cada unidade carrega ponteiro de origem (arquivo, data, trecho). Sem ponteiro, a unidade é descartada. |
| **Risco do regime org** | **O defeito herdado da Rodada 01, agravado.** O PLAYBOOK registra: "sem acesso ao histórico bruto, a extração depende dos docs já destilados — risco de herdar os vieses da destilação". Numa organização isso é pior por uma razão estrutural que o próprio material nomeia: `[LIT]` "Beer criou o S3\* porque **relatórios filtram a realidade** — não por má fé, mas porque toda organização filtra informação." Ata é relatório. Se o A2 roda só sobre atas e relatórios, ele extrai a **identidade declarada** e a chamará de identidade real (ver risco R3, seção 9). |
| **Guardrail** | **Regra 2/3 de proveniência:** no mínimo 1/3 das unidades de sentido deve vir de fonte não-editada (transcrição bruta, mensageria, planilha operacional, extrato). Se não for possível atingir 1/3, o diagnóstico é publicado com a marca **"baseado apenas em fontes editadas"** no cabeçalho — e o valor do S3\* cai a zero. |

### A3 — Extração de padrões (nomeação)

| | |
|---|---|
| **Entrada** | Unidades de sentido do A2. |
| **Saída** | Quatro saídas tipadas, mantidas separadas (colapsá-las destrói o A5): <br>**PO1..POn — padrões de decisão organizacionais** (comportamento repetido: "o que a OCCA faz"); <br>**HO1..HOn — heurísticas institucionais implícitas** (regra obedecida e nunca escrita); <br>**VO1..VOn — valores em ação** (o que é sacrificado por quê — inferido de trade-offs reais, nunca do documento de valores); <br>**BO1..BOn — vieses institucionais a vigiar**. |
| **Quem valida** | As três câmaras da seção 8, com quorum. |
| **Risco do regime org** | **Confundir valor declarado com valor em ação.** Numa pessoa, o sujeito sabe quando está mentindo para si mesmo e o A5 o confronta. Numa organização a mentira é distribuída: ninguém mente, e mesmo assim a soma dos relatos não corresponde à prática. Segundo risco: **um padrão organizacional pode ser o padrão de uma única pessoa** com poder — e ser nomeado como institucional. |
| **Guardrail** | Todo padrão `PO` exige **três instâncias independentes** em pelo menos **duas fontes de tipo diferente** (ex.: uma proposta + uma transcrição). Todo padrão exige um **contraexemplo procurado ativamente** — o extrator deve registrar "procurei um caso em que a OCCA fez o contrário e encontrei / não encontrei". Todo padrão exige **atribuição de escopo**: institucional, de uma área, ou de uma pessoa. |
| **Nota** | Valores em ação só se extraem de **trade-offs**. Pergunta operante: "o que a organização abriu mão, e em favor de quê?" O documento de valores não é evidência de valor; é evidência de aspiração. |

### A4 — Grafo de conhecimento (relação)

| | |
|---|---|
| **Entrada** | PO/HO/VO/BO do A3 + entidades organizacionais (projetos, parceiros, territórios, financiadores, capacidades, decisões). |
| **Saída** | **Arestas tipadas**, mesmo vocabulário da Rodada 01: `gera`, `tensiona`, `colide com`, `realimenta`, `existe para conter`, `irriga`, `refina ou substitui?`. Mais três arestas específicas do regime organizacional: `depende de` (ponto único de falha), `compensa` (o informal que cobre o formal que não funciona), `bloqueia`. |
| **Quem valida** | O grafo **estrutural** vai às três câmaras. O grafo **com nomes de pessoas não vai a lugar nenhum** — ver risco. |
| **Risco do regime org** | **O grafo relacional vira mapa político.** Este é o agente de maior rendimento do pipeline (`[LIT]` PLAYBOOK: "a camada de grafo é onde o valor apareceu — relações, não fatos") e é também o mais perigoso numa organização. Uma aresta `Pessoa X ──bloqueia──> Projeto Y` é uma arma, não um diagnóstico. Segundo risco: **falsa raiz comum** — numa pessoa, achar a raiz única é plausível; numa organização, forçar uma raiz única é o vício do consultor. |
| **Guardrail** | **Regra de nós:** os nós do grafo são **capacidades, papéis, projetos, decisões e tensões** — nunca pessoas nomeadas (seção 5). Onde uma pessoa é estruturalmente insubstituível, o nó é a **capacidade** e a aresta é `depende de: 1 portador` — o achado é o ponto único de falha, não o indivíduo. |
| **Rendimento esperado** | `[HIP]` É aqui que o diagnóstico não-óbvio da OCCA aparece. Candidato mais provável, dado o material: a mesma centralização que produz agilidade na captação (uma cabeça faz S4 inteiro, decide rápido) produz o gargalo de escala e a fragilidade institucional. Mesma raiz, dois efeitos — a forma isomórfica do achado central da Rodada 01 pessoal (`H3 ──produz──> insight E dispersão [mesma raiz]`). **Registrar como previsão antes da coleta, para poder errar publicamente.** |

### A5 — Validação humana (gate)

| | |
|---|---|
| **Entrada** | Grafo + padrões candidatos. |
| **Saída** | **Um conjunto pequeno de perguntas de decisão e uma PAUSA.** Máx. 6 perguntas. |
| **Quem valida** | **Esta é a pergunta que a seção 8 responde inteira.** Resposta curta: três câmaras (liderança, time, externo), com regra de discordância registrada e prazo. |
| **Risco do regime org** | Dois, opostos e ambos fatais. **(a) Captura:** se só a liderança valida, o motor vira instrumento de confirmação do poder — produz um retrato lisonjeiro com aparência de rigor. **(b) Deadlock:** o A5 pessoal é bloqueante e sem timeout, e a Rodada 01 está parada nele há 6 semanas. Numa organização com múltiplos validadores, a probabilidade de deadlock é maior, não menor. |
| **Guardrail** | Prazo (10 dias úteis), quorum, **default explícito** para não-resposta ("não validado" ≠ "validado"), e **registro de discordância como achado** — a divergência entre câmaras é dado, não ruído. Detalhe na seção 8. |

### A6 — Rastreio de evolução (delta)

| | |
|---|---|
| **Entrada** | Resultado validado + estado-base organizacional anterior. |
| **Saída** | **Delta**, com o vocabulário de status da Rodada 01: CONFIRMADO · INTENSIFICADO · AGRAVADA · ATIVA · inalterada · nova. Mais o **PLAYBOOK** da rodada (o que funcionou / o que quebrou / o que eu mudaria). |
| **Quem valida** | O delta não é validado — é comparação mecânica entre dois estados-base. O que se valida é o **estado-base**, no A5. |
| **Risco do regime org** | **(a) Delta fabricado.** Na Rodada 01 organizacional não existe estado-base anterior — logo, **não existe delta**. A tentação de manufaturar evolução comparando o mapa novo com o *documento de requisitos* é forte e ilegítima: comparar diagnóstico com aspiração produz um falso "vocês evoluíram". **(b) Memória de posição.** Registrar que a instituição pensava X e passou a pensar Y é, dentro de uma organização, também registrar **quem** mudou de posição. Isso pode ser usado contra pessoas. |
| **Guardrail** | Na Rodada 01, a seção "Delta de evolução" do mapa operacional é preenchida literalmente com **"não aplicável — primeira rodada, estabelecendo estado-base"**. Delta só existe a partir da Rodada 02, com no mínimo 90 dias de intervalo. Mudanças de posição são registradas no nível da **organização** ("a OCCA passou a recusar editais de X"), nunca no nível do indivíduo. |

### Lacuna que a arquitetura da OCCA tem e o motor cobre

`[LIT]` A lista dos 10 agentes de IA da OCCA (Resumo, Classificação, Busca Semântica, Síntese,
Recomendação, Auditoria, Correlação, Extração, Organização, Predição) **não contém validação
humana nem rastreio de evolução** — exatamente A5 e A6. Contraste direto: A5 e A6 são 2 dos 6
agentes do Identity OS, e a Rodada 01 está parada precisamente no A5.

**Leitura:** a arquitetura institucional automatizou os agentes fáceis (os que produzem texto) e
omitiu os dois que produzem contenção. Isso é a versão institucional do "P6 escrito e não
operado". Se a extensão organizacional contribuir com uma única coisa para a OCCA, que seja
**reinserir A5 e A6 na lista de 10** — e é uma contribuição de arquitetura, não de software.

---

## 3. COLETA SEM DISCIPLINA HUMANA

### 3.1 O princípio

> `[LIT]` "Toda informação manual tende a morrer."
> `[LIT]` "Quem vai alimentar isso na terça-feira às 17h42, quando estiver atrasado para outra reunião?"
> `[LIT]` (R5, harness engineering) "Não peça à IA para ter cuidado; desenhe o sistema onde o erro é difícil de cometer."

Transposto para coleta: **não peça disciplina; colete o exausto.** A organização já produz, sem
nenhum esforço adicional, uma quantidade enorme de sinal: propostas, contratos, extratos,
mensagens, calendários, versões de arquivo. O trabalho do diagnóstico é **ler o que já existe**
e devolver apenas uma pergunta: *confirma?*

### 3.2 Regra dos três atritos

| Nível | Regra | Aplicação |
|---|---|---|
| **Atrito zero** | A organização não faz nada. Nós lemos o que já está lá. | Padrão. 80% da coleta deve estar aqui. |
| **Atrito baixo** | A organização liga um interruptor uma vez (gravação automática de reunião, acesso a uma pasta). Custo único, benefício contínuo. | Aceitável. |
| **Atrito recorrente** | Alguém precisa preencher algo toda semana. | **PROIBIDO na Rodada 01.** Se o diagnóstico depender disso, o diagnóstico morre — e provará o ponto errado. |

Corolário: **nenhum formulário novo.** Nenhuma planilha nova a ser mantida. Nenhum campo
obrigatório. O único instrumento manual permitido é a confirmação semanal descrita em 3.4.

### 3.3 Fontes por razão sinal/atrito

Ordenado por **sinal ÷ atrito**, decrescente. "Sistema" indica o que a fonte ilumina.

| # | Fonte | Sinal | Atrito | O que revela | Sistema | Restrição |
|---|---|---|---|---|---|---|
| 1 | **Propostas de edital submetidas + resultado (aprovado/reprovado/pareceres)** | máximo | zero | Decisão com consequência medida. É a unidade nativa da OCCA. Revela critério real de escolha, linguagem institucional, promessas feitas. | S4, S5, S3 | — |
| 2 | **Contratos, aditivos, termos de parceria** | alto | zero | Limites que a organização de fato aceita e recusa. Cláusulas negociadas = valores em ação. | S5, S3, Jurídico | Confidencialidade |
| 3 | **Extrato/fluxo de caixa e orçamento realizado por projeto** | alto | baixo | Capacidade real vs. capacidade declarada. É o insumo primário do S3\*. | S3, S3\* | Sensível. Acesso nominal restrito |
| 4 | **Prestações de contas e relatórios a financiadores** | alto | zero | O que a organização é obrigada a medir — e o que ela mede só porque é obrigada. | S3, S1 | — |
| 5 | **Calendário compartilhado (24 meses)** | médio-alto | zero | Ritmo real, reuniões recorrentes, conflito de agenda, concentração de presença numa pessoa. Prova quantitativa de sobrecarga. | S2 | — |
| 6 | **Estrutura de pastas + histórico de versões do Drive** | médio-alto | zero | O que a organização considera digno de guardar; onde o trabalho de fato acontece; documentos mortos vs. vivos (última abertura). | Memória, S1 | — |
| 7 | **Atas e memórias de reunião existentes** | médio | zero | Decisões formais, vocabulário oficial. **Já filtrado** — ver risco do A2. | S3, S5 | Marcar como fonte editada |
| 8 | **Gravação+transcrição automática das reuniões recorrentes, daqui para frente** | máximo | baixo (setup único) | Coordenação real, dissenso, como a decisão de fato se forma. É a fonte que mais aproxima do "seis meses de operação". | S2, S3, S5 | Consentimento explícito; aviso em toda sessão |
| 9 | **Grupos de mensageria operacionais (export por período delimitado)** | máximo | baixo | Onde o S2 realmente vive. Tensões em tempo real. O informal que compensa o formal. | S2, Tensões | **Consentimento por grupo, escopo temporal fechado, anonimização na saída.** Ver R1, seção 9 |
| 10 | **Editais analisados e NÃO submetidos** | máximo | **alto** | A melhor evidência de S5 que existe: a recusa. Raramente registrada — costuma existir só na cabeça de uma pessoa. | S5, S4 | Reconstruir por entrevista (seção 4), não por arquivo |
| 11 | **Sistemas em uso (CRM, gestão, planilhas)** — logs de acesso e último uso | médio | baixo | Quais ferramentas estão vivas e quais são zumbis. Antecipa o destino do ERP proposto. | S1, S3 | — |
| 12 | **Site, redes sociais, releases, material de captação** | médio-baixo | zero | Identidade **percebida** e identidade **declarada para fora**. Não confundir com vivida. | S5 (declarado) | — |
| 13 | **Formulário novo pedindo que alguém descreva processos** | baixo | máximo | Nada que já não esteja nas fontes 1-11. | — | **PROIBIDO** |

**Leitura da tabela.** As fontes 1-7 sozinhas já sustentam uma Rodada 00 séria e não exigem nada
de ninguém. As fontes 8-9 são o salto de qualidade — e o salto de risco ético. A fonte 10 é a
mais valiosa e a única que exige humano; por isso ela é o eixo do roteiro de entrevista da
seção 4.

### 3.4 O único instrumento manual: a confirmação

Desenho, transposto de `[LIT]` "a reunião aconteceu, o sistema grava, transcreve, extrai decisões
— e pergunta apenas 'confirma?'":

- **Cadência:** 1 mensagem por semana, por pessoa.
- **Volume:** máximo 5 itens.
- **Formato:** afirmação já redigida + três botões: **Confirma / Corrige / Não sei**.
- **Tempo-alvo:** 90 segundos. Se passar de 3 minutos em duas semanas seguidas, o instrumento
  está mal calibrado — reduzir itens, não pedir mais empenho.
- **Exemplo de item:** *"Na reunião de 14/07 ficou decidido que a proposta do edital X não seria
  submetida por incompatibilidade de contrapartida. Confirma?"*
- **Regra de morte:** se a taxa de resposta cair abaixo de 60% por duas semanas, **desligar o
  instrumento** e registrar isso como achado (a organização não sustenta nem 90 segundos por
  semana — o que é a informação mais importante que o piloto poderia produzir sobre a
  viabilidade do ERP inteiro).

### 3.5 Aviso sobre o Sistema de Atenção

`[LIT]` A OCCA propõe 7 filtros automáticos (Impacto, Novidade, Urgência, Recorrência, Risco,
Alinhamento Estratégico, Relevância) para reduzir variedade antes da memória.

**Não implementar na Rodada 01.** Motivo: um filtro automático que ninguém calibrou descarta
sinal e o descarte é invisível — você nunca sabe o que perdeu. Na Rodada 01 o filtro é o A1
humano, e **todo descarte é registrado** ("olhei e descartei porque X"). Só depois de duas
rodadas de descarte registrado existe base para automatizar. Isto é a aplicação institucional
do anti-padrão 3 (higiene de corpus) — mas com a higiene *auditável*, não delegada a um filtro
opaco.

---

## 4. AS TRÊS VOZES

### 4.1 Por que três

| Voz | O que captura | Falha se ausente |
|---|---|---|
| **Liderança** | Identidade **declarada** — a intenção. | Sem ela, o diagnóstico não sabe contra o que medir o desvio. |
| **Time** | Identidade **vivida** — o que de fato se faz quando ninguém está olhando. | Sem ela, o diagnóstico é um espelho da liderança com aparência de método. **É a voz mais fácil de perder e a mais cara de perder.** |
| **Externo** | Identidade **percebida** — o que o mercado, parceiros e financiadores acham que a OCCA é. | Sem ela, não há S4, e não há teste de realidade sobre a narrativa. |

O produto do diagnóstico **não é a média das três**. É o **triângulo de desvio**: onde as três
concordam, é identidade robusta; onde divergem, é a matéria-prima do achado. `[LIT]` "sistemas
vivos organizam tensão."

### 4.2 Volume e formato

| Voz | N | Duração | Formato | Quem conduz |
|---|---|---|---|---|
| Liderança | 2-3 (quem pode dizer sim/não sozinho) | 75 min | Individual, gravado | Consultor |
| Time | 6-10, ou 100% se a equipe tiver <10 pessoas | 45 min | **Individual, nunca em grupo, sem liderança presente** | Consultor |
| Externo | 5-8 (2 financiadores, 2 parceiros executores, 1-2 do território/comunidade, 1 ex-parceiro ou ex-membro) | 25-30 min | Individual, remoto | Consultor |

`[HIP]` Se a equipe tiver menos de 6 pessoas, a anonimização é impossível na prática e o
protocolo muda: entrevistas ainda individuais, mas **nenhum relato é reportado sequer em
agregado** — só padrões que apareçam em 3+ pessoas, e nunca com marcador de função. Se nem isso
for possível, a voz do time não é coletada e o diagnóstico declara essa limitação no cabeçalho.
**Um diagnóstico que expõe indivíduos é pior que um diagnóstico incompleto.**

### 4.3 Protocolo anti-contaminação

Seis regras, em ordem de importância:

1. **Selagem temporal.** As entrevistas de liderança acontecem **primeiro** e são **seladas** —
   transcritas, datadas e fechadas antes de qualquer entrevista de time. Motivo: impede que a
   versão da liderança seja retroajustada depois de ouvir o time. O que interessa é o desvio
   entre a intenção declarada *antes* e a prática relatada *depois*.
2. **Vocabulário nunca vaza.** As perguntas ao time **não podem conter nenhum termo introduzido
   pela liderança**. Se a liderança disser "somos uma organização de território", a pergunta ao
   time nunca é "como vocês vivem o território?" — é "descreva onde a OCCA trabalha e por quê".
   Toda pergunta do roteiro do time é **aberta e não-sugestiva por construção**.
3. **Ausência física e digital.** Nenhuma pessoa de liderança presente, na sala ou na chamada.
   Nenhuma gravação de time compartilhada com liderança, nem sob pedido, nem depois.
4. **Contrato de anonimato dito em voz alta e por escrito.** No início de cada sessão do time,
   literal: *"Nada do que você disser será atribuído a você. A liderança não terá acesso à
   gravação nem à transcrição. Só entram no relatório padrões que apareçam em pelo menos três
   pessoas, sem marcador de função. Você pode pedir para tirar qualquer coisa do registro a
   qualquer momento, inclusive depois."*
5. **Limiar n≥3.** Nenhuma observação vira achado sem 3 ocorrências independentes. Achado com
   n=1 ou n=2 vai para uma lista separada, entregue **apenas** como "hipótese a verificar na
   próxima rodada" e sem qualquer detalhe que permita identificar a origem.
6. **Sem retorno de conteúdo, só de estrutura.** A liderança recebe o mapa (padrões, tensões,
   contradições). Nunca frases. Nunca "alguém disse que...".

### 4.4 Roteiro — LIDERANÇA (75 min)

Objetivo: capturar intenção declarada, critério de decisão, e o que a liderança **acha** que a
organização é. Gravado e selado.

**Bloco 1 — Constituição (15 min)**
1. Se a OCCA deixasse de existir amanhã, o que exatamente pararia de acontecer no mundo?
2. Quais são as três coisas que a OCCA não faz, mesmo quando pagam bem?
3. Me dê o exemplo mais recente em que vocês recusaram dinheiro. O que foi, quanto era, e qual foi o argumento que ganhou?
4. Qual é a decisão que você tomaria de novo exatamente igual, e qual é a que você não tomaria?

**Bloco 2 — Decisão (20 min)**
5. Descreva, passo a passo, o que aconteceu na última vez que um edital chegou. Quem viu primeiro, quem decidiu, quanto tempo levou.
6. Quem pode dizer sim sozinho? Quem pode dizer não sozinho? São as mesmas pessoas?
7. Qual foi a última vez em que você discordou da decisão que acabou sendo tomada? O que aconteceu?
8. Quando a decisão é difícil, o que vocês consultam? Nomeie o artefato. Quando foi a última vez que ele foi aberto?

**Bloco 3 — Ambiente e futuro / S4 (15 min)**
9. Como você fica sabendo de um edital? Descreva o canal exato, não o processo ideal.
10. Quem, nome ou papel, é responsável por olhar para fora? Se essa pessoa saísse na semana que vem, o que aconteceria?
11. O que mudou no ambiente da OCCA nos últimos 18 meses que ainda não teve resposta interna?
12. Qual é a ameaça que você vê e que o resto da organização ainda não vê?

**Bloco 4 — Capacidade e realidade / S3 e S3\* (15 min)**
13. Se eu perguntar à sua equipe quanta folga existe hoje, a resposta deles vai bater com a sua? Por que não?
14. Qual projeto consumiu muito mais esforço do que o previsto e por quê? Isso mudou alguma coisa depois?
15. Quantos meses de caixa existem hoje sem nova captação?

**Bloco 5 — Autoconhecimento e falha (10 min)**
16. Qual é o padrão de comportamento da OCCA que você já identificou e que ainda não conseguiu mudar?
17. O que já foi implantado aqui, com boa intenção, e morreu? Por quê?
18. Se este diagnóstico produzir um achado que te contrarie, o que você faz com ele?

*(Pergunta 18 é diagnóstica sobre o próprio engajamento. Anotar a resposta literal — ela prevê
a probabilidade de o trabalho virar instrumento de confirmação.)*

### 4.5 Roteiro — TIME (45 min)

Objetivo: identidade vivida. Regra de ouro do roteiro: **perguntar sempre sobre o concreto e o
recente, nunca sobre valores.** Nenhuma pergunta contém a palavra "valores", "missão", "cultura"
ou "identidade". Nenhuma pergunta usa vocabulário da liderança.

**Abertura (obrigatória, literal)**
> "Não existe resposta certa. Não estou avaliando você nem ninguém. Nada será atribuído a
> você — a liderança não vê a gravação nem a transcrição. Só entra no relatório o que aparecer
> em pelo menos três pessoas. Pode pedir para tirar qualquer coisa do registro, inclusive depois
> que a gente terminar. Posso gravar?"

**Bloco 1 — O trabalho real (12 min)**
1. Me conta o que você fez ontem, na ordem. Sem resumir.
2. Qual parte do seu trabalho ninguém vê?
3. Onde as coisas realmente se combinam por aqui — reunião, WhatsApp, corredor, mensagem direta?
4. Qual planilha, arquivo ou grupo você abre todo dia? E qual você nunca abriu?

**Bloco 2 — Decisão vista de baixo (12 min)**
5. Quando você precisa de uma resposta rápida e a pessoa responsável não está, o que você faz?
6. Me dá um exemplo de algo que você decidiu sozinho no último mês. Como você soube que podia?
7. E algo que você não decidiu sozinho e gostaria de ter podido decidir?
8. Como você descobre que uma decisão foi tomada?

**Bloco 3 — Atrito (10 min)**
9. O que trava com mais frequência aqui?
10. Qual é a coisa que todo mundo sabe que não funciona e que ninguém resolve?
11. Já aconteceu de dois projetos precisarem de você ao mesmo tempo? Como foi resolvido?
12. O que você refaz? Existe algum trabalho que você faz duas vezes por motivo de processo?

**Bloco 4 — Identidade inferida, sem nomear identidade (8 min)**
13. Se chegasse aqui amanhã uma proposta com dinheiro bom e você tivesse certeza de que a OCCA
    ia recusar — como seria essa proposta?
14. O que uma pessoa nova aqui demora mais tempo para entender?
15. Você já viu alguém fazer algo aqui que te fez pensar "isso não é a OCCA"? Não precisa dizer
    quem nem o quê — só me diz se já aconteceu, e o que naquilo destoava.
16. Se você tivesse que explicar a OCCA para um amigo em uma frase, sem usar o texto do site?

**Bloco 5 — Fechamento (3 min)**
17. O que eu deveria ter perguntado e não perguntei?
18. Tem alguma coisa que você disse hoje que prefere que não entre de forma nenhuma?

*(P13 é o instrumento central: a identidade se revela pelo formato da recusa antecipada, não pela
declaração. P15 é desenhada para capturar violação de norma sem exigir delação.)*

### 4.6 Roteiro — EXTERNO (25-30 min)

Objetivo: identidade percebida + insumo de S4. Ordem invertida: primeiro percepção crua, depois
contexto — para que o entrevistado não calibre a resposta pelo que ele imagina que queremos.

**Abertura:** "Estou fazendo um diagnóstico organizacional da OCCA, contratado por eles. Vou
usar suas respostas de forma agregada, sem atribuir frases a você. Pode ser franco — o valor
disto para eles é exatamente a parte que não é elogio."

1. Em uma frase, o que é a OCCA? (Anotar **literalmente**. É o dado principal.)
2. Quando você ouve o nome OCCA, qual é a primeira coisa concreta que vem à cabeça?
3. Para que tipo de trabalho você chamaria a OCCA? E para qual você **não** chamaria?
4. Comparando com outras organizações que fazem coisas parecidas, o que a OCCA faz de diferente?
5. Como foi a última vez que vocês trabalharam juntos? O que funcionou e o que você faria diferente?
6. A OCCA entrega no prazo? Responde rápido? Presta contas sem atrito? (Perguntar as três
   separadamente. Isto é **confiabilidade operacional**, e é o que R2 do corpus define como a
   única base legítima de reputação — não impressão subjetiva.)
7. Você já recomendou a OCCA para alguém? Em que situação?
8. O que a OCCA não sabe sobre como ela é vista?
9. *(Se financiador)* O que faz uma proposta da OCCA ganhar ou perder na sua avaliação?
10. *(Se ex-parceiro ou ex-membro)* Por que a relação terminou?

*(A pergunta 6 é a única quantificável e a mais importante para o mapa. A pergunta 10 é a de
maior sinal e a de maior custo relacional — usar com no mínimo 1 ex-parceiro, mesmo que
desconfortável. Se a liderança vetar entrevistas com ex-parceiros, **registrar o veto como
achado**, não discutir.)*

### 4.7 Saída do bloco de vozes

Uma tabela, e ela é o coração do diagnóstico:

| Dimensão | Liderança diz | Time vive | Externo percebe | Δ | Leitura |
|---|---|---|---|---|---|
| O que a OCCA é | | | | | |
| O que a OCCA recusa | | | | | |
| Quem decide | | | | | |
| Onde a coordenação acontece | | | | | |
| Qual é o gargalo | | | | | |
| O que está mudando no ambiente | | | | | |
| Confiabilidade operacional | | | | | |

Δ é classificado como: **convergente** (as três batem) · **desvio de execução** (liderança e
time divergem, externo confirma liderança — a intenção existe mas não desceu) · **desvio de
narrativa** (liderança e time batem, externo diverge — a organização não é lida como se vê) ·
**fratura** (as três divergem entre si — o caso mais grave, e o que torna o S5 inoperante).

---

## 5. MAPA DE CAPACIDADES, NÃO DE PESSOAS

### 5.1 A recomendação, literal

> `[LIT]` "Não mapear pessoas. Mapear capacidades." (conversa VSM, l.481-483)
> `[LIT]` "Você deixa de procurar pessoas. Você procura capacidades. É muito mais escalável."
> `[LIT]` (nota crítica do S1) "mapear capacidades (escrever edital, captar, facilitar) em vez
> de pessoas torna tudo muito mais escalável."

E a lacuna registrada: **a recomendação não foi aplicada.** O S1 do diagrama continua listando
"Pessoas & Times". A crítica e a arquitetura são disjuntas. Este plano aplica.

### 5.2 O que é uma capacidade

Uma capacidade é um **verbo institucional com objeto**, não um cargo e não um nome.

| Não é capacidade | É capacidade |
|---|---|
| "Coordenador de Projetos" | "planejar cronograma de projeto com contrapartida de edital" |
| "Vitória" | "facilitar oficina com adolescentes em território" |
| "Financeiro" | "montar prestação de contas para edital municipal" |
| "boa comunicação" | "escrever proposta narrativa de 20 páginas em 5 dias" |
| "liderança" | "dizer não a um financiador sem perder a relação" |

Teste de validade em três perguntas: (a) dá para observar alguém fazendo? (b) dá para uma
segunda pessoa aprender? (c) dá para dizer que foi feito bem ou mal, com critério? Se as três
forem sim, é capacidade.

### 5.3 Como extrair — protocolo

**Passo 1. Inventário por artefato, não por entrevista.** Pegar os 10-15 artefatos mais
importantes dos últimos 12 meses (uma proposta submetida, uma prestação de contas, um evento,
uma oficina, um contrato negociado). Para cada um, perguntar: *quais capacidades foram
necessárias para que isto existisse?* Isso produz capacidades ancoradas em evidência, não em
autopercepção.

**Passo 2. Decomposição.** Quebrar cada capacidade grossa até o nível em que ela é ensinável.
"Captar recurso" não é uma capacidade — é um portfólio. Decompõe em: monitorar fontes ·
interpretar edital · avaliar aderência · desenhar contrapartida · orçar · redigir narrativa ·
articular carta de anuência · submeter · acompanhar recurso · prestar contas.

**Passo 3. Matriz capacidade × portadores, sem nomes.** Para cada capacidade, três números:

| Campo | Significado |
|---|---|
| `portadores` | quantas pessoas na organização conseguem fazer isto hoje, sem supervisão |
| `demanda` | quantas vezes foi necessária nos últimos 12 meses |
| `criticidade` | o que acontece se ninguém puder fazer por 30 dias: **nada / atrasa / para** |

**Passo 4. Achados automáticos.** A matriz produz três classes de achado sem interpretação:

- **Ponto único de falha:** `portadores = 1` e `criticidade = para`. É o achado que justifica o
  diagnóstico inteiro.
- **Capacidade fantasma:** `demanda > 0` e `portadores = 0`. A organização precisa e não tem —
  hoje isso é coberto por improviso, terceiro ou por não fazer.
- **Capacidade ociosa:** `portadores ≥ 2` e `demanda = 0`. Ou é vestígio de um passado, ou é uma
  aposta não usada.

**Passo 5. Ligação ao grafo (A4).** Capacidades viram **nós**. Arestas: `projeto ──exige──>
capacidade`, `capacidade ──depende de──> N portadores`, `capacidade ──bloqueia──> projeto`.
Nenhuma aresta toca uma pessoa nomeada.

### 5.4 Por que isto é uma decisão ética, não só de escalabilidade

Quatro argumentos, do mais fraco ao mais forte:

1. **Assimetria de poder.** Um mapa de pessoas dentro de uma organização é um dossiê produzido
   por quem tem poder sobre quem não tem, sem que o mapeado tenha pedido, negociado ou possa
   corrigir. Um mapa de capacidades é um mapa da **organização**, não das pessoas — e a
   organização é justamente a entidade que contratou o diagnóstico e pode responder por ele.

2. **Permanência e portabilidade do juízo.** Uma capacidade se ganha e se perde; ela descreve um
   estado, não um caráter. Um mapa de pessoas gera um registro que sobrevive à pessoa, viaja para
   dentro de decisões futuras (promoção, corte, alocação) e nunca é revisado. É a criação de um
   **score interno** — e o corpus é explícito de que a linha a não cruzar é exatamente esta:
   reputação como score subjetivo é o risco Black Mirror/Nosedive, e a tese do Identity OS é
   infraestrutura de **legibilidade**, não de pontuação de pessoas.

3. **O instrumento se destrói se as pessoas souberem que estão sendo mapeadas.** Isto é
   consequencialista e decisivo: se a equipe suspeitar que a entrevista alimenta um perfil
   individual, ninguém responde a P9, P10 e P15 do roteiro do time com honestidade — e essas são
   exatamente as perguntas que produzem valor. **Mapear pessoas não é apenas antiético; torna o
   diagnóstico falso.**

4. **O objeto do Identity OS é o sujeito, e aqui o sujeito é a organização.** No regime pessoal,
   sujeito, validador e beneficiário são a mesma pessoa — mapear "o sujeito" é autoconhecimento.
   No regime organizacional, se o mapa desce ao indivíduo, o motor troca de sujeito sem avisar:
   deixa de diagnosticar a OCCA e passa a diagnosticar funcionários da OCCA. Isso não é uma
   extensão do Identity OS; é outro produto, com outra ética, e o corpus não o autoriza.

**Regra dura, sem exceção:** nenhum artefato entregue no diagnóstico contém nome de pessoa,
exceto os signatários do próprio documento. Onde o achado é sobre uma pessoa, o achado é
reformulado como **estrutura**: não "X é o gargalo", mas "a capacidade *avaliar aderência de
edital* tem 1 portador e criticidade *para*".

---

## 6. DIAGNÓSTICO POR SISTEMA

Para cada sistema: **evidência a coletar · pergunta a responder · sintoma de disfunção.** A
coluna de sintoma é o que torna isto operável — é o que o executor procura ativamente.

### S1 — Operação (unidades autônomas)

| | |
|---|---|
| **Evidência** | Fontes 4, 5, 6, 11 da tabela 3.3. Calendário 24 meses. Estrutura e histórico do Drive. Logs de uso de sistemas. Entrevistas do time, bloco 1. |
| **Pergunta** | Onde o trabalho real acontece, e o que ele produz espontaneamente que hoje ninguém coleta? |
| **Sintoma de disfunção** | (a) O trabalho acontece em ferramentas que a organização não sabe que usa. (b) A unidade autônoma não é autônoma: precisa de autorização para operações de rotina. (c) O sistema existente exige alimentação manual e tem taxa de preenchimento baixa. (d) `[LIT]` "cada unidade gera continuamente ações, documentos, reuniões, decisões, mensagens, indicadores, feedbacks" — se algum desses sete não é recuperável 6 meses depois, há vazamento de S1. |
| **Previsão a falsear** | `[HIP]` A OCCA terá alta produção de documentos e baixíssima recuperabilidade de decisões. |

### S2 — Coordenação

| | |
|---|---|
| **Evidência** | Mensageria (fonte 9), calendário (fonte 5), entrevistas do time bloco 3, matriz de capacidades (demanda simultânea). |
| **Pergunta** | Quais são os padrões de interferência recorrentes que não pertencem a nenhum projeto isolado? `[LIT]` "quando o Projeto A e o B executam juntos, tal pessoa fica sobrecarregada." |
| **Sintoma de disfunção** | (a) O conflito escala para a liderança em vez de se resolver na malha — S2 ausente vira S3 sobrecarregado. (b) A mesma colisão se repete a cada ciclo e ninguém a nomeia como padrão. (c) A coordenação depende de uma pessoa que "sabe de tudo" — S2 personificado, que é o modo mais frágil possível. (d) Existe um grupo de mensageria informal que funciona **melhor** que o processo formal: é S2 real compensando S2 declarado. |
| **Nota estrutural** | O S2 é o ponto cego do próprio material da OCCA: tem definição e a melhor nota crítica do conjunto, mas **não participa de nenhum loop de feedback declarado, não é locus de nenhum dos 9 passos do percurso e não aparece nos 10 passos do ciclo**. Elogiado e inerte. `[HIP]` Se a coleta confirmar que a OCCA coordena por mensageria informal, o S2 é o sistema de maior retorno de diagnóstico da organização inteira — e o mais barato de melhorar. |

### S3 — Governança e controle

| | |
|---|---|
| **Evidência** | Orçamento realizado por projeto (fonte 3), prestações de contas (fonte 4), matriz de capacidades, entrevista de liderança bloco 4. |
| **Pergunta** | Qual é a capacidade real instalada, e como ela é confrontada com o que a organização promete? |
| **Sintoma de disfunção** | (a) Não existe noção de capacidade em unidade alguma (horas, pessoas, projetos simultâneos) — só sensação. (b) Indicadores existem apenas porque financiadores exigem; nenhum é usado internamente para decidir. (c) O orçamento é por projeto e ninguém consegue ver o custo institucional agregado. (d) Diz-se "sim" a mais do que se entrega, e o ajuste acontece por sobrecarga individual em vez de por decisão. |
| **Nota** | `[LIT]` A nota crítica do S3 declara que o VSM "mora na governança: quem decide, quem audita, quais limites existem" — e o próprio material não responde nenhuma das três. Este diagnóstico responde as três, para a OCCA, nominalmente por papel (não por pessoa). |

### S3\* — Auditoria (somente leitura)

| | |
|---|---|
| **Evidência** | Pares: relatório × dado bruto. Ex.: relatório de execução de projeto × extrato bancário; ata de reunião × transcrição da mesma reunião; cronograma planejado × datas reais de entrega; "temos folga" (liderança) × calendário real. |
| **Pergunta** | Onde o que foi reportado diverge do que aconteceu — e a divergência é sistemática ou aleatória? |
| **Sintoma de disfunção** | (a) Não existe nenhum canal de acesso a dado bruto: tudo que a liderança vê já passou por alguém. (b) A divergência é sempre no mesmo sentido (sempre otimista): não é erro, é filtro estrutural. (c) Quem reporta e quem executa são a mesma pessoa, sem terceiro. (d) Nunca houve auditoria e a palavra soa acusatória — sinal de que a organização confunde auditoria com desconfiança. |
| **Protocolo mínimo** | Escolher **3 pares** e medir o desvio. Três pares bem escolhidos valem mais que uma auditoria completa: o objetivo é estabelecer a **existência e a direção** do viés, não quantificá-lo. |
| **Restrição** | S3\* é **somente leitura** — é a única permissão declarada em toda a arquitetura da OCCA, e ela deve ser respeitada no diagnóstico: o auditor observa e não corrige. |

### S4 — Inteligência e planejamento

| | |
|---|---|
| **Evidência** | Editais analisados e não submetidos (fonte 10 — a mais valiosa e mais difícil), canal real de descoberta de oportunidade (liderança P9), entrevistas externas P8/P9, histórico de submissões × mudanças no ambiente. |
| **Pergunta** | Quem olha para fora, com que frequência, por qual canal, e o que acontece com o que ele vê? |
| **Sintoma de disfunção** | (a) A descoberta de oportunidade é acidental (alguém viu num grupo). (b) O S4 mora numa cabeça só e não deixa rastro — o teste é: *se essa pessoa sair na segunda, a organização descobre o próximo edital?* (c) Sinais ambientais persistentes não produzem nenhuma resposta interna (o loop S4→S5 não existe). (d) A organização reage a oportunidades e nunca as antecipa: só há "para dentro/agora", nunca "para fora/depois". |
| **Diagnóstico já registrado** | `[LIT]` "Esta é a maior lacuna do documento da OCCA: o S4 quase não existe — e a OCCA vive justamente de olhar oportunidades, editais e territórios." **Correção necessária:** isso é diagnóstico do *documento*. A hipótese concorrente (I6, seção 1.2) é que o S4 existe, é hiperativo e é invisível ao sistema porque é informal e monopessoal. **As duas hipóteses geram recomendações opostas** — construir um Radar Estratégico vs. tornar legível o radar existente. Distinguir entre elas é o objetivo de maior valor de toda a Rodada 01. |
| **Teste discriminante** | Perguntar a 5 pessoas diferentes: "como a OCCA ficou sabendo do último edital submetido?" Se 4+ apontarem a mesma pessoa, S4 existe e é monopessoal (I6 falso). Se ninguém souber, S4 é acidental (I6 verdadeiro). |

### S5 — Identidade / Constituição

| | |
|---|---|
| **Evidência** | **Recusas** (o que foi dito não, e por quê) — a evidência primária. Cláusulas negociadas em contratos. Liderança bloco 1. Time P13 e P15. Externo P3. Documento de Missão/Valores + **data da última abertura**. |
| **Pergunta** | O que a organização não abre mão quando custa caro? E isso é reconhecível por quem não escreveu o documento? |
| **Sintoma de disfunção** | (a) A identidade só existe como documento e o documento é aberto uma vez por ano — `[LIT]` "ela não é um sistema operacional. Ela é um documento bonito". (b) Não há registro de nenhuma recusa: uma organização que nunca disse não não tem S5 operante, tem S5 decorativo. (c) O critério de decisão muda conforme quem decide. (d) O time (P13) não consegue prever o que a OCCA recusaria — se a identidade não é preditiva, ela não é identidade. (e) A identidade muda rápido: `[LIT]` "uma organização cuja identidade muda toda semana não tem identidade". |
| **Diagnóstico já registrado** | `[LIT]` "Constituição ≠ Memória. A Constituição muda muito pouco; a Memória muda diariamente. O documento da OCCA mistura as duas no 'Cérebro'." **Isto é achado de arquitetura e é sólido** — não depende de acesso à operação, porque é sobre o desenho do sistema proposto. É o único diagnóstico do material que pode ser afirmado hoje sem coleta. |
| **Teste operacional do S5** | O **teste da recusa antecipada**: apresentar 5 oportunidades fictícias plausíveis a liderança e a time separadamente, e pedir aceita/recusa + motivo. Concordância alta = S5 operante e distribuído. Concordância só na liderança = S5 concentrado. Concordância baixa em ambos = S5 inexistente, independentemente do que o documento diga. **Este teste custa 20 minutos e vale mais que ler o documento de valores.** |

### Camadas transversais

| Camada | Evidência | Pergunta | Sintoma de disfunção |
|---|---|---|---|
| **Sistema de Atenção** | O que chega e o que é ignorado: e-mails não lidos, editais vistos e não avaliados, alertas recorrentes. | Quem decide hoje o que merece atenção, e com que critério? | O filtro é a caixa de entrada de uma pessoa. Coisas importantes são descobertas tarde. Não existe registro do que foi descartado — logo, é impossível saber se o filtro funciona. |
| **Memória Institucional** | Teste de recuperação: escolher 5 decisões dos últimos 24 meses e cronometrar quanto tempo leva para alguém reconstruir *por que* foram tomadas. | A organização consegue recuperar **contexto**, ou só documento? `[LIT]` "organizações não sofrem apenas de perda de memória. Elas sofrem de perda de contexto." | Encontra-se o arquivo e não se encontra a razão. A resposta é "isso a fulana sabe". Documentos existem e são irrecuperáveis fora da cabeça de quem os escreveu. |
| **Agentes de IA** | Uso atual de IA, se houver. Quais tarefas já são feitas com LLM, por quem, sem processo. | Que trabalho repetitivo já existe e é determinístico? (R6: o previsível vira código; LLM só onde agrega.) | Uso de IA por empolgação sem tarefa definida (anti-padrão 4 institucional). Ou: proibição de IA sem política, o que gera uso clandestino e invisível. |
| **Aprendizagem Emergente** | Existe algum registro de "lição aprendida"? Foi escrito por obrigação de financiador? Alguém o consultou depois? | A organização repete o mesmo erro? Quantas vezes? | Lições existem como seção obrigatória de relatório e nunca são lidas. O mesmo problema aparece em 3 projetos consecutivos. `[LIT]` "não é preenchido manualmente" é a solução proposta — mas ela pressupõe volume de dados que a OCCA `[?]` provavelmente ainda não tem. |
| **Recursividade (ausente na OCCA)** | Estrutura interna de um projeto grande. | Um projeto da OCCA é ele mesmo um sistema viável — tem sua própria identidade, seu próprio radar, sua própria coordenação? | Em Beer, cada unidade do S1 é um sistema viável completo, e é daí que vem toda a força do modelo. A arquitetura da OCCA achatou o VSM numa pilha hierárquica e **perdeu a recursividade** — o S1 é uma fileira plana de nove caixas sem estrutura interna. **Sintoma organizacional correspondente:** projetos grandes tomam decisões estratégicas sem instrumento próprio, e cada um reinventa seu processo. Diagnosticar num projeto real: rodar o teste da recusa antecipada (S5) dentro de um único projeto e ver se ele tem critério próprio. |
| **Canal algedônico (ausente na OCCA)** | Como uma emergência real chegou ao topo, das últimas 3 vezes. | Existe um caminho de dor que salta a hierarquia? Qual o limiar? | As 8 "Tensões Organizacionais" são o candidato óbvio ao canal algedônico de Beer — mas não são modeladas como bypass, não têm limiar, não têm destino, e 7 das 8 sequer têm percurso implementado. **Sintoma:** o alarme chegou por WhatsApp de madrugada para uma pessoa específica. Isso é canal algedônico informal — funciona e não escala. |

### Síntese: o que já podemos afirmar hoje, sem acesso à OCCA

| Achado | Objeto | Confiança |
|---|---|---|
| A arquitetura mistura Constituição e Memória no mesmo "Cérebro" | o **documento/sistema proposto** | **alta** — é análise de desenho, não de organização |
| A arquitetura não tem validação humana nem rastreio de evolução entre os 10 agentes | o sistema proposto | **alta** |
| A arquitetura perdeu a recursividade do VSM | o sistema proposto | **alta** |
| A arquitetura não tem gate, fase, custo, métrica nem modelo de permissões | o sistema proposto | **alta** |
| As críticas registradas no material não foram propagadas para a arquitetura (o Radar Estratégico nunca foi acrescentado; "Pessoas & Times" continua no S1) | o sistema proposto | **alta** |
| O S4 da OCCA é fraco | **a organização** | **baixa — é inferência a partir de um doc de requisitos.** Ver teste discriminante acima |
| A OCCA depende de alimentação manual e portanto o sistema morrerá | a organização | **média** — o princípio é sólido, a aplicação à OCCA específica não foi verificada |

**Esta tabela é a coisa mais útil da seção 6.** Ela separa cinco achados de arquitetura, que
podem ser entregues amanhã e são defensáveis, de dois achados organizacionais que hoje seriam
chute com aparência de diagnóstico.

---

## 7. AS SAÍDAS

O diagnóstico entrega **um** documento e **três** anexos. O documento espelha exatamente a
estrutura do mapa operacional da Rodada 01 pessoal — mesma ordem, mesmas cinco seções.

### 7.1 Formato do artefato principal

```markdown
# Identity OS — Rodada 01 organizacional (manual)

**Sujeito:** OCCA (organização)
**Data:** AAAA-MM-DD
**Modo:** manual (gate de automação do doc 05: [ATINGIDO via engajamento pago | NÃO ATINGIDO])
**Corpus de entrada:** [listar fontes por número da tabela 3.3, com volume e período]
**Proveniência:** X% fontes não-editadas / Y% fontes editadas   ← regra 2/3 do A2
**Vozes:** liderança N=_ · time N=_ (de _ possíveis) · externo N=_
**Protocolo:** os 6 agentes, em sequência. PAUSA na Validação Humana (seção 5).
**Recusas de escopo:** [o que esta rodada deliberadamente não olhou, e por quê]

---

## Mapa operacional organizacional (consolidado)

**Padrões de decisão (PO):**
PO1 — [nome curto]. [Comportamento repetido, 1 linha.]
      Evidência: 3 instâncias — [fonte/data], [fonte/data], [fonte/data].
      Contraexemplo procurado: [encontrado: ... | não encontrado].
      Escopo: institucional | área | pessoa.
PO2 — ...

**Valores em ação (VO):** — inferidos de trade-offs reais, nunca do documento de valores.
VO1 — [o que foi sacrificado] em favor de [o que foi preservado]. Caso: [...].
VO2 — ...
*(Declarado × em ação: [lista dos valores do documento institucional que NÃO
apareceram em nenhum trade-off observado — a diferença é o achado])*

**Heurísticas institucionais (HO):** — regra obedecida e nunca escrita.
HO1 — [enunciado na forma "quando X, a OCCA faz Y"]. Onde está escrita: em lugar nenhum.
HO2 — ...

**Contradições ativas:**
TO1 — [tensão]. Status: NOVA | ATIVA | AGRAVADA | inalterada.
      Vozes em conflito: liderança diz __ / time vive __ / externo percebe __.
      Classificação do Δ: convergente | desvio de execução | desvio de narrativa | fratura.
TO2 — ...

**Delta de evolução:**
[Rodada 01: "Não aplicável — primeira rodada, estabelecendo estado-base."
 Rodada 02+: status por PO/HO/VO/TO com o vocabulário CONFIRMADO / INTENSIFICADO /
 AGRAVADA / ATIVA / inalterada / nova, comparado contra o estado-base anterior.]

---

## Diagnóstico por sistema

| Sistema | Estado | Evidência principal | Sintoma observado | Prioridade |
|---|---|---|---|---|
| S1 | operante / parcial / ausente | | | |
| S2 | | | | |
| S3 | | | | |
| S3* | | | | |
| S4 | | | | |
| S5 | | | | |
| Atenção | | | | |
| Memória | | | | |
| Recursividade | | | | |
| Canal algedônico | | | | |

---

## Validação humana — PAUSA
[máx. 6 perguntas de decisão. Ver seção 8. Nada acima é estado-base até que respondidas.]

---

## PLAYBOOK desta rodada
- O que funcionou:
- O que quebrou:
- O que eu mudaria:
```

### 7.2 Os três anexos

| Anexo | Conteúdo | Destinatário |
|---|---|---|
| **A — Matriz de capacidades** | Tabela capacidade × portadores × demanda × criticidade, com os três achados automáticos (ponto único de falha, capacidade fantasma, capacidade ociosa). **Sem nomes.** | Liderança + coordenação |
| **B — Grafo** | Arestas tipadas entre PO/HO/VO/TO/capacidades/projetos. Formato texto, uma aresta por linha, como na Rodada 01 §4. Implementação: arquivo `.md` na Rodada 01. Postgres só se houver Rodada 03+. | Todas as câmaras |
| **C — Registro de discordância** | O que cada câmara contestou, e o que não foi resolvido. **Anexo obrigatório, não opcional.** Ver seção 8. | Todas as câmaras |

### 7.3 O que o diagnóstico não entrega

- Não entrega recomendação de ferramenta.
- Não entrega arquitetura de software.
- Não entrega avaliação de pessoas.
- Não entrega roadmap de implantação. `[LIT]` "Você não descobre quais são os verdadeiros S2 ou
  S3 numa sala de reunião. Você descobre observando seis meses de operação." Um roadmap emitido
  junto com o diagnóstico contradiz o próprio diagnóstico.
- **Não entrega slide.** Ver risco R2, seção 9.

---

## 8. VALIDAÇÃO HUMANA ORGANIZACIONAL

### 8.1 O problema, enunciado com precisão

No regime pessoal, sujeito, validador e beneficiário são a mesma pessoa. O A5 pergunta ao sujeito
se o retrato dele confere, e a resposta é auto-evidente. **Nada disso sobrevive à transposição.**

| Papel | Pessoa | Organização |
|---|---|---|
| Sujeito (de quem é o retrato) | Gabriel | a OCCA — que não fala |
| Validador (quem confirma) | Gabriel | `[?]` |
| Beneficiário (quem ganha se o retrato for verdadeiro) | Gabriel | a organização no longo prazo |
| Quem paga | Gabriel | a liderança |

Se validador = quem paga, então o gate A5 — o único mecanismo de contenção do motor — vira
**mecanismo de confirmação do poder**. O motor produzirá exatamente o retrato que a liderança
reconhece, com aparência de rigor metodológico, e o rigor tornará o retrato mais difícil de
contestar. **Isso é pior que não ter diagnóstico nenhum.**

Este é o ponto onde a tese central pode cair. Registre-se: `[LIT]` a heurística **H1
(single-player by design)** do corpus pessoal não sobrevive aqui. Ou H1 é escopo exclusivo do
Identity OS pessoal, ou a extensão organizacional a viola. Não há terceira opção, e a escolha
não é minha — é pergunta de validação humana (seção 8.5, pergunta 6).

### 8.2 Desenho: três câmaras

Nenhuma câmara valida sozinha. Cada uma valida **o que só ela pode validar**.

| Câmara | Composição | O que valida | O que **não** pode validar |
|---|---|---|---|
| **C1 — Liderança** | 2-3 pessoas com autoridade de decisão | Fatos institucionais, contexto histórico, intenção declarada, e **quais achados aceitam consequência** | Não pode validar "identidade vivida" nem vetar tensão. Não pode declarar um achado falso sem contra-evidência documental |
| **C2 — Time** | 3-5 pessoas, sorteadas entre os entrevistados que aceitarem, mandato rotativo | Se os padrões descritos correspondem ao trabalho real. É a única câmara com autoridade sobre a coluna "time vive" | Não valida números, orçamento nem estratégia |
| **C3 — Externo** | 1-2 pessoas de fora sem dependência financeira da OCCA (conselheiro, par de outra organização, financiador que aceite o papel) | Plausibilidade, viés do consultor, e se o diagnóstico é lisonjeiro demais | Não valida fatos internos |

### 8.3 Regras do gate

1. **Discordância é dado, não obstáculo.** Se C1 e C2 divergirem sobre um achado, o achado **não
   é removido**. Ele é reclassificado como **"contestado"** e entra no mapa com as duas versões e
   com o nome da câmara que contestou. O anexo C existe para isso. Um diagnóstico sem nenhum item
   contestado é suspeito por construção.
2. **Quorum e prazo.** 10 dias úteis. Cada câmara responde por escrito. Não-resposta ≠ validação:
   o item permanece com status **"não validado"** e é publicado assim. Isto é o antídoto direto ao
   deadlock que trava a Rodada 01 pessoal há 6 semanas.
3. **Veto limitado.** Só C1 pode vetar a **publicação** de um item, e só com dois requisitos
   cumulativos: (a) justificativa escrita, (b) a justificativa entra no anexo C, visível às três
   câmaras. Veto sem justificativa não é veto — é registro de que houve tentativa de veto, e isso
   também é achado.
4. **Direito de resposta do time.** C2 pode inserir no documento final, sem edição, até 5 linhas
   de discordância. Ninguém pode alterá-las.
5. **Assimetria de acesso preservada.** C1 nunca recebe transcrições. C2 nunca recebe dados
   financeiros nominais. C3 recebe o mapa e o anexo C, nada mais.
6. **O consultor não vota.** Ele redige, apresenta, registra a discordância e assina. Se o
   consultor for também quem valida, o motor não tem gate nenhum.

### 8.4 O que resolve, e o que não resolve

**Resolve:** captura pura pela liderança, deadlock por prazo, e apagamento silencioso de achado
incômodo.

**Não resolve** — declarar honestamente:
- C2 é composta por pessoas com vínculo empregatício. Nenhum protocolo elimina o custo de
  discordar do empregador. A mitigação (anonimato, n≥3, direito de resposta) reduz, não zera.
- C3 é de recrutamento difícil e sem incentivo. Se a OCCA não conseguir uma C3 genuinamente
  independente, o diagnóstico **declara isso no cabeçalho** e rebaixa o próprio status de
  "diagnóstico validado" para "diagnóstico proposto".
- Uma organização pequena pode não ter três câmaras possíveis. Nesse caso o protocolo degrada
  para duas (C1 + C3), a voz do time entra apenas agregada, e **o diagnóstico não pode afirmar
  nada sobre identidade vivida** — só sobre identidade declarada e percebida. Perda declarada,
  não escondida.

### 8.5 As perguntas do A5 organizacional — modelo

Máximo 6. Todas devem ser **decisões**, não opiniões. Modelo a instanciar com os achados reais:

1. **[Padrão contestado]** O padrão PO_ ("...") é institucional ou é de uma área específica?
   Se institucional, aceita entrar no estado-base?
2. **[Recusa como identidade]** As recusas registradas (lista) representam critério estável, ou
   foram circunstanciais? Se estáveis, autoriza escrevê-las como critério de decisão explícito?
3. **[S4]** O diagnóstico indica S4 [inexistente | monopessoal]. A organização aceita esse
   diagnóstico e, se sim, escolhe **tornar legível o que existe** ou **construir função nova**?
   Não fazer nada também é resposta válida — mas precisa ser dita.
4. **[Ponto único de falha]** As capacidades com 1 portador e criticidade "para" (lista) são
   reconhecidas? Qual delas ganha segundo portador nos próximos 90 dias?
5. **[Constituição × Memória]** A organização aceita separar Constituição (muda raro, define
   critério) de Memória (muda diário, guarda fato) como duas coisas distintas no sistema futuro?
6. **[Meta — sobre o motor]** A validação por três câmaras produziu algo que a validação só pela
   liderança não teria produzido? Se não, H1 (single-player by design) se aplica também ao regime
   organizacional e a arquitetura de câmaras é overhead a descartar.

*(A pergunta 6 é o teste da própria seção 8. Ela precisa estar lá para o plano ser falseável.)*

---

## 9. O QUE PODE DAR ERRADO

Cinco riscos, cada um com sintoma observável, guardrail e **gatilho de parada**. O gatilho é o
que torna o guardrail real: sem ele, o guardrail é declaração de intenção.

### R1 — Virar vigilância de funcionário

| | |
|---|---|
| **Como acontece** | O acesso a mensageria, calendário e transcrições é concedido para diagnóstico e produz, como subproduto, um registro detalhado do comportamento individual. Depois alguém pergunta "quem não respondeu?". |
| **Sintoma** | Qualquer pedido, de qualquer origem, por informação individualizada. Perguntas do tipo "quem disse isso?", "quem está sobrecarregado?", "quem não usa o sistema?". |
| **Guardrail** | (a) Nomes nunca entram em artefato entregue (seção 5). (b) Escopo temporal fechado nos exports de mensageria, com data de início e fim declaradas e destruição do bruto ao fim da rodada. (c) Consentimento por grupo, revogável. (d) Agregação com n≥3. (e) O consultor mantém o bruto; a organização recebe só o derivado. (f) O contrato do engajamento proíbe uso do material para decisão de pessoal, por escrito. |
| **Gatilho de parada** | **Um** pedido de informação individualizada = suspensão da coleta e conversa formal registrada. **Dois** = encerramento do engajamento. Sem exceção e dito antes de começar. |

### R2 — Virar consultoria de PowerPoint

| | |
|---|---|
| **Como acontece** | O diagnóstico produz um artefato bonito, a organização o elogia, ninguém decide nada com ele, e a beleza do artefato substitui o efeito. |
| **Sintoma** | O material da OCCA **já exibe este padrão**: uma conversa de 3.400 linhas com 20 críticas afiadas termina gerando prompts de imagem — 30% do documento é estético (paletas hex, "McKinsey, Gartner ou IBM", "engrenagens luminosas"). E a autocrítica foi construída como **feature desligável** (`mostrarAnalise`, default `true`) antes de mostrar à instituição. |
| **Guardrail** | (a) PC3 é pré-condição: existe uma decisão concreta antes de começar. (b) Entrega em Markdown, sem diagramação, na Rodada 01. Nenhum slide. (c) Anti-padrão 3 aplicado ao próprio entregável: *se não for consultado para decidir, não deveria existir*. (d) A pergunta 4 do A5 força um compromisso datado (90 dias). |
| **Gatilho de parada** | 90 dias após a entrega: se nenhuma das decisões do A5 foi tomada, **não existe Rodada 02**. O motor não roda de novo sobre uma organização que não usou a rodada anterior. Isto é a transposição direta do gate do doc 05, e é o mesmo teste que o Identity OS pessoal está falhando hoje. |

### R3 — Capturar a identidade declarada e chamá-la de identidade real

| | |
|---|---|
| **Como acontece** | O corpus vem de atas, relatórios e do documento de valores. Todos são artefatos já filtrados. O pipeline extrai padrões consistentes — e eles são os padrões da **narrativa institucional**, não da prática. O resultado é lisonjeiro, coerente e falso. |
| **Sintoma** | (a) Nenhum achado desconfortável. (b) Os valores extraídos coincidem com os do documento de valores. (c) A coluna "time vive" da tabela 4.7 está vazia ou repete a coluna "liderança diz". (d) Nenhuma contradição ativa foi identificada. |
| **Guardrail** | (a) Regra 2/3 de proveniência (A2). (b) As três vozes, com selagem temporal. (c) O teste da recusa antecipada (S5). (d) S3\* com 3 pares relatório × bruto. (e) Valores só se extraem de trade-offs, nunca de declaração. |
| **Gatilho de parada** | Se a rodada terminar com **zero contradições ativas**, o diagnóstico não é publicado como diagnóstico. É publicado como *"levantamento de identidade declarada"*, com esse título, e o consultor registra que a coleta falhou. Uma organização sem contradição ativa não existe; o que não existe é o instrumento que as detecta. |

### R4 — O motor usado para justificar decisão já tomada

| | |
|---|---|
| **Como acontece** | A liderança já decidiu (comprar o ERP, cortar um projeto, entrar num território) e contrata o diagnóstico como lastro. O rigor do método vira munição. |
| **Sintoma** | (a) O escopo do A1 exclui exatamente a área onde a decisão já foi tomada. (b) Perguntas do tipo "isso comprova que...?" durante a validação. (c) O prazo do diagnóstico coincide suspeitosamente com o prazo da decisão. (d) A resposta à pergunta 18 do roteiro de liderança ("se este diagnóstico produzir um achado que te contrarie, o que você faz com ele?") foi evasiva. |
| **Guardrail** | (a) PC3 registra a decisão-alvo **por escrito e antes**, e o registro declara se ela já está tomada. Uma decisão já tomada não é ilegítima — não declará-la é. (b) Regra da recusa simétrica no A1. (c) Registro de discordância (anexo C) é obrigatório e vai às três câmaras. (d) O diagnóstico declara no cabeçalho quais achados **contrariam** a direção prévia da liderança; se não houver nenhum, isso é dito explicitamente. |
| **Gatilho de parada** | Se o achado que contraria a decisão for vetado sem justificativa escrita, o consultor retira a assinatura do documento e o registra no anexo C. |

### R5 — Reancoragem conceitual do próprio autor (H3) — o risco de dentro

| | |
|---|---|
| **Como acontece** | Este plano **é** a reancoragem nº 9. A sequência do parecer tinha oito (SiaS → Reputation Economy → BaaS → Graph of Self → Harness Engineering → 12 modos → Titans/5 memórias → Motor vs Veículo); VSM/Beer é o nono conceito novo forte, e a tese "o VSM é a forma que o Identity OS assume quando o sujeito é uma organização" é literalmente uma reposição da tese inteira em torno dele. É a definição exata de H3. E é anti-padrão 4 na forma mais difícil de detectar: empolgação com um **framework**, não com uma tecnologia — parece rigor, não brinquedo novo. |
| **Sintoma** | (a) Este plano existe e a Rodada 01 pessoal continua parada nas 4 perguntas. (b) A abstração subiu de nível — de pessoa para instituição — sem que a camada anterior (módulo de oportunidades em beta) tenha sido entregue. (c) T7 (Motor vs. Veículo não decidido) piorou: a pergunta era escolher entre 3 veículos e apareceu um quarto. |
| **Guardrail** | (a) PC1: responder as 4 perguntas antes de executar. (b) PC2: sem engajamento pago que exija o pipeline, este plano é Rodada 00 e nada mais — nenhuma linha de código, nenhum sistema. (c) Este plano só se justifica se for **consultado para decidir** algo concreto na OCCA (anti-padrão 3). |
| **Gatilho de parada** | Se PC1 e PC3 não estiverem cumpridos em 14 dias, este documento é arquivado sem execução — e o arquivamento é registrado como evidência da Rodada 02 pessoal. Escrever o guardrail e não obedecê-lo é o padrão que o corpus já nomeou: **"P6 está sendo escrito mas ainda não operado."** Um terceiro documento de guardrail sem uma única execução fecha o caso. |

---

## 10. SEQUÊNCIA E CUSTO

Estimativas em horas de trabalho de uma pessoa. Marcadas `[HIP]` — não há execução anterior para
calibrar.

### 10.1 Rodada 00 — só com material existente (executável hoje)

Sem acesso à OCCA. **Objeto do diagnóstico é o sistema proposto, não a organização.** Título
obrigatório do entregável: *"Diagnóstico de arquitetura — Sistema Cognitivo Institucional OCCA"*.
Chamar isto de diagnóstico da OCCA seria repetir o defeito descrito em 0.3.

| # | Entrega | Esforço `[HIP]` |
|---|---|---|
| 00.1 | Os 5 achados de arquitetura de alta confiança (tabela final da seção 6) escritos com evidência | 3-4h |
| 00.2 | A lista de perguntas da seção 1.3, formatada para envio | 1h |
| 00.3 | O plano de coleta (seção 3) instanciado com as fontes que a OCCA de fato tem | 1-2h |
| 00.4 | Os três roteiros da seção 4, revisados com quem conhece a OCCA | 2h |
| 00.5 | Registro das duas hipóteses concorrentes sobre o S4 (I6) e o teste discriminante | 1h |
| 00.6 | Proposta do protocolo de três câmaras à liderança | 1h |
| | **Total** | **9-13h** |

Pré-condições: PC1, PC3. Nada mais.
Valor: alto e barato. Os cinco achados de arquitetura são defensáveis, específicos e corrigem
lacunas reais (o Radar Estratégico que a nota crítica pede e o diagrama não tem; A5/A6 ausentes
dos 10 agentes; recursividade perdida; Constituição misturada com Memória; ausência de gate).

**Este é o único bloco autorizado sem PC2.**

### 10.2 Rodada 01 — com acesso à organização

| Etapa | Conteúdo | Esforço `[HIP]` | Calendário |
|---|---|---|---|
| E0 | Contrato, consentimentos, escopo, PC3 por escrito, sessão de fatos (perguntas 1-12) | 5-7h | semana 1 |
| E1 | A1 — plano de extração com recusa simétrica, aprovado por duas assinaturas | 2-3h | semana 1 |
| E2 | Ingestão de arquivo (fontes 1-7): propostas, contratos, financeiro, prestações, calendário, Drive, atas | 10-16h | semanas 1-2 |
| E3 | Liderança: 3 entrevistas × 75min + transcrição + selagem | 7-9h | semana 2 |
| E4 | Time: 6-10 entrevistas × 45min + transcrição + anonimização | 14-20h | semanas 3-4 |
| E5 | Externo: 5-8 entrevistas × 30min + notas | 7-9h | semanas 3-4 |
| E6 | Matriz de capacidades (seção 5, passos 1-4) | 6-8h | semana 4 |
| E7 | S3\* — 3 pares relatório × bruto | 3-5h | semana 4 |
| E8 | A2 + A3 — chunking, extração de PO/HO/VO/BO com regra das 3 instâncias e contraexemplo | 14-20h | semana 5 |
| E9 | A4 — grafo | 5-8h | semana 5 |
| E10 | Redação do mapa operacional + 3 anexos | 8-10h | semana 5 |
| E11 | A5 — três câmaras, 10 dias úteis de prazo, consolidação do anexo C | 6-8h | semanas 6-7 |
| E12 | A6 — "não aplicável, primeira rodada" + PLAYBOOK | 2-3h | semana 7 |
| | **Total** | **89-126h** | **6-7 semanas** |

O calendário é limitado por agenda de terceiros, não por horas de trabalho. Comprimir abaixo de
5 semanas significa cortar E4 (voz do time) — que é exatamente o corte que produz R3.

**Custo mínimo viável, se o orçamento não comportar o total:** E0+E1+E2+E3+E6+E8+E10+E11 ≈ 60h.
O que se perde ao cortar E4/E5/E7: identidade vivida, identidade percebida e verificação de
realidade. Ou seja, **perde-se tudo que distingue este diagnóstico de uma leitura de documentos**.
Se o orçamento só comporta esse corte, a recomendação honesta é fazer a Rodada 00 e parar.

### 10.3 Fica para depois

| Item | Condição de liberação |
|---|---|
| Rodada 02 (delta) | ≥90 dias após a 01 **e** pelo menos uma decisão do A5 tomada (gatilho R2) |
| Gravação automática de reuniões (fonte 8) | Após a Rodada 01, com consentimento e política escrita |
| Sistema de Atenção automatizado (7 filtros) | Após 2 rodadas de descarte registrado manualmente (seção 3.5) |
| Radar Estratégico / módulo de S4 | Só depois do teste discriminante do S4 — as duas hipóteses geram sistemas diferentes |
| Qualquer software, incluindo o ERP | **Gate do doc 05.** E, mesmo com o gate aberto: `[LIT]` "algo extremamente simples. Quase decepcionantemente simples" |
| Memória Institucional como grafo | Só quando houver volume real. Postgres, não HelixDB (P5: princípio gerador, não cópia do artefato) |
| Aprendizagem Emergente | Requer N de projetos suficiente para correlação. `[?]` A OCCA provavelmente não tem. Enquanto não tiver, "lição aprendida" é hipótese humana, não inferência |

### 10.4 Ordem que não pode ser invertida

`[LIT]` A cadeia do corpus — Identidade → **Legibilidade** → Reputação → Confiança → Oportunidade
→ Patrimônio — é ordenada e não pulável. O diagnóstico da Rodada 01 ataca **legibilidade
institucional**: tornar a OCCA legível para si mesma. Métrica institucional, score de
confiabilidade, dashboard de indicadores e qualquer forma de pontuação vêm **depois**, e só se a
legibilidade se estabelecer.

O diagnóstico crítico da Rodada 01 pessoal foi literalmente uma violação dessa ordem: *"a tese
subiu de abstração sem que a camada anterior tenha sido entregue."* Este plano é a chance de não
repetir. Ele só vale se for executado — e a única evidência de que o Identity OS funciona não
será uma extensão mais elegante, será **uma rodada que comece respondendo às perguntas que a
anterior deixou abertas**.
