# Fábrica de Modelos ML

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="PyCaret" src="https://img.shields.io/badge/PyCaret-AutoML-FF9900">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white">
  <img alt="SHAP" src="https://img.shields.io/badge/Explainability-SHAP-6E40C9">
  <img alt="ReportLab" src="https://img.shields.io/badge/Report-PDF-2EA44F">
</p>

Plataforma interativa em **Streamlit + PyCaret** para automatizar o ciclo ponta a ponta de Machine Learning tabular: do upload de um CSV bruto até a comparação de 30+ algoritmos, explicabilidade com SHAP, validação contra overfitting, relatório executivo em PDF e aplicação dedicada para inferência em produção.

---

## Visão Geral

| Aspecto | Detalhes |
|---|---|
| **Objetivo** | Prototipagem rápida, comparação de modelos e deploy local de pipelines de ML |
| **Tarefas suportadas** | Classificação (binária/multiclasse) e Regressão (detecção automática) |
| **Stack principal** | `Streamlit`, `PyCaret`, `scikit-learn`, `SHAP`, `ReportLab`, `Pandas`, `Matplotlib` |
| **Entregáveis** | Pipeline treinado (`best_model_pipeline.pkl`), relatório PDF e app de predições |

---

## Arquitetura do Fluxo

```mermaid
flowchart LR
    A[CSV Bruto] --> B[Limpeza Automática]
    B --> C[Sugestão de Target & Tarefa]
    C --> D[Hard Mode: Semáforo & Fixes]
    D --> E[PyCaret: 30+ Modelos]
    E --> F[Ranking & CV vs Holdout]
    F --> G[Explicabilidade SHAP]
    F --> H[Relatório PDF]
    F --> I[best_model_pipeline.pkl]
    I --> J[predict_app.py]
    J --> K[predicoes.csv]
```

---

## Principais Funcionalidades

### 1. Treinamento e AutoML (`app.py`)
- **Limpeza automática de dados (`basic_cleaning`)**: remove colunas 100% nulas, linhas duplicadas, colunas constantes e converte automaticamente strings em formato de data para `datetime`.
- **Detecção inteligente de Target e Tarefa**: identifica colunas de ID, sugere a variável alvo (`suggest_target`) e infere se o problema é de **classificação** ou **regressão** (`infer_task_type`).
- **Hard Mode (Saúde do Dataset & Robustez)**:
  - Diagnóstico estilo **semáforo** (crítico, atenção, ok) antes do treino.
  - Correções automáticas seguras para evitar falhas de execução.
  - Monitoramento de **overfitting** comparando métricas de Cross-Validation vs. Holdout (gap baixo, moderado ou forte).
- **Comparação de 30+ modelos**: ranking interativo via PyCaret com seleção do melhor pipeline.
- **Explicabilidade (SHAP & Feature Importance)**: geração de gráficos de importância das variáveis para interpretar o modelo vencedor.
- **Exportação**: download direto do pipeline completo (`best_model_pipeline.pkl`) e geração de **relatório em PDF** via `ReportLab`.

### 2. App de Predição e Deploy (`predict_app.py`)
- Carrega automaticamente o `best_model_pipeline.pkl` local ou permite upload de qualquer `.pkl` treinado com PyCaret.
- Detecta se o pipeline é de classificação ou regressão.
- Em classificação, retorna `prediction_label`, `prediction_score` e probabilidades por classe (`Score_<classe>`), com **ajuste interativo de threshold** para problemas binários.
- Exporta os resultados diretamente para `predicoes.csv`.

---

## Exemplo de Explicabilidade

![Feature Importance](Feature%20Importance.png)

---

## Estrutura do Projeto

```text
FabricadeModelosML/
├── app.py                      # Estúdio AutoML (treino, Hard Mode, SHAP, PDF)
├── predict_app.py              # App de deploy para inferência em novos CSVs
├── best_model_pipeline.pkl     # Pipeline treinado exportado pelo PyCaret
├── Feature Importance.png      # Gráfico de importância das features
├── requirements.txt            # Dependências do projeto
└── README.md                   # Documentação
```

---

## Instalação

> **Recomendação:** utilize **Python 3.9 ou 3.10** para melhor compatibilidade com o PyCaret.

**Windows (PowerShell/CMD):**
```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -U pip
python -m pip install -r requirements.txt
```

**Linux / macOS:**
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
```

---

## Como Usar

### 1. Treinar modelos
```bash
python -m streamlit run app.py
```
1. Faça o upload de um arquivo `.csv`.
2. Confirme ou ajuste a variável **target** sugerida automaticamente.
3. Mantenha o **Hard Mode** ativado para checagem de saúde do dataset e maior robustez.
4. Execute o AutoML, analise o ranking, o SHAP e o comparativo **CV vs. Holdout**.
5. Baixe o `best_model_pipeline.pkl` e o relatório em **PDF**.

### 2. Gerar predições com o modelo treinado
```bash
python -m streamlit run predict_app.py
```
1. Use o `best_model_pipeline.pkl` da pasta ou envie um arquivo `.pkl` na barra lateral.
2. Envie um novo CSV com as mesmas colunas de entrada usadas no treino.
3. Ajuste o threshold (em classificação binária, se desejar) e baixe o arquivo `predicoes.csv`.

---

## Observações Técnicas

- O CSV enviado para predição deve manter o mesmo schema de features utilizado no treinamento.
- Alguns estimadores ou versões do PyCaret podem não expor probabilidades por classe (`Score_<classe>`).
- Caso algum modelo específico falhe durante a comparação em datasets complexos, mantenha o **Hard Mode** ativo e revise colunas com excesso de valores nulos ou alta cardinalidade.
