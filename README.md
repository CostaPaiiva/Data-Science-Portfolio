# Data Science Portfolio

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-Apps-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-APIs-009688?logo=fastapi&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/ML-Scikit--learn%20%26%20PyCaret-F7931E?logo=scikit-learn&logoColor=white">
  <img alt="NLP & CV" src="https://img.shields.io/badge/AI-NLP%20%26%20Computer%20Vision-6E40C9">
</p>

Curated portfolio of applied **Data Science, Machine Learning, NLP, Computer Vision, and Web Analytics** projects — designed for fast technical review, reproducible execution, and clear end-to-end delivery.

---

## Portfolio Map

```mermaid
flowchart TB
    Root[Data-Science-Portfolio] --> ML[Machine Learning & AutoML]
    Root --> NLP[NLP & Text Analytics]
    Root --> CV[Computer Vision]
    Root --> EDA[Data Profiling & BI]

    ML --> FML[FabricadeModelosML<br/>PyCaret + SHAP + Streamlit]
    ML --> MLB[Machine_Learning<br/>7 Classic ML Notebooks]

    NLP --> WSX[WebSentix<br/>FastAPI + XLM-RoBERTa + Docker]
    NLP --> W2E[Web2Excel_Insights<br/>spaCy + TF-IDF + Excel]

    CV --> FV[FastVision<br/>YOLO11 + OpenCV LBPH + SQLite]
    CV --> VC[Visao_computacional<br/>CV Index / Experiments]

    EDA --> IM[InsightMind<br/>Auto-Profiling + Plotly + PDF]
```

---

## Projects

| Project | Domain | Stack | Highlights |
|---|---|---|---|
| **[FabricadeModelosML](./FabricadeModelosML)** | AutoML & Tabular ML | `Streamlit`, `PyCaret`, `SHAP`, `ReportLab` | End-to-end CSV-to-model studio comparing 30+ models, dataset health checks (*Hard Mode*), CV vs. Holdout validation, PDF reports, and a dedicated prediction app (`predict_app.py`). |
| **[FastVision](./FastVision)** | Computer Vision | `Streamlit`, `YOLO11`, `OpenCV`, `SQLite` | Real-time object detection (`yolo11n/s`) and Haar Cascade + LBPH face recognition over Webcam/RTSP streams, with SQLite person gallery and CSV/JSON/video export. |
| **[InsightMind](./InsightMind)** | EDA & Data Quality | `Streamlit`, `Pandas`, `Plotly`, `Kaleido`, `ReportLab` | Smart CSV loader, cached quality metrics, on-demand Plotly charts, configurable cleaning pipeline (imputation + IQR clipping), and HTML/PDF report generation. |
| **[WebSentix](./WebSentix)** | NLP & Web API | `FastAPI`, `Transformers`, `YAKE`, `Jinja2`, `Docker`, `Pytest` | Multilingual sentiment analysis (`XLM-RoBERTa`) across text, URLs, `.txt`, `.pdf`, and `.docx` files, with JSON history, REST endpoints, and PDF/TXT/Excel exports. |
| **[Web2Excel_Insights](./Web2Excel_Insights)** | Web Extraction & NLP | `Streamlit`, `BeautifulSoup4`, `spaCy`, `scikit-learn`, `OpenPyXL` | Batch URL scraper that cleans HTML, extracts metadata, runs `pt_core_news_sm` NER + TF-IDF summarization, and exports structured `insights.csv` / `insights.xlsx`. |
| **[Machine_Learning](./Machine_Learning)** | ML Foundations | `Jupyter`, `scikit-learn`, `Seaborn`, `NLTK` | 7 hands-on notebooks covering Linear Regression, Logistic Regression, Naive Bayes (NLP), SVM, K-Means Clustering, and Decision Trees with HTML EDA reports. |
| **[Visao_computacional](./Visao_computacional)** | Computer Vision | `OpenCV` | Directory reserved for foundational CV experiments; points to **[FastVision](./FastVision)** for the full implementation. |

---

## Technical Profile Demonstrated

| Area | Evidence Across Projects |
|---|---|
| **Machine Learning & AutoML** | Automated 30+ model benchmarking, SHAP explainability, overfitting checks, and foundational supervised/unsupervised algorithms. |
| **Natural Language Processing** | Transformer-based sentiment classification (`XLM-RoBERTa`), `spaCy` NER, `YAKE` & `TF-IDF` keyword extraction, and extractive summarization. |
| **Computer Vision** | Real-time `YOLO11` object detection, `OpenCV` Haar Cascade + LBPH face recognition, and RTSP/Webcam stream handling. |
| **Data Engineering & Quality** | Smart CSV encoding/delimiter inference, automated cleaning pipelines, IQR outlier clipping, and SQLite/JSON persistence. |
| **Web Apps, APIs & Packaging** | Interactive `Streamlit` apps, modular `FastAPI` + `Jinja2` services, `Docker` containerization, and `pytest` unit tests. |

---

## Repository Structure

```text
Data-Science-Portfolio/
├── FabricadeModelosML/     # AutoML studio + prediction app
├── FastVision/             # Real-time YOLO11 + LBPH face recognition
├── InsightMind/            # Automated EDA, cleaning, and HTML/PDF reporting
├── Machine_Learning/       # 7 foundational ML & NLP notebooks
├── Visao_computacional/    # CV study directory (links to FastVision)
├── Web2Excel_Insights/     # Batch web scraping + NLP to CSV/Excel
├── WebSentix/              # FastAPI sentiment analysis service + Docker + tests
└── README.md
```

---

## Quick Start

Each project is self-contained with its own `README.md` and `requirements.txt`.

```bash
# 1. Navigate to a project folder
cd WebSentix   # or FabricadeModelosML, FastVision, InsightMind, Web2Excel_Insights

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
# source .venv/bin/activate

# 3. Install dependencies
python -m pip install -U pip
python -m pip install -r requirements.txt

# 4. Run the application
python -m streamlit run app.py   # for Streamlit apps
# or: python run.py              # for WebSentix (FastAPI)
```

---

## Contact

- **GitHub:** [CostaPaiiva](https://github.com/CostaPaiiva)
- **LinkedIn:** [thiagopaiiva](https://www.linkedin.com/in/thiagopaiiva/)
