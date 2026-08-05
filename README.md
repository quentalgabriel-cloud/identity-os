# identity-os

Repositório próprio do **Identity OS** (higiene definida no doc 05 do corpus:
"Identity OS vai para repo próprio, branch fora da main").

O Identity OS é um pipeline de seis agentes que transforma o contexto acumulado de
uma pessoa ou negócio num **mapa operacional**: padrões de decisão, valores,
heurísticas, contradições e evolução no tempo. Hoje roda **manualmente** (modo
dogfooding) — não em construção automatizada (gate de reativação não atingido).

## Hierarquia de autoridade

A rodada de julho/2026 produziu cinco documentos em paralelo, e a auditoria constatou
que o repositório ficou sem resposta única para *"o que estou autorizado a fazer amanhã"*.
Esta é a resposta, e ela vence em caso de conflito:

1. **[`planos/02-motor-veiculos-e-gates.md`](./planos/02-motor-veiculos-e-gates.md)** —
   governa **alocação e autorização**. Se outro arquivo autoriza algo que este proíbe,
   este vence.
2. **[`AUDITORIA-2026-07.md`](./AUDITORIA-2026-07.md)** — governa a **correção** dos
   demais. Nenhuma ação nova; só poda e subordinação.
3. Todo o resto é **especificação**, não autorização. Ler para decidir, não para executar.

**Gate de reativação (doc 05): NÃO atingido.** Nada neste repositório autoriza construir
o pipeline automatizado.

> **Correção de proveniência — 2026-07-29.** O diagnóstico de "nona reancoragem conceitual"
> que atravessava estes documentos **foi revogado**. Ele supunha que o VSM era uma tese que
> Gabriel adotou sozinho; na verdade veio de **Victor, da OCCA**, como diretriz de um projeto
> para o qual Gabriel foi convidado a desenhar a arquitetura. Não é expansão empurrada de
> dentro, é demanda puxando de fora. Ver `AUDITORIA-2026-07.md` §9.
>
> A pergunta em aberto deixou de ser *"isto é distração?"* e passou a ser **"de quem é o
> motor?"** — o sistema será validado na OCCA e vendido como produto/serviço da OCCA, e a
> estrutura (prestação, sociedade ou licença) ainda não foi escolhida. Ver `planos/02` §2.4.
>
> **O que a correção NÃO revoga:** o padrão-meta *"expande a tese mais rápido do que executa"*
> continua vigente — foi confirmado em junho, antes de a OCCA aparecer no material. O que caiu
> foi a atribuição do episódio VSM a esse padrão, não o padrão. Ver `ESTADO.md` §6.

## Conteúdo

- **[`PARECER-2026-06.md`](./PARECER-2026-06.md)** — parecer consolidado de
  junho/2026: análise de todo o material de contexto, extração de repos/insights
  úteis, refinamentos de tese, e recomendação de convergência. Ponto-no-tempo,
  superável em rodadas futuras.
- **[`rodadas/`](./rodadas/)** — registros das rodadas manuais do Identity OS
  (dogfooding). Ver `rodadas/2026-06-15-rodada-01.md` (Rodada 01 — **pausada na
  validação humana desde 15/06**. Fechá-la é a próxima ação do repositório).
- **[`VSM-IDENTITY-OS.md`](./VSM-IDENTITY-OS.md)** — extensão organizacional: cruza o
  motor com o Viable System Model de Beer. Testa a tese *"Identity OS é o S5 de um
  sistema viável"* e a **refuta** na forma forte — é homologia estrutural, não isomorfismo.
- **[`planos/`](./planos/)** — 01: protocolo de diagnóstico organizacional
  (**executável desde 29/07**; o bloqueante remanescente é a estrutura de propriedade,
  ver `planos/02` §2.4). 02: veículos, gates e horizontes de execução.
- **[`veiculos/occa.md`](./veiculos/occa.md)** — o veículo OCCA: o engajamento, a estrutura
  de propriedade do motor, o que o sistema precisa ser, e o caminho de instância a produto.
- **[`ESTADO.md`](./ESTADO.md)** — o livro-razão. Uma decisão só existe se estiver lá, com
  data, dono e veículo. A tabela nasce vazia, e isso é o dado mais importante do repo.
- **[`prompts/`](./prompts/)** — 00: método para fazer modelo pequeno operar com rigor de
  modelo grande. 01: os 26 prompts. **Especificação pré-gate, não fila de execução.**
- **[`AUDITORIA-2026-07.md`](./AUDITORIA-2026-07.md)** — banca adversarial sobre os cinco
  artefatos acima: 38 achados, e uma cláusula de deleção com data (27/08) que se aplica
  também a ela mesma.

## Princípio de higiene (anti-padrão 3)

Toda nova entrada exige justificativa de utilidade. Se não vai ser consultado para
decidir, não entra.
