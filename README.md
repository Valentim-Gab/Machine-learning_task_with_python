<div align="center">

# Machine Learning Task with Python

Português | [English](README.en.md)

Análise exploratória e **classificação da qualidade de vinhos** com scikit-learn, comparando seis algoritmos de aprendizado de máquina.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

</div>

## Sobre

Trabalho 2 da disciplina de Análise de Dados e Extração de Conhecimento. Feito em dupla com Eduardo Londero Vieira. O notebook usa o dataset de qualidade de vinhos tintos (`Wine.txt`), com 11 atributos físico-químicos e a nota de qualidade. Há também uma [versão no Google Colab](https://colab.research.google.com/drive/1yWWjl2yXBza6f3ZUaqZ0T7xht1Va9dn7?usp=sharing).

## Como funciona

1. **Exploração**: número de amostras e atributos, amostras aleatórias, resumo estatístico e contagem de vinhos por nota.
2. **Visualização**: gráfico de pizza da distribuição das notas, matriz de dispersão e relação entre acidez volátil média e qualidade.
3. **Preparação**: tratamento de valores ausentes com `SimpleImputer` e separação em treino e validação com `train_test_split`.
4. **Comparação de modelos** com validação cruzada K-Fold: Regressão Logística, LDA, KNN, Árvore de Decisão (CART), Naive Bayes e SVM.
5. **Avaliação** do modelo escolhido com acurácia, relatório de classificação e matriz de confusão.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Python + Jupyter / Colab | Notebook com o passo a passo comentado |
| pandas | Leitura do dataset, estatísticas e agrupamentos |
| matplotlib | Gráficos e matriz de dispersão |
| scikit-learn | Imputação, divisão dos dados, validação cruzada, seis classificadores e métricas |

## Como executar

Abra `Trabalho_2_Análise_de_Dados.ipynb` no Jupyter ou no Colab e execute as células em ordem.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
