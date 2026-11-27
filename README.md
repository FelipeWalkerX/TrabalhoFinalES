# Trabalho Final - Engenharia de Software

## Integrantes
- Allan Felipe da Silva - 2269333
- Pedro Henrique dos Santos - 2368030
- Gabriel Oliveira de Jesus - 2614090
## Sprint 1 - Definição da Proposta

### Descrição do sistema
O Garage Burger tem várias TVs que passam clipes de música, futebol e NBA, mas hoje não existe nenhum critério para escolher o que vai passar em cada uma, e a caixinha de sugestões vive cheia de reclamação de cliente que não curtiu o que estava passando no momento. A nossa ideia é ajudar o gerente a decidir o que colocar nas TVs com base no que os clientes realmente querem ver. Para isso, os clientes respondem um formulário rápido pelo QR code das mesas, dizendo o que estava passando, se gostaram e o que gostariam de ver. As respostas são exportadas em um CSV, que é a entrada do sistema. O sistema confere os dados, separa as respostas por dia e horário e calcula a aceitação de cada tipo de conteúdo. No final, gera um relatório com o que agradou e o que não agradou em cada horário e uma sugestão de programação para as TVs.

### Pesquisa que justifica o sistema
**Referência:** MALCMAN, M.; AZAR, O. H.; SHAVIT, T.; ROSENBOIM, M. How does background music affect dining duration, tips and bill amounts in restaurants? A field experiment. *Behavioral Sciences*, v. 14, n. 12, art. 1188, 2024. DOI: 10.3390/bs14121188.

**Resumo:**

O estudo em questão foi feito em um restaurante italiano em Tel Aviv, em Israel. Os pesquisadores acompanharam 282 mesas, de uma ou duas pessoas, sem que os clientes soubessem, e compararam três situações: música lenta, música rápida e a playlist normal da casa. Com música lenta, o pessoal ficou em média 80 minutos no restaurante, enquanto com música rápida ficou só 57, ou seja, quase 40% a mais de tempo. Com música rápida, as gorjetas foram um pouco maiores do que com a playlist normal, e o valor da conta não mudou em nenhum dos casos.

O que a gente tira disso é que o que está tocando no ambiente muda o comportamento do cliente, mesmo quando ele nem está prestando atenção. No Garage Burger acontece algo parecido: as TVs passam clipes, futebol e NBA sem nenhum critério, e a caixinha de sugestões mostra que muita gente não curte o que está passando, principalmente certos estilos de música e esportes que quase ninguém acompanha aqui, como NFL e a liga americana de beisebol.

Se o conteúdo interfere no tempo que o cliente fica e na experiência dele, escolher a programação no “achismo” pode fazer o restaurante perder cliente. Por isso a ideia do nosso sistema é pegar as respostas do formulário que os clientes preenchem pelo QR code e mostrar o que agrada e o que não agrada em cada dia e horário, para o gerente montar a programação das TVs com base no que o público realmente quer.

## Sprint 2 - Histórias de usuário e testes

As cinco histórias, os critérios de aceitação e a ligação de cada critério com o seu teste estão em [`Documentos/Sprint_2.md`](Documentos/Sprint_2.md).

| Arquivo | O que tem |
| --- | --- |
| `garage.py` | Estruturas de dados e as cinco funções do sistema |
| `testesGarage.py` | 20 testes, um para cada critério de aceitação |
| `Documentos/Sprint_2.md` | Histórias, critérios e tabela critério x teste |

Para rodar os testes (Python 3.10 ou mais novo, sem instalar nada):

```bash
python -m unittest -v testesGarage
```

Na Sprint 2 os testes falhavam de propósito, porque as funções só foram implementadas na Sprint 3.


## Sprint 3 - Arquitetura e desenvolvimento

As cinco histórias da Sprint 2 foram implementadas no `garage.py` e os 20 testes do `testesGarage.py` passam sem nenhuma alteração. O sistema também pode ser usado pelo terminal. Os componentes, as responsabilidades e as decisões de implementação estão em [`Documentos/Sprint_3.md`](Documentos/Sprint_3.md).

### Arquitetura

```mermaid
flowchart LR
    CSV[("CSV do formulário")] --> IMP["Importação<br/>HU01"]
    IMP --> FIL["Filtro<br/>HU02"]
    FIL --> IND["Indicadores<br/>HU03"]
    IND --> REC["Recomendação<br/>HU04"]
    IND --> EXP["Exportação<br/>HU05"]
    REC --> EXP
    EXP --> OUT[("relatorio.json<br/>ranking.csv")]
```

Cada componente recebe o resultado do anterior como parâmetro e devolve um objeto novo, sem ler nem escrever nada dos outros. Por isso cada parte pode ser testada separada.

### Como executar

Testes (Python 3.10 ou mais novo, sem instalar nada):

```bash
python -m unittest -v testesGarage
```

Demonstração pelo terminal:

```bash
python garage.py dados/exemplo_avaliacoes_simuladas.csv --saida relatorio
```

Para ver todas as opções: `python garage.py --help`.

## Sprint 4 - Refatoração e padrões de projeto

O `garage.py` foi refatorado em quatro passos, um commit por passo, e os 20 testes da Sprint 2 continuaram passando sem alteração. Aplicamos três padrões de projeto:

| Padrão | Classes | Para quê |
| --- | --- | --- |
| Strategy | `CriterioRanking`, `PorAceitacao`, `PorNotaMedia` | Trocar o critério do ranking sem mexer no `gerar_recomendacao` |
| Adapter | `FonteAvaliacoes`, `FormularioCSV`, `PesquisaGarageAdapter` | Usar a pesquisa que o Garage já faz, junto com a programação em blocos |
| Facade | `AnalisadorProgramacao` | Rodar o fluxo inteiro com uma chamada só |

As justificativas, os diagramas de classes de cada padrão e as evidências da refatoração estão em [`Documentos/Sprint_4.md`](Documentos/Sprint_4.md).

```bash
python -m unittest -v testesGarage
python garage.py dados/exemplo_pesquisa_garage.csv --programacao dados/exemplo_programacao_blocos.csv --minimo 3
python garage.py dados/exemplo_pesquisa_garage.csv --programacao dados/exemplo_programacao_blocos.csv --minimo 3 --criterio media
```
