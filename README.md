# 💳 SpendSense AI

> An intelligent Credit Card + UPI spending analysis system powered by Machine Learning.

SpendSense AI unifies your credit card and UPI transaction data into a single pipeline that automatically **categorizes spending**, **detects anomalies**, **forecasts future spend**, and **recommends personalized budgets** — all through an interactive dashboard.

---

## 🚀 Live Demo

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://spendsense-vxidehacmpkeluw8jykpxq.streamlit.app)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏷️ **Auto Categorization** | TF-IDF + Logistic Regression classifies every transaction into 8 spending categories |
| 🚨 **Anomaly Detection** | Isolation Forest flags unusual or potentially fraudulent transactions |
| 📈 **Spend Forecasting** | Holt-Winters Exponential Smoothing predicts next 1–6 months per category |
| 💰 **Budget Recommendations** | Personalized monthly spending caps with projected savings |
| 📊 **Interactive Dashboard** | 8-tab Streamlit dashboard with Plotly charts and smart insights |
| 🔁 **Recurring Detection** | Automatically identifies subscriptions and regular payments |
| 📥 **CSV Export** | Download enriched transaction data with ML-generated labels |

---

## 🖥️ Dashboard Tabs

1. **Overview** — Daily spend chart, recurring transactions, recent activity
2. **Categories** — Spend breakdown by category, source, and city
3. **Anomalies** — Scatter plot of flagged suspicious transactions
4. **Forecast** — Historical + predicted spend per category (1–6 months)
5. **Budget** — Recommended monthly caps vs. actual spend
6. **Patterns** — Heatmap, hour-of-day, day-of-week spending patterns
7. **Merchants** — Top merchants, category drill-down, merchant search
8. **Model Info** — Live model performance metrics (F1, ROC-AUC)

---

## 🧠 ML Models

| Model | Algorithm | Metric |
|---|---|---|
| Spending Categorizer | TF-IDF + Logistic Regression | Macro-F1: **1.00** |
| Anomaly Detector | Isolation Forest | ROC-AUC: **0.988** |
| Spend Forecaster | Holt-Winters Exponential Smoothing | MAPE: 6–23% by category |

---

## 🗂️ Project Structure

```
spendsense/
├── app/
│   └── dashboard.py          # Streamlit dashboard (8 tabs)
├── src/spendsense/
│   ├── data_gen.py           # Synthetic CC + UPI transaction generator
│   ├── preprocess.py         # Schema validation + feature engineering
│   ├── categorize.py         # TF-IDF + Logistic Regression categorizer
│   ├── anomaly.py            # Isolation Forest anomaly detector
│   ├── forecast.py           # Holt-Winters spend forecaster
│   ├── budget.py             # Budget recommendation engine
│   ├── train.py              # CLI: train and save all models
│   └── predict.py            # Inference: enrich DataFrame with ML outputs
├── models/
│   ├── categorizer.joblib    # Trained categorizer
│   ├── anomaly.joblib        # Trained anomaly detector
│   ├── metrics.json          # Model performance metrics
│   └── classification_report.txt
├── data/
│   └── transactions.csv      # Generated transaction dataset
├── tests/
│   └── test_pipeline.py      # pytest unit tests
├── requirements.txt
└── pyproject.toml
```

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Rishika2311/spendsense.git
cd spendsense
```

### 2. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Generate synthetic data
```bash
python -m spendsense.data_gen --out data/transactions.csv
```

### 5. Train the ML models
```bash
python -m spendsense.train --data data/transactions.csv --out models/
```

### 6. Run the dashboard
```bash
streamlit run app/dashboard.py
```

Open **http://localhost:8501** in your browser.

---

## 🧪 Run Tests

```bash
pytest tests/ -v
```

All 4 unit tests should pass:
```
tests/test_pipeline.py::test_data_shape           PASSED
tests/test_pipeline.py::test_categorizer_learns   PASSED
tests/test_pipeline.py::test_anomaly_runs         PASSED
tests/test_pipeline.py::test_forecast_and_budget  PASSED
```

---

## 📊 Unified Transaction Schema

| Column | Type | Description |
|---|---|---|
| `txn_id` | String | Unique transaction ID |
| `timestamp` | DateTime | ISO 8601 date and time |
| `source` | Enum | `credit_card` or `upi` |
| `amount` | Float | Amount in INR (₹) |
| `merchant` | String | Merchant name or UPI VPA handle |
| `raw_desc` | String | Full transaction narration |
| `city` | String | City of transaction |
| `category` | String | Spending category label |
| `predicted_category` | String | ML-predicted category *(added at inference)* |
| `anomaly_score` | Float | Anomaly score — higher = more suspicious *(added at inference)* |
| `anomaly_flag` | 0 / 1 | Flagged as anomaly *(added at inference)* |

---

## 📦 Tech Stack

- **Python 3.10+**
- **scikit-learn** — TF-IDF, Logistic Regression, Isolation Forest
- **statsmodels** — Holt-Winters Exponential Smoothing
- **pandas / numpy** — Data processing and feature engineering
- **Streamlit** — Interactive web dashboard
- **Plotly** — Interactive charts and visualizations
- **joblib** — Model serialization
- **pytest** — Unit testing

---

## 🏙️ Spending Categories

| Category | Weight | Typical Merchants |
|---|---|---|
| 🍔 Food | 20% | Swiggy, Zomato, Dominos, McDonald's |
| 💸 Transfers | 20% | UPI peer payments, NEFT |
| 🛍️ Shopping | 14% | Amazon, Flipkart, Myntra, Nykaa |
| 🛒 Groceries | 13% | BigBasket, Blinkit, DMart, Zepto |
| ✈️ Travel | 10% | IRCTC, Uber, Ola, MakeMyTrip, IndiGo |
| 🎬 Entertainment | 8% | Netflix, Spotify, BookMyShow, PVR |
| 📱 Bills | 8% | Airtel, Jio, Tata Power, BESCOM |
| 🏥 Health | 7% | Apollo Pharmacy, 1mg, Cult.fit |

---

## 🔮 Future Scope

- 🏦 Live bank API integration via Account Aggregator (AA) framework
- 🤖 Fine-tuned transformer model for better real-world categorization
- 📱 React Native mobile application
- 🔔 Real-time anomaly push notifications
- 💬 Conversational AI assistant for natural language financial queries

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👩‍💻 Author

**Rishika** — MCA Final Year Project  
Maharshi Dayanand Saraswati University, Ajmer (2026)# 💳 SpendSense AI

> An intelligent Credit Card + UPI spending analysis system powered by Machine Learning.

SpendSense AI unifies your credit card and UPI transaction data into a single pipeline that automatically **categorizes spending**, **detects anomalies**, **forecasts future spend**, and **recommends personalized budgets** — all through an interactive dashboard.

---

## 🚀 Live Demo

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://spendsense-vxidehacmpkeluw8jykpxq.streamlit.app)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏷️ **Auto Categorization** | TF-IDF + Logistic Regression classifies every transaction into 8 spending categories |
| 🚨 **Anomaly Detection** | Isolation Forest flags unusual or potentially fraudulent transactions |
| 📈 **Spend Forecasting** | Holt-Winters Exponential Smoothing predicts next 1–6 months per category |
| 💰 **Budget Recommendations** | Personalized monthly spending caps with projected savings |
| 📊 **Interactive Dashboard** | 8-tab Streamlit dashboard with Plotly charts and smart insights |
| 🔁 **Recurring Detection** | Automatically identifies subscriptions and regular payments |
| 📥 **CSV Export** | Download enriched transaction data with ML-generated labels |

---

## 🖥️ Dashboard Tabs

1. **Overview** — Daily spend chart, recurring transactions, recent activity
2. **Categories** — Spend breakdown by category, source, and city
3. **Anomalies** — Scatter plot of flagged suspicious transactions
4. **Forecast** — Historical + predicted spend per category (1–6 months)
5. **Budget** — Recommended monthly caps vs. actual spend
6. **Patterns** — Heatmap, hour-of-day, day-of-week spending patterns
7. **Merchants** — Top merchants, category drill-down, merchant search
8. **Model Info** — Live model performance metrics (F1, ROC-AUC)

---

## 🧠 ML Models

| Model | Algorithm | Metric |
|---|---|---|
| Spending Categorizer | TF-IDF + Logistic Regression | Macro-F1: **1.00** |
| Anomaly Detector | Isolation Forest | ROC-AUC: **0.988** |
| Spend Forecaster | Holt-Winters Exponential Smoothing | MAPE: 6–23% by category |

---

## 🗂️ Project Structure

```
spendsense/
├── app/
│   └── dashboard.py          # Streamlit dashboard (8 tabs)
├── src/spendsense/
│   ├── data_gen.py           # Synthetic CC + UPI transaction generator
│   ├── preprocess.py         # Schema validation + feature engineering
│   ├── categorize.py         # TF-IDF + Logistic Regression categorizer
│   ├── anomaly.py            # Isolation Forest anomaly detector
│   ├── forecast.py           # Holt-Winters spend forecaster
│   ├── budget.py             # Budget recommendation engine
│   ├── train.py              # CLI: train and save all models
│   └── predict.py            # Inference: enrich DataFrame with ML outputs
├── models/
│   ├── categorizer.joblib    # Trained categorizer
│   ├── anomaly.joblib        # Trained anomaly detector
│   ├── metrics.json          # Model performance metrics
│   └── classification_report.txt
├── data/
│   └── transactions.csv      # Generated transaction dataset
├── tests/
│   └── test_pipeline.py      # pytest unit tests
├── requirements.txt
└── pyproject.toml
```

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Rishika2311/spendsense.git
cd spendsense
```

### 2. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Generate synthetic data
```bash
python -m spendsense.data_gen --out data/transactions.csv
```

### 5. Train the ML models
```bash
python -m spendsense.train --data data/transactions.csv --out models/
```

### 6. Run the dashboard
```bash
streamlit run app/dashboard.py
```

Open **http://localhost:8501** in your browser.

---

## 🧪 Run Tests

```bash
pytest tests/ -v
```

All 4 unit tests should pass:
```
tests/test_pipeline.py::test_data_shape           PASSED
tests/test_pipeline.py::test_categorizer_learns   PASSED
tests/test_pipeline.py::test_anomaly_runs         PASSED
tests/test_pipeline.py::test_forecast_and_budget  PASSED
```

---

## 📊 Unified Transaction Schema

| Column | Type | Description |
|---|---|---|
| `txn_id` | String | Unique transaction ID |
| `timestamp` | DateTime | ISO 8601 date and time |
| `source` | Enum | `credit_card` or `upi` |
| `amount` | Float | Amount in INR (₹) |
| `merchant` | String | Merchant name or UPI VPA handle |
| `raw_desc` | String | Full transaction narration |
| `city` | String | City of transaction |
| `category` | String | Spending category label |
| `predicted_category` | String | ML-predicted category *(added at inference)* |
| `anomaly_score` | Float | Anomaly score — higher = more suspicious *(added at inference)* |
| `anomaly_flag` | 0 / 1 | Flagged as anomaly *(added at inference)* |

---

## 📦 Tech Stack

- **Python 3.10+**
- **scikit-learn** — TF-IDF, Logistic Regression, Isolation Forest
- **statsmodels** — Holt-Winters Exponential Smoothing
- **pandas / numpy** — Data processing and feature engineering
- **Streamlit** — Interactive web dashboard
- **Plotly** — Interactive charts and visualizations
- **joblib** — Model serialization
- **pytest** — Unit testing

---

## 🏙️ Spending Categories

| Category | Weight | Typical Merchants |
|---|---|---|
| 🍔 Food | 20% | Swiggy, Zomato, Dominos, McDonald's |
| 💸 Transfers | 20% | UPI peer payments, NEFT |
| 🛍️ Shopping | 14% | Amazon, Flipkart, Myntra, Nykaa |
| 🛒 Groceries | 13% | BigBasket, Blinkit, DMart, Zepto |
| ✈️ Travel | 10% | IRCTC, Uber, Ola, MakeMyTrip, IndiGo |
| 🎬 Entertainment | 8% | Netflix, Spotify, BookMyShow, PVR |
| 📱 Bills | 8% | Airtel, Jio, Tata Power, BESCOM |
| 🏥 Health | 7% | Apollo Pharmacy, 1mg, Cult.fit |

---

## 🔮 Future Scope

- 🏦 Live bank API integration via Account Aggregator (AA) framework
- 🤖 Fine-tuned transformer model for better real-world categorization
- 📱 React Native mobile application
- 🔔 Real-time anomaly push notifications
- 💬 Conversational AI assistant for natural language financial queries

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👩‍💻 Author

**Rishika** — MCA Final Year Project  
Maharshi Dayanand Saraswati University, Ajmer (2026)# 💳 SpendSense AI

> An intelligent Credit Card + UPI spending analysis system powered by Machine Learning.

SpendSense AI unifies your credit card and UPI transaction data into a single pipeline that automatically **categorizes spending**, **detects anomalies**, **forecasts future spend**, and **recommends personalized budgets** — all through an interactive dashboard.

---

## 🚀 Live Demo

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://spendsense-vxidehacmpkeluw8jykpxq.streamlit.app)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏷️ **Auto Categorization** | TF-IDF + Logistic Regression classifies every transaction into 8 spending categories |
| 🚨 **Anomaly Detection** | Isolation Forest flags unusual or potentially fraudulent transactions |
| 📈 **Spend Forecasting** | Holt-Winters Exponential Smoothing predicts next 1–6 months per category |
| 💰 **Budget Recommendations** | Personalized monthly spending caps with projected savings |
| 📊 **Interactive Dashboard** | 8-tab Streamlit dashboard with Plotly charts and smart insights |
| 🔁 **Recurring Detection** | Automatically identifies subscriptions and regular payments |
| 📥 **CSV Export** | Download enriched transaction data with ML-generated labels |

---

## 🖥️ Dashboard Tabs

1. **Overview** — Daily spend chart, recurring transactions, recent activity
2. **Categories** — Spend breakdown by category, source, and city
3. **Anomalies** — Scatter plot of flagged suspicious transactions
4. **Forecast** — Historical + predicted spend per category (1–6 months)
5. **Budget** — Recommended monthly caps vs. actual spend
6. **Patterns** — Heatmap, hour-of-day, day-of-week spending patterns
7. **Merchants** — Top merchants, category drill-down, merchant search
8. **Model Info** — Live model performance metrics (F1, ROC-AUC)

---

## 🧠 ML Models

| Model | Algorithm | Metric |
|---|---|---|
| Spending Categorizer | TF-IDF + Logistic Regression | Macro-F1: **1.00** |
| Anomaly Detector | Isolation Forest | ROC-AUC: **0.988** |
| Spend Forecaster | Holt-Winters Exponential Smoothing | MAPE: 6–23% by category |

---

## 🗂️ Project Structure

```
spendsense/
├── app/
│   └── dashboard.py          # Streamlit dashboard (8 tabs)
├── src/spendsense/
│   ├── data_gen.py           # Synthetic CC + UPI transaction generator
│   ├── preprocess.py         # Schema validation + feature engineering
│   ├── categorize.py         # TF-IDF + Logistic Regression categorizer
│   ├── anomaly.py            # Isolation Forest anomaly detector
│   ├── forecast.py           # Holt-Winters spend forecaster
│   ├── budget.py             # Budget recommendation engine
│   ├── train.py              # CLI: train and save all models
│   └── predict.py            # Inference: enrich DataFrame with ML outputs
├── models/
│   ├── categorizer.joblib    # Trained categorizer
│   ├── anomaly.joblib        # Trained anomaly detector
│   ├── metrics.json          # Model performance metrics
│   └── classification_report.txt
├── data/
│   └── transactions.csv      # Generated transaction dataset
├── tests/
│   └── test_pipeline.py      # pytest unit tests
├── requirements.txt
└── pyproject.toml
```

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Rishika2311/spendsense.git
cd spendsense
```

### 2. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Generate synthetic data
```bash
python -m spendsense.data_gen --out data/transactions.csv
```

### 5. Train the ML models
```bash
python -m spendsense.train --data data/transactions.csv --out models/
```

### 6. Run the dashboard
```bash
streamlit run app/dashboard.py
```

Open **http://localhost:8501** in your browser.

---

## 🧪 Run Tests

```bash
pytest tests/ -v
```

All 4 unit tests should pass:
```
tests/test_pipeline.py::test_data_shape           PASSED
tests/test_pipeline.py::test_categorizer_learns   PASSED
tests/test_pipeline.py::test_anomaly_runs         PASSED
tests/test_pipeline.py::test_forecast_and_budget  PASSED
```

---

## 📊 Unified Transaction Schema

| Column | Type | Description |
|---|---|---|
| `txn_id` | String | Unique transaction ID |
| `timestamp` | DateTime | ISO 8601 date and time |
| `source` | Enum | `credit_card` or `upi` |
| `amount` | Float | Amount in INR (₹) |
| `merchant` | String | Merchant name or UPI VPA handle |
| `raw_desc` | String | Full transaction narration |
| `city` | String | City of transaction |
| `category` | String | Spending category label |
| `predicted_category` | String | ML-predicted category *(added at inference)* |
| `anomaly_score` | Float | Anomaly score — higher = more suspicious *(added at inference)* |
| `anomaly_flag` | 0 / 1 | Flagged as anomaly *(added at inference)* |

---

## 📦 Tech Stack

- **Python 3.10+**
- **scikit-learn** — TF-IDF, Logistic Regression, Isolation Forest
- **statsmodels** — Holt-Winters Exponential Smoothing
- **pandas / numpy** — Data processing and feature engineering
- **Streamlit** — Interactive web dashboard
- **Plotly** — Interactive charts and visualizations
- **joblib** — Model serialization
- **pytest** — Unit testing

---

## 🏙️ Spending Categories

| Category | Weight | Typical Merchants |
|---|---|---|
| 🍔 Food | 20% | Swiggy, Zomato, Dominos, McDonald's |
| 💸 Transfers | 20% | UPI peer payments, NEFT |
| 🛍️ Shopping | 14% | Amazon, Flipkart, Myntra, Nykaa |
| 🛒 Groceries | 13% | BigBasket, Blinkit, DMart, Zepto |
| ✈️ Travel | 10% | IRCTC, Uber, Ola, MakeMyTrip, IndiGo |
| 🎬 Entertainment | 8% | Netflix, Spotify, BookMyShow, PVR |
| 📱 Bills | 8% | Airtel, Jio, Tata Power, BESCOM |
| 🏥 Health | 7% | Apollo Pharmacy, 1mg, Cult.fit |

---

## 🔮 Future Scope

- 🏦 Live bank API integration via Account Aggregator (AA) framework
- 🤖 Fine-tuned transformer model for better real-world categorization
- 📱 React Native mobile application
- 🔔 Real-time anomaly push notifications
- 💬 Conversational AI assistant for natural language financial queries

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👩‍💻 Author

**Rishika** — MCA Final Year Project  
Maharshi Dayanand Saraswati University, Ajmer (2026)# 💳 SpendSense AI

> An intelligent Credit Card + UPI spending analysis system powered by Machine Learning.

SpendSense AI unifies your credit card and UPI transaction data into a single pipeline that automatically **categorizes spending**, **detects anomalies**, **forecasts future spend**, and **recommends personalized budgets** — all through an interactive dashboard.

---

## 🚀 Live Demo

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://spendsense-vxidehacmpkeluw8jykpxq.streamlit.app)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏷️ **Auto Categorization** | TF-IDF + Logistic Regression classifies every transaction into 8 spending categories |
| 🚨 **Anomaly Detection** | Isolation Forest flags unusual or potentially fraudulent transactions |
| 📈 **Spend Forecasting** | Holt-Winters Exponential Smoothing predicts next 1–6 months per category |
| 💰 **Budget Recommendations** | Personalized monthly spending caps with projected savings |
| 📊 **Interactive Dashboard** | 8-tab Streamlit dashboard with Plotly charts and smart insights |
| 🔁 **Recurring Detection** | Automatically identifies subscriptions and regular payments |
| 📥 **CSV Export** | Download enriched transaction data with ML-generated labels |

---

## 🖥️ Dashboard Tabs

1. **Overview** — Daily spend chart, recurring transactions, recent activity
2. **Categories** — Spend breakdown by category, source, and city
3. **Anomalies** — Scatter plot of flagged suspicious transactions
4. **Forecast** — Historical + predicted spend per category (1–6 months)
5. **Budget** — Recommended monthly caps vs. actual spend
6. **Patterns** — Heatmap, hour-of-day, day-of-week spending patterns
7. **Merchants** — Top merchants, category drill-down, merchant search
8. **Model Info** — Live model performance metrics (F1, ROC-AUC)

---

## 🧠 ML Models

| Model | Algorithm | Metric |
|---|---|---|
| Spending Categorizer | TF-IDF + Logistic Regression | Macro-F1: **1.00** |
| Anomaly Detector | Isolation Forest | ROC-AUC: **0.988** |
| Spend Forecaster | Holt-Winters Exponential Smoothing | MAPE: 6–23% by category |

---

## 🗂️ Project Structure

```
spendsense/
├── app/
│   └── dashboard.py          # Streamlit dashboard (8 tabs)
├── src/spendsense/
│   ├── data_gen.py           # Synthetic CC + UPI transaction generator
│   ├── preprocess.py         # Schema validation + feature engineering
│   ├── categorize.py         # TF-IDF + Logistic Regression categorizer
│   ├── anomaly.py            # Isolation Forest anomaly detector
│   ├── forecast.py           # Holt-Winters spend forecaster
│   ├── budget.py             # Budget recommendation engine
│   ├── train.py              # CLI: train and save all models
│   └── predict.py            # Inference: enrich DataFrame with ML outputs
├── models/
│   ├── categorizer.joblib    # Trained categorizer
│   ├── anomaly.joblib        # Trained anomaly detector
│   ├── metrics.json          # Model performance metrics
│   └── classification_report.txt
├── data/
│   └── transactions.csv      # Generated transaction dataset
├── tests/
│   └── test_pipeline.py      # pytest unit tests
├── requirements.txt
└── pyproject.toml
```

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Rishika2311/spendsense.git
cd spendsense
```

### 2. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Generate synthetic data
```bash
python -m spendsense.data_gen --out data/transactions.csv
```

### 5. Train the ML models
```bash
python -m spendsense.train --data data/transactions.csv --out models/
```

### 6. Run the dashboard
```bash
streamlit run app/dashboard.py
```

Open **http://localhost:8501** in your browser.

---

## 🧪 Run Tests

```bash
pytest tests/ -v
```

All 4 unit tests should pass:
```
tests/test_pipeline.py::test_data_shape           PASSED
tests/test_pipeline.py::test_categorizer_learns   PASSED
tests/test_pipeline.py::test_anomaly_runs         PASSED
tests/test_pipeline.py::test_forecast_and_budget  PASSED
```

---

## 📊 Unified Transaction Schema

| Column | Type | Description |
|---|---|---|
| `txn_id` | String | Unique transaction ID |
| `timestamp` | DateTime | ISO 8601 date and time |
| `source` | Enum | `credit_card` or `upi` |
| `amount` | Float | Amount in INR (₹) |
| `merchant` | String | Merchant name or UPI VPA handle |
| `raw_desc` | String | Full transaction narration |
| `city` | String | City of transaction |
| `category` | String | Spending category label |
| `predicted_category` | String | ML-predicted category *(added at inference)* |
| `anomaly_score` | Float | Anomaly score — higher = more suspicious *(added at inference)* |
| `anomaly_flag` | 0 / 1 | Flagged as anomaly *(added at inference)* |

---

## 📦 Tech Stack

- **Python 3.10+**
- **scikit-learn** — TF-IDF, Logistic Regression, Isolation Forest
- **statsmodels** — Holt-Winters Exponential Smoothing
- **pandas / numpy** — Data processing and feature engineering
- **Streamlit** — Interactive web dashboard
- **Plotly** — Interactive charts and visualizations
- **joblib** — Model serialization
- **pytest** — Unit testing

---

## 🏙️ Spending Categories

| Category | Weight | Typical Merchants |
|---|---|---|
| 🍔 Food | 20% | Swiggy, Zomato, Dominos, McDonald's |
| 💸 Transfers | 20% | UPI peer payments, NEFT |
| 🛍️ Shopping | 14% | Amazon, Flipkart, Myntra, Nykaa |
| 🛒 Groceries | 13% | BigBasket, Blinkit, DMart, Zepto |
| ✈️ Travel | 10% | IRCTC, Uber, Ola, MakeMyTrip, IndiGo |
| 🎬 Entertainment | 8% | Netflix, Spotify, BookMyShow, PVR |
| 📱 Bills | 8% | Airtel, Jio, Tata Power, BESCOM |
| 🏥 Health | 7% | Apollo Pharmacy, 1mg, Cult.fit |

---

## 🔮 Future Scope

- 🏦 Live bank API integration via Account Aggregator (AA) framework
- 🤖 Fine-tuned transformer model for better real-world categorization
- 📱 React Native mobile application
- 🔔 Real-time anomaly push notifications
- 💬 Conversational AI assistant for natural language financial queries

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👩‍💻 Author

**Rishika** — MCA Final Year Project  
Maharshi Dayanand Saraswati University, Ajmer (2026)# 💳 SpendSense AI

> An intelligent Credit Card + UPI spending analysis system powered by Machine Learning.

SpendSense AI unifies your credit card and UPI transaction data into a single pipeline that automatically **categorizes spending**, **detects anomalies**, **forecasts future spend**, and **recommends personalized budgets** — all through an interactive dashboard.

---

## 🚀 Live Demo

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://spendsense-vxidehacmpkeluw8jykpxq.streamlit.app)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏷️ **Auto Categorization** | TF-IDF + Logistic Regression classifies every transaction into 8 spending categories |
| 🚨 **Anomaly Detection** | Isolation Forest flags unusual or potentially fraudulent transactions |
| 📈 **Spend Forecasting** | Holt-Winters Exponential Smoothing predicts next 1–6 months per category |
| 💰 **Budget Recommendations** | Personalized monthly spending caps with projected savings |
| 📊 **Interactive Dashboard** | 8-tab Streamlit dashboard with Plotly charts and smart insights |
| 🔁 **Recurring Detection** | Automatically identifies subscriptions and regular payments |
| 📥 **CSV Export** | Download enriched transaction data with ML-generated labels |

---

## 🖥️ Dashboard Tabs

1. **Overview** — Daily spend chart, recurring transactions, recent activity
2. **Categories** — Spend breakdown by category, source, and city
3. **Anomalies** — Scatter plot of flagged suspicious transactions
4. **Forecast** — Historical + predicted spend per category (1–6 months)
5. **Budget** — Recommended monthly caps vs. actual spend
6. **Patterns** — Heatmap, hour-of-day, day-of-week spending patterns
7. **Merchants** — Top merchants, category drill-down, merchant search
8. **Model Info** — Live model performance metrics (F1, ROC-AUC)

---

## 🧠 ML Models

| Model | Algorithm | Metric |
|---|---|---|
| Spending Categorizer | TF-IDF + Logistic Regression | Macro-F1: **1.00** |
| Anomaly Detector | Isolation Forest | ROC-AUC: **0.988** |
| Spend Forecaster | Holt-Winters Exponential Smoothing | MAPE: 6–23% by category |

---

## 🗂️ Project Structure

```
spendsense/
├── app/
│   └── dashboard.py          # Streamlit dashboard (8 tabs)
├── src/spendsense/
│   ├── data_gen.py           # Synthetic CC + UPI transaction generator
│   ├── preprocess.py         # Schema validation + feature engineering
│   ├── categorize.py         # TF-IDF + Logistic Regression categorizer
│   ├── anomaly.py            # Isolation Forest anomaly detector
│   ├── forecast.py           # Holt-Winters spend forecaster
│   ├── budget.py             # Budget recommendation engine
│   ├── train.py              # CLI: train and save all models
│   └── predict.py            # Inference: enrich DataFrame with ML outputs
├── models/
│   ├── categorizer.joblib    # Trained categorizer
│   ├── anomaly.joblib        # Trained anomaly detector
│   ├── metrics.json          # Model performance metrics
│   └── classification_report.txt
├── data/
│   └── transactions.csv      # Generated transaction dataset
├── tests/
│   └── test_pipeline.py      # pytest unit tests
├── requirements.txt
└── pyproject.toml
```

---

## ⚙️ Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Rishika2311/spendsense.git
cd spendsense
```

### 2. Create a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Generate synthetic data
```bash
python -m spendsense.data_gen --out data/transactions.csv
```

### 5. Train the ML models
```bash
python -m spendsense.train --data data/transactions.csv --out models/
```

### 6. Run the dashboard
```bash
streamlit run app/dashboard.py
```

Open **http://localhost:8501** in your browser.

---

## 🧪 Run Tests

```bash
pytest tests/ -v
```

All 4 unit tests should pass:
```
tests/test_pipeline.py::test_data_shape           PASSED
tests/test_pipeline.py::test_categorizer_learns   PASSED
tests/test_pipeline.py::test_anomaly_runs         PASSED
tests/test_pipeline.py::test_forecast_and_budget  PASSED
```

---

## 📊 Unified Transaction Schema

| Column | Type | Description |
|---|---|---|
| `txn_id` | String | Unique transaction ID |
| `timestamp` | DateTime | ISO 8601 date and time |
| `source` | Enum | `credit_card` or `upi` |
| `amount` | Float | Amount in INR (₹) |
| `merchant` | String | Merchant name or UPI VPA handle |
| `raw_desc` | String | Full transaction narration |
| `city` | String | City of transaction |
| `category` | String | Spending category label |
| `predicted_category` | String | ML-predicted category *(added at inference)* |
| `anomaly_score` | Float | Anomaly score — higher = more suspicious *(added at inference)* |
| `anomaly_flag` | 0 / 1 | Flagged as anomaly *(added at inference)* |

---

## 📦 Tech Stack

- **Python 3.10+**
- **scikit-learn** — TF-IDF, Logistic Regression, Isolation Forest
- **statsmodels** — Holt-Winters Exponential Smoothing
- **pandas / numpy** — Data processing and feature engineering
- **Streamlit** — Interactive web dashboard
- **Plotly** — Interactive charts and visualizations
- **joblib** — Model serialization
- **pytest** — Unit testing

---

## 🏙️ Spending Categories

| Category | Weight | Typical Merchants |
|---|---|---|
| 🍔 Food | 20% | Swiggy, Zomato, Dominos, McDonald's |
| 💸 Transfers | 20% | UPI peer payments, NEFT |
| 🛍️ Shopping | 14% | Amazon, Flipkart, Myntra, Nykaa |
| 🛒 Groceries | 13% | BigBasket, Blinkit, DMart, Zepto |
| ✈️ Travel | 10% | IRCTC, Uber, Ola, MakeMyTrip, IndiGo |
| 🎬 Entertainment | 8% | Netflix, Spotify, BookMyShow, PVR |
| 📱 Bills | 8% | Airtel, Jio, Tata Power, BESCOM |
| 🏥 Health | 7% | Apollo Pharmacy, 1mg, Cult.fit |

---

## 🔮 Future Scope

- 🏦 Live bank API integration via Account Aggregator (AA) framework
- 🤖 Fine-tuned transformer model for better real-world categorization
- 📱 React Native mobile application
- 🔔 Real-time anomaly push notifications
- 💬 Conversational AI assistant for natural language financial queries

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👩‍💻 Author

**Rishika** — MCA Final Year Project  
Maharshi Dayanand Saraswati University, Ajmer (2026)
