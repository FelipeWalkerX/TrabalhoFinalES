# Sprint 4 - Refatoração e padrões de projeto

**Projeto:** Analisador da programação das TVs do Garage Burger
**Integrantes:** Allan Felipe da Silva, Pedro Henrique dos Santos e Gabriel Oliveira de Jesus

Nesta sprint a gente refatorou o `garage.py` da Sprint 3 em vez de reescrever. A refatoração foi feita em quatro passos, cada um num commit separado, e em todos eles os 20 testes da Sprint 2 continuaram passando **sem nenhuma alteração**. Os testes novos só foram acrescentados no fim do `testesGarage.py`, para as partes novas.

Aplicamos três padrões de projeto: **Strategy**, **Adapter** e **Facade**.

## 1. Evidências da refatoração

### Passo a passo

| Passo | O que mudou | Testes |
| --- | --- | --- |
| 1. Extrair funções | Partes grandes de três funções viraram funções auxiliares: `_validar_filtros` (saiu do `filtrar_avaliacoes`), `_resumir_conteudo` (saiu do `calcular_indicadores`) e `_montar_relatorio` (saiu do `exportar_relatorio`). O comportamento não mudou. | 20 de 20 passando, nenhum teste novo |
| 2. Strategy | A regra de ordenação do ranking saiu de dentro do `gerar_recomendacao` e virou as classes `CriterioRanking`, `PorAceitacao` e `PorNotaMedia`. | 20 originais + 2 novos = 22 passando |
| 3. Adapter | A leitura dos dados passou a ser feita por uma `FonteAvaliacoes`. O CSV do formulário virou a `FormularioCSV`, e foi criada a `PesquisaGarageAdapter`, que lê a pesquisa que o Garage já faz. | 20 originais + 6 novos = 26 passando |
| 4. Facade | O fluxo inteiro (carregar, filtrar, calcular, recomendar e exportar), que estava espalhado no `main()`, virou a classe `AnalisadorProgramacao`. | 20 originais + 8 novos = 28 passando |

Os commits de cada passo estão no histórico do repositório. Em todos eles, `python -m unittest -v testesGarage` termina com `OK`.

### Antes e depois

**Ranking (passo 2).** Antes, a regra estava presa numa função dentro do `gerar_recomendacao`:

```python
# Antes (Sprint 3)
def criterio_ordem(resumo):
    votos = indicadores.preferencias.get(resumo.conteudo, 0)
    return (-resumo.taxa_aceitacao, -votos, resumo.conteudo)

ranking = sorted(elegiveis, key=criterio_ordem)
```

Depois, a regra vem de fora, e dá para trocar sem mexer na função:

```python
# Depois (Sprint 4)
if criterio is None:
    criterio = PorAceitacao()
ranking = sorted(elegiveis, key=lambda resumo: criterio.chave(resumo, indicadores.preferencias))
```

**Terminal (passo 4).** Antes, o `main()` tinha 62 linhas e chamava cada uma das cinco funções na mão, além de imprimir tudo. Depois, ele tem 39 linhas: escolhe a fonte e o critério, chama a fachada e passa o resultado para o `_mostrar_resultado`, que só imprime.

```python
# Depois (Sprint 4)
analisador = AnalisadorProgramacao(fonte, criterio=criterio, min_avaliacoes=args.minimo)
resultado = analisador.analisar(dia_semana=args.dia, hora_inicio=args.hora_inicio, ...)
_mostrar_resultado(resultado, args, criterio)
```

As cinco funções da Sprint 3 (`importar_avaliacoes`, `filtrar_avaliacoes`, `calcular_indicadores`, `gerar_recomendacao` e `exportar_relatorio`) continuam existindo com o mesmo nome e os mesmos parâmetros. Por isso os testes antigos não precisaram mudar.

## 2. Padrão Strategy

**Problema.** A regra do ranking (maior aceitação, depois mais preferências, depois nome) estava escrita dentro do `gerar_recomendacao`. Para ordenar de outro jeito, por exemplo pela nota média, seria preciso mexer na função e arriscar quebrar o que já funcionava.

**Solução.** Cada forma de ordenar virou uma classe com o mesmo método `chave()`. O `gerar_recomendacao` recebe a estratégia como parâmetro e só usa a `chave()` dela, sem saber qual é.

**Por que esse padrão.** É exatamente o caso em que um algoritmo tem variações intercambiáveis. O gerente pode querer olhar o ranking por aceitação num dia e por nota média em outro. Para criar um critério novo, basta uma classe nova, sem alterar o `gerar_recomendacao`. E, sem informar nada, continua valendo a `PorAceitacao`, que é a regra das histórias da Sprint 2.

```mermaid
classDiagram
    class CriterioRanking {
        <<interface>>
        +nome: str
        +chave(resumo, preferencias)
    }
    class PorAceitacao {
        +nome = aceitação
        +chave(resumo, preferencias)
    }
    class PorNotaMedia {
        +nome = nota média
        +chave(resumo, preferencias)
    }
    class gerar_recomendacao {
        <<função>>
        +gerar_recomendacao(indicadores, min_avaliacoes, criterio) Recomendacao
    }
    class ResumoConteudo {
        +conteudo: str
        +qtd_avaliacoes: int
        +nota_media: float
        +taxa_aceitacao: float
    }
    CriterioRanking <|-- PorAceitacao
    CriterioRanking <|-- PorNotaMedia
    gerar_recomendacao --> CriterioRanking : usa a chave()
    CriterioRanking ..> ResumoConteudo : compara
```

Imagem do diagrama: `Documentos/diagramas/strategy.png`.

**No terminal:** a opção `--criterio` escolhe a estratégia (`aceitacao`, o padrão, ou `media`).

## 3. Padrão Adapter

**Problema.** O sistema só entendia o CSV do formulário do QR code, com as sete colunas da Sprint 2. Mas o Garage já faz uma pesquisa de satisfação, com a nota da música, a mesa e a data, só que num formato diferente e sem dizer o que estava tocando. Pedir um segundo questionário ao cliente não faz sentido.

**Solução.** Criamos a interface `FonteAvaliacoes`, com o método `carregar()`, que é o que o resto do sistema espera. O CSV antigo virou a `FormularioCSV`. A `PesquisaGarageAdapter` lê a pesquisa do Garage e a programação em blocos (um arquivo dizendo o que tocou em cada horário) e converte cada resposta numa `Avaliacao`: a nota da música de quem respondeu dentro de um bloco vira a avaliação do conteúdo daquele bloco.

**Por que esse padrão.** É o caso clássico de duas interfaces incompatíveis: os dados que já existem de um lado, e o formato que o sistema espera do outro. O Adapter faz a conversão sem mudar nada no filtro, nos indicadores, na recomendação ou na exportação. Respostas sem nota ou fora de algum bloco viram erros por linha, igual ao que a HU01 já fazia.

```mermaid
classDiagram
    class FonteAvaliacoes {
        <<interface>>
        +carregar() ResultadoImportacao
    }
    class FormularioCSV {
        +caminho
        +carregar() ResultadoImportacao
    }
    class PesquisaGarageAdapter {
        +caminho_pesquisa
        +caminho_programacao
        +carregar() ResultadoImportacao
        -_converter_linha(linha, numero_linha, blocos)
    }
    class BlocoProgramacao {
        +inicio: datetime
        +fim: datetime
        +tv_id: str
        +conteudo: str
    }
    class ResultadoImportacao {
        +avaliacoes: list~Avaliacao~
        +erros: list~ErroImportacao~
    }
    class importar_avaliacoes {
        <<função>>
    }
    class ler_programacao {
        <<função>>
    }
    FonteAvaliacoes <|-- FormularioCSV
    FonteAvaliacoes <|-- PesquisaGarageAdapter
    FormularioCSV --> importar_avaliacoes : usa
    PesquisaGarageAdapter --> ler_programacao : usa
    ler_programacao ..> BlocoProgramacao : cria
    FonteAvaliacoes ..> ResultadoImportacao : devolve
```

Imagem do diagrama: `Documentos/diagramas/adapter.png`.

**No terminal:** com `--programacao`, o arquivo principal é lido como a pesquisa do Garage:

```bash
python garage.py dados/exemplo_pesquisa_garage.csv --programacao dados/exemplo_programacao_blocos.csv --minimo 3
```

**Para usar com a pesquisa real:** abrir a planilha da pesquisa no Excel, salvar como "CSV UTF-8 (delimitado por vírgulas)" com separador `;`, e preencher a programação em blocos (`inicio;fim;tv_id;conteudo`) com o que de fato tocou em cada horário. Os dois arquivos de exemplo em `dados/` foram **inventados** para a demonstração e não são resultados do restaurante.

## 4. Padrão Facade

**Problema.** Para rodar uma análise, quem usava o sistema precisava chamar cinco funções na ordem certa e passar o resultado de uma para a outra. Esse trabalho estava todo dentro do `main()`, misturado com os `print`.

**Solução.** A classe `AnalisadorProgramacao` recebe a fonte, o critério e o mínimo de avaliações, e oferece só dois métodos: `analisar()`, que roda o fluxo inteiro e devolve um `ResultadoAnalise`, e `exportar()`, que grava o JSON e o CSV.

**Por que esse padrão.** O sistema tem vários componentes que precisam ser chamados juntos e sempre na mesma ordem. A fachada esconde essa sequência atrás de uma interface simples. O `main()` ficou só com o que é do terminal (ler os argumentos e imprimir), e o mesmo fluxo pode ser reaproveitado por outra interface no futuro sem copiar código. Os testes da fachada conferem que o resultado é igual ao de chamar as funções uma a uma.

```mermaid
classDiagram
    class AnalisadorProgramacao {
        +fonte: FonteAvaliacoes
        +criterio: CriterioRanking
        +min_avaliacoes: int
        +analisar(filtros) ResultadoAnalise
        +exportar(resultado, caminho_json, caminho_csv)
    }
    class ResultadoAnalise {
        +importacao: ResultadoImportacao
        +selecionadas: list~Avaliacao~
        +indicadores: Indicadores
        +recomendacao: Recomendacao
    }
    class main {
        <<função>>
    }
    class FonteAvaliacoes {
        <<interface>>
        +carregar()
    }
    class CriterioRanking {
        <<interface>>
        +chave()
    }
    class filtrar_avaliacoes {
        <<função>>
    }
    class calcular_indicadores {
        <<função>>
    }
    class gerar_recomendacao {
        <<função>>
    }
    class exportar_relatorio {
        <<função>>
    }
    main --> AnalisadorProgramacao : usa
    AnalisadorProgramacao --> FonteAvaliacoes : 1. carregar
    AnalisadorProgramacao --> filtrar_avaliacoes : 2. filtrar
    AnalisadorProgramacao --> calcular_indicadores : 3. calcular
    AnalisadorProgramacao --> gerar_recomendacao : 4. recomendar
    AnalisadorProgramacao --> exportar_relatorio : exportar
    AnalisadorProgramacao --> CriterioRanking : repassa
    AnalisadorProgramacao ..> ResultadoAnalise : devolve
```

Imagem do diagrama: `Documentos/diagramas/facade.png`.

## 5. Como executar

Testes (Python 3.10 ou mais novo, sem instalar nada):

```bash
python -m unittest -v testesGarage
```

Resultado esperado: `Ran 28 tests ... OK` (os 20 da Sprint 2 e os 8 novos da Sprint 4).

Demonstrações:

```bash
# Formulário, como na Sprint 3 (Facade)
python garage.py dados/exemplo_avaliacoes_simuladas.csv --saida relatorio

# Pesquisa do Garage + programação em blocos (Adapter)
python garage.py dados/exemplo_pesquisa_garage.csv --programacao dados/exemplo_programacao_blocos.csv --minimo 3

# Mesmos dados, ordenando pela nota média (Strategy): a recomendação muda de rock para sertanejo
python garage.py dados/exemplo_pesquisa_garage.csv --programacao dados/exemplo_programacao_blocos.csv --minimo 3 --criterio media
```

## 6. Testes novos

| Padrão | Teste | O que verifica |
| --- | --- | --- |
| Strategy | `test_s4_strategy_padrao_continua_sendo_aceitacao` | Sem informar critério, o ranking é igual ao da Sprint 3 |
| Strategy | `test_s4_strategy_por_nota_media_muda_a_ordem` | Trocando a estratégia, o mesmo dado gera outra ordem |
| Adapter | `test_s4_adapter_usa_o_conteudo_do_bloco_do_horario` | A nota vira avaliação do conteúdo do bloco daquele horário |
| Adapter | `test_s4_adapter_linha_sem_nota_ou_fora_dos_blocos_vira_erro` | Resposta sem nota ou fora da programação vira erro, sem parar a leitura |
| Adapter | `test_s4_adapter_resultado_funciona_no_resto_do_sistema` | O que sai do adapter entra direto nos indicadores |
| Adapter | `test_s4_formulario_csv_da_o_mesmo_resultado_de_antes` | A `FormularioCSV` lê igual ao `importar_avaliacoes` |
| Facade | `test_s4_facade_da_o_mesmo_resultado_das_funcoes_chamadas_uma_a_uma` | A fachada dá o mesmo resultado das funções chamadas na mão |
| Facade | `test_s4_facade_exporta_os_dois_arquivos` | O `exportar()` grava o JSON e o CSV |

## 7. Arquivos da sprint

| Arquivo | Conteúdo |
| --- | --- |
| `garage.py` | Código refatorado, com os três padrões |
| `testesGarage.py` | Os 20 testes da Sprint 2, sem alteração, e os 8 novos |
| `dados/exemplo_pesquisa_garage.csv` | Pesquisa inventada, no mesmo formato da pesquisa do Garage |
| `dados/exemplo_programacao_blocos.csv` | Programação em blocos inventada para a demonstração |
| `Documentos/Sprint_4.md` | Este documento |
| `Documentos/diagramas/` | Os três diagramas em imagem, para o PDF final |
