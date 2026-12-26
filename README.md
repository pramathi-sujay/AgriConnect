# AgriConnect

**AI-Powered Precision Agriculture Platform**

AgriConnect is a microservices-based precision agriculture platform that gives farmers crop disease detection, AI-assisted treatment guidance, irrigation recommendations and mandi market prices through a single API.

It combines computer vision, retrieval-augmented generation (RAG), rule-based decision logic and event-driven communication in a modular backend.

## Table of Contents

- [Overview](#overview)
- [Goals](#goals)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Service Catalog](#service-catalog)
- [End-to-End Workflows](#end-to-end-workflows)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Usage Examples](#api-usage-examples)
- [API Documentation](#api-documentation)
- [Data and Event Architecture](#data-and-event-architecture)
- [Security](#security)
- [Testing and Troubleshooting](#testing-and-troubleshooting)
- [Known Limitations](#known-limitations)
- [Future Enhancements](#future-enhancements)

## Overview

Farmers make decisions using several kinds of information: visible crop symptoms, growth stage, soil moisture, weather and market prices. AgriConnect brings these together in one platform.

The backend is split into independent services. An API Gateway is the single entry point for clients, and specialist services handle disease detection, agricultural advisory, irrigation, market prices and notifications. Shared infrastructure provides persistent storage, caching, event streaming and vector search.

### Core capabilities

- **Crop disease detection:** classifies an uploaded crop image into one of 44 disease classes using a MobileNetV2 model.
- **AI-assisted advisory:** a RAG pipeline retrieves relevant agricultural knowledge and generates treatment guidance.
- **Irrigation recommendations:** rule-based recommendations by crop and growth stage, adjusted for weather conditions.
- **Market prices:** mandi price data and price trends.
- **Notifications:** a dedicated service for downstream alerts.
- **Authentication and API controls:** JWT authentication, bcrypt password hashing and Redis-backed rate limiting at the gateway.

## Goals

AgriConnect is designed to:

- Structure an agriculture application as microservices.
- Expose one unified API while keeping each domain in its own service.
- Integrate an image-classification model into an API workflow.
- Ground generated advice in retrieved agricultural knowledge using RAG.
- Keep irrigation logic transparent with rule-based recommendations.
- Connect services asynchronously through events instead of direct HTTP calls everywhere.
- Run every service and its infrastructure with Docker Compose.

## Key Features

| Feature | Description |
|---|---|
| JWT authentication | Token-based authentication for protected endpoints |
| Password hashing | Passwords are hashed with bcrypt |
| Rate limiting | Redis-backed sliding-window rate limiting at 100 requests per minute |
| Disease classification | MobileNetV2 classifier across 44 PlantVillage classes, with a mock fallback for development |
| RAG-based advisory | LangChain orchestrates retrieval from Qdrant and generation with OpenAI, Ollama or a mock provider |
| Irrigation engine | Rule-based recommendations for 4 crops across 3 growth stages |
| Event-driven integration | Asynchronous processing over 4 Kafka topics |
| Caching | Redis caches market prices, irrigation results and sessions |
| API exploration | Every FastAPI service exposes interactive OpenAPI docs |
| Containerized deployment | Docker Compose runs the full stack |

## System Architecture

```mermaid
flowchart TB
    Farmer[Farmer / Client] --> Nginx[Nginx Reverse Proxy]
    Nginx --> Gateway[API Gateway<br/>FastAPI · JWT · Redis]

    Gateway --> Disease[Disease Detection<br/>FastAPI · MobileNetV2]
    Gateway --> Advisory[AI Advisory<br/>RAG · LangChain · Qdrant]
    Gateway --> Irrigation[Irrigation Service<br/>Rule-based Engine]
    Gateway --> Market[Market Price Service<br/>PostgreSQL · Redis]
    Gateway --> Notify[Notification Service]

    Disease --> Kafka[(Kafka Event Streaming)]
    Kafka --> Advisory
    Kafka --> Notify

    Advisory --> Qdrant[(Qdrant Vector Database)]
    Disease --> PostgreSQL[(PostgreSQL)]
    Advisory --> PostgreSQL
    Irrigation --> Redis[(Redis Cache)]
    Market --> PostgreSQL
    Market --> Redis
```

- **Nginx** is the external reverse proxy.
- **API Gateway** handles authentication, rate limiting and routing.
- **Domain services** each own one capability.
- **Kafka** carries events between services.
- **PostgreSQL** stores relational data.
- **Redis** handles caching and rate limiting.
- **Qdrant** provides vector similarity search for the RAG pipeline.

## Service Catalog

| Component | Port(s) | Technology | Responsibility |
|---|---|---|---|
| Nginx | 80 | nginx:alpine | Reverse proxy and external entry point |
| API Gateway | 8000 | FastAPI, JWT, Redis | Authentication, rate limiting, request routing |
| Disease Detection | 8001 | FastAPI, MobileNetV2, Kafka | Crop-image classification and event publishing |
| AI Advisory (RAG) | 8002 | LangChain, Qdrant, Kafka | Retrieval and generation of agricultural guidance |
| Irrigation | 8003 | FastAPI, Redis | Rule-based irrigation recommendations |
| Market Price | 8004 | FastAPI, PostgreSQL, Redis | Mandi prices and trends |
| Notification | 8005 | FastAPI, Kafka | Notification and alert processing |
| PostgreSQL | 5532 | postgres:16-alpine | Relational persistence |
| Redis | 6579 | redis:7-alpine | Cache and rate limiting |
| Kafka | 9092, 9094 | apache/kafka (KRaft) | Event streaming |
| Qdrant | 6433 | qdrant/qdrant | Vector storage and similarity search |

### 1. Nginx reverse proxy
Nginx accepts external HTTP traffic on port 80 and forwards it to the API Gateway, as configured in `nginx/nginx.conf`. Clients use one address instead of calling internal services directly.

### 2. API Gateway
The FastAPI gateway on port 8000 authenticates requests with JWT, applies Redis-backed rate limiting and routes each request to the right domain service.

### 3. Disease Detection
Accepts an uploaded crop image, preprocesses it and classifies it with MobileNetV2 into one of 44 PlantVillage classes. A mock fallback lets the service run without model weights during development. Results are stored in PostgreSQL and published to Kafka, where the AI Advisory and Notification services consume them.

### 4. AI Advisory (RAG)
Combines retrieval and generation. LangChain orchestrates the flow: relevant agricultural knowledge is retrieved from Qdrant, and the configured language model generates guidance from that context. It consumes disease events from Kafka, so a detected disease can flow straight into treatment guidance.

### 5. Irrigation
Calculates irrigation recommendations from crop type, growth stage, soil moisture and temperature, using rules for 4 crops and 3 growth stages. Results are cached in Redis.

### 6. Market Price
Serves mandi prices and trends. Data is stored in PostgreSQL and frequently requested responses are cached in Redis.

### 7. Notification
Consumes events from Kafka and processes alerts and notifications.

### 8. Shared infrastructure
- **PostgreSQL:** relational data storage.
- **Redis:** caching and rate limiting.
- **Kafka:** asynchronous event streaming.
- **Qdrant:** vector storage and semantic retrieval for agricultural knowledge.

## End-to-End Workflows

### Workflow A: Crop disease detection

```mermaid
sequenceDiagram
    participant F as Farmer / Client
    participant G as API Gateway
    participant D as Disease Detection
    participant DB as PostgreSQL
    participant K as Kafka
    participant A as AI Advisory

    F->>G: Upload crop image
    G->>D: Route authenticated request
    D->>D: Validate and preprocess image
    D->>D: Run MobileNetV2 inference
    D->>DB: Persist result
    D->>K: Publish disease event
    K-->>A: Advisory service consumes event
```

1. The client uploads a crop image through the gateway.
2. The disease service validates and preprocesses the image, then runs MobileNetV2 inference.
3. The result is stored in PostgreSQL and published to Kafka as a disease event.
4. The AI Advisory service consumes the event to generate treatment guidance.

### Workflow B: RAG-based advisory

```mermaid
flowchart TD
    Input[Crop and disease context] --> Query[Build retrieval query]
    Query --> Embed[Create text embedding]
    Embed --> Search[Search relevant vectors in Qdrant]
    Search --> Context[Assemble retrieved context]
    Context --> Prompt[Build model prompt]
    Prompt --> LLM[Configured LLM provider]
    LLM --> Advice[Generated agricultural advisory]
```

1. A retrieval query is built from the crop and disease context.
2. The query is embedded and used to search the agricultural knowledge base in Qdrant.
3. The most relevant passages are assembled into context and inserted into the prompt.
4. The configured LLM (OpenAI, Ollama or mock) generates guidance grounded in that context.

> RAG reduces, but does not eliminate, incorrect output. AgriConnect provides decision support and is not a replacement for qualified agricultural advice.

### Workflow C: Irrigation recommendation
1. The client sends crop, growth stage, soil moisture and temperature.
2. The irrigation service evaluates the inputs against its rules.
3. Weather conditions adjust the base recommendation.
4. The recommendation is returned and cached in Redis.

### Workflow D: Market-price lookup
1. The client requests prices by crop and state.
2. The market-price service checks Redis for a cached response.
3. On a cache miss, it reads the data from PostgreSQL and caches the result.
4. Prices and trend data are returned to the client.

## Technology Stack

| Technology | Role |
|---|---|
| Python | Backend language |
| FastAPI + Uvicorn | API framework and ASGI server for every service |
| Nginx | Reverse proxy |
| JWT | Token-based authentication |
| bcrypt | Password hashing |
| PostgreSQL | Relational database |
| SQLAlchemy | ORM |
| Alembic | Database migrations |
| Redis | Caching and rate limiting |
| Apache Kafka (KRaft) | Event streaming between services |
| PyTorch / MobileNetV2 | Crop disease classification |
| LangChain | RAG orchestration |
| Qdrant | Vector database |
| OpenAI / Ollama / mock | Swappable LLM providers for advisory generation |
| Docker Compose | Multi-service orchestration |

## Repository Structure

```
AgriConnect/
├── docker-compose_v2.yml       # Full-stack Docker Compose configuration
├── .env.example                # Environment-variable template
├── nginx/
│   └── nginx.conf              # Reverse-proxy configuration
├── shared/
│   ├── config.py               # Shared Pydantic settings
│   ├── database.py             # SQLAlchemy setup
│   ├── models/                 # Shared SQLAlchemy models
│   └── schemas/
│       └── events.py           # Kafka event schemas
├── migrations/                 # Alembic migrations
├── alembic.ini                 # Alembic configuration
├── gateway/                    # API Gateway (port 8000)
├── disease_detection/          # Disease Detection (port 8001)
├── ai_advisory/                # AI Advisory / RAG (port 8002)
├── irrigation/                 # Irrigation Engine (port 8003)
├── market_price/               # Market Price service (port 8004)
├── notification/               # Notification service (port 8005)
└── ai_ml_models/               # MobileNetV2 model assets
```

## Prerequisites

- Docker and Docker Compose (`docker compose`)
- Git
- `curl` and `jq` for the example API calls
- A crop image (for example `sample_leaf.jpg`) to test disease detection
- An OpenAI API key, only if you use the OpenAI provider

Commands assume a Bash-compatible shell. On Windows, use WSL or Git Bash.

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/pramathi-sujay/AgriConnect.git
cd AgriConnect
```

### 2. Configure environment variables
```bash
cp .env.example .env
```
Edit `.env` as needed. Add `OPENAI_API_KEY` only if you use the OpenAI provider. Never commit `.env`.

### 3. Build and start the platform
```bash
docker compose -f docker-compose_v2.yml up -d --build
```

### 4. Check status and logs
```bash
docker compose -f docker-compose_v2.yml ps
docker compose -f docker-compose_v2.yml logs -f
docker compose -f docker-compose_v2.yml logs -f gateway   # one service
```

### 5. Check the health endpoint
```bash
curl http://localhost:8000/api/v1/health   # gateway directly
curl http://localhost/api/v1/health        # through Nginx
```

### 6. Stop the platform
```bash
docker compose -f docker-compose_v2.yml down
```
Use `docker compose down -v` only if you also want to delete stored data volumes.

## Configuration

All environment variables are listed in `.env.example`. The advisory service's LLM provider is selected with `LLM_PROVIDER`:

| Setting | Purpose |
|---|---|
| `LLM_PROVIDER=mock` | Mock provider for local testing; no API key needed |
| `LLM_PROVIDER=openai` | OpenAI provider; requires `OPENAI_API_KEY` |
| `LLM_PROVIDER=ollama` | Local models through Ollama |
| `OPENAI_API_KEY` | OpenAI credential; never commit it |

Local testing:
```bash
LLM_PROVIDER=mock
```

OpenAI:
```bash
LLM_PROVIDER=openai
OPENAI_API_KEY=replace_with_your_key
```

## API Usage Examples

### 1. Health check
```bash
curl http://localhost:8000/api/v1/health
```

### 2. Register a farmer
```bash
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Ravi Kumar",
    "email": "ravi@example.com",
    "password": "replace-with-a-strong-password",
    "state": "Karnataka"
  }'
```

### 3. Log in and capture the token
```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "ravi@example.com",
    "password": "replace-with-the-password-used-at-registration"
  }' | jq -r '.access_token')

echo "$TOKEN"
```

### 4. Detect crop disease
```bash
curl -X POST http://localhost:8000/api/v1/detect \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@sample_leaf.jpg"
```

### 5. Get an irrigation recommendation
```bash
curl -G "http://localhost:8000/api/v1/irrigation" \
  -H "Authorization: Bearer $TOKEN" \
  --data-urlencode "crop=rice" \
  --data-urlencode "soil_moisture=35" \
  --data-urlencode "temperature=32" \
  --data-urlencode "growth_stage=vegetative"
```

### 6. Check market prices
```bash
curl -G "http://localhost:8000/api/v1/market-prices" \
  -H "Authorization: Bearer $TOKEN" \
  --data-urlencode "crop=rice" \
  --data-urlencode "state=Karnataka"
```

## API Documentation

Each service exposes interactive OpenAPI docs once it is running:

| Service | URL |
|---|---|
| API Gateway (through Nginx) | http://localhost/docs |
| API Gateway (direct) | http://localhost:8000/docs |
| Disease Detection | http://localhost:8001/docs |
| AI Advisory | http://localhost:8002/docs |
| Irrigation | http://localhost:8003/docs |
| Market Price | http://localhost:8004/docs |
| Notification | http://localhost:8005/docs |

## Data and Event Architecture

### PostgreSQL
Relational storage for application data. Models live in `shared/models/`, and schema changes are managed with Alembic migrations in `migrations/`.

### Redis
Caches market prices, irrigation results and sessions, and backs the gateway's sliding-window rate limiter.

### Kafka
Services communicate asynchronously over 4 Kafka topics running in KRaft mode. Event schemas are defined in `shared/schemas/events.py`.

### Qdrant
Stores embeddings of the agricultural knowledge base. For each advisory query, the most relevant passages are retrieved by vector similarity and passed to the language model as context.

## Security

- **Secrets:** API keys, database credentials and signing keys are read from environment variables and never committed.
- **Passwords:** hashed with bcrypt.
- **JWT:** protected endpoints require a valid, signed, unexpired token.
- **Rate limiting:** the gateway allows 100 requests per minute using a Redis sliding window.
- **Network exposure:** in production, keep PostgreSQL, Redis, Kafka and Qdrant on an internal network, not exposed publicly.

## Testing and Troubleshooting

```bash
docker compose -f docker-compose_v2.yml ps
docker compose -f docker-compose_v2.yml logs --tail=200
docker compose -f docker-compose_v2.yml logs --tail=200 disease_detection
```

| Symptom | What to check |
|---|---|
| A container exits on startup | Its logs and required environment variables |
| Gateway is unreachable | Gateway status, port mappings and Nginx config |
| Login fails | Registration response, credentials and database connectivity |
| Protected endpoint returns 401 | The token is valid and sent as `Authorization: Bearer <token>` |
| Disease endpoint rejects the image | File path, multipart field name (`file`) and image format |
| Advisory fails | `LLM_PROVIDER`, credentials, and the local model if using Ollama |
| Kafka-driven behaviour doesn't happen | Broker health, topics and producer/consumer logs |
| Cached values look stale | Cache TTL for that service |
| API docs don't load | The service is running and its port is published |

## Known Limitations

- The mock fallback in disease detection returns placeholder results, not real predictions.
- Irrigation recommendations are rule-based, not predicted by a trained model.
- Like any LLM system, the advisory service can produce incomplete or incorrect guidance even with retrieval.
- This is a development setup and has not been through a production security review.

## Future Enhancements

- Automated tests and stronger input validation for every service.
- Confidence thresholds with a safe fallback for uncertain disease predictions.
- Source citations and expert review for treatment recommendations.
- Data-source and last-updated timestamps for market prices.
- Distributed tracing, structured logging and metrics.
- Kafka retries, idempotent consumers and dead-letter queues.
- Role-based authorization and centralized secret management.
- Wider crop and regional coverage.
- Multilingual support for farmers.
