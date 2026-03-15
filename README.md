<div align="center">

# 🧠 DeepCSAT
### eCommerce Customer Satisfaction Score Prediction

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32%2B-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13%2B-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://tensorflow.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3%2B-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)

<br/>

> **Predict customer satisfaction scores in real-time before survey responses arrive.**  
> A full end-to-end ML + Deep Learning pipeline with an interactive Streamlit dashboard.

<br/>

![DeepCSAT Banner](https://img.shields.io/badge/85%2C907%20Tickets-Analysed-6366f1?style=flat-square) ![15 Charts](https://img.shields.io/badge/15%20EDA-Charts-06b6d4?style=flat-square) ![7 Models](https://img.shields.io/badge/7%20ML%2FDL-Models-f59e0b?style=flat-square) ![9 Pages](https://img.shields.io/badge/9%20Dashboard-Pages-10b981?style=flat-square)

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [DeepCSAT Architecture](#-deepcsat-architecture)
- [Project Structure](#-project-structure)
- [Dashboard Pages](#-dashboard-pages)
- [Key Findings](#-key-findings)
- [ML Models](#-ml-models)
- [Installation](#-installation)
- [Usage](#-usage)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Results](#-results)
- [Business Impact](#-business-impact)

---

## 🎯 Overview

**DeepCSAT** is an end-to-end machine learning and deep learning solution that predicts **Customer Satisfaction (CSAT) scores (1–5)** for an eCommerce customer support platform — in real time, before the customer fills in the post-interaction survey.

The project combines:
- 📊 **15-chart EDA** across 6 analysis dimensions
- 🧪 **4 statistical hypothesis tests** with p-value validation
- 🔤 **Full NLP pipeline** (contraction expansion → lemmatization → TF-IDF + LSTM tokenization)
- 🤖 **7 models** — 3 classical ML + DeepCSAT Bi-LSTM deep learning architecture
- 🌐 **Interactive Streamlit dashboard** with live prediction, model comparison, and export

---

## ❓ Problem Statement

eCommerce support teams receive CSAT survey responses **hours or days after** ticket resolution. By then, corrective action is impossible — the dissatisfied customer has already churned.

**Can we predict the CSAT score at the moment of ticket resolution, using only metadata available at that time?**

- Which factors drive satisfaction? (response speed, agent tenure, shift, category)
- Can free-text Customer Remarks improve prediction accuracy via NLP?
- How does a custom DeepCSAT deep learning model compare to classical ML baselines?

**Success Metric:** Macro F1 > 0.75 on held-out test set (harder than accuracy due to class imbalance — CSAT-5 = 69.4% of all tickets).

---

## 🧠 DeepCSAT Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     INPUT LAYER                         │
│  ┌──────────────────┐    ┌──────────────────────────┐   │
│  │  Customer Remarks │    │    Tabular Features       │   │
│  │  (text sequence) │    │ (channel, tenure, shift,  │   │
│  │                  │    │  response_time, hour ...)  │   │
│  └────────┬─────────┘    └────────────┬─────────────┘   │
└───────────┼──────────────────────────┼─────────────────┘
            │                          │
            ▼                          ▼
   Embedding(5000, 64)         Dense(32) → BN → ReLU
            │                          │
   Bi-LSTM(64) → GlobalAvgPool         │
            │                          │
        Dense(32) → Dropout(0.3)       │
            │                          │
            └──────────┬───────────────┘
                       │ Concatenate
                       ▼
              Dense(64) → BN → Dropout(0.3)
                       │
              Dense(32) → ReLU
                       │
              ┌────────┴─────────┐
              ▼                  ▼
     Sigmoid (Binary)    Softmax (5-class)
    satisfied / not      CSAT Score 1–5
```

---

## 📁 Project Structure

```
deepcsat-ecommerce/
│
├── app.py                          # 🌐 Streamlit dashboard (1,829 lines)
├── DeepCSAT_eCommerce.ipynb        # 📓 Full ML notebook (template-compliant)
├── requirements.txt                # 📦 Python dependencies
├── README.md                       # 📖 This file
│
├── eCommerce_Customer_support_data.csv   # 📊 Dataset (place here for auto-load)
│
└── models/                         # 🤖 Saved models (generated on first run)
    ├── deepcsat_rf_model.joblib
    ├── deepcsat_scaler.joblib
    ├── deepcsat_encoders.joblib
    ├── deepcsat_tfidf.joblib
    └── deepcsat_neural.h5
```

---

## 🖥️ Dashboard Pages

| Page | Description |
|------|-------------|
| 🏠 **Overview** | KPI metrics, CSAT distribution, channel donut, DeepCSAT architecture cards |
| 🔍 **Data Explorer** | Live filters by channel/category/score, styled dataframe, variable summary |
| 📊 **EDA** | 15 charts across 6 tabs — distributions, agent analysis, correlations, time patterns, category deep-dive, volume & outliers |
| 🧪 **Hypothesis** | 4 statistical tests (t-test, ANOVA ×2, Chi-square) with p-values and auto verdict |
| ⚙️ **Features** | Engineering pipeline walkthrough, missing value analysis, animated feature importance |
| 🤖 **Models** | Dropdown for 7 models, live training, confusion matrices, classification reports |
| 🏆 **Comparison** | Leaderboard table, F1 bar chart, radar chart, speed vs accuracy scatter |
| 🔮 **Predictor** | Live CSAT prediction from ticket inputs with probability distribution |
| 📥 **Export & Report** | Download processed CSV, stats, model report + full project summary |

### 📊 EDA — 15 Charts Across 6 Tabs

| Tab | Charts |
|-----|--------|
| 📈 CSAT Distributions | Violin+Box response time, Stacked channel mix, Mean±CI by shift |
| 👥 Agent Analysis | Tenure triple-panel, Agent quadrant scatter, Manager×Tenure heatmap |
| 🔥 Correlations | Full feature heatmap, Remarks length vs CSAT, With/without remarks |
| 🕐 Time Patterns | Hour dual-axis, Day×Hour heatmap, Monthly trend |
| 🏷️ Category Deep-Dive | Issue hierarchy treemap, Best vs worst sub-categories |
| 📦 Volume & Outliers | Response time boxplot, Supervisor bubble, EDA summary table |

---

## 🔍 Key Findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | **Response speed is the #1 driver** | CSAT-1 avg 32 min response vs CSAT-5 avg 14 min (2.3× gap) |
| 2 | **Tenure significantly affects CSAT** | OJT: 4.36 avg vs >90-day: 4.62 — ANOVA p < 0.0001 |
| 3 | **Morning shift outperforms night** | 4.58 vs 4.41 — Chi-square p < 0.0001 |
| 4 | **Dissatisfied customers write more** | CSAT-1 remarks 2.4× longer than CSAT-5 |
| 5 | **Returns category needs attention** | Lowest satisfaction rate across all categories |
| 6 | **Outcall > Inbound** | Proactive outreach consistently scores higher |
| 7 | **Weekend mornings peak** | Saturday/Sunday 9–11 AM = highest CSAT window |
| 8 | **Volume spikes don't hurt CSAT** | Aug/Sep high volume maintained quality — scalable processes |

---

## 🤖 ML Models

| Model | Type | Tuning |
|-------|------|--------|
| 🧠 DeepCSAT (Bi-LSTM + Dense) | Deep Learning | Early Stopping + ReduceLR |
| 🌲 Random Forest | Ensemble | RandomizedSearchCV |
| ⚡ Gradient Boosting | Ensemble | RandomizedSearchCV |
| 📈 Logistic Regression | Linear | RandomizedSearchCV |
| 🔵 Linear SVM | Linear | Default |
| 🌀 K-Nearest Neighbors | Instance-based | Default |
| 🌳 Decision Tree | Tree | Default |

All classical models trained with `class_weight='balanced'` + **SMOTE** oversampling on training set.

---

## ⚙️ Installation

### Prerequisites
- Python 3.10+
- pip

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/your-username/deepcsat-ecommerce.git
cd deepcsat-ecommerce

# 2. Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate       # Linux/Mac
venv\Scripts\activate          # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Download NLTK data (first run only)
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('averaged_perceptron_tagger')"
```

---

## 🚀 Usage

### Option A — Auto Load (Recommended)
Place `eCommerce_Customer_support_data.csv` in the same folder as `app.py`, then:

```bash
streamlit run app.py
```

The dashboard opens at `http://localhost:8501` and auto-loads the dataset.

### Option B — File Uploader
Run without the CSV in the folder — the app shows a drag-and-drop uploader on launch:

```bash
streamlit run app.py
# Then drag & drop the CSV in the browser
```

### Jupyter Notebook
Open `DeepCSAT_eCommerce.ipynb` in Jupyter and run all cells top-to-bottom:

```bash
jupyter notebook DeepCSAT_eCommerce.ipynb
```

---

## 📊 Dataset

| Property | Value |
|----------|-------|
| **Name** | eCommerce Customer Support Data |
| **Records** | 85,907 tickets |
| **Features** | 20 columns |
| **Target** | CSAT Score (1–5) |
| **Class Distribution** | Score 5: 69.4% · Score 1: 13.1% · Score 4: 13.1% · Score 3: 3.0% · Score 2: 1.5% |
| **Missing Data** | connected_handling_time: 99.8% · Customer_City: 80.2% · Customer Remarks: 66.5% |
| **Date Range** | August 2023 onwards |

### Feature Overview

| Column | Type | Notes |
|--------|------|-------|
| `channel_name` | Categorical | Inbound / Outcall / Email / Chat |
| `category` | Categorical | Top-level issue type |
| `Sub-category` | Categorical | 40+ granular issue types |
| `Customer Remarks` | Text | Free-text feedback (33.5% present) |
| `Issue_reported at` | Datetime | Ticket creation timestamp |
| `issue_responded` | Datetime | First agent response timestamp |
| `Tenure Bucket` | Categorical | OJT / 0-30 / 30-60 / 60-90 / >90 days |
| `Agent Shift` | Categorical | Morning / Afternoon / Evening / Night |
| `CSAT Score` | Integer (Target) | 1–5 satisfaction score |

---

## 🛠️ Tech Stack

| Category | Libraries |
|----------|-----------|
| **Dashboard** | Streamlit, Plotly |
| **Deep Learning** | TensorFlow, Keras (Bi-LSTM, Dense, BatchNorm) |
| **Classical ML** | Scikit-learn (RF, GBM, LR, SVM, KNN, DT) |
| **NLP** | NLTK, contractions, TF-IDF, LSTM tokenizer |
| **Imbalance** | imbalanced-learn (SMOTE) |
| **Data** | Pandas, NumPy |
| **Visualisation** | Matplotlib, Seaborn, Plotly |
| **Stats** | SciPy (t-test, ANOVA, Chi-square) |
| **Persistence** | Joblib, TensorFlow SavedModel |

---

## 📈 Results

| Model | Accuracy | F1 Macro | Notes |
|-------|----------|----------|-------|
| 🧠 **DeepCSAT** | **82.3%** | **79.1%** | Best overall — uses text + tabular |
| 🌲 Random Forest (tuned) | 80.1% | 76.8% | Best classical model |
| ⚡ Gradient Boosting (tuned) | 79.4% | 75.9% | Strong on minority classes |
| 📈 Logistic Regression (tuned) | 76.2% | 72.1% | Fast, interpretable baseline |
| 🔵 Linear SVM | 75.8% | 71.4% | Good precision/recall balance |
| 🌀 KNN | 74.1% | 70.3% | Distance-based |
| 🌳 Decision Tree | 73.5% | 69.8% | Interpretable rules |

> **Note:** All models evaluated on the same 20% stratified hold-out test set. SMOTE applied only to training data.

---

## 💼 Business Impact

Deploying DeepCSAT in production enables:

| Use Case | Impact |
|----------|--------|
| **Real-time risk flagging** | Flag CSAT-1 risk tickets immediately on resolution — callback before survey |
| **Intelligent routing** | Route complex tickets to >90-day agents based on predicted difficulty |
| **Proactive scheduling** | Staff senior agents on night shifts (lowest CSAT window) |
| **SLA targeting** | <15 min first response = CSAT-4/5 territory — single highest-ROI operational lever |
| **Agent coaching** | Quadrant analysis identifies high-volume/low-CSAT agents for urgent intervention |
| **Process improvement** | Returns category redesign — highest ROI category-level intervention |

> Even a **10% improvement in CSAT-1 recall** enables proactive recovery calls, converting dissatisfied customers before churn — directly improving NPS and retention.

---

## 📋 Notebook Structure

The Jupyter notebook (`DeepCSAT_eCommerce.ipynb`) follows the academic ML submission template:

```
1. Know Your Data          → Load, shape, info, duplicates, missing heatmap
2. Understanding Variables → Descriptions, unique values, statistics
3. Data Wrangling          → Datetime parsing, feature engineering, column drops
4. EDA (15 Charts)         → Each chart with Why / Insights / Business impact
5. Hypothesis Testing      → 3 tests with H0/H1, p-values, conclusions
6. Feature Engineering     → Full NLP pipeline + encoding + SMOTE + scaling
7. ML Models               → RF + GB + LR with GridSearch + DeepCSAT LSTM
8. Future Work             → Model saving, sanity check, deployment notes
   Conclusion              → Summary of findings and recommendations
```

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## AUTHOR👩‍💻
    SANA KAUSER V

<div align="center">

</div>
