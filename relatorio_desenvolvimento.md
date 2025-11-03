# Mini-relatório do desenvolvimento 

* Metodologia: Crisp-DM

O modelo CRISP-DM (Cross Industry Standard Process for Data Mining) é uma metodologia 
amplamente utilizada para o desenvolvimento de projetos de ciência de dados. Ele é 
composto por seis fases principais que se inter-relacionam de forma cíclica. 

1. Entendimento do Negócio 

• Quais são os objetivos estratégicos da organização? 

• Que problema de negócio o projeto deve resolver? Previsão da quantidade de vendas de um item. 

• Quais são as restrições, prazos e recursos disponíveis? Prazo: Nov/25; Recursos: Os dados são públicos e trazem informações sobre vendas de produtos. 

• Como o sucesso será medido? Mediante a previsão quantidade de vendas previstas.

2. Estudo dos Dados  

• Quais são as fontes de dados disponíveis? Kaggle. 

• Os dados estão completos e consistentes? Há incompletude que precisa ser tratada.

• Há necessidade de integração de diferentes fontes? Melhoria futura. 

• Quais insights iniciais podem ser obtidos com a análise exploratória? 

• Granularidade dos dados: por registro de transação, que considera 1 data, 1 tipo de máquina. 

• Etapas envolvidas: coleta e escolha do conjunto de dados público, a exploração e tratamento dos dados. Foi vista a qualidade dos dados, presença de ruídos (valores ausentes ou valores discrepantes), compreensão das características, valores únicos. O tratamento dos dados considerou conversões que não proporcionassem adição de ruído para o treinamento.

• Os dados apresentam um cenário multi-classe com 3 classes presentes de quantidades demandadas: 1, 2 e 3. 

3. Preparação dos Dados

• Quais variáveis são relevantes para o problema? Localizacao, Maquina, Produto, Categoria, Data_Transacao, Tipo, Preco_Real, Qtd_Real.

• Como tratar valores ausentes ou inconsistentes? Análise do conjunto que apresenta esse tipo de valor. 

• É necessário transformar, normalizar ou criar novas variáveis? Conversão numérica, análise das escalas. 

• Como dividir os dados em conjuntos de treino e teste?

4. Modelagem

• Quais técnicas de modelagem são mais adequadas? Para previsão de série temporal, considerar técnicas como ARIMA.  

• Como validar o desempenho do modelo? Métrica MSE. 

5. Avaliação

• O modelo atende aos objetivos de negócio definidos? Sim. 

• Quais métricas serão usadas para avaliar o modelo? MSE. 

• Existem riscos ou limitações identificados? Necessidade do uso de variável Data. 

• Os resultados são compreensíveis para os stakeholders? Sim. 

6. Implantação

• Como o modelo será implementado no ambiente de produção? Será obtido o arquivo gerado e posteriormente pode ser criado um job no Databricks com o fluxo a ser seguido.

• Quais processos serão necessários para monitorar e manter o modelo? Ver logs dos jobs. 

• Existem planos para atualização ou melhoria contínua do modelo? Aprimorar a ingestão de dados para que eles possam ser atualizados. Rever a janela de tempo que será considerada e buscar o retreino do modelo. Uma alternativa é uma janela histórica de 1 ano e previsão de até próximos 3 meses de demanda. 

• Passos do job: ingestão de dados -> análise dos dados -> processamento dos dados -> predições futuras de demanda -> output de dados (conjunto tratato e conjunto de predições) 

Documentação gerada com auxílio de assistente conversacional provido pelo DataBricks e com ChatGPT. 