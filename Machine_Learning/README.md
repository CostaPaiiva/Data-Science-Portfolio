# Machine Learning — Fundamentos & Projetos Práticos

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white">
  <img alt="ML" src="https://img.shields.io/badge/Machine%20Learning-Supervisionado%20%26%20Clusterização-success">
</p>

Coleção estruturada de projetos práticos de **Machine Learning** cobrindo regressão, classificação, processamento de linguagem natural (NLP), clusterização não supervisionada e árvores de decisão — com datasets reais/clássicos, notebooks comentados e relatórios exploratórios em HTML.

---

## Visão Geral

| Aspecto | Detalhes |
|---|---|
| **Foco** | Fundamentos de ML supervisionado, não supervisionado e NLP |
| **Stack principal** | `Python`, `Jupyter`, `scikit-learn`, `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `NLTK` |
| **Entregáveis** | Notebooks `.ipynb`, datasets `.csv` e relatórios exploratórios `.html` |
| **Progressão** | 7 projetos práticos organizados por algoritmo e tipo de problema |

---

## Mapa de Algoritmos

```mermaid
flowchart TB
    ML[Machine Learning] --> SUP[Supervisionado]
    ML --> NSUP[Não Supervisionado]

    SUP --> REG[Regressão Linear<br/>1 - Ecommerce]
    SUP --> CLS[Classificação]
    CLS --> LOG[Regressão Logística<br/>2 - Anúncios]
    CLS --> NB[Naive Bayes NLP<br/>3 & 6 - Tweets]
    CLS --> SVM[SVM<br/>4 - Músicas]
    CLS --> DT[Árvore de Decisão<br/>7 - Iris]

    NSUP --> KM[K-Means Clustering<br/>5 - Iris]
```

---

## Catálogo de Projetos

| # | Pasta | Algoritmo / Técnica | Tipo de Problema | Principais Arquivos |
|---|---|---|---|---|
| 1 | [1-Ecomerce_Regressao_linear](./1-Ecomerce_Regressao_linear) | Regressão Linear | Regressão | `Projeto_Ecomerce.ipynb`, `Ecommerce.csv`, `relatorio_ecommerce.html` |
| 2 | [2-Regressao_logistica_Projeto](./2-Regressao_logistica_Projeto) | Regressão Logística | Classificação Binária | `Projeto_Regressão_Logística.ipynb`, `advertising.csv`, `relatorio_dos_anuncios_v1.html` |
| 3 | [3-Classificação_Sentimentos_Naive Bayes](./3-Classifica%C3%A7%C3%A3o_Sentimentos_Naive%20Bayes) | Naive Bayes | NLP / Análise de Sentimentos | `Nayve_Bayes.ipynb`, `Tweets_Mg.csv` |
| 4 | [4-SVM_classificador_musicas](./4-SVM_classificador_musicas) | Support Vector Machine (SVM) | Classificação | `Machine Learning-SVM.ipynb`, `data.csv` |
| 5 | [5-Clusterização_Flores_Iris_K-Means](./5-Clusteriza%C3%A7%C3%A3o_Flores_Iris_K-Means) | K-Means | Clusterização (Não Supervisionado) | `K-Means Iris.ipynb`, `iris.csv`, `iris-data-set.png` |
| 6 | [6-Naive_Bayes_Analise_Sentimentos](./6-Naive_Bayes_Analise_Sentimentos) | Naive Bayes | NLP / Análise de Sentimentos | `Nayve_Bayes.ipynb`, `Tweets_Mg.csv` |
| 7 | [7-Arvore_decisao_flores_iris](./7-Arvore_decisao_flores_iris) | Árvore de Decisão | Classificação Multiclasse | `Arvore-decisao.ipynb`, `imagens/min-samples-split.png` |

---

## Como Executar

### 1. Criar ambiente virtual e instalar dependências
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
# source .venv/bin/activate

python -m pip install -U pip
python -m pip install pandas numpy scikit-learn matplotlib seaborn jupyter nltk
```

### 2. Abrir os notebooks
```bash
jupyter lab
```
Ou abra diretamente a pasta no **VS Code** com a extensão oficial do Jupyter e execute as células em ordem dentro de cada subprojeto.

---

## Observações

- Os arquivos `relatorio_ecommerce.html` e `relatorio_dos_anuncios_v1.html` (projetos 1 e 2) podem ser abertos diretamente no navegador para visualizar a análise exploratória (EDA) gerada para os datasets.
- Nos projetos de análise de sentimentos (3 e 6), caso utilize recursos adicionais do `nltk` (como stopwords/tokenizers), execute `nltk.download(...)` conforme indicado no notebook.
