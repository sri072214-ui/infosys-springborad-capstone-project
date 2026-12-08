# 🛡️ Insider Threat Behavioral Intelligence System (InsightGuard Pro)

An end-to-end machine learning system that detects risky insider behavior from organizational activity logs, and presents the results in a Flask web dashboard with explainable risk scores.

Built as part of the **Infosys Springboard** internship capstone using the **CERT r4.2** insider threat dataset.

---

## 📌 What It Does

Insiders (employees with legitimate access) can leak data or sabotage systems. This project:

1. Turns raw logs (logins, USB use, files, emails, web activity) into **per-user, per-day behavior features**
2. Trains an ML model to flag **suspicious user-days**
3. Shows a **0–100 risk score** with a **severity tier** (Critical / High / Medium / Low)
4. Explains *why* a user was flagged using **SHAP**

---

## ✨ Key Highlights

- **Real ground-truth labels:** Labels come from CERT's official answer files (matched by log-row ID), not synthetic threshold rules. This avoids the circular-labeling trap where a model just re-learns the rules used to create the labels.
- **No identity leakage:** Train/test split is **by user** (`GroupShuffleSplit`), so the model never sees the same person in both sets.
- **Leakage audited:** A label-leakage bug was found and fixed mid-project; all reported metrics are post-fix.
- **Supervised beats unsupervised:** XGBoost clearly outperformed the Isolation Forest baseline.

---

## 🔄 Pipeline

```
Raw CERT r4.2 logs
   │  (logon, device, file, email, http + LDAP)
   ▼
Preprocessing  ──►  Feature Engineering  ──►  Real Label Matching
 (chunked, handles       (per user, per day,        (CERT answer files)
  very large HTTP CSV)    + LDAP org context)
   ▼
Train / Test split (by user)  ──►  XGBoost  (+ Isolation Forest baseline)
   ▼
Saved model artifacts  ──►  Flask app  ──►  Dashboard, predictions, reports
```

### Data at a glance

| Item | Value |
|---|---|
| Dataset | CERT Insider Threat r4.2 |
| User-day records | ~330K |
| Malicious user-days | ~986 (~72 unique insiders) |
| Data sources | Logon, Device, File, Email, HTTP + monthly LDAP |

### Engineered features (examples)

`logon_count` · `off_hours_logons` · `distinct_pcs` · `device_connects` · `email_count` · `total_email_size` · `total_attachments` · `file_activity_count` · `http_request_count` · `distinct_urls`

---

## 📊 Results

| Model | Type | F1 | Notes |
|---|---|---|---|
| Isolation Forest | Unsupervised | ~0.06 | Baseline |
| **XGBoost** | **Supervised** | **~0.29** | `scale_pos_weight` for class imbalance; PR-AUC ≈ 0.40 |

> Insider events are extremely rare (<0.3% of records), so PR-AUC and F1 are used instead of accuracy.

---

## 🖥️ Web App Features

- 🔐 Login / logout authentication
- 📈 Executive dashboard
- 👥 Employee directory with search and individual profiles
- 🎯 Threat prediction engine with SHAP explanations
- 🤖 AI analysis endpoint for insider-threat assessment (OpenAI-powered)
- 📄 PDF report export (ReportLab)
- 🧭 Pipeline methodology page

---

## 📁 Project Structure

```
├── app.py                  # Flask app + prediction endpoints
├── preprocess.py           # Log cleaning (incl. HTTP preprocessing)
├── feature_engineering.py  # Per-user-per-day features + LDAP context
├── model_training.py       # Training and evaluation
├── model/                  # model.pkl, scaler.pkl, feature_columns.pkl,
│                           # le_dict.pkl, isolation_forest.pkl
├── templates/              # login, dashboard, employees, profile,
│                           # predictions, pipeline pages
├── employees.json          # Employee data for predictions
├── requirements.txt
└── .env.example
```

---

## 🚀 Run Locally

```bash
# 1. Clone and switch to the working branch
git clone https://github.com/springboardmentor442n-coder/Insider-Threat-Behavioral-Intelligence-System.git
cd Insider-Threat-Behavioral-Intelligence-System
git checkout Srinidhi

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set up environment variables
cp .env.example .env        # then add your OPENAI_API_KEY

# 4. Start the app
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

> 🔒 Never commit your real `.env` file or API key.

---

## 📓 Training Notebook

The full pipeline (preprocessing → features → labeling → training) runs on Kaggle:
👉 [Insider Threat – Real Labels (Kaggle)](https://www.kaggle.com/code/srinidhigolla/insider-threat-real-labels)

---

## 🛠️ Tech Stack

**ML:** Python, pandas, scikit-learn, XGBoost, Isolation Forest, SHAP
**Web:** Flask, HTML/CSS/JS, ReportLab
**Tools:** Kaggle, VS Code, GitHub, ngrok (optional public URL)

---

## 🧠 Lessons Learned

- If results look too good, **check for label leakage first.**
- Synthetic labels make circular pipelines; **real labels** give honest results.
- Under heavy class imbalance, models turn conservative, so thresholds and realistic inputs matter.

---

## 👩‍💻 Author

**Srinidhi Golla**: CSE (AI & ML), Vardhaman College of Engineering
Infosys Springboard Internship
