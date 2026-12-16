
Objetivo
Este trabalho descreve como o valor do aluguel residencial varia entre os imóveis anunciados em cinco cidades brasileiras. Também prepara os dados para uma futura regressão, cujo alvo é rent (aluguel mensal em R$, sem condomínio, IPTU e seguro-incêndio).

O escopo termina na preparação dos dados. Nenhum modelo é treinado.

Hipóteses

H1: o aluguel varia entre as cidades (city).
H2: o aluguel cresce com a área do imóvel (area).
H3: imóveis mobiliados (furniture) têm aluguel mediano maior, e a diferença se mantém dentro de cada cidade.
Dataset
Item	Valor
Fonte	Kaggle, Brazilian Houses to Rent (link)
Autor	[[PREENCHER: autor na página do Kaggle]]
Licença	[[PREENCHER: licença indicada na página do Kaggle]]
Versão do arquivo	[[PREENCHER: versão do conjunto]]
Data do download	[[PREENCHER: data]]
Arquivo	houses_to_rent.csv, com 10.692 linhas e 13 colunas
Cidades	São Paulo, Rio de Janeiro, Belo Horizonte, Porto Alegre e Campinas
Coleta	Web crawler (segundo a descrição do conjunto)
A cópia do CSV neste repositório permite executar o notebook sem conta no Kaggle. Confirme se a licença permite redistribuir o arquivo.

Estrutura do repositório
.
├── MVP_Reserva_Imoveis_Aluguel_executado.ipynb   # notebook executado, com saídas e análises
├── houses_to_rent.csv                            # base de dados original
└── README.md
Como executar
No Google Colab (recomendado)

Abra o notebook pelo badge acima ou faça o upload em colab.research.google.com.
Na seção 3, altere URL_DADOS para a URL raw do CSV neste repositório:
URL_DADOS = "https://raw.githubusercontent.com/<usuario>/<repositorio>/main/houses_to_rent.csv"
Use Ambiente de execução → Executar tudo. Nenhuma credencial é necessária.
Localmente

pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook MVP_Reserva_Imoveis_Aluguel_executado.ipynb
Com o CSV na mesma pasta do notebook, o valor padrão URL_DADOS = "houses_to_rent.csv" funciona. A semente aleatória é fixa (SEED = 42).

Principais resultados
Hipótese	Resposta	Evidência
H1: cidade	Apoiada	Mediana do aluguel de R$ 3.400 em São Paulo contra R$ 1.500 em Campinas. Por m², a ordem quase se mantém (R$ 30,56 contra R$ 18,33).
H2: área	Apoiada, como associação monotônica (não linear)	Spearman de 0,728 e Pearson de 0,181. Áreas impossíveis distorcem a Pearson, que sobe para 0,689 após o tratamento de extremos.
H3: mobília	Apoiada nas duas partes	Mediana de R$ 3.500 contra R$ 2.400 (+46%). Dentro de cada cidade, a diferença vai de +43% a +57%, e não se explica pela área (87 m² contra 92 m²).
Outros achados da EDA

Não há nulos explícitos. Há 358 linhas duplicadas (3,35%).
O código - em floor aparece em 23% dos registros e tem perfil de casa: área mediana de 190 m² e 84% sem condomínio.
Há erros de registro prováveis, como condomínio de R$ 1.117.000, IPTU de R$ 313.700, área de 46.335 m² e andar 301.
rent é assimétrico (1,84), mas quase simétrico em log (0,25). O valor de R$ 15.000 concentra 231 registros, e só 13 ficam acima dele, o que indica um possível teto de coleta.
Decisões de pré-processamento
Decisão	Escolha	Justificativa
D1: duplicatas	Remover as duplicatas exatas antes da divisão	Se fossem mantidas, 5,19% do teste teria uma cópia exata no treino, o que seria vazamento.
D2: colunas derivadas do alvo	Excluir total e fire_insurance	total contém o aluguel. fire_insurance é cerca de 1,3% do aluguel (Spearman de 0,988).
D3: - em floor	Tratar como ausente, criar o indicador floor_ausente e imputar a mediana do treino	Preserva o grupo "casa". Substituir por 0 derrubaria a correlação com o aluguel de 0,233 para 0,042.
D4: valores extremos (area, hoa, property_tax, floor)	Limitar ao percentil 99 do treino	Afeta cerca de 1% por variável e não remove linhas. A remoção alternativa descartaria 5,7% do treino.
Prevenção de vazamento. A divisão é de 80/20, estratificada por cidade. Todos os parâmetros, como limites, medianas, codificador e escalonador, são ajustados apenas no treino com ColumnTransformer. O resultado final tem 8.267 linhas no treino e 2.067 no teste, com 17 variáveis e nenhum valor ausente.

Limitações
Os valores são preços de anúncio coletados por crawler, não de contratos fechados. A base não tem identificador de anúncio, data nem bairro.
A análise é descritiva, sem testes estatísticos. As diferenças entre grupos são associações e não permitem inferir causalidade.
As comparações não controlam as demais variáveis ao mesmo tempo.
Os limiares de plausibilidade e de extremos são escolhas do autor.
Três pontos não têm confirmação da fonte: o possível teto de R$ 15.000 no aluguel, o significado do código - e os zeros em hoa e property_tax.
Próximos passos
Treinar modelos de regressão com validação cruzada e o pré-processamento dentro de um Pipeline.
Avaliar o alvo em escala logarítmica, com métricas robustas como o erro absoluto mediano.
Usar OneHotEncoder(drop="if_binary") em modelos lineares.
