# Análise de Dashboard de Vendas

## Visão Geral do Projeto

Este projeto tem como objetivo realizar uma análise exploratória de dados (EDA) em um conjunto de dados de vendas, buscando identificar padrões, tendências e insights de negócio.

A análise foi desenvolvida utilizando Python, com foco na manipulação, visualização e interpretação dos dados.

---

## Objetivos

Os principais objetivos deste projeto são:

- Analisar o faturamento total
- Identificar padrões de vendas ao longo do tempo
- Avaliar a distribuição das vendas
- Detectar outliers (valores extremos)
- Explorar relações entre variáveis

---

## Ferramentas e Tecnologias

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Conjunto de Dados

O dataset contém informações sobre vendas, incluindo:

- Valor total da venda (faturamento)
- Dia da semana
- Período do dia (Almoço/Jantar)
- Outras variáveis relacionadas

---

## Análises Realizadas

### Análise Exploratória de Dados (EDA)

- Estrutura dos dados com `.info()` e `.describe()`
- Limpeza e preparação dos dados
- Agrupamento de faturamento por dia e período

---

### Visualizações

- Gráfico de barras: faturamento por dia
- Gráfico de barras: faturamento por período do dia
- Histograma: distribuição das vendas
- Heatmap: correlação entre variáveis

---

### Análise de Outliers

- Identificação de valores extremos
- Avaliação do impacto no faturamento

---

## Principais Insights

- Alguns dias da semana apresentam maior faturamento
- O período noturno (jantar) tende a gerar mais receita
- A distribuição das vendas apresenta variação significativa
- Existem outliers que impactam a média das vendas

---

## Como Executar o Projeto

1. Clonar o repositório:
git clone https://github.com/debora-berg/sales-dashboard-analysis.git

2. Acessar a pasta do projeto:
cd sales-dashboard-analysis

3. Instalar as dependências:
pip install pandas matplotlib

4. Executar o Jupyter Notebook:
jupyter notebook