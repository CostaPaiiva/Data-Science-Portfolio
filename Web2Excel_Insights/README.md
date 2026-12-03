# Web2Excel Insights

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="spaCy" src="https://img.shields.io/badge/NLP-spaCy%20%2B%20TF--IDF-09A3D5?logo=spacy&logoColor=white">
  <img alt="Excel" src="https://img.shields.io/badge/Export-CSV%20%26%20Excel-217346?logo=microsoftexcel&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

Aplicação **Streamlit** para extração automatizada de conteúdo web e análise de texto com **NLP (spaCy + TF-IDF)**, transformando múltiplas URLs em planilhas estruturadas prontas para download em **CSV** (`insights.csv`) e **Excel** (`insights.xlsx`).

---

## Visão Geral

| Aspecto | Detalhes |
|---|---|
| **Objetivo** | Coletar páginas web em lote e extrair insights textuais estruturados |
| **Stack principal** | `Streamlit`, `Requests`, `BeautifulSoup4`, `spaCy`, `scikit-learn`, `Pandas`, `OpenPyXL` |
| **Entrada** | Lista de URLs (uma por linha) |
| **Saídas** | Tabela interativa + exportação em `insights.csv` (`utf-8-sig`) e `insights.xlsx` |

---

## Arquitetura do Pipeline

```mermaid
flowchart LR
    A[Lista de URLs] --> B[Requests - Download HTML]
    B --> C[BeautifulSoup - Limpeza & Metadados]
    C --> D[spaCy pt_core_news_sm - NER & Stopwords]
    C --> E[TfidfVectorizer - Keywords & Resumo]
    D --> F[DataFrame Estruturado]
    E --> F
    F --> G[insights.csv / insights.xlsx]
```

---

## Colunas Geradas na Exportação

Para cada URL processada, o `extrair_insights` gera um registro com as seguintes colunas:

- **Identificação & Metadados**: `URL`, `Título`, `Descrição`
- **Conteúdo & Resumo**: `Texto Completo`, `Resumo` (sumarização extrativa via TF-IDF sem necessidade de LLM)
- **Tópicos & NLP**: `Palavras-chave`, `Temas` (unigramas e bigramas), `Entidades (Top)`, `Entidades por Tipo` (NER via spaCy) e `Top Palavras Frequentes`
- **Métricas de Leitura**: `Palavras`, `Frases`, `Leitura (min)`

---

## Estrutura do Projeto

```text
Web2Excel_Insights/
├── app.py              # Aplicação Streamlit (coleta, NLP, TF-IDF e exportação)
├── requirements.txt    # Dependências Python
├── LICENSE             # Licença MIT
└── README.md           # Documentação
```

---

## Instalação

**Windows (PowerShell/CMD):**
```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -U pip
python -m pip install -r requirements.txt
python -m spacy download pt_core_news_sm
```

**Linux / macOS:**
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
python -m spacy download pt_core_news_sm
```

---

## Como Usar

```bash
python -m streamlit run app.py
```

1. Cole uma ou mais URLs na caixa de texto (uma por linha).
2. Clique em **Coletar Insights** para processar todas as páginas.
3. Visualize a tabela gerada na tela.
4. Faça o download em **📥 Baixar CSV** (`insights.csv`) ou **📥 Baixar Excel** (`insights.xlsx`, aba `Insights`).

---

## Limitações e Solução de Problemas

| Situação | Motivo / Solução |
|---|---|
| `Can't find model 'pt_core_news_sm'` | Execute `python -m spacy download pt_core_news_sm` no ambiente ativo |
| Pouco texto extraído em uma URL | Páginas SPA/renderizadas exclusivamente via JavaScript podem não expor conteúdo no HTML estático |
| Erro HTTP / bloqueio (403/503) | Sites com proteção anti-bot (ex.: Cloudflare) podem bloquear requisições diretas via `requests` |
| Acentuação no Excel ao abrir CSV | O app exporta em `utf-8-sig`; caso o Excel não reconheça automaticamente, prefira baixar diretamente o `.xlsx` |
