# Proporção de viagens por transporte coletivo na RMSP

Código do trabalho de Resolução de Problemas 2 (EACH-USP), que prevê a proporção de viagens por transporte coletivo em cada zona da Região Metropolitana de São Paulo com dados da Pesquisa Origem-Destino 2023 (Metrô-SP).

Autores: Davi Moura Araujo, Nina Miki Santos e João de Araújo Barbosa da Silva.

## Visão geral

- Variável-alvo: proporção de viagens por transporte coletivo (metrô, trem, ônibus, fretado e escolar) sobre o total de viagens produzidas na zona.
- Base: 527 zonas da OD 2023, com 492 zonas após o filtro de população maior que zero.
- Datasets: básico (10 variáveis) e estendido (12 variáveis, com matrículas por habitante e renda mediana familiar).
- Modelos: Regressão Linear, Ridge, Lasso, Random Forest e Gradient Boosting.
- Protocolo: divisão 80/20 com semente 42 e validação cruzada de 5 partições com semente 42.
- Variável espacial: distância do centroide da zona à Sé e variante com distância ao subcentro de empregos. O shapefile está no sistema de coordenadas original (Córrego Alegre / UTM 23S, EPSG:22523).

## Estrutura

- `codigo_RP2.ipynb`: notebook com construção da base, análise exploratória, modelos, importância das variáveis, ablação espacial e gráfico de previsto contra observado.
- `tabela_consolidada_OD2023.csv` e `Tabelas_Site_OD2023_REV_190225.xlsx`: tabelas oficiais da OD 2023.
- `shape/`: shapefile das zonas da OD 2023.
- `figuras/`: figuras geradas pelo notebook.
- `requirements.txt`: dependências.

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook codigo_RP2.ipynb
```

Execute as células em ordem, com os arquivos de dados na mesma pasta do notebook.

## Fonte dos dados

Pesquisa Origem-Destino 2023, Companhia do Metropolitano de São Paulo (Metrô-SP).
