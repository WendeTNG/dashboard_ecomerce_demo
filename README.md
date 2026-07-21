# 📊 Dashboard E-commerce Demo

## 📝 Sobre o Projeto
Este repositório contém um projeto de análise de dados ponta a ponta voltado para um modelo de e-commerce. A solução abrange desde a extração, tratamento e enriquecimento de dados brutos utilizando Python, até a construção de um dashboard analítico completo com KPIs de negócio e painéis interativos.

## 📁 Estrutura do Repositório
* **`pipeline_tratamento_dados.ipynb`**: Notebook contendo todo o pipeline de ETL (Extração, Transformação e Carga) dos dados transacionais.
* **`projeto_dashboard_ecomerce.pbix`**: Arquivo base do Power BI contendo o dashboard desenvolvido.
* **`projeto_dashboard_ecomerce.pdf`**: Documento com as visões estáticas das páginas do dashboard.

## ⚙️ Pipeline de Tratamento de Dados (Python)
O tratamento de dados foi integralmente construído através da biblioteca Pandas em ambiente Jupyter. O fluxo de engenharia de dados inclui:

* **Carregamento de Dados**: Leitura do dataset `ecommerce_sales_analytics_5000.csv`, contendo o registro de 5000 vendas.
* **Tipagem e Limpeza**: Estruturação dos tipos de dados, transformando datas para o formato `datetime`, definindo colunas numéricas como `Int64` e `float`, e formatando variáveis de texto como categorias padronizadas[cite: 2].
* **Validação de Regras de Negócio**: Processo de auditoria para identificar inconsistências (ex: quantidades ou preços negativos) e cálculos exatos para faturamento líquido, faturamento bruto e volume de descontos[cite: 2].
* **Engenharia de Recursos (Feature Engineering)**: Criação de novas variáveis essenciais para a análise do negócio:
  * Variáveis temporais (ano, mês, trimestre e dia da semana).
  * `average_item_value`: Valor médio do item.
  * `rating_goup`: Agrupamento numérico em categorias de satisfação (Ruim, Regular, Boa, Excelente).
  * `delivery_status`: Qualificação do status logístico (Entrega Rápida, Normal e Demorada).
* **Exportação**: Geração da base limpa e enriquecida no arquivo `ecomerce_sheet.xlsx` para o consumo do dashboard.

## 📈 Dashboard Operacional
O dashboard foi organizado através de um "Índice" que permite a navegação fluida entre quatro painéis principais de gestão:

* **Visão Geral**: 
  * Consolida os principais KPIs da operação em poucos segundos.
  * Apresenta um Faturamento Bruto de R$ 6.240.021,96 e Faturamento Líquido de R$ 5.109.775,74, gerados a partir de 5000 pedidos e 989 clientes únicos[cite: 1].
* **Painel Financeiro**: 
  * Detalha de onde vem a receita e o impacto das promoções.
  * Monitora o custo total de descontos (R$ 1.130.246,06, representando 18,11%) e compara o faturamento bruto vs. líquido segmentado por região (West, North, South, East) e por categoria de produto (Electronics, Clothing, Home, Beauty)[cite: 1].
* **Clientes**: 
  * Focado em entender o perfil do cliente e os níveis de satisfação.
  * Cruza dados de métricas de avaliações (1164 Excelentes, 1231 Boas, 1261 Regulares, 1344 Ruins) com métodos de pagamento e região[cite: 1].
* **Logística**: 
  * Avalia a eficiência da malha de distribuição.
  * Apresenta um tempo médio de entrega de 6,12 dias e cruza o volume de entregas demoradas (1883 pedidos) com as notas de avaliação para identificar impactos diretos na satisfação do cliente[cite: 1].

## 🛠️ Tecnologias Utilizadas
* **Python** (Biblioteca Pandas)
* **Jupyter Notebook** / Google Colab
* **Power BI**
