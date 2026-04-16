# 🚀 Fatigue Data Extraction & HEA Fatigue Life Prediction(High entrophy alloys ->Elements which are having different elements concentration)-Used in automobiles,aerospace etc.. 

An end-to-end Python system for:

* 📄 Extracting fatigue data from scientific PDFs
* 📊 Predicting fatigue life using survival models
* fatigue life -material life span under cyclic loadings
* UI of Model : Result
* <img width="877" height="546" alt="image" src="https://github.com/user-attachments/assets/92a3264c-b0d5-40ed-bd22-a892c49038fa" />

<img width="1041" height="560" alt="image" src="https://github.com/user-attachments/assets/60ea1ce0-197b-40c5-88d3-373b1db4ffd7" />

---

## 🧠 Key Features

* Automated PDF data extraction (figures, tables, text)
* ML-based classification (ResNet, RoBERTa)
* GPT-based structured data extraction
* Survival analysis models (Weibull, Cox, RSF)
* Interactive visualization (Streamlit + Plotly)
* REST API for predictions

---

## ⚙️ Tech Stack

Python • FastAPI • Streamlit • PyMuPDF • pdfplumber
PyTorch • Transformers • OpenAI GPT • SQLAlchemy • Plotly

---

## 📦 Project Structure

```
 Major Project/
├── hea_fatigue/
│   ├── data/loader.py              # Excel data loader + merger
│   ├── preprocessing/preprocessor.py  # Imputation, scaling, encoding
│   ├── feature_engineering/feature_engineer.py  # VEC, ΔSmix, ΔHmix
│   ├── models/
│   │   ├── weibull_model.py        # Weibull AFT
│   │   ├── cox_model.py            # Cox Proportional Hazards
│   │   ├── rsf_model.py            # Random Survival Forest
│   │   └── trainer.py              # Unified trainer + CV
│   ├── evaluation/evaluator.py     # C-index, Brier Score, calibration
│   └── visualization/plotter.py   # 7 interactive Plotly charts
├── api/server.py                   # FastAPI REST API
├── app.py                          # Streamlit interactive UI
├── main.py                         # End-to-end pipeline runner
├── requirements.txt
└── FatigueData-CMA2022.xlsx        # Real experimental dataset
```

---

## ⚡ Quick Start

```bash
pip install -r requirements.txt
python main.py
streamlit run app.py
```

---

## 🔌 API

* `POST /predict` → survival probability
* `POST /sn_curve` → S-N curve
* `POST /risk_map` → failure heatmap

---

## 📊 Models

* Weibull AFT
* Cox Proportional Hazards
* Random Survival Forest

---

## 📋 Dataset

* 1,492 fatigue data points
* Metallic Glass (MG), MPEA
* Includes censored (runout) data

---

## 🎯 Highlights

* End-to-end pipeline (Data → ML → API → UI)
* Combines AI + Materials Science
* Real experimental dataset

---

## 📝 License

MIT License
