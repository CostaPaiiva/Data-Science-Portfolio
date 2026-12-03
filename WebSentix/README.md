# WebSentix

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white">
  <img alt="Transformers" src="https://img.shields.io/badge/HuggingFace-XLM--RoBERTa-FFD21E?logo=huggingface&logoColor=black">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white">
  <img alt="Pytest" src="https://img.shields.io/badge/Tests-Pytest-0A9EDC?logo=pytest&logoColor=white">
</p>

Aplicação web em **FastAPI + Jinja2** para análise de sentimentos em português (e multilíngue) a partir de **texto livre, URLs e documentos (`.txt`, `.pdf`, `.docx`)** — com extração de palavras-chave via **YAKE**, resumo extrativo, histórico em JSON, API REST documentada e exportação em **PDF, TXT e Excel**.

---

## Visão Geral

| Aspecto | Detalhes |
|---|---|
| **Objetivo** | Analisar sentimentos, polaridade e termos-chave de textos, páginas web e documentos |
| **Modelo NLP** | `cardiffnlp/twitter-xlm-roberta-base-sentiment` (HuggingFace Transformers) |
| **Stack principal** | `FastAPI`, `Jinja2`, `Transformers`, `PyTorch`, `YAKE`, `BeautifulSoup4`, `ReportLab`, `OpenPyXL` |
| **Entradas** | Texto manual, URLs HTTP/HTTPS e arquivos `.txt`, `.pdf`, `.docx` |
| **Saídas** | Interface web, endpoints JSON, histórico local e exportação em **PDF / TXT / Excel** |

---

## Arquitetura da Aplicação

```mermaid
flowchart LR
    A[Texto / URL / PDF / DOCX] --> B[Routers: pages.py & api.py]
    B --> C[content_extractor.py / file_reader_service.py]
    C --> D[text_cleaner.py]
    D --> E[sentiment_service.py<br/>XLM-RoBERTa + YAKE]
    E --> F[history_service.py<br/>data/analysis_history.json]
    E --> G[export_service.py<br/>PDF / TXT / Excel]
```

---

## Principais Funcionalidades

- **Múltiplas fontes de entrada**:
  - Texto colado diretamente na interface ou enviado via API.
  - Extração automática de conteúdo de URLs (`httpx` / `requests` + `BeautifulSoup4` + `lxml`).
  - Upload e leitura de arquivos **`.txt`**, **`.pdf`** (`pypdf`) e **`.docx`** (`python-docx`).
- **Análise NLP & Sumarização**:
  - Classificação em **positivo**, **negativo** ou **neutro** com score de confiança e polaridade.
  - Extração de palavras-chave com **YAKE** e resumo extrativo.
- **Histórico & Exportação**:
  - Persistência local em JSON (`data/analysis_history.json`).
  - Exportação do último resultado em **PDF** (`ReportLab`), **TXT** e **Excel** (`OpenPyXL`), além de exportação completa do histórico em Excel.
- **Pronto para produção**:
  - Configuração tipada via `.env` com `pydantic-settings`.
  - Containerização via `Dockerfile` (`python:3.11-slim`).
  - Suíte de testes unitários com `pytest`.

---

## Estrutura do Projeto

```text
WebSentix/
├── app/
│   ├── config/          # Settings tipadas (pydantic-settings / .env)
│   ├── models/          # Schemas Pydantic
│   ├── routers/         # Rotas HTML (pages.py), API (api.py) e exports (exports.py)
│   ├── services/        # Extração web, leitura de arquivos, NLP, histórico e exportação
│   ├── static/          # CSS e JS
│   ├── templates/       # Templates Jinja2 (base, index e partials)
│   └── utils/           # Logger, limpeza de texto e validadores
├── tests/               # Testes unitários (pytest)
├── data/                # Persistência local do histórico
├── .env.example         # Variáveis de ambiente de exemplo
├── Dockerfile           # Imagem Docker (Python 3.11-slim)
├── requirements.txt     # Dependências fixadas
├── run.py               # Entrypoint local
└── README.md            # Documentação
```

---

## Instalação Local

**Windows (PowerShell/CMD):**
```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -U pip
python -m pip install -r requirements.txt
copy .env.example .env
```

**Linux / macOS:**
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
cp .env.example .env
```

### Principais Variáveis de Ambiente (`.env`)

| Variável | Padrão | Descrição |
|---|---|---|
| `MODEL_NAME` | `cardiffnlp/twitter-xlm-roberta-base-sentiment` | Modelo HuggingFace para sentimento |
| `REQUEST_TIMEOUT` | `12` | Timeout (s) para scraping de URLs |
| `MAX_CONTENT_CHARS` | `12000` | Limite de caracteres processados |
| `HISTORY_FILE` | `data/analysis_history.json` | Caminho do histórico local |

---

## Como Executar

```bash
python run.py
```
Ou diretamente com Uvicorn:
```bash
uvicorn app.main:app --reload
```
Acesse **`http://127.0.0.1:8000`** (documentação interativa da API em `/docs`).

### Executando com Docker
```bash
docker build -t websentix .
docker run -p 8000:8000 websentix
```

---

## Endpoints Principais

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/` | Interface web principal (Jinja2) |
| `POST` | `/api/analyze` | Análise enviada via formulário HTML |
| `POST` | `/api/analyze/json` | Análise programática com retorno JSON |
| `GET` | `/exports/latest/pdf` | Exporta o último resultado em PDF |
| `GET` | `/exports/latest/txt` | Exporta o último resultado em TXT |
| `GET` | `/exports/latest/excel` | Exporta o último resultado em Excel |
| `GET` | `/exports/history/excel` | Exporta o histórico completo em Excel |
| `GET` | `/health` | Healthcheck da aplicação |

---

## Testes

Com as dependências instaladas no ambiente virtual:
```bash
pytest -q
```
Cobre extração de conteúdo (`test_content_extractor.py`), leitura de arquivos (`test_file_reader_service.py`), serviço de sentimento (`test_sentiment_service.py`) e limpeza de texto (`test_text_cleaner.py`).

---

## Limitações Conhecidas

- Páginas protegidas por anti-bot ou renderizadas exclusivamente via JavaScript podem bloquear ou limitar a extração via HTTP.
- PDFs escaneados como imagem exigem OCR (não incluído nesta versão).
- O resumo gerado é extrativo e heurístico, e o modelo multilíngue pode se beneficiar de fine-tuning para jargões muito específicos.
