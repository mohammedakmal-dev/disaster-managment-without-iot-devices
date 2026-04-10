# GenAI-Driven Disaster Management and Alert System

A real-time disaster management and alert system using multimodal, non-IoT data sources with deterministic risk scoring and GenAI-based explainability.

> **📘 For complete documentation, see [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md)**

## 🎯 Overview

This system operates exclusively on software-based data sources (weather APIs, news feeds, social media, historical datasets) to provide early disaster warnings without IoT sensor dependency. It features:

- **Deterministic Risk Scoring**: Transparent, rule-based decision-making
- **Multimodal Data Fusion**: Weather, news, social media, and historical data
- **GenAI Explainability**: LLaMA-powered explanations via Groq Cloud (post-decision only)
- **Real-time Alerts**: Low-latency alert generation with severity and priority levels
- **Professional Dashboard**: React-based monitoring interface
- **Geolocation Support**: Analyze disaster risk for your current location with one click
- **Persistent Storage**: SQLite database with complete audit trail

## 🏗️ Architecture

The system follows a layered architecture with 8 distinct layers:

1. **Data Sources Layer**: External APIs (OpenWeather, NewsAPI, X/Twitter)
2. **Data Ingestion Layer**: Asynchronous API calls with error handling
3. **Preprocessing Layer**: Data cleaning and normalization
4. **Feature Extraction Layer**: Disaster-relevant indicator derivation
5. **Risk Scoring Layer**: Deterministic risk computation
6. **Multimodal Fusion Layer**: Late fusion with confidence weighting
7. **Explainability Layer**: GenAI-based natural language explanations
8. **Alert Generation Layer**: Threshold-based alert triggering

## 🚀 Technology Stack

### Backend

- **Framework**: FastAPI
- **Language**: Python 3.11+
- **Async**: HTTPX, AsyncIO
- **Data Processing**: NumPy, Pandas
- **AI Platform**: Groq Cloud (LLaMA-3)

### Frontend

- **Framework**: React 18+ with TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React Query
- **Visualization**: Recharts, Leaflet
- **Build Tool**: Vite

## 📋 Prerequisites

- Python 3.11+
- Node.js 18+
- API Keys:
  - OpenWeather API
  - NewsAPI
  - X/Twitter API (optional)
  - Groq Cloud API

## 🛠️ Installation

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Frontend Setup

```bash
cd frontend
npm install
```

## ⚙️ Configuration

### Backend Configuration

Create `.env` file in the backend directory:

```env
# API Keys
OPENWEATHER_API_KEY=your_openweather_key
NEWSAPI_KEY=your_newsapi_key
TWITTER_BEARER_TOKEN=your_twitter_token
GROQ_API_KEY=your_groq_key

# System Configuration
ALERT_THRESHOLD=0.65
WEATHER_WEIGHT=0.4
TEXT_WEIGHT=0.35
HISTORICAL_WEIGHT=0.25
```

### Frontend Configuration

Create `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:8000/api
VITE_OPENWEATHER_API_KEY=your_openweather_key
```

**Note**: The frontend needs the OpenWeather API key for the geolocation feature to convert coordinates to city names.

## 🏃 Running the Application

### Start Backend

```bash
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Start Frontend

```bash
cd frontend
npm run dev
```

Access the dashboard at: `http://localhost:5173`

## � Documentation

- **[PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md)**: Complete project documentation including:
  - Detailed architecture and design
  - API reference and examples
  - Database schema
  - Performance optimizations
  - Troubleshooting guide
  - Testing procedures
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: System architecture diagram
- **[QUICKSTART.md](QUICKSTART.md)**: Quick start guide for setup
- **API Docs**: http://localhost:8000/api/docs (when backend is running)

## �📊 API Endpoints

### Core Endpoints

- `POST /api/analyze`: Trigger disaster risk analysis
- `GET /api/alerts`: Retrieve recent alerts
- `POST /api/alerts/dummy/generate`: Generate dummy alerts for testing
- `GET /api/health`: System health check

### Analytics Endpoints

- `GET /api/analytics/stats?days=7`: System statistics and performance metrics
- `GET /api/analytics/data-quality`: Data source reliability metrics

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

## 📈 Evaluation Datasets

The system was evaluated using:

1. Historical Disaster Dataset (Kaggle)
2. Weather Data Dataset (OpenWeather + historical records)

## 🔬 Key Features

### Deterministic Risk Scoring

All disaster detection decisions use transparent mathematical formulas:

- Weather Risk: `R_w = Σ(w_i × f_i)`
- Text Risk: `R_t = Σ(α_j × t_j)`
- Composite Risk Index: `CRI = λ_w × R_w + λ_t × R_t + λ_h × R_h`

### Severity-Priority Separation

- **Severity**: Potential impact magnitude
- **Priority**: Response urgency
- Reduces false positives while maintaining early warning capability

### GenAI Explainability

- Uses Groq Cloud with LLaMA-3 for ultra-low-latency inference
- Generates explanations ONLY after decisions are made
- Does not influence risk scores or alert triggering

## 📚 Project Structure

```
disaster-management-system/
├── backend/
│   ├── app/
│   │   ├── layers/
│   │   │   ├── data_ingestion.py
│   │   │   ├── preprocessing.py
│   │   │   ├── feature_extraction.py
│   │   │   ├── risk_scoring.py
│   │   │   ├── multimodal_fusion.py
│   │   │   ├── explainability.py
│   │   │   └── alert_generation.py
│   │   ├── models/
│   │   ├── services/
│   │   └── utils/
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── types/
│   └── package.json
└── README.md
```

## 🎓 Academic Reference

This implementation is based on the research paper:
**"GenAI-Driven Disaster Management and Alert System Using Multimodal, Non-IoT Data"**

Key contributions:

- Non-IoT disaster management architecture
- Transparent deterministic risk scoring
- Separation of decision logic and GenAI explainability
- Real-time multimodal data fusion

## 📄 License

MIT License

## 👥 Contributors

Developed for Aavishkarr Projects

## 🙏 Acknowledgments

- OpenWeather API for weather data
- NewsAPI for news aggregation
- Groq Cloud for ultra-low-latency GenAI inference
- IEEE and arXiv research references
