# Bibliotecas utilizadas:
 - pandas: manipulação e análise de dados em DataFrames.
 - numpy: operações matemáticas e manipulação de arrays.
 - matplotlib.pyplot: visualização gráfica dos dados.
 - seaborn: gráficos estatísticos avançados.
 - sklearn.preprocessing.LabelEncoder: transformação de variáveis categóricas em numéricas.
 - json: serialização de dicionários para salvar os mapeamentos.
 - os: manipulação de diretórios e arquivos no sistema operacional.

# Dicionário de dados:
 - label_maps: traz a conversão de dados considerada (sem considerar a mudança da escala feita para a variável produto.)
 - label_produto: traz a conversão de dados feita para variável produto, já convertida anteriormente, considerando escala de valores entre [0,5].

# Pastas:
 - dados: traz arquivos pertinentes aos dados
 - graficos: traz os graficos gerados
 - modelo: traz o arquivo do modelo treinado que foi salvo 
 - predicoes_futuras: traz o arquivo com predições pde Qtd feitas para as próximas datas

# Fonte de dados: 
 - vending machine dataset: https://www.kaggle.com/datasets/awesomeasingh/vending-machine-sales
 - licensa: CC0: Public Domain
 - arquivo único em csv 
 - tamanho do arquivo: 1.52 MB


# Fluxo de execução projeto:
- 1. vending-machine-data-study: para estudo dos dados 
- 2. vending-machine-preparing-data: para preparação dos dados
- 3. vending-machine-predic data - prediction: para predição dos dados sobre um horizonte de tempo futuro
- 4. vendind-machine-conversao-reversa: para obter dados_preparados com os respectivos nomes ao invés de números

 Documentação gerada com auxílio de editor de código provido pelo Databricks. 