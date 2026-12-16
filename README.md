
# Aluguel de imóveis no Brasil: análise exploratória e preparação de dados

MVP da disciplina de Análise de Dados e Boas Práticas.
**Autor:** João Pedro Paciello Sobrinho Ribeiro

## Objetivo
Entender quais características de um imóvel (cidade, área, mobília etc.) se associam ao valor do aluguel e preparar os dados para um futuro modelo de regressão. O alvo é `rent`, o aluguel mensal sem condomínio, IPTU e seguro.

## Dataset
- **Fonte:** [Brazilian Houses to Rent (Kaggle)](https://www.kaggle.com/rubenssjr/brasilian-houses-to-rent)
- **Arquivo:** `houses_to_rent.csv`, com 10.692 imóveis e 13 colunas
- **Cidades:** São Paulo, Rio de Janeiro, Belo Horizonte, Porto Alegre e Campinas

## Hipóteses e resultados
| Hipótese | Resultado |
|---|---|
| H1: o aluguel varia entre cidades | Confirmada: mediana de R\$ 3.400 em SP contra R\$ 1.500 em Campinas |
| H2: o aluguel cresce com a área | Confirmada: correlação de Spearman de 0,73 |
| H3: imóveis mobiliados são mais caros | Confirmada: +46% no geral, com a diferença mantida em todas as cidades |

## Preparação dos dados
- Remoção de 358 linhas duplicadas
- Exclusão de `total` e `fire_insurance`, que vazam o valor do alvo
- Tratamento do código `-` em `floor` (casas) como ausente, com um indicador
- Valores extremos limitados ao percentil 99
- Divisão treino/teste (80/20) estratificada por cidade, feita antes de qualquer ajuste

## Limitações
- Os preços são de anúncio, não de contrato fechado
- O aluguel parece ter um teto de R\$ 15.000 na coleta
- A base não tem identificador de anúncio nem data

## Como executar
1. Abra o notebook no Google Colab
2. Execute todas as células (Ambiente de execução → Executar tudo)

## Tecnologias
Python, pandas, numpy, matplotlib, seaborn e scikit-learn.
Usar OneHotEncoder(drop="if_binary") em modelos lineares.
