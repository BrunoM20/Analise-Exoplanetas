# Análise de Exoplanetas Descobertos pela NASA

Este projeto realiza uma **análise exploratória de dados astronômicos** sobre exoplanetas catalogados pelo **NASA Exoplanet Archive**, buscando compreender padrões nas descobertas, métodos de detecção e características físicas desses corpos celestes.


## Objetivo

Analisar os **exoplanetas conhecidos até o momento**, com ênfase em:
- Evolução histórica das descobertas;
- Principais métodos de detecção;
- Relação entre propriedades físicas (massa, raio, temperatura de equilíbrio);
- Comparações estatísticas entre planetas e estrelas hospedeiras.


## Fonte dos Dados

- **Base de Dados:** [NASA Exoplanet Archive – Planetary Systems Table](https://exoplanetarchive.ipac.caltech.edu/)  
- **Arquivo Original:** PS_2025.10.31_16.41.47.csv
- **Atualização:** Outubro de 2025  
- **Formato:** CSV  


## Etapas do Projeto

1. **Extração dos Dados**
   - Leitura do dataset oficial da NASA.
   - Remoção de colunas redundantes e erros de medição.

2. **Limpeza e Tratamento**
   - Renomeação de colunas e seleção de variáveis relevantes.
   - Conversão de tipos de dados e filtragem de registros incompletos.

3. **Análises Realizadas**
   - **Contagem total de exoplanetas descobertos.**
   - **Distribuição de descobertas ao longo dos anos.**
   - **Métodos de detecção mais utilizados** (Trânsito, Velocidade radial, Microlente, etc.).
   - **Distribuições de massa, raio e densidade** dos exoplanetas.
   - **Distribuição Demográfica dos planetas** conforme seu raio, densidade e período orbital
   - **Análise de Planetas em Zona Habitável**
   - **Relações entre tamanho e temperatura da estrela hospedeira** e seus planetas.

4. **Visualizações**
   - Gráficos de barras e linhas com **Matplotlib** e **Seaborn**.
   - Gráficos interativos de dispersão e densidade com **Plotly Express**.


## Tecnologias e Bibliotecas

- **Python 3**
- **Pandas** - Limpeza e manipulação dos dados  
- **Matplotlib / Seaborn** - Visualização estática  
- **Plotly Express** - Visualização interativa  

## 📁 Estrutura do Projeto

