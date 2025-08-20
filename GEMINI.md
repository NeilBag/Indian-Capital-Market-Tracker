---
# 🇮🇳 GEMINI.md — Indian Capital Market Tracker (Flask + NSE API)

## 📌 Project Overview

**GEMINI** (Geo-Economic Market Intelligence for NSE Insights) is a Python Flask-based dashboard that tracks trading activity across Indian capital markets. It integrates with the National Stock Exchange (NSE) API to provide real-time data on:

- Market indices (NIFTY 50, BANK NIFTY, etc.)
- Sectoral performance
- Asset-level trading activity
- Historical trends and volume analytics

This project is modular, scalable, and designed for enterprise-grade deployment with support for CSV ingestion, RESTful APIs, and customizable dashboards.

---

## 🧱 Architecture Overview

```plaintext
+------------------+       +------------------+       +------------------+
|  Flask Backend   | <---> |   NSE API Client | <---> |   NSE Live Feed  |
+------------------+       +------------------+       +------------------+
        |                          |
        v                          v
+------------------+       +------------------+
|   SQLite / CSV   |       |   Caching Layer  |
+------------------+       +------------------+
        |
        v
+------------------+
|   Dash/Plotly UI |
+------------------+
```

---

## 🚀 Features

- 📊 Real-time market index tracking (NIFTY, SENSEX, etc.)
- 🏦 Sector-wise performance dashboard
- 📈 Asset-level trading activity (volume, price, change %)
- 🕰️ Historical data visualization
- 🔍 Searchable asset registry
- 🧩 Modular API endpoints for integration

---

## 🛠️ Tech Stack

| Layer            | Technology            |
|------------------|------------------------|
| Backend          | Python 3.11, Flask     |
| Data Source      | NSE India API          |
| Frontend         | Dash, Plotly, Bootstrap |
| Storage          | SQLite / CSV           |
| Deployment       | Docker, Gunicorn       |

---

## 📂 Project Structure

```bash
gemini/
├── app.py
├── config.py
├── nse_client.py
├── models/
│   └── asset.py
├── templates/
│   └── dashboard.html
├── static/
│   └── styles.css
├── data/
│   └── assets.csv
├── utils/
│   └── cache.py
├── requirements.txt
└── README.md
```

---

## 🔌 NSE API Integration

### ✅ Endpoints Used

- `https://www.nseindia.com/api/allIndices`
- `https://www.nseindia.com/api/equity-stockIndices?index=NIFTY%2050`
- `https://www.nseindia.com/api/quote-equity?symbol=RELIANCE`

> ⚠️ Note: NSE API requires headers mimicking a browser request. Use `requests.Session()` with appropriate headers and cookies.

### 🧠 Sample NSE Client Snippet

```python
def fetch_index_data(index_name="NIFTY 50"):
    url = f"https://www.nseindia.com/api/equity-stockIndices?index={index_name}"
    headers = {
        "User-Agent": "Mozilla/5.0",
        "Accept-Language": "en-US,en;q=0.9",
    }
    session = requests.Session()
    response = session.get(url, headers=headers)
    return response.json()
```

---

## 🖥️ Dashboard Modules

### 1. 📈 Market Overview

- NIFTY 50, BANK NIFTY, SENSEX
- Live price, % change, volume

### 2. 🏭 Sectoral Performance

- Auto, Pharma, IT, FMCG
- Heatmap visualization

### 3. 📋 Asset Tracker

- Searchable table of listed assets
- Real-time price and volume
- Historical trend charts

### 4. 📊 Historical Analytics

- Candlestick charts
- Volume overlays
- Moving averages

---

## 🔧 Setup Instructions

### 1. Clone the Repo

```bash
git clone https://github.com/yourusername/gemini-market-tracker.git
cd gemini-market-tracker
```

### 2. Install Dependencies

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Run the App

```bash
export FLASK_APP=app.py
flask run
```

### 4. Access Dashboard

Open [http://localhost:5000](http://localhost:5000) in your browser.

---

## 🧪 API Endpoints

| Endpoint                  | Method | Description                          |
|---------------------------|--------|--------------------------------------|
| `/api/index/<name>`       | GET    | Fetch index data                     |
| `/api/asset/<symbol>`     | GET    | Fetch asset-level data               |
| `/api/sector/<sector>`    | GET    | Sector-wise performance              |
| `/api/assets`             | GET    | List all tracked assets              |

---

## 📘 Best Practices

- Use caching for NSE API calls to avoid rate limits
- Modularize asset ingestion via CSV for offline analysis
- Secure endpoints with token-based auth for production
- Log API failures and retry with exponential backoff

---

## 📦 Deployment

### Dockerfile

```dockerfile
FROM python:3.11
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["gunicorn", "app:app", "-b", "0.0.0.0:5000"]
```

### Run with Docker

```bash
docker build -t gemini-tracker .
docker run -p 5000:5000 gemini-tracker
```

---
## 📚 References

- [NSE India Official Site](https://www.nseindia.com/)
- [Dash by Plotly](https://dash.plotly.com/)
- [Flask Documentation](https://flask.palletsprojects.com/)

---