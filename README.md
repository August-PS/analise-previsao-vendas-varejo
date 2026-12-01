Previsão de Vendas e Faturamento com Facebook Prophet

**[Baixar o relatório Power BI (.pbix)](https://github.com/August-PS/projeto_de_analise_de_series_temporais/raw/refs/heads/main/Vendas%20ao%20longo%20do%20tempo.pbix)** · Abra o arquivo no Power BI Desktop.

Este projeto utiliza modelagem de séries temporais com o Facebook Prophet para prever vendas e faturamento de um dataset fictício.
O objetivo é demonstrar habilidades, incluindo:

Manipulação e limpeza de dados

Análise exploratória

Visualização gráfica

Criação e avaliação de modelos preditivos

Comunicação de resultados


## Resultados visuais

Os dois painéis mostram os totais observados por mês.

![Barras mensais de vendas e faturamento](graficos/historico-mensal.png)

Na previsão de 30 dias, cada ponto representa a média das previsões diárias por registro no
período indicado. As barras mostram intervalos de previsão de 80% para essas
médias, calculados a partir das simulações do Prophet.

![Previsão de faturamento por semana com intervalos de previsão](graficos/previsao-faturamento-30-dias.png)

[1ª consulta · previsão de 90 dias](projeto%20de%20analise%20de%20series%20temporais/1%C2%B0%20consulta.ipynb)
· [2ª consulta · previsão de 30 dias](projeto%20de%20analise%20de%20series%20temporais/2%C2%B0%20consulta.ipynb)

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

**Vendas ao longo do tempo** reúne três páginas com dados fictícios de janeiro de 2022 a dezembro de 2023.

- **Visão geral** — faturamento e unidades vendidas por mês, com filtros de mês, loja e categoria.
- **Categorias e lojas** — faturamento por categoria e unidades por produto, com interação entre os gráficos.
- **Previsão e avaliação** — horizonte de 90 dias do Prophet e MAE calculado sobre o histórico de ajuste.

Abra o arquivo .pbix no Power BI Desktop. Os dados fictícios já estão incluídos.
