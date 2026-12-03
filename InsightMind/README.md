# InsightMind

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="Plotly" src="https://img.shields.io/badge/Plotly-Visuals-3F4F75?logo=plotly&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-Data%20Profiling-150458?logo=pandas&logoColor=white">
  <img alt="ReportLab" src="https://img.shields.io/badge/Report-HTML%20%26%20PDF-2EA44F">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

Dashboard inteligente em **Streamlit** para **Data Profiling, Diagnóstico de Qualidade, Limpeza Automatizada e Geração de Relatórios (HTML/PDF)** a partir de arquivos CSV — com leitura inteligente de encoding/separador, cache de processamento e visualizações interativas sob demanda com **Plotly**.

---

## Visão Geral

| Aspecto | Detalhes |
|---|---|
| **Objetivo** | Acelerar a análise exploratória (EDA) e a preparação de dados tabulares |
| **Stack principal** | `Streamlit`, `Pandas`, `Plotly`, `scikit-learn`, `ReportLab`, `Kaleido` |
| **Entrada** | Arquivos `.csv` com detecção automática de separador e encoding |
| **Saídas** | Métricas de qualidade, gráficos interativos, CSV limpo e relatório **HTML / PDF** |

---

## Arquitetura do Fluxo

```mermaid
flowchart LR
    A[Upload CSV] --> B[loader.py - Detecção Encoding/Sep]
    B --> C[profiler.py - Resumo & Qualidade]
    B --> D[insights.py - Diagnóstico Automático]
    B --> E[visuals.py - Gráficos Plotly sob demanda]
    B --> F[cleaning.py - Pipeline de Limpeza]
    F --> G[Download CSV Tratado]
    C --> H[report.py - Relatório HTML / PDF]
    D --> H
    E --> H
```

---

## Funcionalidades por Aba

1. **📌 Resumo (`core/profiler.py`)**
   - Resumo estatístico por coluna (`basic_summary`) e painel de métricas de qualidade (`make_quality_metrics`), com cache via Streamlit.
2. **📈 Gráficos (`core/visuals.py`)**
   - Geração de visualizações interativas com **Plotly** acionada sob demanda (evita gargalos em datasets grandes, com amostragem automática).
3. **✅ Diagnóstico (`core/insights.py`)**
   - Diagnóstico automático (`generate_auto_insights`) apontando problemas estruturais e recomendações práticas antes da modelagem.
4. **🧼 Limpeza (`core/cleaning.py`)**
   - Pipeline configurável (`clean_dataset`) com:
     - Conversão automática de datas (`_try_parse_dates`)
     - Padronização/trim de strings (`_trim_strings`)
     - Remoção de colunas constantes (`_drop_constant_cols`)
     - Imputação de valores ausentes (numéricos e categóricos)
     - Tratamento de outliers via IQR (`_clip_outliers_iqr`)
   - Download direto do dataset tratado em `.csv`.
5. **🧾 Relatório (`core/report.py`)**
   - Exportação de relatório consolidado em **HTML** (`build_html_report`) e **PDF** (`build_pdf_report` com `ReportLab` + `Kaleido` para embutir gráficos Plotly).

> O pacote `core/` também inclui módulos auxiliares de Q&A sobre o dataset (`llm_chat.py`, `offline_chat.py` e `fallback_chat.py`) com suporte opcional à API da OpenAI e fallback offline.

---

## Estrutura do Projeto

```text
InsightMind/
├── app.py                   # Aplicação principal Streamlit (5 abas + cache)
├── core/
│   ├── __init__.py
│   ├── loader.py            # Leitura inteligente de CSV (encoding e separador)
│   ├── profiler.py          # Resumo estatístico e métricas de qualidade
│   ├── visuals.py           # Gráficos Plotly sob demanda e figuras para relatório
│   ├── insights.py          # Diagnóstico automático e recomendações
│   ├── cleaning.py          # Pipeline de limpeza, imputação e clipping IQR
│   ├── report.py            # Geração de relatórios HTML e PDF
│   ├── llm_chat.py          # Integração opcional de chat com OpenAI
│   ├── offline_chat.py      # Respostas analíticas offline
│   └── fallback_chat.py     # Fallback determinístico de perguntas
├── requirements.txt         # Dependências Python
├── runtime.txt              # Versão alvo de runtime (python-3.11)
├── LICENSE                  # Licença MIT
└── README.md                # Documentação
```

---

## Instalação

> **Runtime recomendado:** Python **3.11** (conforme `runtime.txt`).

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

Execute o dashboard:
```bash
python -m streamlit run app.py
```

### Fluxo Recomendado
1. Faça upload do seu arquivo `.csv` (o `load_csv_smart` detecta automaticamente encoding e separador).
2. Confira o preview e inspecione **📌 Resumo** e **✅ Diagnóstico**.
3. Acesse **📈 Gráficos** e clique para gerar as visualizações apenas quando necessário.
4. Na aba **🧼 Limpeza**, aplique as transformações desejadas e baixe o CSV tratado.
5. Na aba **🧾 Relatório**, exporte o relatório executivo em **HTML** ou **PDF**.

---

## Observações Técnicas

- Para exportar gráficos Plotly dentro do PDF, o pacote **`kaleido`** precisa estar instalado no mesmo ambiente.
- Em arquivos CSV muito grandes, reduza o limite de linhas do preview na barra lateral para manter a interface responsiva.
