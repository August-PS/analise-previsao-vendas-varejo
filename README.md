Previsão de Vendas e Faturamento com Facebook Prophet

**[Baixar o relatório Power BI (.pbix)](https://github.com/August-PS/projeto_de_analise_de_series_temporais/raw/refs/heads/main/Vendas%20ao%20longo%20do%20tempo.pbix)** · Abra o arquivo no Power BI Desktop.

Este projeto utiliza modelagem de séries temporais com o Facebook Prophet para prever vendas e faturamento de um dataset fictício.
O objetivo é demonstrar habilidades, incluindo:

Manipulação e limpeza de dados

Análise exploratória

Visualização gráfica

Criação e avaliação de modelos preditivos

Comunicação de resultados


    Tecnologias Utilizadas

Python 3.9+

Pandas

NumPy

Matplotlib

Seaborn

Facebook Prophet

Jupyter Notebook

    Análises Realizadas
🔹 1. Análise Exploratória

Verificação de tipos de dados

Identificação de valores nulos

Conversão de datas

Ordenação da série temporal

Visualização da tendência de vendas e faturamento

🔹 2. Modelagem com Prophet

Foram criados dois modelos:

Modelo 1 — Previsão de Vendas

Modelo 2 — Previsão de Faturamento

Ambos com:

Sazonalidade anual

Sazonalidade semanal

Modo aditivo

🔹 3. Forecast de 90 dias

O Prophet gera:

Previsões (yhat)

Intervalo inferior (yhat_lower)

Intervalo superior (yhat_upper)

Componentes de tendência e sazonalidade

🔹 4. Cálculo de Erro (MAE)

O erro médio absoluto foi calculado para avaliar a precisão dos model



    Conclusões

O Prophet capturou bem tendências de vendas e faturamento.

O modelo é simples, eficiente e de fácil interpretação.

O MAE ajuda a entender o nível de precisão da previsão.

Este projeto demonstra domínio em:

ETL com Pandas

Visualização

Machine Learning para séries temporais

Storytelling com dados


## Relatório interativo no Power BI

[Vendas ao longo do tempo](power-bi/Vendas%20ao%20longo%20do%20tempo.pbip) reúne três páginas com dados fictícios de janeiro de 2022 a dezembro de 2023.

- **Visão geral** — faturamento e unidades vendidas por mês, com filtros de mês, loja e categoria.
- **Categorias e lojas** — faturamento por categoria e unidades por produto, com interação entre os gráficos.
- **Previsão e avaliação** — horizonte de 90 dias do Prophet e MAE calculado sobre o histórico de ajuste.

O arquivo .pbix já inclui os dados e pode ser aberto sozinho. Para trabalhar com o projeto versionado, clone ou baixe o repositório e abra o arquivo `power-bi/Vendas ao longo do tempo.pbip` no Power BI Desktop, mantendo as duas pastas de definição ao lado dele. Na primeira abertura, clique em **Atualizar** para carregar a base fictícia incorporada ao modelo.
