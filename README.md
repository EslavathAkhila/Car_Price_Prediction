# 🚗 Car Price Prediction API

> A production-ready Machine Learning API built with **FastAPI** that predicts used car selling prices based on vehicle characteristics. The system features JWT authentication, Redis caching, and comprehensive monitoring with Prometheus and Grafana.

![FastAPI](https://img.shields.io/badge/FastAPI-0.110.0-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-5.0.4-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Model Input Features](#-model-input-features)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Local Development](#local-development)
  - [Docker Deployment](#docker-deployment)
- [API Documentation](#-api-documentation)
- [Authentication](#-authentication)
- [Monitoring & Observability](#-monitoring--observability)
- [Deployment](#-deployment)
  - [Deploy to Render](#deploy-to-render)
- [Project Structure](#-project-structure)
- [Environment Variables](#-environment-variables)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- 🤖 **ML-Powered Predictions** — Scikit-learn model trained on real-world used car data, served via a clean REST interface
- 🔐 **Dual Authentication** — JWT token-based auth and API key validation for flexible access control
- ⚡ **Redis Caching** — Intelligent caching layer to optimize repeated prediction response times
- 📊 **Monitoring Stack** — Pre-configured Prometheus metrics collection and Grafana dashboards for real-time visibility
- 🐳 **Fully Containerized** — Complete Docker and Docker Compose setup for seamless local and cloud deployment
- 📚 **Auto-Generated Docs** — Interactive API documentation via Swagger UI and ReDoc, zero setup required
- ☁️ **Cloud-Ready** — One-click deployment configuration included for Render (`render.yaml`)
- 🔄 **Async Support** — Built on ASGI/Uvicorn for high-performance non-blocking operations

---

## 🏗️ Architecture

The application is orchestrated via Docker Compose and consists of four services connected on a shared `backend` bridge network:

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Network (backend)              │
│                                                         │
│  ┌──────────────┐    ┌──────────┐    ┌──────────────┐  │
│  │  FastAPI App │───▶│  Redis   │    │  Prometheus  │  │
│  │  :8000       │    │  :6379   │    │  :9090       │  │
│  └──────┬───────┘    └──────────┘    └──────┬───────┘  │
│         │                                   │           │
│         │            ┌──────────────────────┘           │
│         │            ▼                                   │
│         │     ┌────────────┐                            │
│         └────▶│  Grafana   │                            │
│               │  :3000     │                            │
│               └────────────┘                            │
└─────────────────────────────────────────────────────────┘
```

- **FastAPI App** — Core prediction service (`app/main.py`) with JWT/API key auth, ML inference, and Redis-backed caching
- **Redis** — Caches prediction results to reduce model inference load on repeated identical inputs
- **Prometheus** — Scrapes `/metrics` endpoint exposed by `prometheus-fastapi-instrumentator`
- **Grafana** — Visualizes Prometheus data in pre-built dashboards (default credentials: `admin / admin`)

---

## 🧠 Model Input Features

The ML model accepts the following input parameters for price prediction:

| Feature | Type | Description | Example |
|---|---|---|---|
| `company` | string | Car manufacturer / brand | `"Maruti"`, `"Hyundai"`, `"Honda"` |
| `year` | integer | Year of manufacture | `2015`, `2018` |
| `owner` | string | Ownership history | `"First"`, `"Second"`, `"Third"` |
| `fuel` | string | Fuel type | `"Petrol"`, `"Diesel"`, `"CNG"` |
| `seller_type` | string | Seller category | `"Individual"`, `"Dealer"` |
| `transmission` | string | Transmission type | `"Manual"`, `"Automatic"` |
| `km_driven` | integer | Total kilometres driven | `45000`, `120000` |
| `mileage_mpg` | float | Fuel efficiency (mpg) | `18.5`, `22.3` |
| `engine_cc` | integer | Engine displacement (cc) | `1200`, `1500` |
| `max_power_bhp` | float | Maximum power output (BHP) | `88.5`, `120.0` |
| `torque_nm` | float | Engine torque (Nm) | `115.0`, `200.0` |
| `seats` | integer | Seating capacity | `5`, `7` |

### Sample Request Payload

```json
{
  "company": "Maruti",
  "year": 2015,
  "owner": "Second",
  "fuel": "Petrol",
  "seller_type": "Individual",
  "transmission": "Manual",
  "km_driven": 70000,
  "mileage_mpg": 20.5,
  "engine_cc": 1197,
  "max_power_bhp": 88.5,
  "torque_nm": 115.0,
  "seats": 5
}
```

---

## 🚀 Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) *(recommended)*
- Python 3.11+ *(for local development without Docker)*
- Redis *(for local development caching)*

### Local Development

**1. Clone the repository**

```bash
git clone https://github.com/EslavathAkhila/Car_Price_Prediction.git
cd Car_Price_Prediction
```

**2. Create and activate a virtual environment**

```bash
python -m venv myenv
# On Linux/macOS:
source myenv/bin/activate
# On Windows:
myenv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Set up environment variables**

Create a `.env` file in the project root:

```env
API_KEY=your-secure-api-key
JWT_SECRET_KEY=your-jwt-secret-key
REDIS_URL=redis://localhost:6379
MODEL_PATH=app/models/model.joblib
```

**5. Run the application**

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be live at `http://localhost:8000`.

---

### Docker Deployment

**Build and start all services (API + Redis + Prometheus + Grafana)**

```bash
docker-compose up --build
```

**Run in detached mode**

```bash
docker-compose up -d
```

**View live logs**

```bash
docker-compose logs -f api
```

**Stop all services**

```bash
docker-compose down
```

> **Note:** The `docker-compose.yml` spins up four containers — `fastapi-app`, `redis1`, `prometheus1`, and `grafana1` — all connected on a shared `backend` bridge network. Default environment variables (`API_KEY=demo-key`, `JWT_SECRET_KEY=secret`) are baked in for local testing. **Replace these before any production deployment.**

---

## 📚 API Documentation

Once the application is running, access the interactive documentation at:

| Interface | URL |
|---|---|
| Swagger UI | `http://localhost:8000/docs` |
| ReDoc | `http://localhost:8000/redoc` |
| OpenAPI Schema | `http://localhost:8000/openapi.json` |

### Core Endpoints

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `POST` | `/api/v1/predict` | Get a used car price prediction | ✅ Yes |
| `POST` | `/api/v1/auth/token` | Generate a JWT access token | ❌ No |
| `GET` | `/health` | Service health check | ❌ No |
| `GET` | `/metrics` | Prometheus metrics scrape endpoint | ❌ No |

---

## 🔐 Authentication

The API supports two interchangeable authentication methods.

### 1. API Key Authentication

Pass your API key in the `X-API-Key` request header:

```bash
curl -X POST "http://localhost:8000/api/v1/predict" \
  -H "X-API-Key: your-api-key" \
  -H "Content-Type: application/json" \
  -d '{"company": "Maruti", "year": 2015, ...}'
```

### 2. JWT Token Authentication

**Step 1 — Obtain a token:**

```bash
curl -X POST "http://localhost:8000/api/v1/auth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=demo&password=demo123"
```

**Step 2 — Use the token in subsequent requests:**

```bash
curl -X POST "http://localhost:8000/api/v1/predict" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"company": "Maruti", "year": 2015, ...}'
```

---

## 📊 Monitoring & Observability

### Prometheus Metrics

Access real-time raw metrics at `http://localhost:9090`.

Key metrics tracked via `prometheus-fastapi-instrumentator`:

- HTTP request count and latency by route and status code
- Prediction cache hit/miss rates
- Model inference duration
- Overall HTTP status code distribution

### Grafana Dashboards

Access visualisation dashboards at `http://localhost:3000`.

**Default credentials:** `admin / admin` *(change on first login)*

Pre-configured dashboard panels include:

- API request throughput over time
- Response time percentiles (p50, p95, p99)
- Redis cache performance metrics
- Error rate tracking

### Raw Metrics Endpoint

Prometheus-formatted metrics are also directly available at:

```
http://localhost:8000/metrics
```

---

## 🌐 Deployment

### Deploy to Render

This project ships with a `render.yaml` blueprint for one-click cloud deployment.

**1. Push your code to GitHub**

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

**2. Connect to Render**

- Navigate to the [Render Dashboard](https://dashboard.render.com/)
- Click **New +** → **Blueprint**
- Connect your GitHub repository — Render will automatically detect `render.yaml`

**3. Set environment variables in the Render Dashboard**

```
MODEL_PATH=app/models/model.joblib
API_KEY=your-production-api-key
JWT_SECRET_KEY=your-production-jwt-secret
REDIS_URL=your-redis-connection-url
```

**4. Deploy** — Render builds the Docker image and deploys automatically. Live URL format:

```
https://fastapi-car-price-api.onrender.com
```

> The `render.yaml` configures the service as a Docker-based web service on the free plan with auto-deploy enabled on every push to `main`.

### Other Platforms

This project is compatible with any container-based hosting platform:

- **AWS** — ECS / Fargate
- **Google Cloud** — Cloud Run
- **Azure** — Container Apps

---

## 📁 Project Structure

```
Car_Price_Prediction/
│
├── app/
│   ├── main.py                 # FastAPI application entry point & router registration
│   ├── api/
│   │   ├── routes/             # Prediction and auth route handlers
│   │   └── dependencies.py     # Shared dependency injection (auth, Redis, model)
│   ├── models/
│   │   └── model.joblib        # Serialised scikit-learn trained ML model
│   ├── schemas/                # Pydantic request/response models
│   ├── services/               # Business logic (prediction service, cache service)
│   └── core/
│       ├── config.py           # Settings & environment variable management
│       └── security.py         # JWT creation, API key validation logic
│
├── data/                       # Raw and processed training datasets
├── notebooks/                  # Jupyter notebooks for EDA and model experimentation
├── training/                   # Model training scripts and pipelines
├── myenv/                      # Local virtual environment (git-ignored)
│
├── docker-compose.yml          # Multi-container orchestration (API, Redis, Prometheus, Grafana)
├── Dockerfile                  # Container image — python:3.11-slim base, uvicorn entrypoint
├── prometheus.yml              # Prometheus scrape configuration
├── render.yaml                 # Render cloud deployment blueprint
├── requirements.txt            # Pinned Python dependencies
├── .dockerignore               # Files excluded from Docker build context
├── .gitignore                  # Files excluded from version control
└── README.md                   # Project documentation
```

---

## ⚙️ Environment Variables

| Variable | Description | Default | Required |
|---|---|---|---|
| `API_KEY` | API key for `X-API-Key` header authentication | — | ✅ Yes |
| `JWT_SECRET_KEY` | Secret key used for signing JWT tokens | — | ✅ Yes |
| `REDIS_URL` | Redis connection URL | `redis://localhost:6379` | ✅ Yes |
| `MODEL_PATH` | Filesystem path to the serialised `.joblib` model | `app/models/model.joblib` | ✅ Yes |
| `LOG_LEVEL` | Uvicorn/application logging verbosity | `INFO` | ❌ No |
| `CACHE_TTL` | Redis cache entry expiration time in seconds | `3600` | ❌ No |

> ⚠️ **Never commit real secrets to version control.** Use a `.env` file locally and your cloud provider's secret manager in production.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch — `git checkout -b feature/YourFeature`
3. Commit your changes — `git commit -m 'Add YourFeature'`
4. Push to the branch — `git push origin feature/YourFeature`
5. Open a Pull Request

Please ensure your code:

- Follows [PEP 8](https://peps.python.org/pep-0008/) style guidelines
- Includes appropriate unit/integration tests
- Updates documentation where relevant

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👩‍💻 Author

**Eslavath Akhila**

- GitHub: [@EslavathAkhila](https://github.com/EslavathAkhila)

---

## 🙏 Acknowledgments

- API framework powered by [FastAPI](https://fastapi.tiangolo.com/)
- ML model trained using [scikit-learn](https://scikit-learn.org/)
- Metrics collection via [Prometheus](https://prometheus.io/) & [prometheus-fastapi-instrumentator](https://github.com/trallnag/prometheus-fastapi-instrumentator)
- Dashboards visualised with [Grafana](https://grafana.com/)
- Prediction caching backed by [Redis](https://redis.io/)