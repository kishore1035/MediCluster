# 🏥 MediCluster — AI Clinical Decision Support & Patient Risk Stratification Platform

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Vite](https://img.shields.io/badge/Vite-5.1-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.2-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Ollama](https://img.shields.io/badge/Ollama-LLM%20Copilot-black?logo=ollama&logoColor=white)](https://ollama.com/)

**An end-to-end, multi-modal clinical decision support system combining unsupervised risk clustering, DenseNet-121 chest pathology vision, LSTM/Prophet vital forecasting, NLP clinical notes analysis, SHAP explainability, and ARIA emergency ambulance dispatch.**

[Overview](#-overview) •
[Key Features](#-comprehensive-features) •
[Architecture](#-system-architecture) •
[Quick Start](#-quick-start) •
[API Reference](#-api-reference) •
[Project Structure](#-project-structure)

<br/>

![MediCluster Banner](medicluster/image.png)

</div>

---

## 🌟 Overview

Modern healthcare systems face severe triage bottlenecks, unstructured medical notes, imaging backlogs, and delayed emergency response. **MediCluster** bridges these gaps by providing clinicians and emergency responders with an intelligent, multi-tier clinical intelligence platform:

1. **Unsupervised Patient Risk Stratification**: Automatically groups patient cohorts into 4 risk tiers (**Low**, **Moderate**, **High**, **Critical**) from raw physiological vitals without requiring pre-labeled training data.
2. **Explainable AI (XAI)**: Demystifies machine learning predictions with SHAP (SHapley Additive exPlanations) values and ANOVA / Mutual Information feature ranking so clinicians understand *why* a patient is marked at-risk.
3. **Deep Learning Medical Imaging**: Classifies 15+ pathologies from chest X-rays using DenseNet-121 (TorchXRayVision) with Grad-CAM visual heatmaps.
4. **Physiological Forecasting & Early Warning**: Detects clinical deterioration hours in advance using LSTM neural networks, Facebook Prophet, and MEWS/NEWS2 scoring.
5. **Clinical Notes NLP**: Parses unstructured doctor notes to extract symptoms, ICD-10 diagnostic codes, and medication interaction safety warnings.
6. **ARIA Emergency Ambulance Dispatch**: Coordinates emergency dispatch in the "golden hour" with real-time GPS fleet tracking, OSRM routing, hospital bed capacity awareness, and mass-casualty (MCI) triage boards.
7. **RAG Clinical Copilot**: Natural-language conversational Q&A over patient cohorts powered by local or cloud LLMs (Ollama, Nemotron, Gemma, Qwen, DeepSeek).

---

## 🚀 Comprehensive Features

### 1. 🔬 Unsupervised Risk Stratification & Clustering
- **4 Clustering Algorithms**:
  - **K-Means**: Fast centroid partitioning with customizable cluster counts ($k$).
  - **DBSCAN**: Density-based spatial clustering capable of discovering arbitrary cluster shapes and isolating outliers.
  - **Hierarchical (Agglomerative)**: Ward/average linkage with interactive D3-rendered dendrograms and dynamic cut-height slicing.
  - **Gaussian Mixture Models (GMM)**: Soft probabilistic cluster assignments and covariance estimation.
- **Dimensionality Reduction & Visualization**:
  - **PCA**: Real-time principal component projection onto interactive 2D scatter plots color-coded by risk tier.
  - **UMAP & t-SNE**: Non-linear manifold projections for complex high-dimensional patient distributions.
- **Cluster Quality Metrics**: Real-time computation of **Silhouette Score**, **Davies-Bouldin Index**, and **Calinski-Harabasz Index**.
- **Automated Risk Labeling**: Converts mathematical clusters into standardized clinical risk tiers (**Low**, **Moderate**, **High**, **Critical**) based on physiological biomarker deviations.

### 2. 🧠 Explainable AI & AutoML
- **SHAP Feature Attribution**: Generates local and global feature importance scores showing exactly how biomarkers (e.g., blood pressure, glucose, SpO2) shift risk scores.
- **AutoML Optimal-K Selector**: Automated Elbow Method and Silhouette sweeps to identify the mathematically optimal cluster count.
- **Discriminative Feature Ranking**: Ranks patient vitals by discriminative power using ANOVA F-statistic and Mutual Information (MI).
- **Isolation Forest Anomaly Detection**: Uncovers clinically anomalous or outlier patients who deviate sharply from the general population.
- **Supervised Baseline Classifier**: Rapid baseline model training (Random Forest, Logistic Regression, XGBoost) for labeled datasets with confusion matrices and ROC-AUC curves.

### 3. 🩻 Medical Imaging AI & Pathology Vision
- **TorchXRayVision DenseNet-121**: Pretrained deep convolutional neural network for detecting 15+ chest pathologies:
  - *Pneumothorax, Atelectasis, Cardiomegaly, Infiltration, Consolidation, Effusion, Pneumonia, Edema, Nodule, Mass, Hernia*, and more.
- **PyTorch Grad-CAM Heatmaps**: Computes activation gradient heatmaps overlaid onto radiographs to highlight exact anatomical areas driving model predictions.
- **DICOM & Standard Formats**: Native support for hospital DICOM (.dcm) files, JPEG, and PNG.
- **Multimodal LLM Second Opinion**: Integration with multimodal vision models (Gemma-3/4, Qwen-VL, LLaVA, Pixtral) for natural language radiological reporting.

### 4. 📈 Vital Signs Forecasting & Early Deterioration Warning
- **LSTM Deep Forecasting**: Multi-step recurrent vital prediction for SpO2, heart rate, blood pressure, and respiratory rate.
- **Facebook Prophet Decomposition**: Trend, seasonality, and anomaly boundary forecasting for patient vital histories.
- **Clinical Early Warning Scores**:
  - **MEWS** (Modified Early Warning Score)
  - **NEWS2** (National Early Warning Score 2)
  - Automatic escalation alerts for patients nearing septic or hemodynamic collapse.

### 5. 📝 Clinical NLP & Prescription Intelligence
- **Clinical Notes Analyzer**: Extracts clinical entities, diagnoses, and medical trajectories from unstructured EHR clinical notes.
- **ICD-10 Mapping**: Automatically maps documented conditions to standardized billing and diagnostic ICD-10 codes.
- **Symptom & Triage Extractor**: Flags emergency keywords (e.g., chest pain, shortness of breath, sudden numbness) for immediate triage escalation.
- **Drug-Drug Interaction Checker**: Evaluates co-prescribed medications against a comprehensive clinical interaction database, warning of adverse reactions.
- **Prescription to Reminders**: Converts unstructured doctor orders into automated, scheduled medication reminders with SMS/push-ready adherence alerts.

### 6. 🚑 ARIA Emergency Dispatch & MCI Triage
- **Real-Time Ambulance Fleet Tracking**: Live GPS telemetry of available, en-route, and on-scene emergency units.
- **OSRM Intelligent Routing**: Road-network travel time estimation considering traffic and urgent priority.
- **Hospital Bed Capacity Awareness**: Dynamically balances patient routing based on emergency department (ED) and ICU bed availability.
- **Mass Casualty Incident (MCI) Board**:
  - START triage color-tagging (**Green / Minor**, **Yellow / Delayed**, **Red / Immediate**, **Black / Expectant**).
  - Voice-to-triage transcription powered by LLMs for field EMTs.

### 7. 🤖 RAG Clinical Assistant & Copilot
- **Vector Search RAG**: FAISS-indexed vector store with TF-IDF fallback for natural language querying over patient cohorts.
- **Private Local LLM Execution**: Out-of-the-box support for **Ollama** (Nemotron, Gemma, Mistral, Qwen, DeepSeek) for complete patient data privacy, with optional cloud fallback.
- **Clinical Cohort Summarization**: Instant plain-English narrative summaries of patient clusters and treatment recommendations.

---

## 🏛️ System Architecture

MediCluster operates on a decoupled microservices architecture designed for resilience, modularity, and high throughput:

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             PRESENTATION LAYER (Browser)                         │
│   React 18 (Vite) + Tailwind CSS + Recharts + D3.js + Leaflet Maps               │
│   • Dashboard Page        • Clinical AI Copilot     • Medical Imaging AI         │
│   • Algorithm Selector    • Population Risk Board   • ARIA Ambulance Dispatch    │
└────────────────────────────────────────┬─────────────────────────────────────────┘
                                         │ REST (JSON / Multipart)  Port 3000 -> 5000
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY & BUSINESS LOGIC                           │
│                          Node.js + Express.js (Port 5000)                        │
│   • Authentication & RBAC                    • Patient & Dataset Management      │
│   • Multi-Model LLM Orchestration (Ollama)   • Dispatch & Triage Controllers     │
│   • Graceful Degradation (In-Memory Fallback)• File Uploads & GridFS Storage     │
└───────────────────────┬─────────────────────────────────┬────────────────────────┘
                        │                                 │
                 Port 27017                               │ Port 8080 (REST)
                        ▼                                 ▼
         ┌──────────────────────────────┐  ┌───────────────────────────────────────┐
         │       DATABASE LAYER         │  │           PYTHON ML ENGINE            │
         │          MongoDB 6           │  │          Flask 3.0 (Port 8080)        │
         │   • Datasets                 │  │  • Scikit-Learn: K-Means, GMM, DBSCAN │
         │   • ClusterResults           │  │  • PyTorch: DenseNet-121, Grad-CAM    │
         │   • Ambulances & Hospitals   │  │  • LSTM & Prophet: Vital Forecasting  │
         │   • Patient Records          │  │  • SHAP & Isolation Forest            │
         └──────────────────────────────┘  │  • SpaCy & BioBERT Clinical NLP       │
                                           │  • FAISS Vector Store RAG             │
                                           └───────────────────────────────────────┘
```

---

## 📁 Project Structure

```
medicluster/
├── medicluster/
│   ├── frontend/                   # React 18 + Vite frontend application
│   │   ├── src/
│   │   │   ├── components/         # Reusable UI components (Dendrogram, ScatterPlot, etc.)
│   │   │   ├── pages/              # Main routes (Dashboard, Imaging, Dispatch, Copilot)
│   │   │   ├── api/                # Axios API client bindings
│   │   │   └── data/               # Bundled sample patient cohort (100 patients)
│   │   ├── vite.config.js          # Vite configuration with backend proxy
│   │   └── package.json
│   │
│   ├── backend/                    # Node.js + Express API gateway
│   │   ├── routes/                 # Express route handlers (/cluster, /ai, /dispatch, etc.)
│   │   ├── models/                 # Mongoose schemas (Dataset, ClusterResult, Ambulance)
│   │   ├── utils/                  # Row serializers, Ollama LLM provider client
│   │   ├── server.js               # Entry point with zero-config DB fallback
│   │   └── package.json
│   │
│   ├── ml-engine/                  # Python Flask Machine Learning microservice
│   │   ├── clustering/             # K-Means, DBSCAN, Hierarchical, GMM implementations
│   │   ├── preprocessing/          # Imputation, RobustScaler, PCA pipelines
│   │   ├── explainability/         # SHAP value calculators & feature importance
│   │   ├── imaging/                # TorchXRayVision DenseNet-121 & Grad-CAM visualizer
│   │   ├── forecasting/            # LSTM & Prophet time-series vitals models + MEWS
│   │   ├── nlp/                    # Clinical notes analyzer, symptom extractor, ICD-10
│   │   ├── chatbot/                # FAISS vector store and RAG pipeline
│   │   ├── anomaly/                # Isolation Forest outlier detection
│   │   ├── risk/                   # Advanced longitudinal risk profiler & timeline
│   │   ├── app.py                  # Flask REST API server (Port 8080)
│   │   └── requirements.txt
│   │
│   ├── sample_chest_xrays/         # Sample radiographs for imaging tests
│   ├── sample_patients.csv         # 100-patient sample vitals CSV
│   └── docker-compose.yml          # Multi-container orchestration
│
├── ambulance-dispatch/             # Standalone emergency coordination system
│   ├── backend/                    # Dispatch WebSocket and OSRM engine
│   ├── frontend/                   # Real-time dispatcher dashboard
│   └── mobile/                     # Mobile EMT application
│
└── docs/                           # Architectural diagrams and documentation
```

---

## ⚡ Quick Start

You can run MediCluster either via **Docker Compose** or directly on your local system.

### Option A: Docker Compose (Recommended for Production)

```bash
# 1. Navigate to the medicluster directory
cd medicluster

# 2. Build and launch all services
docker compose up --build

# 3. Open your browser
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000
# ML Engine: http://localhost:8080
```

---

### Option B: Local Development (Without Docker)

#### Prerequisites
- **Node.js**: v18+ (tested on Node v20/v24)
- **Python**: v3.10+ (tested on Python 3.10 - 3.14)
- **MongoDB** *(Optional)*: If MongoDB is not running, MediCluster automatically switches to **zero-config in-memory mode** using the bundled 100-patient sample dataset.

#### 1. Start the Python ML Engine
```bash
cd medicluster/ml-engine

# Create & activate virtual environment (optional)
python -m venv venv
# Windows:
.\venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
# Or core ML packages:
pip install flask flask-cors pandas scikit-learn numpy scipy

# Launch ML Engine (runs on port 8080)
python app.py
```

#### 2. Start the Node.js Backend API
```bash
cd medicluster/backend

# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Launch backend (runs on port 5000)
npm run dev
# or
node server.js
```

#### 3. Start the React Frontend
```bash
cd medicluster/frontend

# Install dependencies
npm install

# Launch Vite dev server (runs on port 3000)
npm run dev
```

Visit **[http://localhost:3000](http://localhost:3000)** in your browser!

---

## ⚙️ Configuration Reference

Configure backend and ML engine settings via `medicluster/backend/.env`:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `5000` | Node.js Express server port |
| `MONGO_URI` | `mongodb://localhost:27017/medicluster` | MongoDB connection string |
| `ML_ENGINE_URL` | `http://localhost:8080` | URL of the Python Flask ML Engine |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama daemon or Ollama Cloud endpoint (`https://ollama.com`) |
| `OLLAMA_API_KEY` | *empty* | API key for Ollama Cloud (leave blank for local daemon) |
| `OLLAMA_MODEL` | `nemotron-mini` | Default text LLM for clinical explanations |
| `OLLAMA_VISION_MODEL` | `minimax-m3:cloud` | Default multimodal vision model for X-rays |

---

## 📡 Key API Endpoints

### 🩺 Clustering & Risk Analytics
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/cluster` | Run K-Means, DBSCAN, Hierarchical, or GMM clustering on patient cohort |
| `POST` | `/api/cluster/optimal-k` | Auto-detect optimal cluster count via Elbow & Silhouette sweep |
| `POST` | `/api/cluster/detect-anomalies` | Detect anomalous patients via Isolation Forest |
| `POST` | `/api/cluster/explain` | Compute SHAP feature importance values |
| `POST` | `/api/data/upload` | Upload CSV dataset of patient vitals |

### 🩻 Medical Imaging AI
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/media/models` | List available pathology classification models |
| `POST` | `/api/media/analyze/:fileId` | Predict 15+ pathologies from chest X-ray |
| `POST` | `/api/media/gradcam/:fileId` | Generate visual Grad-CAM localization heatmap |
| `POST` | `/api/media/ai-chat` | Interactive multimodal AI discussion on radiographic findings |

### 📝 Clinical NLP & Predictive Intelligence
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/ml/analyze-notes` | Extract clinical entities, ICD-10 codes, and trajectory |
| `POST` | `/api/ml/extract-symptoms` | Parse emergency symptoms and triage recommendations |
| `POST` | `/api/ml/forecast-vitals` | Predict future vital readings via LSTM / Prophet |
| `POST` | `/api/ai/drug-interactions` | Check contraindications and drug-drug interactions |
| `POST` | `/api/ml/ask` | RAG natural language Q&A over patient dataset |

### 🚑 ARIA Emergency Dispatch & Triage
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/dispatch/ambulances` | Get real-time status and coordinates of all ambulances |
| `POST` | `/api/dispatch/emergency` | Submit 911/emergency incident and get optimal dispatch route |
| `GET` | `/api/dispatch/hospitals` | List nearby hospitals with real-time bed capacity |
| `POST` | `/api/triage/voice` | Voice-to-triage conversion from EMT field reports |
| `POST` | `/api/triage/score` | Compute MEWS / NEWS2 scores for incoming patients |

---

## 📊 Patient Risk Scoring & Evaluation Metrics

MediCluster calculates standardized quality metrics for every clustering run:

- **Silhouette Score ($-1$ to $+1$)**: Measures how tightly grouped patients are within their cluster relative to other clusters.
- **Davies-Bouldin Index**: Lower values indicate better separation between risk tiers.
- **Calinski-Harabasz Index**: Higher ratio of between-cluster variance to within-cluster variance reflects distinct patient groups.
- **Risk Stratification Matrix**:
  - 🟢 **Low Risk**: Normal physiological vitals within standard reference bounds.
  - 🟡 **Moderate Risk**: Mildly elevated markers (pre-hypertensive, borderline tachycardia).
  - 🟠 **High Risk**: Multiple abnormal vitals requiring close clinical monitoring.
  - 🔴 **Critical Risk**: Acute physiological distress (hypoxia, hypertensive crisis, severe shock) requiring immediate intervention.

---

## 🔒 Security & HIPAA Design Principles

- **Zero-Storage Demonstration Mode**: Demonstrations run in-memory using synthetic patient cohorts without storing PHI.
- **On-Premises LLM Inference**: Fully compatible with local Ollama runtimes, ensuring patient data never leaves the hospital perimeter.
- **Robust Input Sanitization**: Defensive boundary checks and type validation across all REST inputs.
- **Graceful Error Recovery**: All ML components feature automatic fallbacks (rule-based heuristic baselines) if specialized neural network weights or hardware accelerators are unavailable.

---

## 🤝 Contributing

Contributions, bug reports, and feature proposals are welcome!
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/clinical-feature`)
3. Commit your changes (`git commit -m 'Add new clinical feature'`)
4. Push to the branch (`git push origin feature/clinical-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">
  <sub>Built with ❤️ by the MediCluster Team for modern healthcare providers.</sub>
</div>