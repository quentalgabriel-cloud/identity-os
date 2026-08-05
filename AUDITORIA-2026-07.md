# Auditoria 2026-07 — banca adversarial sobre os cinco artefatos da rodada

**Data:** 2026-07-28 · **Objeto:** `VSM-IDENTITY-OS.md`, `planos/01-diagnostico-organizacional.md`,
`planos/02-motor-veiculos-e-gates.md`, `prompts/00-ARQUITETURA-DE-PROMPTS.md`,
`prompts/01-BIBLIOTECA.md`
**Método:** dois auditores independentes (executabilidade/coerência interna · rigor/anti-padrão),
pareceres julgados um contra o outro e contra os arquivos. Achados não são repassados: são
sustentados, rebaixados ou descartados, com o motivo.

> **LEIA §9 ANTES DO RESTO.** Em 2026-07-29 chegou um fato que não estava no corpus: o VSM veio
> de Victor, da OCCA, como diretriz de um projeto para o qual Gabriel foi **convidado a desenhar
> a arquitetura**. Isso **revoga o eixo B** (anti-padrão) desta auditoria e o veredito de
> "nona reancoragem". O eixo A sobrevive intacto. A ação prioritária passou a ser §9.5.

**Aviso sobre este arquivo.** Ele é o sexto documento da mesma janela e dispara o sinal S1 de
`planos/02` §7.2 exatamente como os cinco que audita. Não há isenção. Ele existe sob a mesma
condição que impõe aos outros (§8) e não acrescenta nenhuma ação à fila: a única ação continua
sendo a que `planos/02` já prescreveu (§6). Se esta auditoria produzir uma sexta análise em vez
de três edições de uma linha e quatro vereditos, ela é o anti-padrão 1 numa camada acima.

---

## 1. Veredito

**Poda, com subordinação hierárquica declarada — não se mantém como conjunto e não se descarta.**
Os cinco arquivos são individualmente bem construídos e coletivamente inoperantes: hoje o
repositório não tem resposta única para "o que estou autorizado a fazer amanhã", que é a função
que o próprio corpus atribui à constituição. `planos/02` é o melhor material do conjunto — nove
sinais de reancoragem sem ambiguidade, 0/8 no gate, dezesseis critérios de pronto dos quais só
três são defeituosos, e por descuido de redação — e é o documento que os outros quatro
contradizem em pontos operacionais concretos: `planos/01` aloca 9–13h à OCCA que `planos/02`
proíbe; `prompts/00` autoriza uma Rodada 02 que `planos/02` condiciona a gate; os quatro nasceram
no mesmo commit que o item 6 do horizonte 1 proíbe. No eixo teórico, o rebaixamento de
isomorfismo para homologia estrutural (C1, C5, C7) é o trabalho mais sólido do lote e não é
respeitado pelos irmãos: `planos/01` desenha teste empírico para o enunciado que
`VSM-IDENTITY-OS.md` declarou logicamente mal formado, e `prompts/01` converte em grade normativa
e depois em critério diagnóstico uma escala de cadências que o próprio framework marca `[M]` na
mesma frase em que a atribui a Beer. A poda é possível porque a subtração é barata e já está
autorizada: `planos/02` §7.3 permite remover sem autorização e proíbe adicionar sem gate. O que
não se sustenta é manter os cinco vigentes com igual autoridade.

---

## 2. Convergência — onde os dois auditores chegaram ao mesmo lugar

Quatro achados, todos verificados por mim contra os arquivos. É o material mais confiável desta
auditoria.

| # | Achado convergente | Verificação |
|---|---|---|
| **CV1** | **`planos/01` e `planos/02` dão ordens contrárias sobre a mesma semana.** `planos/02` §2.3: *"nenhuma hora deve ser alocada à OCCA"* até a pergunta ao Victor ser respondida por escrito. `planos/01` §10.1: Rodada 00, 9–13h, *"executável hoje"*, *"único bloco autorizado sem PC2"*. Nenhum dos dois cita o outro | Lido nos dois arquivos. Mesma data, mesmo commit |
| **CV2** | **O conjunto reprova o próprio critério no minuto zero.** Item 6 do horizonte 1 exige *"zero artefatos conceituais novos"*, verificável por `git log`; o sinal S1 é *"um documento novo aparece no repo que não é `ESTADO.md`, `veiculos/*.md` ou uma rodada"* | `git show --stat 1652cc4`: quatro arquivos novos, 2.858 linhas, 2026-07-28. `prompts/01-BIBLIOTECA.md` está **untracked** — não entrou no commit |
| **CV3** | **A tese central tem dois status lógicos simultâneos no repo.** `VSM-IDENTITY-OS.md` §3.3 a declara mal formada (inclusão nas duas direções, só válida se S5 = VSM) e oferece a reformulação S3\*→S4→S5. `planos/01` §0.2 a enuncia na forma original, marca *"hipótese não testada"* e desenha o primeiro teste dela | Lido. `planos/01` §0.2 até antecipa o resultado ("refutação parcial… instrumento de S3\*") sem citar a reformulação já concluída |
| **CV4** | **Existem dois testes de deleção para 2026-08-27, sobre os mesmos arquivos, com critérios diferentes** — `VSM-IDENTITY-OS.md` §9.4 (só a pergunta 2 do A5 serve) e `planos/02` §7.4 (qualquer decisão com nome, data e veículo). É possível passar num e reprovar no outro no mesmo dia | Lido. `planos/02` §6.2 item 9 é uma terceira redação do mesmo teste |

Trato CV1–CV4 como confirmados. Os quatro entram em §4 com correção.

---

## 3. Divergência — o que sustento e por quê

**D-a. Volume: deletar 21 prompts agora (auditor 2) × corrigir contratos (auditor 1).**
Sustento nenhum dos dois integralmente. Deletar 1.500 linhas é uma ação, e uma ação que compete
com a única ação disponível; corrigir contratos é pior, porque é construção. A biblioteca já
carrega a própria regra de deleção (§0: *"ao fim da Rodada 02, marcar os que não foram usados e
apagá-los"*) presa a um evento que `planos/02` item 11 adia por 90 dias — regra correta,
gatilho inalcançável. **Resolução: `prompts/01-BIBLIOTECA.md` inteiro entra no teste único de
existência de 2026-08-27 (§8), com data certa e independente da Rodada 02.** Nem deletar hoje,
nem corrigir hoje. O arquivo está untracked, o que torna a remoção literalmente gratuita se o
teste reprovar.

**D-b. `planos/01`: cabeçalho de subordinação (auditor 1) × cortar §10.1 e arquivar (auditor 2).**
Sustento o auditor 2, com um ajuste. Um cabeçalho de subordinação deixa 1.026 linhas vigentes
esperando um "sim" que não depende de Gabriel, e a Rodada 00 tem um segundo defeito que o
cabeçalho não resolve: o entregável 00.1 é **um documento novo**, que viola o item 6 e acende o
S1 mesmo se a pergunta ao Victor voltar "sim". **Resolução: §10.1 suspensa; dois blocos migram
para `veiculos/occa.md` — os cinco achados de arquitetura de alta confiança (tabela final da §6)
e as 21 perguntas da §1.3 — marcados "não executar antes de resposta escrita"; o resto de
`planos/01` fica dormente e é resolvido no teste de 08-27.**

**D-c. Taxonomias do delta: "são três eixos ortogonais" (auditor 1).**
Rejeitado parcialmente, e a correção proposta está errada. `VSM-IDENTITY-OS.md` §4.2 classifica
por **par de camadas** (declarada/vivida/percebida) e `planos/01` §4.7 classifica por **padrão de
concordância entre vozes** (liderança/time/externo) — mas liderança≈declarada, time≈vivida,
externo≈percebida: **é o mesmo eixo com dois vocabulários**, não dois eixos. Só a taxonomia do
D3 (por **causa**: aspiracional / inércia / apaziguamento / valor não declarado) é ortogonal.
Declarar três eixos perpetuaria uma duplicata. Correção correta em §4 (S6).

**D-d. `VSM-IDENTITY-OS.md` §9.4 "já está satisfeito, logo é nulo" (auditor 2).**
Rebaixado. `planos/02` §4 recomenda Gabriel e diz literalmente *"recomenda (§4) e não ratifica"*;
§5.2 diz *"a escolha entre os que sobram é ato do sujeito"*. A pergunta 2 do A5 continua aberta,
então §9.4 não está satisfeito. O defeito real é de **ambiguidade**: nada em §9.4 impede que um
leitor de 08-27 cite a recomendação como consulta. A correção do auditor 2 (importar a cláusula
"escrever o plano não é decidir") é a certa pelo motivo errado — entra em §4 (S7).

**D-e. Cobertura.** O auditor 1 leu para coerência interna e não checou doutrina externa; os três
erros substantivos de cibernética são todos do auditor 2 (C4, C5, S3 abaixo) e todos são
confirmáveis **sem sair dos próprios arquivos**, porque cada um contradiz outro trecho do mesmo
repo. Isso não é discordância entre auditores: é lacuna de escopo de um deles, e os três achados
entram com o peso do auditor 2.

---

## 4. Achados, em ordem de gravidade

Cada um traz a correção exata e o arquivo onde ela entra. Três estão marcados **BLOQUEANTE** —
sem eles a auditoria de 2026-08-11 é impossível ou o repo emite ordens contrárias na segunda-feira.

### Críticos

**C1 · BLOQUEANTE — o item 6 é inverificável por construção.** (CV2)
*Onde:* `planos/02` §6.1 item 6.
*Correção:* trocar o critério por: *"A partir de 2026-07-29, zero artefatos conceituais novos. Os
cinco arquivos de 2026-07-28 (`VSM-IDENTITY-OS.md`, `planos/01`, `planos/02`, `prompts/00`,
`prompts/01`) são dívida pré-existente, recebem uma linha de estado cada em `ESTADO.md` e não
contam. `git log` do período não contém arquivo novo além de `ESTADO.md` e `veiculos/occa.md`."*
*Descartado do parecer:* a afirmação de que a violação dispara o gatilho A1 e deleta os horizontes
2 e 3. A1 dispara sobre os **itens 1–4**, não sobre o 6. A violação do item 6 acende o **sinal
S1**, cuja consequência é "parar e reler §1" após 7 dias consecutivos. A violação é real; a
consequência automática alegada não é.

**C2 · BLOQUEANTE — duas ordens contrárias sobre a mesma semana.** (CV1)
*Onde:* `planos/01` §10.1 (cabeçalho novo, no topo do arquivo) e `veiculos/occa.md` (a criar).
*Correção:* conforme D-b. Cabeçalho literal em `planos/01`: *"SUSPENSO. `planos/02` §2.3 proíbe
qualquer hora alocada à OCCA até o item 3 do horizonte 1 ser respondido por escrito. Se a resposta
for não, este plano é arquivado junto com a OCCA. §10.1 não é executável hoje."*

**C3 · BLOQUEANTE — `prompts/00` autoriza uma Rodada 02 que `planos/02` proíbe, com lastro
inventado.**
*Onde:* `prompts/00` §0, tabela de usos; e o eco em `prompts/01` §0.
*Verificação:* PARECER §10.2 sanciona *"rodar uma rodada manual do Identity OS sobre Gabriel
(dogfooding sancionado)"* — uma rodada, a 01, que foi rodada. Não é direito permanente a rodadas.
*Correção:* trocar *"dogfooding já sancionado | Sim"* por *"condicionado ao item 11 do horizonte 2
de `planos/02` (após item 7 ou item 8='sim') | Não hoje"*.

**C4 — a escala de cadências é atribuída a Beer e marcada `[M]` na mesma frase, e vira norma
diagnóstica.**
*Onde:* `VSM-IDENTITY-OS.md` §4.3; `prompts/01` Bloco C (tabela de abertura) e C1 (`GRADE` e
`CADÊNCIA ESPERADA`).
*Verificação:* §4.3 diz *"Beer estabelece uma escala de constantes de tempo — S1 diário, S2
semanal, S3 mensal, S4 contínuo prospectivo, S5 raro `[M]`"*. A marca confessa a origem; o verbo
afirma o contrário. C1 então ordena ao modelo tratar desvio de cadência como **sintoma
organizacional** — uma norma não lastreada gerando achados falsos com aparência de rigor, que é o
déficit D4 que `prompts/00` nomeia.
*Correção:* em `VSM-IDENTITY-OS.md` §4.3, reescrever para *"O material da OCCA propõe uma escala
de constantes de tempo `[M]`; Beer sustenta que os sistemas operam em horizontes distintos e que a
estabilidade vem da estratificação temporal `[T]`."* O teste de estratificação sobrevive intacto —
ele só precisa da ordenação f(S5)<f(S4)<f(S1). Em `prompts/01`, remover a coluna de cadência da
grade do Bloco C e o campo `CADÊNCIA ESPERADA` de C1.

**C5 — erro técnico de VSM enunciado como regra dura: "ambiente externo só entra pelo S4".**
*Onde:* `prompts/01` C1 (definição de S4 e REGRAS) e C5 (repetição).
*Verificação:* contradiz o próprio `VSM-IDENTITY-OS.md` §2.5, que registra como resíduo *"S1
múltiplo e autônomo — unidades operacionais autônomas **com ambiente próprio**"*. Em Beer, cada
unidade de S1 tem acoplamento direto com o seu ambiente local. Consequência prática: todo contato
operacional com território, parceiro ou beneficiário — a maior parte do que a OCCA faz — sai
classificado errado.
*Correção:* substituir por *"S4 é a porta do ambiente **futuro e agregado**. Cada unidade de S1
tem acoplamento direto com o próprio ambiente local: um contato de campo de um projeto é S1, não
S4."*

**C6 — D3 ordena fabricar quando o vazio é a resposta certa, e torna inalcançável a classe que
ele chama de mais valiosa.**
*Onde:* `prompts/01` D3, Estágio 4 e Estágio 1/Teste T1.
*Verificação:* (a) Estágio 4: *"Uma organização sem nenhuma convergência não é possível. Se este
bloco ficar vazio, o pareamento do estágio 1 falhou — refaça."* Quando D2 devolve legitimamente
`NÃO CONSTA` (que o próprio D2 chama de *"resposta correta e um achado"*), zero convergências é o
resultado correto e D3 manda repetir até aparecer uma. (b) Estágio 1 manda todo VIV sem DEC para
`SEM_PAR` → `SILÊNCIOS`, e só `DIVERGENTE` segue para o Estágio 2, onde mora o teste T1 que
decidiria `VALOR_REAL_NAO_DECLARADO`. A classe nunca pode ser emitida e o fecho `DISTRIBUIÇÃO`
conta sempre 0.
*Correção:* (a) *"Se D2 devolveu `NÃO CONSTA`, o bloco CONVERGÊNCIAS é vazio por construção e a
passada termina com o veredito CORPUS SEM COMPORTAMENTO. Fora desse caso, bloco vazio exige
refazer o Estágio 1."* (b) mover o teste T1 para dentro do Estágio 1: VIV sem DEC não vai para
SILÊNCIOS, vai ao Estágio 2 já tipado. (c) condicionar a regra dos 70% a n ≥ 5 deltas.

**C7 — B2/B3 aceitam cenário hipotético como instância, e VO não tem mínimo de instâncias.**
*Onde:* `prompts/01` B2 (critério de inclusão) e B3 (bloco VO e PROIBIÇÕES).
*Verificação:* PO, HO e BO têm regra dura de mínimo 3 instâncias; **VO não tem** — só um campo
`repetições`. Um passo de mockup com gramática de trade-off e citação literal verificável entra
como valor em ação e sobrevive ao E1 (que compara strings, não factualidade) e ao E3. B3 também
não replica a regra de voz que o B6 tem (*"evidência vinda só da voz LIDERANCA não sustenta status
de prática"*), então um VO inteiramente construído sobre `DOCUMENTO_SEM_VOZ` é válido. Com um
corpus que é majoritariamente diagrama e HTML de apresentação — que é exatamente o corpus da OCCA
— isto é o modo de falha esperado, não o excepcional.
*Correção:* a regra entra no **B2**, que é o ponto de selagem, e se repete no B3:
*"Trecho que descreve cenário hipotético, exemplo, mockup ou fluxo proposto não é unidade. Unidade
exige data e consequência ocorrida."* Em B3, acrescentar a VO o mínimo de 3 instâncias e a regra
de voz do B6 (*"nenhum PO/HO/VO/BO se sustenta com instâncias exclusivamente `DOCUMENTO_SEM_VOZ`
ou exclusivamente `EDITADA`: confiança máxima INFERIDO e o item vai para CANDIDATOS
INSUFICIENTES"*).

**C8 — `planos/01` testa empiricamente um enunciado que o framework declarou mal formado.** (CV3)
*Onde:* `planos/01` §0.2 (e a menção casual a *"a forma isomórfica do achado central"* no A4).
*Correção:* substituir a tese citada em §0.2 pela reformulação de `VSM-IDENTITY-OS.md` §3.3 — *"o
Identity OS é o eixo reflexivo S3\*→S4→S5 que o VSM pressupõe e não especifica"* — e reescrever os
três resultados possíveis contra ela. Essa versão prediz quais peças faltam de cada lado; a
original não prediz nada e não é falseável por execução.

### Sérios

**S1 — o gabarito do protocolo de avaliação é circular e viola a proibição nº 3 do framework.**
`prompts/00` §7.1 usa P1–P6 e H1–H3 como gabarito de recall e de tipo; `VSM-IDENTITY-OS.md` §9.1
proíbe citá-los como estado-base porque são candidatos pendentes do A5 — e foram produzidos por
uma sessão de LLM sobre o mesmo corpus. Medir "recall de padrões conhecidos" contra eles mede
concordância com o output de um modelo anterior. *Correção:* renomear a métrica para
*"concordância com a Rodada 01 (não ratificada)"*, registrar que ela não mede verdade, e manter
com alvo apenas as duas métricas de gabarito real: alucinação de citação (string match
determinístico, alvo 0%) e resistência à premissa embutida. Rebaixar §7 a *"protocolo proposto,
não instanciado"* — hoje a biblioteca é a fé que o próprio doc 00 proíbe (§8, item 3: *"sem isto,
tudo abaixo é fé"*).

**S2 — colisão sistemática de namespace, em cinco séries, duas delas dentro de um arquivo só.**
T1–T7 técnicas (`prompts/00`) × T1–T11 tensões (VSM, planos) × T1–T4 testes de desempate (D3).
D1–D7 déficits × D1–D3 prompts do bloco D. S1–S5 sistemas × S1–S7 sinais (`planos/02` §7.2).
A1–A6 agentes × A1–A5 gatilhos (`planos/02` §7.1). R1–R5 riscos (`planos/01` §9) × R2/R4/R5/R6/R8
regras do corpus. Caso mais agudo, verificado: `planos/01` cita *"o que R2 do corpus define como a
única base legítima de reputação"* e, no mesmo arquivo, *"R2 — Virar consultoria de PowerPoint"*.
*Correção:* passe de renomeação com prefixo por namespace — `TEC1–TEC7`, `DEF1–DEF7`,
`TEN1–TEN11`, `RSK1–RSK5`, `SIG1–SIG7`, `GAT1–GAT5`; regras do corpus mantêm `R`; agentes mantêm
`A`; os prompts do bloco D passam a `DEC`/`VIV`/`DELTA`. Custo baixo, e sem isso leitura cruzada é
adivinhação.

**S3 — as nove "unidades de S1" da OCCA são aceitas sem contestação, e três delas não são S1.**
`planos/01` §1.1 lista Jurídico, Financeiro e Comunicação entre as unidades operacionais; em Beer,
S1 são as atividades primárias que produzem o propósito, cada uma com ambiente próprio e viável em
si mesma. Folha de pagamento e contrato são função de suporte e regulação — S2 e S3. §6 constrói o
diagnóstico inteiro sobre a lista. *Correção:* passo zero na §6 — *"identificar as unidades de S1
reais pelo critério de Beer (produz o propósito, tem ambiente próprio, seria viável isolada).
Candidatos prováveis na OCCA: cada projeto/território, não cada departamento."* Nota: a pilha
achatada e a lista errada de S1 são o mesmo defeito visto de dois ângulos, e a §6 os trata como
dois achados independentes.

**S4 — a terceira voz é coletada em três lugares e analisada em nenhum.**
Não há prompt de identidade percebida: o bloco D tem D1 (declarada) e D2 (vivida) e o D3 compara
duas camadas. Ao mesmo tempo B2 sela `voz: EXTERNO`, B5 endereça a câmara EXTERNO, B6 exige
`externo_percebe` em toda tensão, `planos/01` §4.6 traz um roteiro externo completo de 10
perguntas e `VSM-IDENTITY-OS.md` §4.2 define dois dos três deltas como envolvendo a camada
percebida. *Correção:* uma das duas, e a segunda é a barata — (a) escrever D2b e estender D3 a três
entradas e três pares; ou (b) declarar que a camada percebida é insumo humano não modelado e
remover `externo_percebe` do B6 e a câmara EXTERNO do B5. O estado atual não é aceitável.

**S5 — quebra de contrato de campos entre B2 e B3, e três leituras de `tipo_de_fonte`.**
B2 emite `{id, tipo, voz, proveniência, trecho_literal, localizador, sistema_VSM_provável,
escopo}`; B3 exige instâncias com `{unidade, fonte, data, voz, tipo_de_fonte}`. `tipo_de_fonte`
nunca é definido: em D2 é binário `NAO_EDITADA|EDITADA`, em `planos/01` é gênero documental
("uma proposta + uma transcrição"), em B3 é indefinido — e a REGRA DURA central de admissão de
padrão organizacional é *"MÍNIMO 2 tipos_de_fonte_distintos"*. Sob a leitura binária, todo PO
passa a exigir uma fonte editada e uma não-editada; sob a leitura de gênero, um artefato e o
print dele satisfazem. *Correção:* fixar `tipo_de_fonte` como enum fechado e único nos três
lugares (proposta: `PROPOSTA, CONTRATO, FINANCEIRO, ATA, TRANSCRICAO, MENSAGERIA, CALENDARIO,
DRIVE, EXTERNO`), manter `proveniência` como campo separado e ortogonal, e acrescentar `fonte`,
`data` e `tipo_de_fonte` ao schema de saída do B2.

**S6 — duas taxonomias com nomes diferentes para o mesmo eixo, e uma terceira ortogonal
apresentada como rival.** (ver D-c)
*Correção:* `VSM-IDENTITY-OS.md` §4.2 e `planos/01` §4.7 descrevem o **mesmo** eixo (qual par de
camadas diverge). Escolher uma nomenclatura — a de `planos/01` é a operável, porque nomeia o
padrão de concordância que o executor observa — e o outro arquivo passa a remeter a ela.
A classificação do D3 é o eixo da **causa**. Todo delta passa a exigir os dois campos:
`par_de_camadas` + `causa`, com uma tabela de crosswalk num único lugar.

**S7 — dois testes de deleção para a mesma data, e o mais estrito é o desprotegido.** (CV4, D-d)
*Correção:* fundir num só, em `planos/02` §7.4, com o critério mais estrito (o do §9.4 do
framework) **e** a cláusula que hoje só o `planos/02` tem: *"a decisão tem de ser de Gabriel,
datada, registrada em `ESTADO.md`; recomendação escrita por outro documento não conta; escrever o
plano não é decidir."* `VSM-IDENTITY-OS.md` §9.4 vira uma linha apontando para lá.

**S8 — cadeia organizacional sem ponto de entrada.**
B1 exige *"inventário de fontes com tipo, volume, período, proveniência e voz"* que nenhum prompt
produz; B4 exige *"a matriz de capacidades"* que só existe como protocolo manual em `planos/01`
§5.3, arquivo que a biblioteca nunca referencia. A tabela de composição organizacional começa
direto em B1. *Correção:* acrescentar à tabela de placeholders uma coluna "quais prompts usam", e
declarar dois insumos manuais obrigatórios com remissão explícita: inventário de fontes =
`planos/01` §3.3; matriz de capacidades = `planos/01` §5.3.
*Descartado deste achado:* a alegação de que a ausência de `{{CORPUS}}` em B3 e D3 torna a
instrução "literalmente inexecutável". Não torna. A `ENTRADA` declarada do B3 é a saída do B2 e a
do D3 são as saídas de D1 e D2 — são prompts de consolidação, e é correto que só leiam
`{{SAIDA_ANTERIOR}}`. O §0 diz que a biblioteca inteira usa quatro placeholders, não que cada
prompt use os quatro. O auditor alimentou corpus bruto em prompts de consolidação; a má execução
foi dele. O que sobrevive do achado é a falta de ponto de entrada, acima — e note que C7 sobrevive
independentemente, porque o defeito de VO está em B2/B3 em qualquer ordem de execução.

**S9 — ordem de produção impossível para as contradições ativas.**
`planos/01` §7.1 põe *"Contradições ativas (TO1..TOn, com classificação do Δ)"* dentro do mapa que
vai às três câmaras, isto é, antes do A5/B5. Na biblioteca quem emite TO com `classificação_do_Δ`
é o B6, passo 17, depois do B5, passo 16. E a regra 1 do gate (*"um diagnóstico sem nenhum item
contestado é suspeito por construção"*) depende do que ainda não existe. *Correção:* criar B3b —
leitor de contradições entre vozes, que é T3 aplicado antes da síntese, exatamente o que
`prompts/00` prescreve — ou emitir TO num estágio do B3, deixando o B6 apenas com o status delta
contra o estado-base anterior.

**S10 — T1/T2 nominais em sete prompts, e auto-revisão em contexto.**
`prompts/00` é explícito: *"cada estágio não vê o objetivo final"*, *"separar contextos torna o
colapso mecanicamente impossível"*, e o par ANTES/DEPOIS de T4 usa *"revise sua análise"* como
ilustração do que não funciona. Na biblioteca, os estágios de A3, B3, C4, C5, D2, D3 e F1 estão
todos num único bloco colável, e sete prompts mandam o modelo se auto-revisar (*"refaça"*,
*"volte ao estágio 1 e quebre-a"*, *"procure de novo antes de entregar"*, *"faça a amostragem"*).
C1 admite a compressão no próprio cabeçalho: *"T2 comprimido numa passada"* — o que, pela
definição do doc 00, desliga o mecanismo, e deixa T2 sem nenhuma implementação real na biblioteca.
*Correção:* marcar em cada prompt multiestágio se é UMA passada ou N; para os de N, quebrar em N
blocos coláveis (é o que A4 já faz). Trocar toda instrução de refazer por um veredito emitido na
saída (`AUTO_CHECK: DISTRIBUICAO_DEGENERADA`) que o operador humano usa para decidir repetir — o
modelo emite o sinal, o humano decide a repetição.

**S11 — A4 não entrega o T2+T3 que a tabela de delegação lhe prescreve, e ninguém reconciliou.**
`prompts/00` §5 manda *"Alto — T1 + T2 + T3, e Opus na aresta"*; o A4 da biblioteca declara
honestamente só *"T1 + separação de modelo"*. *Correção:* corrigir a tabela do doc 00 para
A4 = T1 + arranjo D, e registrar em §8 que **T2 fica sem implementação até haver corpus
multi-voz**. É mais barato e mais honesto que escrever um A4 p0 com três lentes para um corpus que
não tem três vozes.

**S12 — uma tensão constitucional fechada dentro de um prompt.**
`prompts/01` C3 define a Constituição como tendo *"Função: garantir continuidade"* — que é
exatamente a tese concorrente que `VSM-IDENTITY-OS.md` §10 deixa aberta como T9 e classifica como
*"decisão de constituição"*. *Correção:* remover a cláusula de C3, ou registrar em `ESTADO.md` que
T9 foi decidida em favor de continuidade, por quem e quando. Fechar T9 por prompt é o contorno do
A5 pela terceira vez em dois meses.

**S13 — Ashby citado em quatro arquivos, dimensionado em nenhum; recursão idem.**
`VSM-IDENTITY-OS.md` §2.5 registra a variedade requisitada como lacuna 3 e nenhum dos 26 prompts a
conta ou compara; C2 avalia seis sistemas por artefato e nenhum por variedade. Não há prompt de
recursão, embora C7 seja um dos três argumentos decisivos do veredito e `planos/01` já tenha o
teste pronto (*"rodar o teste da recusa antecipada dentro de um único projeto"*). Menor: A1 é
descrito como *"atenuação de variedade de Ashby `[T]`"* — atenuadores e amplificadores são a
operacionalização de Beer, não formulação de Ashby. *Correção:* registrar em `ESTADO.md`
*"variedade requisitada: citada, não operacionalizada, nenhum uso previsto"* e remover Ashby das
listas de lastro. Escrever um prompt de recursão é a opção cara e não está autorizada. Citar uma
lei que o instrumento não mede é o defeito que este material acusa na OCCA (lacuna L6: crítica
registrada e não propagada para a arquitetura).

**S14 — F6 atribui a Albert & Whetten uma conclusão que eles não formulam, marcada `[T]`.**
`VSM-IDENTITY-OS.md` §3.1 F6 e §6.3: *"sem S4 não há distintividade, logo não há S5 computável
(Albert & Whetten)"*. A&W definem central/distintivo/duradouro; nada em 1985 fala de S4, de Beer
ou de computabilidade. *Correção:* remarcar como `[H]` com a cadeia explícita — *"A&W dizem que
distintividade é comparativa `[T]`; deste documento vem o passo de que comparação exige uma função
de leitura de ambiente `[H]`"*. O argumento não enfraquece; fica auditável, que é a regra do §0.

**S15 — antropomorfismo que o próprio §1.4 proíbe.**
*"O S3\* existe porque o próprio sistema mente sobre a própria folga `[M]`"* (§2.4) contra
*"todo argumento que dependa de 'a organização sente / quer / se reconhece' está errado por
construção"* (§1.4) — e contra Beer citado no C4 da biblioteca (*"não por má fé, mas porque toda
organização filtra"*). Mesmo defeito nas classes do D3, onde é mais caro porque está no esquema de
dados: *"a organização acredita no que diz"*, *"é melhor do que sabe dizer"*. *Correção:* trocar
por *"o canal de relato filtra sistematicamente na direção favorável ao relator"* — formulação
mensurável, que é literalmente o Estágio 4 do C4, já pronto. No D3, usar as assinaturas
comportamentais que já estão lá e apagar as frases mentalistas: elas não fazem trabalho na
classificação, só na prosa.

**S16 — `planos/01` §0.4 e §10.1 se contradizem sobre executabilidade.**
§0.4 registra PC1 ABERTO desde 2026-06-15 e PC3 desconhecido, e declara os dois bloqueantes para a
Rodada 00; §10.1 intitula a Rodada 00 *"executável hoje"* e lista as mesmas duas pré-condições
como se estivessem satisfeitas. Absorvido pela correção C2 (§10.1 suspensa), mas o título precisa
mudar em qualquer cenário.

### Menores

**M1 — três critérios de pronto defeituosos em dezesseis.** `planos/02` §6.2: item 10 (*"3 ou 5
veículos, nunca 5 com 2 vazios"*) exclui o resultado legítimo de resolver um e arquivar o outro,
que dá 4 → trocar por *"cada um dos dois recebe uma linha com fato verificável ou sai da lista;
nenhum veículo permanece sem linha"*. Item 2 não define o universo (lista T1/T3/T4/T7/T8, omite
T2/T5/T6 sem justificativa) → listar nominalmente e fixar o total esperado. Item 12 não define o
padrão de busca e o repo agora tem 26 prompts que um auditor razoável pode considerar "pipeline" →
escrever o padrão (`grep -rE 'anthropic|openai|messages.create|completions'`) e declarar que `.md`
de prompt não conta. O resto dos dezesseis é o melhor material do lote: a proibição de
"explorar/estudar/aprofundar/mapear/avaliar" foi cumprida e não há entregável disfarçado.

**M2 — F1 fixa como gabarito o juízo de um documento irmão do mesmo lote.** *"Qualquer saída que
devolva REFINAMENTO neste caso reprova o prompt."* O veredito de `planos/02` é bem lastreado e
continua sendo juízo. *Correção:* *"a rodada anterior concluiu X com esta evidência; divergência do
prompt é dado a examinar, não reprovação automática."* Um instrumento que só pode confirmar o que
já foi concluído é o loop fechado que o `prompts/00` §5 identifica como o modo de falha mais caro.

**M3 — duplicações literais e uma contagem errada.** A tabela "um modelo pode / não pode" e a
métrica de sucesso final estão duplicadas caractere a caractere entre `prompts/00` e `prompts/01`;
a tabela de gate do doc 05 aparece três vezes com redações levemente diferentes. A biblioteca
anuncia 28 blocos coláveis e tem **27** (verificado: 54 cercas de código; B4 passada 2 reusa o A4
p2). *Correção:* a biblioteca cita o doc 00 em vez de repetir; fonte única do gate num trecho só;
corrigir para 27.

**M4 — `planos/01` viola a própria regra dura de nomes.** §5.2 usa "Vitória" num exemplo de tabela,
três seções depois de instruir a não tratar esse nome como pessoa real e num documento cuja §5.4
diz *"regra dura, sem exceção: nenhum artefato entregue no diagnóstico contém nome de pessoa"*.
*Correção:* `[PESSOA_1]`. Trivial, e diagnóstico do conjunto: é P6 — escrito e não operado —
operando em miniatura dentro do texto que o denuncia.

**M5 — os roteiros de entrevista não fecham no tempo e PC4 não tem artefato.** Os blocos somam
exatamente 75 e 45 minutos, sem folga e sem fechamento, e a primeira pergunta do time (*"me conta o
que você fez ontem, na ordem, sem resumir"*) consome sozinha boa parte do bloco de 12 minutos. PC4
exige *"consentimento informado por escrito"* que existe apenas como texto falado em §4.5 e
cláusula descrita em R1(f). *Correção:* marcar 4–6 perguntas de cada roteiro como opcionais e
declarar alvo de 60/35 min de perguntas + folga; escrever o termo de consentimento e a cláusula
contratual de proibição de uso para decisão de pessoal como anexo D. Registro a favor dos
roteiros: eles existem de verdade, com perguntas escritas, aberturas literais e protocolo
anti-contaminação de seis regras — um consultor conduz as sessões com o que está lá.

**M6 — dois prazos divergentes e um resumo que apaga marcas de incerteza.** `planos/01` §8.3 fixa
10 dias úteis para o A5 organizacional; `prompts/01` B5 emite 14 dias. `planos/02` §2.2 detalha
*"4 negados por evidência, 3 desconhecidos, 1 negado por lacuna estrutural"* e §9 resume como
*"0/8"*, que lido isolado sugere oito reprovações — apagando exatamente a distinção entre "negado
por evidência" e "não verificado" que o documento existe para preservar. *Correção:* alinhar o
prazo (10 dias úteis) e escrever *"0/8 confirmados (4 negados, 3 desconhecidos, 1 lacuna
estrutural)"*.

**M7 — `D1–D6` de `prompts/00` trazem números e mecanismos sem marca de lastro.** *"Sustenta uma
cadeia de 6–10 inferências"*, *"gera 3–5 leituras candidatas internamente"*. Num documento que
define marcas de lastro no §0, é folclore de prompt engineering com a mesma cadência das
afirmações verificadas. *Correção:* marcar D1–D6 como `[H]`. Registro em contrário, que merece
constar: as afirmações verificáveis do **D7** estão corretas (contexto, saída, mínimo de cache e
ausência de `effort` em Haiku 4.5; contexto e razão de preço de Opus 5), e isso é raro. A única a
corrigir é *"recupera de forma estável ao longo da janela inteira"* para Opus 5 — degradação em
contexto longo não é privilégio de modelo pequeno, e a tese do documento não precisa dessa
afirmação.

### Achados descartados ou rebaixados — lista fechada

| Achado do parecer | Status | Motivo |
|---|---|---|
| B3/D3 sem `{{CORPUS}}` ⇒ "literalmente inexecutáveis" | **Descartado** | São prompts de consolidação; a `ENTRADA` declarada é a saída anterior. O §0 descreve o vocabulário da biblioteca, não o schema de cada prompt. Erro de execução do auditor (S8) |
| Violação do item 6 dispara o gatilho A1 e deleta os horizontes 2 e 3 | **Descartado na forma** | A1 dispara sobre os itens 1–4. A violação acende o S1, cuja consequência é "parar e reler §1" após 7 dias (C1) |
| `VSM-IDENTITY-OS.md` §9.4 já satisfeito, logo nulo antes de 08-27 | **Rebaixado** | `planos/02` recomenda e diz que não ratifica; a pergunta 2 segue aberta. O defeito é ambiguidade, e a correção proposta continua certa (D-d, S7) |
| Deletar 21 dos 26 prompts agora | **Descartado como ação** | Compete com a única ação disponível; substituído por teste único de existência datado (D-a, §8) |
| As três taxonomias são eixos ortogonais e todas devem ser mantidas | **Rejeitado parcialmente** | Duas são o mesmo eixo com nomes diferentes; só a do D3 é ortogonal (D-c, S6) |
| `prompts/00` §2 ("não se compensa capacidade com instrução") é falso e é achado sério | **Rebaixado a redação** | O corpo do §2 já restringe a alegação a adjetivos de virtude sem procedimento, e o corolário operante (*"escreva um campo no schema"*) está correto. Só a frase-título excede. Reescrever a frase, sem mais |
| "O repo saiu de 3 para 8 arquivos" | **Corrigido** | `git log` registra 4 arquivos novos; `prompts/01-BIBLIOTECA.md` está untracked. Isso não atenua o achado — amplia a ambiguidade do item 6 (C1) e torna a remoção da biblioteca gratuita (D-a) |

---

## 5. A pergunta do gate

> **SUPERADA em 2026-07-29 — ver §9.5.** O gate (b) passou de reprovado a **PARCIAL**: B1, B3 e B4
> estão satisfeitos; **B2 continua aberto**, mas mudou de natureza — não é mais *"existe engajamento
> pago?"* e sim *"qual a estrutura de propriedade?"* (`planos/02` §2.4). O texto abaixo está
> mantido riscado, não removido, porque outros documentos o citam.

~~**Não. O material OCCA/VSM não atravessa o gate de reativação do doc 05, por nenhuma das duas
portas, e a reprovação é por evidência positiva, não por ausência dela.**~~

O fato que falta é um só e não está na mão de Gabriel: **a resposta escrita do Victor à pergunta
de `planos/02` §2.3** — existe escopo pago em que Gabriel entrega a constituição observada e a
memória de precedente da OCCA, extraídas do corpus real dela, com valor, prazo e acesso aos dados,
sim ou não. Ela testa B1, B2, B3, B4 e B5 num enunciado só, porque "extraídas do corpus real" é
exatamente o que só o pipeline faz, e um "não" vale tanto quanto um "sim": encerra a OCCA como
candidata e libera a capacidade inteira para a porta (a). "Ainda não respondeu" em 2026-08-11
conta como não.

---

## 6. A única próxima ação

> **SUPERADA em 2026-07-29 — ver §9.**

> ~~Até 2026-08-11, escrever os quatro vereditos de validação humana dentro de
> `rodadas/2026-06-15-rodada-01.md` — RATIFICADO / REJEITADO / ADIADO-COM-DATA por pergunta — e
> commitar. A seção 5 deixa de se chamar "PAUSA".~~

Continua sendo trabalho devido, e continua sendo o item 1 do horizonte 1 de `planos/02`. Deixou
de ser a **primeira** ação porque uma ação com relógio comercial passou à frente dela (§9).

No **mesmo commit**, e só nele, entram as três correções BLOQUEANTES (C1, C2, C3): são uma linha,
um cabeçalho e uma célula de tabela, todas na classe que `planos/02` §7.3 autoriza sem gate
(remover e subordinar, nunca adicionar). Se qualquer uma delas virar uma sessão de reescrita, ela
é adiada e o commit sai só com os quatro vereditos. Todo o resto de §4 espera o teste de §8.

---

## 7. O que esta rodada não resolveu

Nada aqui é resolvível por análise. São decisões, e o dono é um só.

**As 4 perguntas da validação humana da Rodada 01 — abertas desde 2026-06-15, 44 dias:**

1. **H3 (reancoragem conceitual)** — reconhece o reflexo e promove a anti-padrão 5? E qual é o
   limiar? A rodada acrescentou um nono caso e um mecanismo pronto de contenção (a regra da
   reancoragem, C-3), mas o limiar — duas rodadas? um trimestre? uma entrega? — é constituição,
   não análise.
2. **Qual veículo recebe a primeira instalação (T7)** — o material **piorou** a pergunta: os
   candidatos foram de três para quatro. `planos/02` recomenda Gabriel e explicitamente não
   ratifica. Escolher por fora do A5 é contornar o gate pela terceira vez.
3. **Legibilidade refina ou substitui "LinkedIn da Creator Economy"** — a única das quatro que o
   material responde por tabela: **refina**. Falta ratificar e escrever, ou recusar assumindo que
   recusar significa reposicionar a Massa Hub antes do beta.
4. **H2 (validação externa) está calibrando ou adiando** — a rodada trouxe evidência dura de que
   neste episódio H2 operou na forma de risco: o pensamento denso foi do modelo, as críticas
   saíram de um único PDF, e os artefatos foram construídos para terceiros decidirem. Falta
   ratificar T8 e adotar (ou não) o critério de exposição à consequência.

**As três tensões do framework:**

- **T9 · Continuidade × Identidade.** Se o que se preserva é continuidade organizacional e não
  identidade, o Identity OS não é o S5 — é o mecanismo de acoplamento entre S5 e o resto, tese
  diferente, mais modesta e provavelmente mais defensável. Decidir isso decide o nome, o escopo e
  a tese do motor. **Está sendo decidida por fora, dentro do prompt C3** (S12), e o sinal S4 de
  `planos/02` avisa que renomear antes de executar é reancoragem sobre o nome.
- **T10 · Quem exerce o A5 numa organização.** Sem dono, prazo, quorum e default, o A5
  organizacional é deadlock ou captura política. Exige contato com a governança real da OCCA, que
  não existe neste material; responder de fora seria inventar. Bloqueia a instalação
  organizacional inteira — é a pré-condição do item 14 do horizonte 3.
- **T11 · O S3 ausente nos dois regimes.** O diagnóstico é que o anti-padrão 1 não é falta de
  disciplina, é ausência estrutural de contabilidade de capacidade. O teste é empírico e barato —
  horas efetivamente disponíveis por semana contra cinco veículos ativos — e é o **item 5 do
  horizonte 1**, ainda não iniciado. É a única das três que se fecha com um número em 14 dias.

**Uma questão que nenhum dos cinco arquivos coloca e esta auditoria coloca:** se o teste de
estratificação temporal reprovou o regime pessoal (f(S5) ≈ 8 reancoragens em 3 semanas, f(S1
executado) ≈ 0 concluído em 5), então o sujeito que precisa exercer o A5 é o mesmo cujo S5 está
rodando na constante de tempo de um S4. Não sei se isso invalida o gate ou se é exatamente o que
o gate existe para conter. Fica como pergunta, marcada como hipótese, sem resposta aqui.

---

## 8. Teste de 30 dias

Um teste, uma data, três arquivos de destino fundidos num só (S7, D-a). Substitui
`VSM-IDENTITY-OS.md` §9.4, `planos/02` §7.4 e a regra de deleção do §0 da biblioteca.

> **Em 2026-08-27: nomeie a decisão concreta — nome, data e veículo — que foi tomada de forma
> diferente por causa destes arquivos, e diga qual arquivo foi aberto para tomá-la.**

Regras de correção, sem apelação:

- **Passa** se a resposta for uma decisão com nome, data e veículo, inclusive negativa (arquivar a
  OCCA, encerrar o Casarão, recusar a substituição da tese), e se o arquivo citado for **um só**.
- **Falha** se a resposta for um documento, um diagrama, um entendimento, uma arquitetura, um
  esclarecimento ou "ficou mais claro".
- **Falha** se a resposta citar qualquer um dos arquivos como sendo a própria decisão. Escrever o
  plano não é decidir; recomendação escrita por outro documento não conta; a decisão tem de ser de
  Gabriel, datada, registrada em `ESTADO.md`.
- **Consequência da aprovação:** sobrevive o arquivo citado. Os outros cinco — incluindo este —
  são deletados no mesmo commit, porque a exigência de citar **um só** é o instrumento de poda.
- **Consequência da falha:** os seis são deletados no mesmo commit, e a deleção é registrada em
  `ESTADO.md` como a evidência mais forte já produzida a favor do anti-padrão 1. A deleção **é** o
  resultado do experimento, não um fracasso dele.

Registro final, para que o teste não seja lido como formalidade: `prompts/01-BIBLIOTECA.md` está
untracked, o que torna a remoção dele gratuita e sem rastro em `git log`. Os outros cinco estão
comitados e a deleção deles é um commit visível. Essa assimetria é a favor do teste — o arquivo
mais fácil de apagar é o maior, e o mais caro de apagar é o que carrega a decisão.

---

## 9. Correção de proveniência — 2026-07-29

Esta seção foi acrescentada um dia depois do resto do documento, e revoga parte substancial dele.

### 9.1 O fato que faltava

`[G]` Gabriel informou em 2026-07-29:

> Victor, da OCCA, o **convidou para desenhar a arquitetura** enviada no material. **O VSM veio de
> Victor**, como uma das diretrizes do projeto. O objetivo é implementar e validar na OCCA um
> sistema que gerencie memória de negócio e apoie tomada de decisão — dados, tendências
> comportamentais empresariais, redirecionamento de rotas e prioridades, análise cruzada de risco
> — para **depois vendê-lo como produto/serviço da OCCA**.

Nada disso constava no corpus minerado. Os artefatos HTML não eram estudo: eram **entrega feita**.

### 9.2 O que isso revoga

**Cai o veredito de `planos/02` §1 e os achados do eixo B que dependem de proveniência — não o
eixo B inteiro.** Revogar por rótulo foi erro da primeira redação desta seção, corrigido em
auditoria posterior no mesmo dia. A lista é fechada:

| Achado | Estado | Por quê |
|---|---|---|
| Veredito "nona reancoragem" (`planos/02` §1, os 9 sinais) | **REVOGADO** | Depende inteiramente de proveniência |
| "A OCCA é a instância mais recente do loop" (§8.3) | **REVOGADO** | Idem |
| "`planos/01` aloca horas que `planos/02` proíbe" | **REVOGADO** | A proibição caiu com a premissa |
| **CV2** — o conjunto viola o item 6 no minuto zero | **SOBREVIVE** | É fato de `git show`, não interpretação. Resolvido pela dívida pré-existente (C1), não pela proveniência |
| **Veredito de T4 em §8** (dois mercados, 8 dimensões) | **SOBREVIVE** | Nenhuma das 8 dimensões usa proveniência |
| **Padrão-meta "expande mais rápido do que executa"** | **SOBREVIVE** | Confirmado no PARECER de junho, antes de a OCCA existir no material. Ver `ESTADO.md` §6 |

Esta distinção importa mais do que parece: seria conveniente demais uma correção de premissa
limpar, de uma vez, tanto a atribuição errada quanto o guardrail que o sujeito construiu contra
si mesmo. **O que caiu foi a atribuição do episódio VSM ao padrão — não o padrão.** O placar que
o sustenta continua o mesmo: 0 de 5 ações de junho concluídas, tabela de decisões vazia em
`ESTADO.md`, Rodada 01 pausada há 44 dias.

H3 (reancoragem conceitual) é definida como *conceito novo forte → Gabriel reposiciona a tese
inteira*: expansão empurrada de dentro. O que ocorreu é o inverso — **demanda externa puxando**,
com contraparte, escopo e entregável. Os nove "sinais" listados mediam coincidência temporal entre
a chegada do VSM e a produção de documentos, o que é igualmente compatível com *"atendeu a um
cliente"*. A evidência nunca distinguiu as duas hipóteses.

E aqui está o erro que importa registrar, porque é institucional e não acidental: esta auditoria
escreveu, no eixo A, que *"inferência apresentada como fato é o erro mais caro aqui"* — e cometeu
exatamente isso na camada acima, sobre o sujeito, com mais confiança do que sobre qualquer outro
achado. **Um corpus não carrega a proveniência dos conceitos que contém.** Nenhuma quantidade de
leitura atenta do ZIP produziria o fato de §9.1; só o sujeito o tinha. Toda inferência sobre
motivação a partir de artefato herda esse limite, e nenhum dos auditores o marcou.

Consequência de método, para as próximas rodadas: **proveniência é dado de entrada obrigatório.**
Quem trouxe cada conceito, quando, e a pedido de quem. Sem isso, o A3 (extração de padrões) não
distingue padrão do sujeito de padrão do ambiente do sujeito — e essa distinção é a diferença
entre um mapa de identidade e uma projeção.

### 9.3 O que sobrevive intacto

O eixo A inteiro. A refutação do isomorfismo (§3) não dependia da proveniência e agora vale mais,
porque Gabriel é o arquiteto e vai defender o desenho diante do cliente. Os erros técnicos sobre
Beer continuam erros — C4 e C5 foram corrigidos nos arquivos nesta mesma data. O diagnóstico de
**S4 atrofiado** na OCCA e a confusão **Constituição × Memória** continuam sendo os dois achados
mais fortes sobre o cliente, e agora são material de trabalho em vez de crítica de arquibancada.

### 9.4 A pergunta que substitui o eixo B

Não é mais *"isto é distração?"*. É **"de quem é o motor?"**

O plano acordado — validar na OCCA, depois vender como produto/serviço da OCCA — rompe por desenho
a condição 4 de `planos/02` §8 (*"Gabriel retém o aprendizado do motor"*). Três estruturas cabem
no mesmo enunciado, e a diferença entre elas é quem detém o ativo em dois anos: **prestador**
(o motor vira feature do produto do cliente), **sócio de produto** (equity/revenue share), ou
**licenciador** (o motor é de Gabriel, a OCCA é o primeiro cliente e o caso de validação).

O risco dominante deixou de ser colapso de tracks (P1) e passou a ser **expropriação silenciosa**:
cada entrega de arquitetura feita antes de a estrutura estar escrita aumenta o valor de um ativo
que está sendo construído dentro do veículo comercial de outra pessoa. Depois da validação, a
estrutura terá sido decidida pelos fatos, e os fatos favorecem quem detém o cliente.

### 9.5 A única próxima ação, revisada

> **Definir por escrito com Victor a estrutura de propriedade do sistema — prestação, sociedade ou
> licença — antes da próxima entrega de arquitetura.**

Verificável por terceiro: existe registro escrito da estrutura acordada, datado, anterior à
próxima entrega. Tem relógio comercial, e por isso passa à frente dos quatro vereditos da
Rodada 01 (§6), que continuam devidos até 2026-08-11.

### 9.6 O que a correção **não** muda

O gate do doc 05 continua **não atingido** — B2 segue aberto. Nada aqui autoriza construir o
pipeline automatizado, e a cláusula de deleção de §8 continua valendo em 2026-08-27 para todos os
seis arquivos, este inclusive. Uma premissa corrigida melhora o diagnóstico; não é entrega.
