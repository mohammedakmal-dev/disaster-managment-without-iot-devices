# System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DISASTER MANAGEMENT SYSTEM                          │
│                    GenAI-Driven, Non-IoT Architecture                       │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                           FRONTEND (React + TypeScript)                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │  Dashboard  │  │  Analysis   │  │   Alerts    │  │    About    │      │
│  │    Page     │  │    Page     │  │    Page     │  │    Page     │      │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘      │
│         │                │                │                │                │
│         └────────────────┴────────────────┴────────────────┘                │
│                              │                                               │
│                    ┌─────────▼──────────┐                                   │
│                    │   API Service      │                                   │
│                    │  (Axios Client)    │                                   │
│                    └─────────┬──────────┘                                   │
└──────────────────────────────┼────────────────────────────────────────────┘
                               │
                    HTTP/REST  │  JSON
                               │
┌──────────────────────────────▼────────────────────────────────────────────┐
│                      BACKEND (FastAPI + Python)                            │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │                    API ENDPOINTS LAYER                         │        │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │        │
│  │  │  Health  │  │ Analysis │  │  Alerts  │  │   Stats  │      │        │
│  │  │   /api/  │  │   /api/  │  │   /api/  │  │   /api/  │      │        │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│  ┌─────────────────────────▼──────────────────────────────────────┐        │
│  │                   ORCHESTRATOR SERVICE                         │        │
│  │              (Coordinates all layers)                          │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│  ┌─────────────────────────▼──────────────────────────────────────┐        │
│  │  LAYER 1: DATA INGESTION (data_ingestion.py)                  │        │
│  │  • Async API calls (OpenWeather, NewsAPI, Twitter)             │        │
│  │  • Error handling & retry logic                                │        │
│  │  • Response caching                                             │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│  ┌─────────────────────────▼──────────────────────────────────────┐        │
│  │  LAYER 2: PREPROCESSING (preprocessing.py)                     │        │
│  │  • Data cleaning & normalization                               │        │
│  │  • Text noise reduction                                         │        │
│  │  • Temporal alignment                                           │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│  ┌─────────────────────────▼──────────────────────────────────────┐        │
│  │  LAYER 3: FEATURE EXTRACTION (feature_extraction.py)           │        │
│  │  • Weather features (rainfall, wind, pressure, temp)           │        │
│  │  • Text features (keywords, urgency, context)                  │        │
│  │  • Historical features (regional vulnerability)                │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│  ┌─────────────────────────▼──────────────────────────────────────┐        │
│  │  LAYER 4: RISK SCORING (risk_scoring.py)                       │        │
│  │  • Weather Risk:    R_w = Σ(w_i × f_i)                        │        │
│  │  • Text Risk:       R_t = Σ(α_j × t_j)                        │        │
│  │  • Historical Risk: R_h = H                                    │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│  ┌─────────────────────────▼──────────────────────────────────────┐        │
│  │  LAYER 5: MULTIMODAL FUSION (risk_scoring.py)                  │        │
│  │  • CRI = λ_w×R_w + λ_t×R_t + λ_h×R_h                         │        │
│  │  • Severity = (1 + tanh(k × (CRI - τ_s))) / 2                │        │
│  │  • Priority = Severity / (1 - CRI + ε)                        │        │
│  └──────────────────────────┬─────────────────────────────────────┘        │
│                             │                                               │
│                  ┌──────────▼──────────┐                                    │
│                  │   CRI ≥ Threshold?  │                                    │
│                  └──────────┬──────────┘                                    │
│                       YES   │   NO                                          │
│              ┌──────────────┴───────────┐                                   │
│              │                          │                                   │
│  ┌───────────▼──────────────┐     ┌────▼──────┐                           │
│  │  LAYER 6: EXPLAINABILITY │     │  Return   │                           │
│  │  (explainability.py)     │     │  Results  │                           │
│  │  • Groq Cloud LLaMA-3    │     └───────────┘                           │
│  │  • Generate explanation   │                                              │
│  │  • Post-decision only     │                                              │
│  └───────────┬──────────────┘                                              │
│              │                                                               │
│  ┌───────────▼──────────────┐                                              │
│  │  LAYER 7: ALERT          │                                              │
│  │  GENERATION              │                                              │
│  │  (alert_generation.py)   │                                              │
│  │  • Create alert object    │                                              │
│  │  • Store in history       │                                              │
│  │  • Return to API          │                                              │
│  └──────────────────────────┘                                              │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL DATA SOURCES                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │  OpenWeather API │  │     NewsAPI      │  │   Twitter API    │         │
│  │                  │  │                  │  │   (Optional)     │         │
│  │  • Temperature   │  │  • News Articles │  │  • Social Posts  │         │
│  │  • Humidity      │  │  • Headlines     │  │  • Mentions      │         │
│  │  • Pressure      │  │  • Sources       │  │  • Engagement    │         │
│  │  • Wind Speed    │  │                  │  │                  │         │
│  │  • Rainfall      │  │                  │  │                  │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
│                                                                              │
│  ┌──────────────────┐  ┌──────────────────┐                               │
│  │  Groq Cloud API  │  │  Historical DB   │                               │
│  │                  │  │                  │                               │
│  │  • LLaMA-3 Model │  │  • Past Events   │                               │
│  │  • Explanations  │  │  • Regional Risk │                               │
│  │  • Low Latency   │  │  • Frequency     │                               │
│  └──────────────────┘  └──────────────────┘                               │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              DATA FLOW                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. User inputs location in frontend                                        │
│  2. Frontend sends POST /api/analyze request                                │
│  3. Orchestrator triggers Layer 1 (Data Ingestion)                          │
│  4. Raw data passes through Layers 2-5 (Processing Pipeline)                │
│  5. CRI computed and compared against threshold                             │
│  6. If alert: Layer 6 generates explanation (GenAI)                         │
│  7. Layer 7 creates alert object                                            │
│  8. Results returned to frontend                                            │
│  9. Dashboard displays risk scores, alerts, and explanations                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                         KEY DESIGN PRINCIPLES                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ✓ Non-IoT: All data from software APIs, no physical sensors               │
│  ✓ Deterministic: Transparent mathematical risk scoring                     │
│  ✓ Multimodal: Weather + Text + Historical data fusion                     │
│  ✓ Explainable: GenAI for explanations ONLY (no decision influence)        │
│  ✓ Modular: Each layer independently testable and scalable                 │
│  ✓ Real-time: Low-latency processing and alert generation                  │
│  ✓ Separation: Severity vs Priority to reduce false positives              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Technology Stack

**Backend**

- Language: Python 3.11+
- Framework: FastAPI
- Async: HTTPX, AsyncIO
- Data: NumPy, Pandas
- AI: Groq Cloud (LLaMA-3)

**Frontend**

- Language: TypeScript
- Framework: React 18
- Styling: Tailwind CSS
- State: React Query
- Charts: Recharts

**APIs**

- OpenWeather (weather)
- NewsAPI (news)
- Twitter/X (social media)
- Groq (GenAI)
