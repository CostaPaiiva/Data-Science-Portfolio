# FastVision

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="YOLO11" src="https://img.shields.io/badge/Ultralytics-YOLO11-00FFFF">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-Haar%20%2B%20LBPH-5C3EE8?logo=opencv&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Local%20DB-003B57?logo=sqlite&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

Aplicação local de **Visão Computacional em Tempo Real** construída com **Streamlit**, **Ultralytics YOLO11** e **OpenCV**, unindo detecção de objetos, cadastro e reconhecimento facial (Haar Cascade + LBPH), persistência em SQLite e exportação de eventos em **CSV**, **JSON** e vídeo anotado.

---

## Visão Geral

| Aspecto | Detalhes |
|---|---|
| **Foco** | Visão computacional local em tempo real (Webcam / RTSP) |
| **Detecção de Objetos** | Ultralytics YOLO11 (`yolo11n.pt` e `yolo11s.pt`) |
| **Reconhecimento Facial** | Haar Cascade + LBPH (`opencv-contrib-python`) |
| **Persistência** | Banco SQLite (`data/app.db`) + galeria local de imagens |
| **Saídas** | Stream anotado, gravação de vídeo e logs em `CSV` / `JSON` |

---

## Arquitetura Modular

```mermaid
flowchart LR
    A[Webcam / Stream RTSP] --> B[app.py - Interface Streamlit]
    B --> C[yolo_backend.py - YOLO11]
    B --> D[face_recog.py - Haar + LBPH]
    D --> E[db.py - SQLite people/images]
    C --> F[Frame Anotado + Logs]
    D --> F
    F --> G[exporters.py - CSV / JSON / Vídeo]
```

---

## Principais Funcionalidades

- **Detecção de Objetos com YOLO11 (`yolo_backend.py`)**:
  - Suporte aos pesos `yolo11n.pt` (mais rápido em CPU) e `yolo11s.pt` (maior precisão).
  - Parâmetros configuráveis via `PredictConfig`: `conf`, `iou`, `imgsz`, `max_det`, filtro de classes e seleção de dispositivo (`cpu` / `cuda`).
- **Cadastro e Reconhecimento Facial (`face_recog.py` + `db.py`)**:
  - Cadastro de pessoas e gerenciamento de imagens em **SQLite** (`people` e `images` em `data/app.db`).
  - Detecção de faces com **Haar Cascade** (`assets/haarcascade_frontalface_default.xml`) e pré-processamento `160x160` em escala de cinza.
  - Treinamento local de reconhecedor **LBPH** (`cv2.face.LBPHFaceRecognizer_create`) com ajuste de `threshold` de distância para classificar rostos conhecidos vs. `desconhecido`.
- **Monitoramento Live & Exportação (`app.py` + `exporters.py`)**:
  - Captura via **Webcam** local ou URL **RTSP**.
  - Gravação opcional de vídeo anotado.
  - Exportação estruturada das detecções por frame em **CSV** (`export_csv`) e **JSON** (`export_json`).

---

## Estrutura do Projeto

```text
FastVision/
├── app.py                                   # Aplicação principal Streamlit (abas Cadastro e Live)
├── yolo_backend.py                          # Wrapper Ultralytics YOLO e PredictConfig
├── face_recog.py                            # Detecção (Haar Cascade) e reconhecimento (LBPH)
├── db.py                                    # Camada SQLite (pessoas e caminhos de imagens)
├── exporters.py                             # Exportação de registros em CSV e JSON
├── assets/
│   └── haarcascade_frontalface_default.xml  # Classificador Haar Cascade para faces
├── yolo11n.pt                               # Pesos YOLO11 Nano
├── yolo11s.pt                               # Pesos YOLO11 Small
├── requirements.txt                         # Dependências Python
├── LICENSE                                  # Licença do projeto
└── README.md                                # Documentação
```

---

## Requisitos

- **Python 3.10+**
- Webcam local ou câmera/stream compatível com **RTSP**
- Pesos YOLO11 (`yolo11n.pt` ou `yolo11s.pt`) na raiz do projeto
- Arquivo `assets/haarcascade_frontalface_default.xml`

> **Importante:** utilize apenas `opencv-contrib-python` (não `opencv-python`), pois o algoritmo **LBPH** depende do módulo `cv2.face`.

---

## Instalação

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

Inicie a aplicação Streamlit:
```bash
python -m streamlit run app.py
```
Acesse no navegador o endereço exibido no terminal (por padrão, `http://localhost:8501`).

### Fluxo Recomendado
1. **Aba Cadastro**: cadastre o nome da pessoa e envie imagens com o rosto bem visível.
2. **Treinamento**: atualize/treine o reconhecedor facial LBPH com as amostras salvas no SQLite.
3. **Aba Live**: selecione a fonte de vídeo (**Webcam** ou **RTSP**).
4. **Ajustes na Sidebar**: escolha o modelo (`yolo11n.pt` ou `yolo11s.pt`), `conf`, `iou`, `imgsz` e o `threshold` do reconhecimento facial.
5. **Captura e Exportação**: inicie o stream e exporte os registros em **CSV/JSON** ou grave o vídeo anotado.

---

## Solução de Problemas

| Erro / Sintoma | Causa provável | Como resolver |
|---|---|---|
| `ModuleNotFoundError: ultralytics` | Dependências instaladas fora do ambiente ativo | Ative a `.venv` e execute `pip install -r requirements.txt` |
| `AttributeError: module 'cv2' has no attribute 'face'` | `opencv-python` instalado no lugar do `contrib` | Desinstale `opencv-python` e instale `opencv-contrib-python` |
| `FileNotFoundError` no Haar Cascade | XML ausente em `assets/` | Confirme `assets/haarcascade_frontalface_default.xml` |
| FPS baixo em CPU | Modelo pesado ou resolução alta | Use `yolo11n.pt` e reduza `imgsz` para `416` ou `480` |
