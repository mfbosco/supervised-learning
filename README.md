# MO432 - Aprendizado Supervisionado

Repositório contendo os projetos práticos desenvolvidos na disciplina MO432 (Aprendizado Supervisionado) do programa de mestrado em Ciências da Computação da Unicamp.

## 📋 Descrição

Este repositório contém implementações de técnicas de aprendizado de máquina aplicadas a problemas reais, incluindo detecção de fraudes e modelos de regressão com ensembles.

## 📂 Estrutura do Projeto

```
.
├── 1-FraudDetection/              # Atividade 1: Detecção de Fraude
│   ├── Atividade1_final.ipynb     # Notebook principal
|   ├── atividade1-relatorio.pdf   # Relatório com resultados e exercícios teóricos
│   └── figs/                      # Figuras e visualizações
│
└── 2-RegressionAndEssembles/      # Atividade 2: Regressão e Ensembles
    ├── atividade2 - final.ipynb   # Notebook principal
    ├── atividade2-relatorio.pdf   # Relatório com resultados e exercícios teóricos
    └── figs/                      # Figuras e visualizações
```

## 🎯 Atividades

### Atividade 1: Detecção de Fraude

**Objetivo:** Desenvolver e avaliar modelos de machine learning para detecção de fraudes em transações financeiras.

**Técnicas Implementadas:**
- Análise Exploratória de Dados (EDA)
- Tratamento de dados desbalanceados
- Regressão Logística
- LightGBM (Gradient Boosting)
- Detecção de anomalias usando Distância de Mahalanobis
- Análise de métricas: Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Curvas ROC e Precision-Recall

**Dataset:** Credit Card Fraud Detection (Kaggle)

**Principais Bibliotecas:**
- pandas, numpy
- scikit-learn
- LightGBM
- matplotlib, seaborn

### Atividade 2: Modelos de Regressão e Ensembles

**Objetivo:** Aplicar e comparar diferentes modelos de regressão e técnicas de ensemble para predição de preços de imóveis.

**Técnicas Implementadas:**
- Análise Exploratória de Dados
- Pré-processamento e Feature Engineering
- Regressão Linear e Ridge
- Support Vector Regression (SVR)
- Random Forest Regressor
- LightGBM
- Otimização de hiperparâmetros com Optuna
- Análise de dependência parcial
- Validação cruzada estratificada

**Dataset:** California Housing Prices (Kaggle)

**Principais Bibliotecas:**
- pandas, numpy
- scikit-learn
- LightGBM
- Optuna
- matplotlib, seaborn


## 📊 Resultados

Os notebooks contêm análises detalhadas, visualizações e comparações de desempenho entre diferentes modelos. Cada atividade inclui:

- Visualizações exploratórias dos dados
- Métricas de avaliação dos modelos
- Gráficos de desempenho (curvas ROC, importância de features, etc.)
- Análise comparativa entre diferentes abordagens
- Relatório final de cada projeto


