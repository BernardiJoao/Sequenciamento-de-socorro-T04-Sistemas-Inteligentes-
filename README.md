# Sequenciamento de Socorro com Algoritmo Genético (T04)

Planejamento do resgate de 410 vítimas por cinco socorristas. O programa distribui sete grupos de vítimas entre os agentes e usa um **algoritmo genético** para definir a ordem de atendimento em cada grupo, equilibrando distância percorrida e gravidade. Projeto desenvolvido para a disciplina de Sistemas Inteligentes (UTFPR).

## O problema

- Os grupos vêm do agrupamento com K-Means feito no T03.
- A triagem (`tri`) e a probabilidade de sobrevivência (`sobr`) vêm dos modelos do T01 e do T02.
- Os socorristas 1 e 2 atendem todas as idades. Os socorristas 3, 4 e 5 atendem apenas maiores de 12 anos.
- Cada grupo é uma viagem que sai da base e volta para ela.

## Como funciona

### 1. Atribuição dos grupos

Uma busca exaustiva avalia 1.400 configurações de grupos e agentes. Nos grupos dos socorristas 3, 4 e 5, as crianças são transferidas para o grupo mais próximo dos socorristas 1 ou 2. Vence a configuração em que a maior rota entre os agentes é a menor possível (*makespan*), com desempate pela distância total.

As distâncias dessa etapa são estimadas com vizinho mais próximo e 2-opt.

### 2. Sequenciamento

O algoritmo genético minimiza, em cada grupo:

```
F = distância total + λ × tempo médio de chegada ponderado pela triagem
```

| Triagem  | Peso |
|----------|------|
| Vermelho | 4    |
| Amarelo  | 2    |
| Verde    | 1    |
| Preto    | 0,5  |

| Parâmetro             | Valor |
|-----------------------|-------|
| População             | 150   |
| Máximo de gerações    | 800   |
| Parada sem melhora    | 250 gerações |
| Seleção               | Torneio binário |
| Cruzamento            | OX, probabilidade 0,90 |
| Mutação               | Troca, inversão ou inserção, probabilidade 0,80 |
| Elitismo              | 4 indivíduos |
| Busca local           | No novo melhor indivíduo |
| Execuções por grupo   | 5 |
| λ                     | 1,0 |

As distâncias são euclidianas e não consideram obstáculos.

## Resultados

| Grupo | Agente | Verde | Amarelo | Vermelho | Preto | Total | Distância | `sobr` médio |
|:-----:|:------:|:-----:|:-------:|:--------:|:-----:|:-----:|:---------:|:------------:|
| 1     | 5      | 0     | 0       | 19       | 43    | 62    | 274,05    | 0,305        |
| 2     | 3      | 16    | 15      | 9        | 0     | 40    | 189,05    | 0,799        |
| 3     | 4      | 13    | 16      | 3        | 0     | 32    | 171,23    | 0,816        |
| 4     | 1      | 14    | 18      | 27       | 25    | 84    | 382,59    | 0,556        |
| 5     | 4      | 24    | 21      | 11       | 0     | 56    | 206,94    | 0,817        |
| 6     | 3      | 13    | 16      | 9        | 0     | 38    | 201,68    | 0,790        |
| 7     | 2      | 21    | 18      | 35       | 24    | 98    | 386,23    | 0,573        |

| Agente | Ordem dos grupos | Distância total |
|:------:|:----------------:|:---------------:|
| 1      | 4                | 382,59          |
| 2      | 7                | 386,23          |
| 3      | 2 → 6            | 390,73          |
| 4      | 5 → 3            | 378,17          |
| 5      | 1                | 274,05          |

O *makespan* foi de **390,73**, e a soma das distâncias, de **1.811,77**.

A discussão completa está no [relatório](Relat%C3%B3rio%20de%20sequenciamento%20de%20socorro%20-%20Tarefa%204.pdf).

## Estrutura

```
.
├── sequenciamento_de_socorro.py   # Atribuição e algoritmo genético
├── map_preditos.csv               # Mapa com triagem e sobrevivência previstas
├── clusters_entrada/              # Grupos gerados no T03
├── clusters_saida/                # Vítimas de cada grupo na ordem de socorro
├── requirements.txt               # Dependências
└── Relatório de sequenciamento de socorro - Tarefa 4.pdf
```

## Como executar

É necessário ter o Python 3 instalado.

```bash
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
cd NOME_DO_REPOSITORIO
pip install -r requirements.txt
python sequenciamento_de_socorro.py
```

A execução pode levar alguns minutos. O programa mostra a tabela de resultados no terminal e gera:

- `clusters_saida/cluster_1.txt` a `cluster_7.txt`, com os IDs na ordem de socorro;
- `tabela_resultados.csv`, com as métricas de cada grupo.

## Autor

- João Vitor Bernardi
