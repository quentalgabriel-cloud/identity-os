# Veículo OCCA — o engajamento, a estrutura e o sistema

**Data:** 2026-08-05 · **Sujeito do documento:** o engajamento OCCA (não a OCCA)
**Contraparte:** Victor, OCCA · **Autor do motor:** Gabriel Quental
**Autorização:** arquivo nomeado como exceção no item 6 do horizonte 1 de `planos/02` §6.1.

Este documento existe porque a premissa anterior estava errada. Tudo que o repositório produziu
sobre a OCCA até 2026-07-28 assumiu que ela era **uma tentação a resistir**; a correção de
proveniência de 29/07 (`AUDITORIA-2026-07.md` §9, `ESTADO.md` §4) estabeleceu que é **um
engajamento a estruturar**. As duas leituras não diferem em ênfase: geram recomendações
opostas. Esta é a primeira análise escrita com a premissa correta.

## Convenção de lastro

| Marca | Significado |
|---|---|
| `[G]` | Informado por Gabriel. Fato de primeira mão, não estava em nenhum corpus. |
| `[R]` | Está nos arquivos deste repositório. |
| `[M]` | Está no material minerado (HTMLs da OCCA, diagrama-mãe, conversa VSM). **Atenção: material sobre um documento de requisitos, não sobre a operação da OCCA.** |
| `[INF]` | Inferência deste documento. Plausível, não verificada. |
| `[?]` | Desconhecido. Só a OCCA, Victor ou um contrato respondem. |

**Regra dura:** nenhuma frase sobre a OCCA real vale sem marca. A rodada anterior naufragou
por apresentar inferência como fato — sobre proveniência — e a auditoria registrou isso como o
erro mais caro do repositório `[R]` §9.2. Aqui a separação é estrutural, não estilística: a §1
é dividida por lastro antes de ser dividida por assunto.

---

## 1. O engajamento

### 1.1 O que se sabe `[G]`

Cinco fatos, todos informados por Gabriel em 2026-07-29, nenhum inferido:

| # | Fato |
|---|---|
| G1 | **Victor, da OCCA, convidou Gabriel para desenhar a arquitetura** do sistema. A iniciativa é de fora para dentro. |
| G2 | **O VSM (Beer) veio de Victor**, como uma das diretrizes do projeto. Não foi conceito adotado por Gabriel por conta própria. |
| G3 | Os artefatos HTML minerados ("Sistema Cognitivo Institucional", "Sistema Navegável") e o diagrama-mãe são **entrega já feita** por Gabriel, não estudo. |
| G4 | **Objetivo declarado:** implementar e validar na OCCA um sistema operacional que gerencie **memória de negócio** de maneira mais inteligente e apoie diversos tipos de tomada de decisão — dados, tendências comportamentais empresariais, redirecionamento de rotas e prioridades, análise cruzada e inteligente considerando os riscos de cada possibilidade. |
| G5 | **Depois, vendê-lo como produto/serviço da OCCA.** |

Fato adicional `[G]`, do enunciado desta rodada: a OCCA é uma instituição real, com projetos,
editais, captação, territórios, educação, parceiros, jurídico, financeiro, comunicação, eventos
e CRM. Isso é diferente de tudo em `[M]`, que descrevia módulos de um documento de requisitos.

**Consequência de G4+G5, e é a mais importante deste documento:** o objetivo não é um
diagnóstico nem uma arquitetura. É um produto, com um caso de validação e um plano de
comercialização, construído dentro do veículo comercial de outra pessoa. Isso rompe por desenho
a condição 4 de `planos/02` §8 — *"Gabriel retém o aprendizado do motor; o cliente retém o
output sobre si"* `[R]` — e a ruptura não é acidente: é a estrutura do negócio proposto.

### 1.2 O que está no material `[M]` — e o que ele não é

O material minerado sustenta afirmações sobre **o desenho de um sistema**, não sobre a operação
da OCCA. `planos/01` §6 já separou as duas classes e a separação vale integralmente aqui: cinco
achados de arquitetura com confiança alta (Constituição misturada com Memória; A5 e A6 ausentes
dos 10 agentes; recursividade perdida; sem gate/métrica/custo/permissões; críticas não
propagadas para a arquitetura) e dois achados organizacionais com confiança baixa (S4 fraco;
dependência de alimentação manual) `[R]`.

Existe um interlocutor nomeado — Victor — e uma frase que hoje precisa ser relida:
*"Victor está desenvolvendo um produto"* `[M]` l.1758-1783. Em julho isso foi lido como
"o projeto não é de Gabriel". Com G1–G5, a leitura correta é: **o produto é da OCCA, o
arquiteto é Gabriel, e o motor é a peça cuja titularidade ninguém escreveu.**

### 1.3 O que se infere `[INF]` — marcado porque é aqui que um diagnóstico ruim nasce

| # | Inferência | Base | Força |
|---|---|---|---|
| N1 | A OCCA é organização de terceiro setor / cultural-educacional que capta via editais públicos e privados | "editais", "captação", "territórios", "educação", "prefeitura em troca de gestão" `[M]` + `[G]` | alta |
| N2 | A receita é por projeto, não recorrente; o problema de caixa está **entre** editais | modo de vida via editais + tensão "Fluxo de Caixa" `[M]`; R4 transposto `[R]` | média-alta |
| N3 | Vender software a partir de uma associação sem fins lucrativos tem restrição estatutária e fiscal, e **equity provavelmente não existe como instrumento** (associação não emite cotas) | forma jurídica típica do setor `[INF]`, não verificada | média — **e decisiva para a §2** |
| N4 | Quem detém a relação com o comprador final do produto é a OCCA, não Gabriel: a rede do terceiro setor é dela | G5 + N1 | alta |
| N5 | O S4 da OCCA existe, é hiperativo, informal e monopessoal — não inexistente | I6 de `planos/01` §1.2: "o S4 quase não existe" é diagnóstico de um **documento de ERP**, e documentos de ERP raramente têm módulo de inteligência ambiental | **baixa — a inferência mais perigosa do conjunto, e a que muda a recomendação de produto** |
| N6 | Parte do desenvolvimento pode ser custeada por recurso de edital ou de financiador | N1 + G4 | baixa — **mas o custo de errar é altíssimo** (cláusulas de propriedade intelectual do financiador) |
| N7 | Não houve, até 2026-08-05, contrato escrito sobre titularidade | ausência de qualquer registro em `[R]` e `ESTADO.md` §5 pergunta 1 | alta |

**N5 merece destaque duplicado.** As duas hipóteses concorrentes — S4 inexistente × S4
monopessoal — geram sistemas diferentes: *construir um radar* contra *tornar legível o radar que
já existe numa cabeça só*. Distinguir entre elas custa cinco perguntas (§6, item 4) e é o item
de maior retorno por hora de todo o engajamento.

### 1.4 O que falta perguntar `[?]` — ordenado por custo de errar

Ordem = quanto se perde por agir sem a resposta, não quanto é urgente.

| # | Pergunta | Custo de errar |
|---|---|---|
| Q1 | **Quem detém o motor?** O pipeline de seis agentes, o modelo de grafo, os prompts e o método são de Gabriel, da OCCA, ou de ninguém em particular? | **Perda do ativo.** Irreversível na prática: depois da validação a estrutura terá sido decidida pelos fatos, a favor de quem detém o cliente `[R]` §9.4 |
| Q2 | O que "**vender como produto/serviço da OCCA**" significa juridicamente: a OCCA como vendedora e Gabriel como fornecedor? Quem assina o contrato com o comprador final? Quem responde por defeito? | Define se Gabriel é fornecedor de insumo (margem de hora) ou titular remunerado por uso (margem de royalty). Diferença de ordem de grandeza em 2 anos |
| Q3 | O desenvolvimento é custeado por recurso de edital, convênio ou financiador? Qual a cláusula de propriedade intelectual desse instrumento? | Uma cláusula-padrão de edital pode transferir titularidade ao financiador — **anulando qualquer acordo entre Gabriel e a OCCA**. É a única pergunta cuja resposta pode invalidar as três estruturas da §2 |
| Q4 | Existe contraprestação financeira? Valor, forma (projeto, hora, mensal), data do primeiro pagamento? (= B2, o único predicado do gate (b) ainda aberto `[R]`) | Sem isso não há engajamento pago, e a porta (b) do gate do doc 05 continua fechada |
| Q5 | Victor tem autoridade para assinar em nome da OCCA? Se não, quem tem — diretoria, conselho, assembleia? | Um acordo com quem não pode assinar não é acordo. Retrabalho total da negociação |
| Q6 | Qual o escopo já acordado: arquitetura, especificação, implementação, operação? Há prazo declarado? | Define se "próxima entrega" é daqui a uma semana ou a um trimestre — e o guardrail do §5.1 depende disso |
| Q7 | Existe acesso ao corpus real — propostas submetidas com resultado, contratos, financeiro, calendário, Drive, mensageria? Com que autorização? (= B5 `[R]`) | Sem corpus, o que se entrega é diagnóstico de documento outra vez, e o produto vira o defeito que ele existe para corrigir `[R]` `planos/01` §0.3 |
| Q8 | Quem, na OCCA, pode alterar a Constituição institucional e quem aprova uma recomendação do sistema? (= T10) | Sem resposta, o A5 organizacional é deadlock ou captura política. Bloqueia a instalação, não só a qualidade dela |
| Q9 | Já foi verbalizada exclusividade, não-concorrência ou "isso aqui é nosso"? | Uma promessa verbal não escrita é a forma mais comum de expropriação — ninguém mente, e mesmo assim o ativo troca de dono |
| Q10 | Quem é o comprador imaginado do produto final: outras OSCs, institutos financiadores, prefeituras? | Determina o menor pedaço vendável (§4) e se o produto é B2B de nicho ou venda a poder público (ciclo longo, licitação) |
| Q11 | Quantas submissões de edital nos últimos 24 meses, e quantas aprovadas? | Sem N, a memória de precedente (§3.3) pode não ter massa crítica. É o único número que decide se a peça de maior valor é construível já |

Q1, Q2 e Q3 formam um bloco: **nenhuma entrega nova de arquitetura deveria ocorrer antes das
três estarem respondidas por escrito.** Q3 é a que ninguém está olhando e é a que pode anular
tudo.

---

## 2. De quem é o motor — a decisão que precede tudo

`planos/02` §2.4 nomeou três estruturas e parou aí `[R]`. Esta seção as leva até o fim.

### 2.1 Prestador

| | |
|---|---|
| **Entrega** | Arquitetura, especificação e implementação, por projeto ou por hora. Entrega o resultado do trabalho e, na cláusula-padrão de contrato de desenvolvimento, **a titularidade do que foi produzido**. |
| **Retém** | Aprendizado tácito. Talvez nem o caso público, se houver confidencialidade. Nada mais. |
| **Dinheiro** | Fee por projeto ou hora. Previsível, imediato, encerra quando o escopo encerra. É a única das três que paga bem no primeiro trimestre. |
| **Em 2 anos** | A OCCA vende o sistema. O motor está dentro do produto dela, indistinguível dele. Gabriel foi pago uma vez pelo que virou o ativo permanente de outro. Se o produto for bem, ele vê zero — e provavelmente é chamado para manutenção, o que converte o autor do motor em fornecedor de horas do próprio motor. |
| **Modo de falha específico** | **Expropriação silenciosa por default contratual, não por má-fé.** Ninguém precisa querer tomar nada: basta não escrever quem é o dono, e o direito supletivo, o costume do mercado e a posse do código decidem por omissão a favor de quem paga. O sinal de que já aconteceu é tardio e inequívoco: a próxima entrega é pedida como obrigação, e não como novo escopo. |

### 2.2 Sócio de produto

| | |
|---|---|
| **Entrega** | O mesmo da prestação, mais **continuidade**: presença nas decisões de produto, roadmap, suporte à venda. É a estrutura que consome mais horas, e horas são o recurso escasso de um solo `[R]` T11. |
| **Retém** | Equity ou revenue share sobre o que for vendido. |
| **Dinheiro** | Pouco ou nada no curto prazo. Upside contingente à competência da OCCA em **vender software** — competência que não está demonstrada em lugar nenhum do material `[?]`. Vender projeto social e vender SaaS são funções comerciais diferentes. |
| **Em 2 anos** | Governança compartilhada de um ativo que era solo. H1 (single-player by design) quebra formalmente, não só metodologicamente `[R]`. E há o problema jurídico de N3: se a OCCA for associação sem fins lucrativos, **não há cota para receber** — a "sociedade" só existe se for criada uma empresa-veículo nova, com custo, contabilidade e sócios, o que é um sexto track para um fundador que já não tem contabilidade de capacidade `[R]` T11. |
| **Modo de falha específico** | **A sociedade que não pode ser constituída vira promessa.** Sem instrumento jurídico, o "sócio" opera como prestador não pago, com expectativa de participação futura e sem título nenhum. É a pior das três: os custos da sociedade (horas, diluição de foco, governança compartilhada) com os direitos da prestação (nenhum). |

### 2.3 Licenciador

| | |
|---|---|
| **Entrega** | Licença de uso do Motor + implementação da instância OCCA. Duas coisas separadas, com dois preços. |
| **Retém** | Titularidade do Motor e o direito de licenciá-lo a outros. |
| **Dinheiro** | Entra por dois canais: fee de implementação, que paga as horas agora; e licença/royalty sobre uso e sobre revenda, que paga depois. O primeiro canal torna a estrutura viável no curto prazo — é o que a distingue da sociedade. |
| **Em 2 anos** | A OCCA é o primeiro cliente e o caso de validação. Gabriel tem um motor com caso real, portável para o Massa Hub e para um segundo cliente. Se a OCCA vender bem, ele recebe pela venda dela sem ter que vender. |
| **Modo de falha específico** | **O motor não existe ainda como coisa licenciável.** Não há código, não há especificação separada da instância, não há versão. Licenciar o inexistente é um convite a "então não pago licença por algo que ainda vou ajudar a validar" — objeção legítima. Modo de falha secundário: **método não se protege**. O que se protege é código, base de dados, prompts como obra e marca. Uma licença que descreva "os seis agentes" como ideia protege pouco; uma que descreva o software e os prompts como obra protege o que dá para proteger. |

### 2.4 A linha de corte natural

A fronteira defensável não é comercial, é técnica: **o que roda para qualquer sujeito** contra
**o que só existe porque o sujeito é a OCCA.**

| Motor — de Gabriel | Instância OCCA — da OCCA |
|---|---|
| Os 6 agentes e a sequência entre eles (A1…A6) `[R]` | A **constituição observada da OCCA**: os artigos extraídos das decisões dela |
| O modelo Graph of Self: entidades, arestas tipadas, evolução temporal `[R]` | A **memória de precedente dela**: editais, recusas, resultados, glosas, parceiros, territórios |
| As regras de método: regra 2/3 de proveniência; três instâncias + contraexemplo; três vozes nunca fundidas; capacidades e não pessoas; A5 com prazo/quorum/default; A6 com delta tipado; separação Constituição/Memória/Estado `[R]` | O **mapa de capacidades dela** e os pontos únicos de falha dela |
| Os prompts e o esquema de dados genérico `[R]` | Os **conectores para as fontes dela**: Drive, financeiro, calendário, mensageria, CRM |
| A regra de reancoragem e os gates | Todos os **dados**, sem exceção, e tudo que o motor produzir sobre a OCCA |
| — | A interface, a marca e o material de venda do produto da OCCA |

**Por que é defensável.** A fronteira coincide com uma diferença que qualquer terceiro consegue
verificar: rode o motor sobre outro corpus. O que continua funcionando é Motor. O que quebra por
falta de dado da OCCA é Instância. É a mesma fronteira que separa um banco de dados do esquema
de um cliente, e o mercado inteiro de software já a precifica assim.

**Por que é negociável.** A fronteira é uma linha; tudo em volta dela são botões: valor da
licença (pode ser zero no primeiro ano), percentual de sublicença, exclusividade setorial
temporária, prazo, direito de citação como co-criador, crédito de implementação. Dá para ceder
muito sem mover a linha — e é isso que faz dela uma posição negociável em vez de um ultimato.

**A frase que cabe num contrato:**

> **1. Objeto.** O **Motor** — o software, seu código-fonte, o esquema de dados, a biblioteca de
> prompts como obra, e a marca sob a qual é identificado, os quais implementam um pipeline de seis
> agentes sobre um modelo de grafo de identidade — é e permanece de titularidade exclusiva de
> Gabriel Quental. *(O método e o pipeline aparecem aqui como descrição do objeto, não como objeto
> de titularidade: método não é protegível, e enumerá-lo como propriedade enfraquece a cláusula
> em vez de reforçá-la.)*
>
> **2. Delimitação temporal.** Integra o Motor tudo o que for anterior a 2026-07, comprovável pelo
> histórico versionado do repositório do titular. Incrementos desenvolvidos durante o engajamento
> integram o Motor quando genéricos, e a **Instância** quando específicos da OCCA.
>
> **3. Licença.** Gabriel concede à OCCA licença **não exclusiva e perpétua, restrita a uso
> interno** — assim entendido o uso pela própria OCCA em suas operações, excluída qualquer
> disponibilização a terceiros —, **resolúvel por inadimplemento** das obrigações da cláusula 5.
>
> **4. Instância.** A **Instância OCCA** — dados, constituição observada, memória de precedente,
> mapa de capacidades e conectores para os sistemas da OCCA — é e permanece de titularidade
> exclusiva da OCCA.
>
> **5. Sublicença.** Qualquer disponibilização do sistema a terceiros, gratuita ou onerosa,
> constitui **sublicença do Motor**, depende de anuência escrita e é remunerada por royalty não
> inferior a **[PISO NUMÉRICO]**, com **obrigação de reporte trimestral e direito de auditoria**
> do titular sobre os registros pertinentes.
>
> **6. Não-cessão.** O Motor **não é obra por encomenda**. A especificação entregue é licenciada,
> não cedida.
>
> **7. Não-reimplementação.** Pelo prazo de **[12–24] meses** após o término, a OCCA não
> desenvolverá nem contratará sistema de funcionalidade substancialmente equivalente derivado da
> especificação entregue.

(Rascunho para advogado, **não é peça jurídica e não é aconselhamento**.)

**Por que esta versão e não a anterior.** A redação original foi reprovada na auditoria por três
defeitos independentes, todos reais: enumerava *método* como objeto de titularidade — contradizendo
a própria §2.3, que registra que método não se protege — e **omitia código e marca**, que são os
objetos que de fato se protegem; concedia licença *"perpétua e irrevogável"* **sem resolução por
inadimplemento**, o que eliminava a única alavanca de execução caso a sublicença não fosse paga; e
remetia a remuneração a um *"Anexo I"* inexistente, enquanto §2.6 põe o valor do royalty na zona de
troca — reduzindo o mínimo inegociável a *"existe um anexo"*, cujo número pode ser zero.

Faltavam ainda duas coisas que a auditoria nomeou e que agora estão nas cláusulas 5 e 7:
**auditoria e reporte** (sem eles não há como saber que houve sublicença, num documento que exige
"verificável por terceiro" em todo o resto) e **não-reimplementação** — o buraco maior, porque
método não é protegível e a especificação está sendo escrita e paga por quem detém o cliente, de
modo que a OCCA poderia reconstruir o sistema legalmente com outro fornecedor após a validação,
sem violar nenhuma linha da licença anterior.

A cláusula 2 existe porque a linha de corte de §2.4 tratava o Motor como se pré-existisse inteiro,
enquanto §2.5 Contra-2 admite o oposto — *não há código, versão nem separação física entre motor e
instância*. A distinção entre **Motor anterior a 2026-07** e **incrementos financiados pelo
engajamento** é exatamente o que a doutrina de obra por encomenda captura, e o `git log` deste
repositório é a evidência datada, de terceiro, que Gabriel já tem.

### 2.5 Recomendação única

**Licenciador, na forma "licença não exclusiva + implementação paga + sublicença remunerada".**

Antes de sustentá-la, os quatro melhores argumentos contra ela — inclusive o que não tem
refutação elegante.

**Contra-1 — quem detém a distribuição vence quem detém a tecnologia.** A OCCA detém o cliente,
o caso de validação, a rede do terceiro setor e a legitimidade setorial `[INF]` N4. Gabriel solo
não tem canal. Uma licença sem canal é papel: o titular do motor assiste ao dono do canal ganhar
o mercado, e a titularidade vale exatamente o que ela consegue cobrar — que pode ser nada.

**Contra-2 — o motor não existe como produto licenciável.** Não há código, versão, documentação
de instalação nem separação física entre motor e instância. Propor licença hoje é propor a venda
de algo que ainda vai ser construído com dinheiro e dados do licenciado. A objeção do outro lado
se escreve sozinha.

**Contra-3 — capacidade.** Licenciador tem obrigações continuadas: suporte, correção, versão,
compatibilidade. Um fundador solo com Massa Hub como track prioritário `[R]` não tem como
honrá-las, e um licenciador que não honra vira inadimplente da própria estrutura.

**Contra-4 — custo relacional.** Victor convidou. Há confiança e há um trabalho já entregue de
graça ou quase. Chegar com contrato pode ser lido como desconfiança, e a relação é o ativo mais
barato de destruir e o mais caro de reconstruir.

**Por que sustento assim mesmo.**

1. **Prestação é dominada, e a dominância é estrita.** Compare os piores casos, não os melhores.
   O pior caso da licença (nunca gerar um centavo de royalty) é numericamente igual ao caso
   normal da prestação — Gabriel recebe pelas horas — com uma diferença: **o motor continua
   sendo dele e continua reutilizável no Massa Hub e em qualquer veículo futuro.** Uma estrutura
   que domina outra no pior caso e a supera no melhor não é uma escolha entre trade-offs. O único
   custo da licença é a negociação, e negociação é reversível; cessão não é.

2. **Contra-1 é verdadeiro, e por isso a recomendação o absorve em vez de negá-lo.** A licença é
   **não exclusiva com direito de sublicença remunerada**: a OCCA fica com a distribuição, que é
   onde ela é forte, e paga quando ganha. Ninguém está sendo impedido de vender. A estrutura
   entrega à contraparte exatamente a vantagem que ela tem — e é por isso que ela é assinável.
   Uma recomendação que exigisse da OCCA abrir mão do canal seria elegante e recusada.

3. **Contra-2 confunde perímetro com produto.** Um contrato de licença não precisa descrever
   software acabado; precisa descrever **o que é de quem**. O perímetro é escrevível hoje, em
   cinco linhas (§2.4). O código não existe — e o contrato de implementação é justamente o que
   paga para escrevê-lo. Aliás, o argumento se inverte: quanto menos o motor existe, **mais
   barato é escrever a fronteira agora**, porque não há valor acumulado para disputar. Cada
   semana de entrega sem estrutura torna a mesma conversa mais cara.

4. **Contra-3 se resolve no texto, não na capacidade.** Licença **as-is**, sem SLA, sem obrigação
   de roadmap, com suporte e evolução vendidos à parte por hora. Isso é o que torna a estrutura
   compatível com um solo — e, de quebra, cria o segundo canal de receita sem criar obrigação.

5. **Contra-4 tem uma resposta e é a mais forte da seção.** Quem convidou alguém para desenhar
   a arquitetura de um produto que será vendido **já sabe que existe uma pergunta de
   titularidade**. Não perguntar não é delicadeza: é deixar que a resposta seja dada pelos fatos.
   E há um teste barato de boa-fé embutido: uma contraparte que reage mal a "vamos escrever quem
   é dono do quê" antes da próxima entrega acabou de dar a informação mais valiosa do
   engajamento, e deu de graça.

6. **Sociedade não é descartada — é adiada e deslocada.** A recomendação não veta equity; veta
   equity **sobre o motor**. Se houver empresa-veículo para vender o produto, sociedade nela é
   compatível com a licença e pode ser excelente. Sócio no veículo, licenciador do motor: as duas
   coisas convivem, e essa distinção é o próprio vocabulário "Motor vs. Veículo" `[R]` aplicado a
   uma cap table em vez de a uma agenda.

### 2.6 Se Victor propuser outra coisa

**Mínimo inegociável — três itens, e nenhum deles é sobre dinheiro:**

1. **O Motor não é obra por encomenda e não é cedido.** Nenhuma cláusula de transferência de
   titularidade sobre pipeline, método, prompts ou esquema. Gabriel continua podendo usá-lo em
   outros veículos, incluindo o Massa Hub.
2. **Nenhuma exclusividade ampla e gratuita.** Exclusividade setorial, temporária e remunerada é
   negociável; exclusividade genérica sem contrapartida transforma licença em cessão com outro
   nome.
3. **Revenda a terceiro é sublicença remunerada e escrita.** A OCCA pode vender — e quando
   vender, paga. Sem esta, G5 é a expropriação inteira num único item.

**Zona de troca — praticamente tudo o mais:** valor e forma do royalty; licença inicial zerada;
desconto grande ou até isenção na implementação em troca da titularidade; exclusividade de 12 a
24 meses em cultura/terceiro setor mediante mínimo garantido; crédito público de co-criação para
a OCCA; direito de Gabriel citar a OCCA como caso; prazo; parcelamento; propriedade de 100% dos
dados e de todo o output sobre a OCCA — que já é dela por desenho e serve como concessão real
numa negociação, porque tem valor percebido alto e custo zero.

**Três contrapropostas prováveis e a resposta a cada uma:**

| Se Victor propuser | Resposta |
|---|---|
| "É trabalho contratado, a OCCA financia, então é da OCCA" | Legítimo — mas então o preço compra o **ativo**, não as horas. O número tem que refletir a compra do motor, com um múltiplo, e não a diária de um arquiteto. Se o número não for esse, a premissa está errada, não o preço |
| "Vamos ser sócios" | Sim — **no veículo que vende**, nunca no motor. E antes: qual instrumento jurídico (N3)? Se não houver instrumento, não é sociedade, é promessa |
| "Depois a gente resolve isso" | É a única resposta que não é negociável, porque "depois" já tem resultado conhecido: decide-se pelos fatos, a favor de quem detém o cliente `[R]` §9.4. A contraproposta é uma folha de papel com três linhas e uma data, hoje |

---

## 3. O que o sistema precisa ser

Não repetição da arquitetura entregue. Crítica e complemento.

### 3.0 O que já está errado no que foi entregue `[M]`

Seis defeitos verificados, todos contra os dois HTMLs e o diagrama-mãe: o VSM foi **achatado
numa pilha hierárquica** e perdeu a recursividade, que é a fonte de toda a força do modelo; não
há canal algedônico (7 das 8 "Tensões" não têm percurso implementado); **as próprias críticas
não foram propagadas para a arquitetura** — a nota do S4 pede um Radar Estratégico e nenhum foi
acrescentado, a nota do S1 pede capacidades e "Pessoas & Times" continua lá, a nota do S5 diz que
Constituição e Memória estão misturadas e elas continuam misturadas; os 10 agentes de IA não
incluem **validação humana nem rastreio de evolução**; não há gate, fase, custo, métrica nem
modelo de permissões; e a camada de autocrítica é uma **feature desligável** (`mostrarAnalise`,
default `true`).

O último item é o mais sério dos seis, e não é cosmético: uma arquitetura cuja crítica se
desliga antes de mostrar ao cliente treina o sistema inteiro a produzir concordância. É a versão
de software do risco que a §5.3 descreve.

### 3.1 O Radar S4 que falta

`[M]` "Esta é a maior lacuna do documento da OCCA: o S4 quase não existe — e a OCCA vive
justamente de olhar oportunidades, editais e territórios."

**Antes de construir: o teste discriminante** (N5). Perguntar a 5 pessoas *"como a OCCA ficou
sabendo do último edital submetido?"*. Se 4+ apontarem a mesma pessoa, o S4 existe e é
monopessoal — e o produto é **capturar o que aquela pessoa já faz**, não construir um crawler.
Se ninguém souber, o S4 é acidental e o crawler se justifica. Duas hipóteses, dois sistemas
diferentes; construir antes do teste é escolher no cara ou coroa `[R]` `planos/01` §6.

**Fontes** (ordenadas por sinal ÷ atrito):

| # | Fonte | Por quê |
|---|---|---|
| 1 | O canal informal onde os editais **hoje** chegam: caixa de entrada, grupos de mensageria, listas | É o S4 real. Capturá-lo é atrito zero e é P2 — organizar o que já existe `[R]` |
| 2 | Portais de editais públicos federais/estaduais/municipais e leis de incentivo dos territórios da OCCA | Fonte primária, pública, estruturável `[INF]` |
| 3 | Diários oficiais dos municípios e estados dos territórios | Chega antes do portal e antes da concorrência |
| 4 | Editais de fundações, institutos e organismos internacionais; newsletters dos financiadores atuais | Onde está o dinheiro privado |
| 5 | **Resultados publicados de editais** — quem foi aprovado, com que projeto, por quanto | A fonte mais subutilizada do setor: é inteligência competitiva pública e alimenta o precedente |
| 6 | Mudança normativa (marco regulatório das OSCs, regras de prestação de contas) | Muda o custo de operar, não a oportunidade — e é o sinal que ninguém vê a tempo |
| 7 | Mudança política nos territórios: eleição, troca de secretariado, mudança de gestão | É a tensão "Mudança Política" `[M]` transformada em sinal com antecedência |

**Cadência.** Varredura automática diária; **um** digest semanal com no máximo 7 itens; revisão
trimestral do próprio conjunto de fontes, com uma pergunta só: quais fontes produziram algo que
virou submissão?

**Saída.** Não é uma lista. É uma **fila de decisão**: para cada oportunidade — prazo, valor,
aderência ao território, aderência à constituição observada, capacidades exigidas × capacidades
com portador disponível, precedente ("já submetemos algo assim; resultado; parecer") e uma
**recomendação binária submeter / não submeter, com motivo**. Um item sem recomendação binária
não entra na fila.

**Como evita virar mais um agregador de notícias** — três regras, e a terceira é a que morde:

1. **Nada entra sem decisão datada associada.** Se o item não tem prazo e não pede um sim ou um
   não, ele não é oportunidade, é notícia — e notícia vai para outro lugar ou para lugar nenhum.
2. **Toda saída carrega precedente e capacidade.** É exatamente o que um agregador não pode
   produzir: ele não tem a memória interna da organização. A defensibilidade do radar está do
   lado de dentro, não do lado de fora.
3. **Duas métricas, publicadas:** proporção das submissões que nasceram no radar, e proporção dos
   itens do radar que ninguém abriu. Se a segunda passar de 50% por dois meses, o radar é podado
   até voltar — reduzir itens, nunca pedir mais empenho `[R]`.

### 3.2 Constituição × Memória, operacionalizada

`[M]` "Constituição ≠ Memória. A Constituição muda muito pouco; a Memória muda diariamente. O
documento da OCCA mistura as duas no 'Cérebro'." É o achado de arquitetura mais sólido do
material, e o único afirmável hoje sem acesso à operação `[R]`.

| | Constituição | Memória |
|---|---|---|
| **Contém** | Critérios de decisão; limites (o que não se aceita, a que preço); regras de precedência entre conflitos; definição do que é território da OCCA; papéis com autoridade; **e o procedimento de alteração da própria Constituição** | Fatos com data e ponteiro de origem: decisões tomadas, editais submetidos e resultados, contratos, parceiros, atas, transcrições, indicadores, glosas |
| **Não contém** | Nenhum fato. Nenhuma narrativa. Nenhum indicador | Nenhuma regra. Nenhum "devemos" |
| **Muda** | Por ato de autoridade, com caso concreto anexado | Continuamente, por consequência da operação |
| **Teste de pertencimento** | Se para mudar é preciso alguém decidir, é Constituição | Se muda sozinho quando um projeto termina, é Memória |
| **Tamanho** | Máximo 12 artigos. Um artigo sem 3 instâncias observadas no log de decisões não é artigo, é aspiração | Sem limite |

**Quem pode alterar a Constituição.** `[?]` — é T10 e é da OCCA responder (Q8). O que o desenho
exige, independentemente da resposta: um órgão **nomeado** (diretoria, conselho ou comitê),
quorum declarado, prazo de 10 dias úteis, e default explícito para o silêncio ("não alterado").
Nunca o sistema. Nunca a IA. Nunca o consultor. E uma regra herdada do regime pessoal, que é a
melhor peça que o motor tem a oferecer aqui: **alteração constitucional exige um caso concreto
que a motivou.** Sem caso, não há alteração — é a versão institucional da regra da reancoragem
`[R]`, e existe pelo mesmo motivo: *"uma organização cuja identidade muda toda semana não tem
identidade"* `[M]`.

**O que acontece quando a operação contradiz a Constituição.** O sistema **não bloqueia** — um
sistema que bloqueia é contornado em uma semana e morre em duas. Ele registra uma **exceção
constitucional** tipada: decisão, artigo contrariado, quem autorizou, motivo, data. E aplica uma
regra de acumulação: **três exceções ao mesmo artigo em 12 meses forçam revisão do artigo**, com
uma pergunta binária ao órgão competente — *o artigo está errado, ou a operação está fora dele?*
Qualquer resposta serve; não responder não serve.

Isto é a peça que falta em toda a arquitetura entregue: L11 registra que "alinhamento vence
receita" é norma retórica sem mecanismo `[M]`. A exceção tipada é o mecanismo. E é a instanciação
operável de Δ(declarada, vivida) — a "deriva constitucional" de `VSM-IDENTITY-OS.md` §4.2 `[R]`
deixa de ser diagnóstico de consultor e vira um contador que a própria organização lê.

### 3.3 Memória de precedente para editais — a peça de maior valor imediato

Ataca a dor real e verificável: **retrabalho, prazo, aprovação.**

**Unidade de dado: a submissão** (e a não-submissão). Esquema mínimo:

```
edital        → órgão, linha, valor, prazo, exigências, contrapartida, território
decisão       → submeter / não submeter · quem · quando · com base em quê
proposta      → texto, orçamento previsto, parceiros, capacidades usadas
resultado     → aprovado / reprovado · parecer literal · nota
execução      → o que foi entregue, o que atrasou, custo real vs. previsto
prestação     → glosas, ressalvas, prazo de aprovação
lição         → correlação observada, nunca regra a priori
```

**As não-submissões são obrigatórias.** A recusa é a melhor evidência de S5 que existe `[R]`
`planos/01` §6 e é a fonte que hoje só existe na cabeça de alguém. Um sistema que registra só o
que foi submetido captura o que a OCCA fez, não o que ela é.

**Consulta, no momento em que um edital novo chega.** O sistema devolve, em minutos: os 3
precedentes mais próximos com resultado; os trechos de proposta reutilizáveis, com data e com o
resultado que tiveram; os parceiros que já entraram nesse tipo de edital; orçamento previsto ×
real das vezes anteriores; as glosas que aquele financiador específico aplicou; e o motivo pelo
qual algo parecido foi recusado.

**Por que é a primeira peça a construir:**
- É construível **só com a fonte 1 da tabela 3.3** `[R]` — propostas submetidas e resultados —
  que é atrito zero e já existe em pasta.
- Não exige diagnóstico organizacional, nem constituição, nem VSM, nem falar de identidade.
- Melhora sozinha: cada submissão nova vira precedente. É o único componente com retorno
  crescente sem trabalho adicional.
- Tem critério de pronto verificável: **uma submissão real preparada consultando o precedente,
  com o tempo gasto registrado e comparado ao de uma submissão anterior comparável.**

Pré-condição de existência: Q11. Se a OCCA tiver menos de ~15 submissões em 24 meses `[?]`, não
há massa para inferência — mas ainda há valor de recuperação, e o produto se posiciona como
"recuperar", não como "aprender". Dizer isso antes é honestidade; descobrir depois é fracasso.

### 3.4 Capacidades em vez de pessoas

**Como implementar** — protocolo em cinco passos, já escrito `[R]` `planos/01` §5 e aqui
condensado ao que muda o software:

1. Capacidade é **verbo institucional com objeto**: "montar prestação de contas para edital
   municipal", não "Financeiro"; "dizer não a um financiador sem perder a relação", não
   "liderança".
2. Extração **por artefato, não por entrevista**: 10-15 artefatos dos últimos 12 meses; para cada
   um, *quais capacidades foram necessárias para que isto existisse?* Evidência, não
   autopercepção.
3. Matriz capacidade × três números: `portadores` (quantos conseguem fazer sem supervisão),
   `demanda` (quantas vezes nos últimos 12 meses), `criticidade` (nada / atrasa / para).
4. Três achados saem sem interpretação: **ponto único de falha** (portadores=1, criticidade=para),
   **capacidade fantasma** (demanda>0, portadores=0), **capacidade ociosa**.
5. No grafo, capacidades são **nós**; nenhuma aresta toca uma pessoa nomeada. Onde alguém é
   insubstituível, o nó é a capacidade e a aresta é `depende de: 1 portador`.

**A regra de engenharia que faz isso ser real e não uma promessa:** `portadores` é um **contador,
não uma lista**. Se existir a lista de quem, ela vive fora do sistema, com quem já tem essa
responsabilidade, e nunca entra no grafo. E o A3 fica **proibido** de emitir padrão cujo sujeito
seja indivíduo nomeado `[R]` `VSM-IDENTITY-OS.md` §8.3.

**Por que também é decisão ética, em três movimentos:**
- Um mapa de pessoas é um dossiê produzido por quem tem poder sobre quem não tem, sem que o
  mapeado tenha pedido, negociado ou possa corrigir. Um mapa de capacidades é um mapa da
  **organização** — que é a entidade que contratou e pode responder por ele.
- Capacidade se ganha e se perde; descreve estado. Um registro sobre pessoa sobrevive à pessoa,
  viaja para decisões futuras de promoção e corte, e nunca é revisado: é a criação de um **score
  interno**, exatamente a linha que a tese do Identity OS proíbe cruzar — legibilidade, não
  pontuação `[R]`.
- E é consequencialista, o que torna o argumento decisivo mesmo para quem não se comove com os
  dois primeiros: **se a equipe suspeitar que o sistema alimenta perfil individual, as respostas
  honestas desaparecem — e o diagnóstico fica falso.** Mapear pessoas não é só antiético; produz
  um sistema que mente.

### 3.5 Onde o Identity OS entra de verdade — e por que é o argumento comercial mais forte

**O VSM é anatomia, não método de descoberta.** Beer descreve *que* uma organização viável tem um
S5. Ele não diz **como descobrir qual é o S5 de uma organização que nunca o escreveu** `[R]`
`VSM-IDENTITY-OS.md` §6.1. E o método ingênuo — perguntar — é estruturalmente insuficiente, por
duas literaturas independentes que chegam à mesma conclusão: Beer cria o S3\* porque *"relatórios
filtram a realidade — não por má fé, mas porque toda organização filtra informação"* `[M]`;
Argyris mostra que a theory-in-use é inacessível à introspecção, de modo que perguntar ao sujeito
o que ele acredita produz sistematicamente a resposta errada. **O autorrelato não serve, e a
solução dos dois é a mesma: um canal de observação que não passe pelo relato.**

Esse canal é o pipeline. Não por analogia — item a item:

| Agente | O que faz na descoberta da constituição | O que ele impede |
|---|---|---|
| **A1** | Plano de extração com foco **e recusa** declarados; para cada foco, qual achado incômodo ele poderia produzir | Captura do escopo por quem paga |
| **A2** | Unidades de sentido = decisão com consequência, recusa, exceção, mudança de posição, atrito recorrente — cada uma com ponteiro de origem; ≥1/3 de fonte não editada | Extrair a narrativa institucional e chamá-la de prática |
| **A3** | Padrões com **3 instâncias em 2 tipos de fonte**, contraexemplo procurado ativamente e escopo atribuído (institucional / de área / de pessoa) | Promover o hábito de uma pessoa poderosa a valor da instituição |
| **A4** | Grafo de arestas tipadas, incluindo `discorda_de` com origem por voz. O produto é o **mapa de desacordos**, não o mapa de valores | Fundir três vozes numa média que ninguém reconhece |
| **A5** | Validação com prazo, quorum, default para o silêncio, e discordância registrada como **achado**, não como ruído | Deadlock e captura — os dois modos de falha opostos |
| **A6** | Delta tipado: a organização pensava X e passou a pensar Y, com data e caso | Que o S5 mude sem que ninguém saiba que mudou |

**A inversão que isso produz** `[M]`: a OCCA pergunta "qual valor institucional este projeto
representa?" e recebe um formulário morto. O motor pergunta "o que vocês querem transformar?" e
**infere** o valor — a identidade aparece como consequência, não como campo preenchido.

**O enunciado comercial, e é o mais forte que Gabriel tem:**

> O VSM diz que sua organização precisa de uma constituição. Ele não diz qual é a sua. Nós
> descobrimos a sua a partir do que vocês já decidiram — com ponteiro para o documento, a data e
> a decisão que sustentam cada artigo.

Três razões pelas quais este é o argumento defensável, e não os outros:

1. **É o único pedaço da entrega que não é reproduzível lendo Beer.** O VSM está publicado desde
   os anos 1970 e qualquer consultor pode desenhar cinco camadas. O método de descoberta da
   constituição observada não está em livro nenhum — é o que Gabriel traz que Victor não tinha,
   e é literalmente por isso que o convite existiu.
2. **Nenhuma categoria de ferramenta do mercado faz isso.** ERP registra fato. BI mostra número.
   LLM resume documento. Nenhum dos três produz uma **regra de decisão com procedência auditável**
   nem o delta entre o que a organização diz e o que ela faz.
3. **É o que sustenta preço de licença em vez de preço de hora.** Um método reproduzível com
   perímetro descritível é licenciável; um relatório artesanal não é. A §2.5 depende desta seção:
   sem contribuição própria e nomeável, a estrutura de licenciador não tem o que licenciar.

Contribuição adicional, barata e de arquitetura pura: **reinserir A5 e A6 na lista dos 10 agentes
da OCCA.** A lista atual automatizou os agentes fáceis — os que produzem texto — e omitiu
exatamente os dois que produzem contenção `[M]`. É a versão institucional de "P6 escrito e não
operado" `[R]`, e custa uma linha de especificação.

### 3.6 O erro de classificação herdado — Jurídico, Financeiro e Comunicação não são S1

`[M]` O S1 do diagrama lista nove unidades: Projetos · Pessoas & Times · Financeiro ·
Comunicação · Educação · CRM & Parceiros · Eventos · Jurídico · Outros Processos.

**Em Beer, S1 é a unidade que produz a razão de existir da organização em contato com o próprio
ambiente** — e que, por isso, é ela mesma um sistema viável completo. O teste é uma pergunta:
*esta unidade tem ambiente externo próprio e poderia, em princípio, existir sozinha?*

| Unidade listada | Classificação correta | Justificativa |
|---|---|---|
| Projetos / programas em território | **S1** | Tem ambiente próprio (comunidade, poder público local, parceiros), entrega-fim, e passa no teste de recursão |
| Educação / formação | **S1** | Idem, se for entrega-fim e não serviço interno |
| Eventos | **S1 condicional** | S1 se for entrega-fim; S2/serviço se existir para apoiar projetos |
| **Financeiro** | **S3** (com componente de S2) | Aloca recurso, mede capacidade, impõe limite. É função reguladora do metassistema, não unidade operacional |
| **Jurídico** | **S3 / S3\*** | Conformidade e limite. Parte é auditoria: verificar se o executado corresponde ao contratado |
| **Comunicação** | **Depende, e a divisão é a correção**: comunicação **institucional** é S4/S5 (interface com ambiente, expressão de identidade); comunicação **de projeto** é serviço interno ao S1 e coordenação (S2) | Tratá-la como uma unidade só é o que produz o sintoma de "a comunicação não sabe o que priorizar" |
| **Pessoas & Times** | **S3** | Alocação de capacidade. Não é unidade nenhuma — e é o rótulo que empurra o sistema para o mapa de pessoas (§3.4) |
| **CRM & Parceiros** | **S4** com registro em Memória | Relação com financiador e parceiro é leitura de ambiente, não operação autônoma |

**Por que isto não é pedantismo de nomenclatura.** A classificação errada produz dois efeitos
mecânicos e observáveis:

1. **Uma função reguladora classificada como unidade autônoma recebe autonomia que não deve ter,
   e o freio fica sem dono.** Se Financeiro é S1, ele "opera"; ninguém está no papel de confrontar
   capacidade instalada com o que foi prometido.
2. **O S3 fica vazio** — e S3 vazio tem sintoma nomeado: dizer sim a mais do que se entrega, com
   o ajuste acontecendo por sobrecarga individual em vez de por decisão `[R]` `planos/01` §6.
   Isso é coerente com duas das oito tensões que a própria OCCA nomeou: "Sobrecarga" e "Fluxo de
   Caixa" `[M]`.

Ressalva de honestidade: uma função de suporte **pode** ser S1 de outra recursão — um jurídico
que venda assessoria para fora é S1 do sistema "escritório jurídico". Na OCCA `[?]` não há
evidência disso, e a classificação acima é a que vale até haver.

---

## 4. De instância a produto

G5 é o objetivo `[G]`. Esta seção diz o que precisa ser verdade para ele não virar consultoria
repetida com outro nome.

### 4.1 O que é genuinamente reusável × o que é sempre bespoke

| Reusável entre organizações | Sempre bespoke |
|---|---|
| O motor: 6 agentes, grafo, prompts, método | A constituição observada — por definição, é de quem é |
| O **esquema** da memória de precedente. Edital no Brasil é forma padronizada: órgão, linha, contrapartida, prestação de contas. É isto que faz um produto ser produto | O mapa de capacidades e os pontos únicos de falha |
| O **radar de editais**: a fonte é pública e compartilhada por todas as organizações do setor. O mesmo crawler serve N clientes e o custo marginal cai. **É o único componente com economia de escala real** | Territórios, parceiros, financiadores, história |
| Conectores para as fontes de fato comuns: Drive/Workspace, export de mensageria, calendário, e-mail, planilha | Integração com o sistema idiossincrático que aquele cliente usa |
| A biblioteca de glosas e exigências por financiador — acumula entre clientes e melhora com cada um | O A5: quem valida é questão política e é diferente em cada casa |

A coluna da esquerda tem uma propriedade que a da direita não tem: **acumula entre clientes.** O
radar e a biblioteca de glosas ficam melhores a cada organização que entra. Esse é o único
lugar do desenho onde existe efeito de rede — e por isso é ali que o produto está.

### 4.2 O risco do "produto" com três meses de implantação artesanal

A Rodada 01 organizacional custa **89-126 horas em 6-7 semanas** `[R]` `planos/01` §10.2. Se
cada cliente exigir isso, a economia é de consultoria: receita linear com horas, margem de
serviço, e o "produto" é o material de venda. Não é fraude — é um modelo diferente, com valuation
diferente, e precisa ser chamado pelo nome.

**Métrica verificável, e é a única que decide a questão:** a proporção de horas **não
reutilizadas** tem que cair do cliente 1 para o 2, e do 2 para o 3. Se no segundo cliente mais de
40% das horas repetirem trabalho que o primeiro já pagou, sem reaproveitamento de artefato, não
há produto — há uma metodologia. Nesse caso a resposta correta não é insistir: é **precificar e
vender como consultoria de alto valor**, que é um bom negócio, e parar de chamar de produto.

Regra de construção que evita o desfecho: **toda implantação converte pelo menos um pedaço do
trabalho artesanal em componente.** Se uma implantação termina sem nenhum componente novo, ela
foi um projeto de serviço, e isso entra no registro.

### 4.3 O menor pedaço vendável

> **O radar de editais com memória de precedente.**

É o análogo institucional exato do módulo de oportunidades da Massa Hub `[R]`, e pelas mesmas
razões estruturais:

- **Fonte pública e compartilhada** → custo marginal decrescente por cliente.
- **Dor com prazo e dinheiro atrelados** → o comprador sabe quanto perde: um edital perdido tem
  valor em reais e data.
- **Não exige diagnóstico organizacional para começar** → vende sem VSM, sem constituição, sem
  falar de identidade. Nenhuma venda deveria começar pela palavra "identidade".
- **Melhora com o uso** → cada submissão vira precedente, sem trabalho adicional.
- **A OCCA é o melhor primeiro usuário possível**, porque vive de editais `[M]` — o caso de
  validação e o cliente coincidem.

E tem a propriedade que mais importa para um fundador solo: é vendável **antes** de o resto
existir, e o resto (constituição observada, radar S4 completo, mapa de capacidades) é upsell
sobre uma relação já paga, não uma promessa numa proposta.

### 4.4 Quem é o comprador e que dor ele já paga hoje

**Comprador primário `[INF]`:** o dirigente ou a coordenação de captação — quem responde pela
receita da organização. Não o coordenador de projeto: quem sente a dor no caixa é quem assina o
cheque.

**Dores que já são pagas hoje** `[INF]`, e é isso que torna a venda possível: consultoria de
elaboração de projeto (por fee ou percentual sobre o captado); assessoria contábil e de prestação
de contas; assinaturas de boletins e plataformas de editais. A dor concreta em três formas:
perder edital por prazo; reescrever do zero uma proposta que já existia; tomar glosa em prestação
de contas.

**Comprador secundário, e é o caminho de distribuição `[INF]`:** o financiador — instituto,
fundação, empresa com lei de incentivo — que quer que as organizações apoiadas prestem contas
melhor e com menos atrito. Compra em volume e distribui para a carteira. Exige que o produto seja
legível **para ele**, não só para a organização.

**Marca de honestidade:** os dois parágrafos acima são `[INF]`, não pesquisa. A verificação não é
um estudo — são cinco conversas de trinta minutos com organizações que não a OCCA, perguntando
o que já pagam e quanto. Enquanto isso não for feito, o comprador é hipótese, e o produto está
sendo desenhado para um comprador imaginado.

---

## 5. Riscos, e o guardrail de cada um

Guardrail sem gatilho observável é declaração de intenção `[R]`. Cada item abaixo tem os dois.

### 5.1 Expropriação silenciosa do motor
- **Como acontece:** por omissão. Entregas se acumulam, o valor sobe, ninguém escreve titularidade, e depois da validação a estrutura é decidida pelos fatos, a favor de quem detém o cliente `[R]` §9.4.
- **Guardrail:** nenhuma entrega nova de arquitetura ou de código **a partir de 2026-08-05** sem a estrutura escrita e aceita (§2.6, mínimos). A data de 2026-08-11 é **prazo de resposta de Victor** (item 1), nunca início da proibição — a redação anterior dizia "depois de 11/08" e criava por implicação uma janela livre justamente na semana em que uma entrega é mais provável, contradizendo `planos/02` §2.4, `AUDITORIA` §9.5 e o cabeçalho de `planos/01`. Toda entrega já feita e toda entrega futura recebem uma linha datada no registro da §6.
- **Verificável por terceiro:** existe mensagem ou documento com aceite datado, anterior à data da entrega seguinte, colado neste arquivo. Se a data da entrega for anterior à do aceite, o guardrail falhou — e isso é legível no arquivo.

### 5.2 O sistema virar vigilância de funcionário
- **Como acontece:** o acesso a mensageria, calendário e transcrição é concedido para diagnóstico e produz, como subproduto, um registro de comportamento individual. Depois alguém pergunta "quem não respondeu?".
- **Guardrail:** nomes nunca em artefato entregue; `portadores` é contador e não lista; agregação com n≥3; escopo temporal fechado nos exports, com destruição do bruto ao fim da rodada; cláusula contratual proibindo uso do material para decisão de pessoal.
- **Gatilho verificável:** **um** pedido de informação individualizada, de qualquer origem, suspende a coleta e vira registro escrito. **Dois** encerram o engajamento. Dito antes de começar, por escrito.

### 5.3 O A5 organizacional virar instrumento de confirmação da liderança (T10)
- **Como acontece:** validador = quem paga. O motor produz o retrato que a liderança reconhece, com aparência de rigor — e o rigor torna o retrato mais difícil de contestar. É pior do que não ter diagnóstico `[R]` `planos/01` §8.1.
- **Guardrail:** três câmaras (liderança / time / externo), prazo de 10 dias úteis, default "não validado" para o silêncio, discordância publicada com o nome da câmara, direito de resposta do time de até 5 linhas inalteráveis, e **o consultor não vota**.
- **Verificável:** o documento final contém pelo menos **um item marcado "contestado"**. Zero itens contestados não significa consenso — significa que o instrumento falhou, e o entregável é rebaixado de "diagnóstico validado" para "diagnóstico proposto" no próprio cabeçalho.

### 5.4 Dependência de cliente único
- **Como acontece:** todo o valor construído fica acoplado a uma instância, e o motor deixa de ser separável do cliente. A partir daí, sair custa recomeçar.
- **Guardrail:** licença **não exclusiva** por escrito (§2.6, mínimo 2) e o motor mantido em repositório próprio, sem nenhum dado da OCCA.
- **Verificável:** **teste de portabilidade** — o mesmo pipeline, com os mesmos prompts, roda sobre um corpus que não é da OCCA (o pessoal serve) e produz saída. Executado uma vez, com a saída anexada. Se não rodar, o motor já é da instância, independentemente do que o contrato diga.

### 5.5 Capturar a identidade declarada e chamá-la de real
- **Como acontece:** o corpus vem de atas, relatórios e do documento de valores — todos já filtrados. O pipeline extrai padrões consistentes, e eles são os padrões da narrativa. O resultado é coerente, lisonjeiro e falso.
- **Guardrail:** regra 2/3 de proveniência (≥1/3 de fonte não editada); valores extraídos **só de trade-offs**, nunca de declaração; teste da recusa antecipada; 3 pares relatório × dado bruto (S3\*).
- **Gatilho verificável:** se a rodada terminar com **zero contradições ativas**, o entregável muda de título para *"levantamento de identidade declarada"* e o consultor registra que a coleta falhou. Uma organização sem contradição ativa não existe; o que não existe é o instrumento que as detecta.

### 5.6 Colisão com o Massa Hub — horas de um fundador solo
- **Como acontece:** o engajamento tem contraparte, relógio e cobrança; o Massa Hub não tem ninguém cobrando. O que tem dono externo sempre vence o que tem dono interno, e o track prioritário morre por atrito e não por decisão.
- **Guardrail:** teto de horas declarado **antes** de assinar (≤30% das horas semanais registradas `[R]` `planos/02` §8.4); contagem diária por veículo em `ESTADO.md`; um cliente institucional por vez.
- **Gatilho verificável:** duas semanas consecutivas acima do teto ⇒ **a próxima entrega da OCCA é adiada por escrito** — nunca a do Massa Hub. A assimetria é deliberada e precisa estar dita antes, porque no momento da colisão ela não será tomada.

### 5.7 O risco que não estava na lista e é o mais provável: big bang arquitetural
- **Como acontece:** G4 descreve um sistema grande — memória de negócio, tendências, redirecionamento de rotas, análise cruzada de risco. A tentação é construir o desenho inteiro, e o material já contém o antídoto: *"Construiria primeiro algo extremamente simples. Quase decepcionantemente simples"* `[M]`.
- **Guardrail:** a primeira entrega em software é **uma** peça — a memória de precedente (§3.3) — e nada mais.
- **Verificável:** a primeira entrega tem um único critério de pronto, e ele é de uso real, não de funcionalidade: uma submissão preparada com o precedente, com tempo registrado.

### 5.8 Propriedade intelectual amarrada a financiador (Q3)
- **Como acontece:** o desenvolvimento é custeado por edital ou convênio cuja cláusula-padrão transfere titularidade do que for produzido ao financiador. Nenhum acordo entre Gabriel e a OCCA sobrevive a isso.
- **Guardrail:** ler o instrumento antes de assinar qualquer coisa.
- **Verificável:** a cláusula foi lida e está **citada por número** neste arquivo, ou está registrado que não há recurso de terceiro envolvido.

---

## 6. Sequência

Nenhum item contém "explorar", "estudar", "aprofundar", "mapear" ou "avaliar". Todo item tem
artefato e estado binário verificável por terceiro.

### 6.1 Duas semanas — até 2026-08-19

| # | Entregável | Critério de pronto (binário) |
|---|---|---|
| 1 | **Estrutura de propriedade aceita por escrito**, com os três mínimos de §2.6. Prazo interno: **2026-08-11** | Existe mensagem ou documento de Victor com aceite explícito, datado, colado na §8 deste arquivo. "Ainda não respondeu" em 11/08 conta como **não** e dispara o guardrail 5.1 |
| 2 | **Zero entregas novas de arquitetura antes do item 1** | O registro de entregas da §8 não ganha linha com data posterior a 05/08 e anterior à do aceite |
| 3 | **Q1–Q11 enviadas numa única mensagem e respondidas por escrito** | As 11 respostas coladas na §8, ou marcadas SEM RESPOSTA com data. Zero perguntas sem uma das duas marcas |
| 4 | **Teste discriminante do S4 executado**: 5 pessoas respondem "como a OCCA ficou sabendo do último edital submetido?" | 5 respostas registradas + conclusão escrita: **monopessoal** ou **acidental**. Sem conclusão, não conta |
| 5 | **Teste da recusa antecipada**: 5 oportunidades fictícias plausíveis, apresentadas a liderança e a time **separadamente** | Tabela com 10 respostas e a taxa de concordância calculada |
| 6 | **Inventário de submissões dos últimos 24 meses** | Tabela com N linhas; campos órgão, valor, data, resultado preenchidos em 100% das linhas. Responde Q11 |
| 7 | **Rodada 01 pessoal fechada** (item 1 do horizonte 1 de `planos/02`, devido em 11/08) `[R]` | 4 vereditos no arquivo da rodada. Não é item da OCCA, mas bloqueia: PC1 de `planos/01` |

### 6.2 Noventa dias — até 2026-11-03

Nenhum item inicia antes de 1, 3 e 4 estarem concluídos.

| # | Entregável | Critério de pronto (binário) |
|---|---|---|
| 8 | **Memória de precedente v1**, sobre 24 meses de submissões | Uma submissão real preparada consultando o precedente, com tempo registrado e comparado ao de uma submissão anterior comparável. Sem a comparação, não está pronto |
| 9 | **Constituição observada v1**: no máximo 12 artigos, cada um com ≥3 instâncias e ponteiro de origem | Arquivo com ≤12 artigos, 100% com fonte citada; ata das câmaras com **≥1 item contestado** |
| 10 | **Radar S4 v1**, na forma que o item 4 determinar | Um edital real chegou pelo radar, foi classificado, e a classificação foi confrontada com o desfecho da decisão. Registrado com data |
| 11 | **Matriz de capacidades**, sem nomes | N capacidades com portadores/demanda/criticidade; lista de pontos únicos de falha; **uma** capacidade com segundo portador iniciado, com data |
| 12 | **Erro de classificação corrigido no desenho vigente na OCCA** (§3.6) | A especificação/diagrama vigente não lista Jurídico, Financeiro, Comunicação e Pessoas & Times como unidades de S1. Versão datada |
| 13 | **Teste de portabilidade do motor** (guardrail 5.4) | Saída gerada a partir de um corpus não-OCCA, com os mesmos prompts, anexada |
| 14 | **Mecanismo de exceção constitucional em uso** | ≥1 exceção registrada com artigo, autorizador e motivo. Se não houver nenhuma em 90 dias, registrar: ou a Constituição está vazia demais, ou o mecanismo não está ligado |
| 15 | **Decisão sobre continuidade registrada em `ESTADO.md`** | Uma de duas linhas: contrato assinado com escopo, valor, prazo e acesso a dados; ou OCCA marcada ARQUIVADA-ATÉ-NOVO-FATO. **"Em conversa" não é estado permitido** `[R]` |

### 6.3 Depois — só com 1, 8, 9 e 10 concluídos

| # | Entregável | Critério de pronto |
|---|---|---|
| 16 | **Primeira sublicença**: o sistema é disponibilizado a um terceiro pela OCCA | Registro de pagamento de royalty ou de mínimo garantido. Sem pagamento, não houve sublicença — houve cessão |
| 17 | **Cliente 2, com a métrica de bespoke** (§4.2) | Duas contagens de horas comparadas; proporção de horas não reutilizadas **menor** que a do cliente 1 |
| 18 | **A6 institucional**: primeiro delta registrado | ≥1 registro "a OCCA pensava X e passou a pensar Y", com data e caso concreto |
| 19 | **Revisão constitucional disparada por acumulação** | ≥1 artigo revisado por três exceções em 12 meses, com a resposta binária do órgão competente registrada |

---

## 7. O que este documento não decide

- **Não decide se há dinheiro.** B2 continua aberto `[R]`. Nada aqui declara o gate (b) atingido,
  e nada aqui autoriza construir o pipeline automatizado.
- **Não decide a estrutura.** Recomenda (§2.5). Quem decide é Gabriel, e a decisão é bilateral —
  Victor é contraparte, não destinatário.
- **Não ratifica nada da Rodada 01.** P1–P6, H1–H3, T7 e T8 continuam candidatos, não estado-base.
  O A5 pessoal segue aberto desde 2026-06-15 `[R]`.
- **Não responde a pergunta 2 do A5** — qual veículo recebe a primeira instalação do motor. Um
  engajamento com contraparte não é, por si, a resposta a uma pergunta de constituição.
- **Não afirma nada sobre a operação real da OCCA.** Tudo aqui sobre a organização é `[M]` sobre
  um documento de requisitos ou `[INF]`. A §1.4 é longa de propósito: é o tamanho real da nossa
  ignorância, e reduzi-la custa uma conversa, não uma análise.
- **Não substitui contrato.** A frase de §2.4 é rascunho para advogado, e a cláusula de
  não-cessão ainda precisa ser escrita por quem sabe escrevê-la.

---

## 8. Registro — a preencher

Esta seção existe para ser preenchida com fatos, e é o que `planos/02` §6.1 item 3 exige que
viva neste arquivo `[R]`. Enquanto estiver vazia, nada da §6 aconteceu.

**Entregas feitas** (data · o que foi entregue · houve estrutura escrita antes? S/N)

| Data | Entrega | Estrutura escrita antes |
|---|---|---|
| ~jul/2026 | Arquitetura "Sistema Cognitivo Institucional" + "Sistema Navegável" + diagrama-mãe `[G]` | **NÃO** |

**Respostas de Victor** (colar literal, com data)

> *(vazio)*

**Estrutura acordada**

> *(vazio — enquanto esta linha estiver vazia, o guardrail 5.1 está ativo)*
