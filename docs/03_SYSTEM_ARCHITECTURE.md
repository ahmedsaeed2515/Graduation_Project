# Section 3 — System Architecture

> **Document:** 03_SYSTEM_ARCHITECTURE.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 3.1 High-Level Architecture Overview

Hasad 360 follows a **Client-Heavy, Cloud-Augmented** architecture pattern. The mobile client performs the majority of AI inference locally (on-device), while the cloud backend handles data synchronization, model updates, price predictions, and extended NLU processing.

### Architecture Style

| Layer       | Pattern                     | Rationale                                              |
| ----------- | --------------------------- | ------------------------------------------------------ |
| Mobile      | Clean Architecture (MVVM)   | Separation of concerns, testability, offline support   |
| Backend     | Microservices (lightweight) | Independent scaling of AI services                     |
| AI Pipeline | ML Ops with model registry  | Versioned models, A/B testing, gradual rollout         |
| Data        | Event Sourcing (sync)       | Reliable offline-to-cloud data synchronization         |
| API         | REST + gRPC                 | REST for general APIs, gRPC for real-time AI inference |

---

## 3.2 Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        MOBILE CLIENT (Flutter)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │ Disease  │ │  Pest    │ │  Voice   │ │  Price   │ │  Farm    │ │
│  │ Scanner  │ │ Detector │ │ Assistant│ │ Viewer   │ │ Planner  │ │
│  │ (Camera) │ │  (Mic)   │ │  (ASR)   │ │ (Charts) │ │ (Calendar│ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ │
│       │             │            │             │            │       │
│  ┌────┴─────────────┴────────────┴─────────────┴────────────┴────┐ │
│  │                    PRESENTATION LAYER (MVVM)                   │ │
│  │          ViewModels / State Management (Riverpod)              │ │
│  └────────────────────────┬──────────────────────────────────────┘ │
│                           │                                        │
│  ┌────────────────────────┴──────────────────────────────────────┐ │
│  │                      DOMAIN LAYER                              │ │
│  │    Use Cases │ Entities │ Repository Interfaces                │ │
│  └────────────────────────┬──────────────────────────────────────┘ │
│                           │                                        │
│  ┌────────────────────────┴──────────────────────────────────────┐ │
│  │                       DATA LAYER                               │ │
│  │  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │ │
│  │  │ SQLite  │  │ TFLite   │  │  Sync    │  │  REST/gRPC    │  │ │
│  │  │ (Local  │  │ Models   │  │  Engine  │  │  API Client   │  │ │
│  │  │  DB)    │  │ (On-Dev) │  │ (Queue)  │  │  (Dio/HTTP)   │  │ │
│  │  └─────────┘  └──────────┘  └──────────┘  └───────────────┘  │ │
│  └───────────────────────────────────────────────────────────────┘ │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                    ┌──────────┴──────────┐
                    │   NETWORK LAYER     │
                    │  (Online/Offline    │
                    │   State Manager)    │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
┌─────────────────┐ ┌──────────────┐ ┌──────────────────┐
│  API GATEWAY    │ │  AUTH SERVER │ │  CDN / STATIC    │
│  (FastAPI)      │ │  (Firebase)  │ │  (Model Files)   │
│  /api/v1/*      │ │  Auth + OTP  │ │  TFLite Bundles  │
└────────┬────────┘ └──────────────┘ └──────────────────┘
         │
         ├─────────────────────────────────────────┐
         │                                         │
         ▼                                         ▼
┌──────────────────┐                    ┌──────────────────┐
│  AI SERVICES     │                    │  DATA SERVICES   │
│  ┌────────────┐  │                    │  ┌────────────┐  │
│  │ Disease    │  │                    │  │ User       │  │
│  │ Inference  │  │                    │  │ Service    │  │
│  │ (Cloud)    │  │                    │  │ (Profile)  │  │
│  ├────────────┤  │                    │  ├────────────┤  │
│  │ Price      │  │                    │  │ Farm Log   │  │
│  │ Prediction │  │                    │  │ Service    │  │
│  ├────────────┤  │                    │  ├────────────┤  │
│  │ NLU        │  │                    │  │ Knowledge  │  │
│  │ Pipeline   │  │                    │  │ Base       │  │
│  ├────────────┤  │                    │  ├────────────┤  │
│  │ Model      │  │                    │  │ Market     │  │
│  │ Registry   │  │                    │  │ Data Svc   │  │
│  └────────────┘  │                    │  └────────────┘  │
└──────────────────┘                    └────────┬─────────┘
                                                 │
                                                 ▼
                                        ┌──────────────────┐
                                        │   DATABASES      │
                                        │  ┌────────────┐  │
                                        │  │ PostgreSQL │  │
                                        │  │ (Primary)  │  │
                                        │  ├────────────┤  │
                                        │  │ Redis      │  │
                                        │  │ (Cache)    │  │
                                        │  ├────────────┤  │
                                        │  │ Firebase   │  │
                                        │  │ Storage    │  │
                                        │  │ (Images)   │  │
                                        │  └────────────┘  │
                                        └──────────────────┘
```

---

## 3.3 Data Flow Diagrams

### 3.3.1 Disease Diagnosis Flow (Offline)

```
User Taps Camera
       │
       ▼
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ Image Capture│────▶│ Preprocessing    │────▶│ TFLite Inference │
│ (Camera API) │     │ • Resize 224x224 │     │ • MobileNetV3    │
│              │     │ • Normalize      │     │ • 28 classes     │
│              │     │ • Augment (opt.) │     │ • Confidence %   │
└──────────────┘     └──────────────────┘     └───────┬──────────┘
                                                      │
                                                      ▼
                                              ┌──────────────────┐
                                              │ Result Mapping   │
                                              │ • Disease name   │
                                              │ • Severity       │
                                              │ • Treatment DB   │
                                              │   lookup         │
                                              └───────┬──────────┘
                                                      │
                                        ┌─────────────┼─────────────┐
                                        ▼             ▼             ▼
                                 ┌────────────┐ ┌──────────┐ ┌───────────┐
                                 │ Display    │ │ Save to  │ │ Queue for │
                                 │ Result     │ │ Local DB │ │ Cloud     │
                                 │ Card       │ │ (SQLite) │ │ Sync      │
                                 └────────────┘ └──────────┘ └───────────┘
```

### 3.3.2 Acoustic Pest Detection Flow

```
User Places Phone on Tree Trunk
       │
       ▼
┌──────────────────┐     ┌──────────────────────┐     ┌───────────────────┐
│ Audio Recording  │────▶│ Audio Preprocessing  │────▶│ Feature Extraction│
│ • 16kHz Mono     │     │ • Noise reduction    │     │ • Mel Spectrogram │
│ • 10–30 seconds  │     │ • Bandpass filter    │     │ • 128 mel bands   │
│ • WAV format     │     │   (200Hz–8kHz)       │     │ • MFCC (optional) │
└──────────────────┘     │ • Amplitude norm.    │     └───────┬───────────┘
                         └──────────────────────┘             │
                                                              ▼
                                                   ┌──────────────────┐
                                                   │ CNN Classifier   │
                                                   │ • 2D CNN on      │
                                                   │   spectrogram    │
                                                   │ • Binary: pest/  │
                                                   │   no-pest        │
                                                   │ • Optional: pest │
                                                   │   type ID        │
                                                   └───────┬──────────┘
                                                           │
                                                           ▼
                                                   ┌──────────────────┐
                                                   │ Result + Action  │
                                                   │ • Confidence %   │
                                                   │ • Recommendation │
                                                   │ • Save to log    │
                                                   └──────────────────┘
```

### 3.3.3 Price Prediction Flow (Online)

```
User Selects Crop + Market
       │
       ▼
┌──────────────┐     ┌──────────────────┐     ┌──────────────────────┐
│ Request      │────▶│ API Gateway      │────▶│ Price Prediction     │
│ Parameters   │     │ • Auth check     │     │ Service              │
│ • crop_id    │     │ • Rate limit     │     │ • Fetch latest data  │
│ • market_id  │     │ • Cache check    │     │ • Run LSTM/Prophet   │
│ • horizon    │     │                  │     │ • Generate forecast  │
└──────────────┘     └──────────────────┘     └───────┬──────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────────┐
                                              │ Response         │
                                              │ • 7/14/30d pred  │
                                              │ • Confidence     │
                                              │ • Buy/Sell signal│
                                              │ • Cache locally  │
                                              └──────────────────┘
```

### 3.3.4 Offline Sync Flow

```
┌────────────────────────────────────────────────────────────┐
│                    OFFLINE STATE                           │
│                                                            │
│  User actions generate events:                             │
│  • DiagnosisCompleted(image, result, timestamp)            │
│  • ProfileUpdated(fields)                                  │
│  • PlanModified(plan_id, changes)                          │
│           │                                                │
│           ▼                                                │
│  ┌──────────────────┐                                      │
│  │  Event Queue     │ ← Persisted in SQLite                │
│  │  (FIFO, durable) │ ← Each event has UUID + timestamp    │
│  └────────┬─────────┘                                      │
│           │                                                │
└───────────┼────────────────────────────────────────────────┘
            │
            │  ◄── Connectivity detected (NetworkManager listener)
            │
            ▼
┌────────────────────────────────────────────────────────────┐
│                    ONLINE STATE                            │
│                                                            │
│  ┌──────────────────┐     ┌──────────────────┐             │
│  │  Sync Engine     │────▶│  Cloud API       │             │
│  │  • Batch upload  │     │  • Idempotent    │             │
│  │  • Retry logic   │     │    endpoints     │             │
│  │  • Conflict      │     │  • Returns ack   │             │
│  │    resolution    │     │    per event     │             │
│  └──────────────────┘     └──────────────────┘             │
│           │                                                │
│           ▼                                                │
│  ┌──────────────────┐                                      │
│  │  Pull Updates    │                                      │
│  │  • New model     │                                      │
│  │    versions      │                                      │
│  │  • Knowledge     │                                      │
│  │    base updates  │                                      │
│  │  • Price data    │                                      │
│  │    refresh       │                                      │
│  └──────────────────┘                                      │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 3.4 AI Model Pipeline

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ DATA        │────▶│ TRAINING     │────▶│ EVALUATION   │────▶│ DEPLOYMENT   │
│ COLLECTION  │     │              │     │              │     │              │
│ • Kaggle    │     │ • PyTorch/   │     │ • Test set   │     │ • Convert    │
│ • PlantVil. │     │   TF         │     │   accuracy   │     │   to TFLite  │
│ • Field     │     │ • Transfer   │     │ • F1 score   │     │ • Quantize   │
│   photos    │     │   Learning   │     │ • Confusion  │     │   (INT8)     │
│ • Augment.  │     │ • Fine-tune  │     │   matrix     │     │ • Bundle in  │
│             │     │ • Validate   │     │ • Edge case  │     │   APK        │
└─────────────┘     └──────────────┘     │   review     │     │ • Upload to  │
                                         └──────────────┘     │   model CDN  │
                                                              └──────┬───────┘
                                                                     │
                                                              ┌──────┴───────┐
                                                              │ MONITORING   │
                                                              │ • Inference  │
                                                              │   logs       │
                                                              │ • Accuracy   │
                                                              │   drift      │
                                                              │ • User       │
                                                              │   feedback   │
                                                              └──────────────┘
```

---

## 3.5 Backend Architecture

### Microservice Decomposition

| Service                  | Responsibility                                    | Technology        | Port |
| ------------------------ | ------------------------------------------------- | ----------------- | ---- |
| **API Gateway**          | Request routing, auth verification, rate limiting | FastAPI + Nginx   | 8000 |
| **Auth Service**         | User registration, OTP, token management          | Firebase Auth     | —    |
| **Disease AI Service**   | Cloud-side disease inference (high-res analysis)  | FastAPI + PyTorch | 8001 |
| **Price Service**        | Price data ingestion, LSTM inference, caching     | FastAPI + Prophet | 8002 |
| **NLU Service**          | Speech-to-text, intent classification, TTS        | FastAPI + Whisper | 8003 |
| **User Service**         | Profile CRUD, farm management, preferences        | FastAPI           | 8004 |
| **Sync Service**         | Event ingestion from mobile, conflict resolution  | FastAPI           | 8005 |
| **Knowledge Service**    | Treatment DB, crop encyclopedia, pest library     | FastAPI           | 8006 |
| **Notification Service** | Push notifications, scheduled reminders           | FastAPI + FCM     | 8007 |

### Inter-Service Communication

```
API Gateway ──REST──▶ All Services (synchronous)
Disease AI Service ──Event──▶ Notification Service (async, via Redis Pub/Sub)
Price Service ──Event──▶ Notification Service (async, sell-window alerts)
Sync Service ──Event──▶ User Service (profile updates from mobile)
```

---

## 3.6 Mobile Architecture (Flutter)

### Architecture Pattern: Clean Architecture + MVVM

```
┌────────────────────────────────────────────────────────────┐
│                     PRESENTATION                           │
│  ┌────────────────────────────────────────────────────────┐│
│  │ Screens (Widgets)                                      ││
│  │ • HomeScreen, DiagnosisScreen, PestScreen, PriceScreen ││
│  │ • VoiceScreen, CalendarScreen, ProfileScreen           ││
│  └───────────────────────┬────────────────────────────────┘│
│                          │ observes                        │
│  ┌───────────────────────┴────────────────────────────────┐│
│  │ ViewModels (Riverpod StateNotifiers)                   ││
│  │ • DiagnosisViewModel, PestViewModel, PriceViewModel    ││
│  │ • VoiceViewModel, CalendarViewModel                    ││
│  └───────────────────────┬────────────────────────────────┘│
│                          │ calls                           │
├──────────────────────────┼─────────────────────────────────┤
│                     DOMAIN                                 │
│  ┌───────────────────────┴────────────────────────────────┐│
│  │ Use Cases                                              ││
│  │ • DiagnoseDisease, DetectPest, PredictPrice            ││
│  │ • ProcessVoiceCommand, GenerateCalendar                ││
│  ├────────────────────────────────────────────────────────┤│
│  │ Entities                                               ││
│  │ • Diagnosis, PestResult, PriceForecast, FarmPlan       ││
│  │ • User, Farm, Crop, Treatment                          ││
│  ├────────────────────────────────────────────────────────┤│
│  │ Repository Interfaces (abstract)                       ││
│  │ • IDiagnosisRepository, IPriceRepository, etc.         ││
│  └───────────────────────┬────────────────────────────────┘│
│                          │ implements                      │
├──────────────────────────┼─────────────────────────────────┤
│                     DATA                                   │
│  ┌───────────────────────┴────────────────────────────────┐│
│  │ Repositories (concrete implementations)               ││
│  │ • DiagnosisRepositoryImpl (local + remote)             ││
│  ├────────────────────────────────────────────────────────┤│
│  │ Data Sources                                           ││
│  │ • LocalDataSource (SQLite via drift)                   ││
│  │ • RemoteDataSource (Dio HTTP client)                   ││
│  │ • MLDataSource (TFLite interpreter)                    ││
│  ├────────────────────────────────────────────────────────┤│
│  │ Models (DTOs)                                          ││
│  │ • DiagnosisModel, PriceForecastModel, etc.             ││
│  └────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────┘
```

### State Management: Riverpod

**Why Riverpod:**

- Compile-time safety (no runtime errors from missing providers)
- Built-in support for async state (AsyncValue)
- Testable (providerContainer for unit tests)
- No BuildContext dependency for business logic
- Efficient rebuilds (granular subscriptions)

### Navigation: GoRouter

**Why GoRouter:**

- Declarative routing
- Deep link support
- Type-safe route parameters
- Nested navigation for bottom nav bar

---

## 3.7 Offline Logic Architecture

### Offline-First Principles

1. **Local First**: All data is written to SQLite first, then synced to cloud
2. **Optimistic UI**: UI reflects local state immediately, not waiting for cloud confirmation
3. **Queue Everything**: All cloud-bound operations enter a durable FIFO queue
4. **Idempotent Sync**: Every sync operation can be safely retried without side effects
5. **Conflict Resolution**: Last-Write-Wins (LWW) with timestamp, server timestamp is authority

### Offline Capability Matrix

| Feature            | Offline Capability | Data Required Locally                        |
| ------------------ | :----------------: | -------------------------------------------- |
| Disease Diagnosis  |      ✅ Full       | TFLite model (~15MB), Treatment DB (~2MB)    |
| Pest Detection     |      ✅ Full       | TFLite model (~8MB)                          |
| Price Prediction   |   ⚠️ Cached only   | Last cached prediction (auto-refreshed)      |
| Voice Commands     |   ⚠️ Basic only    | Whisper Tiny model (~40MB), basic intent map |
| Farm Calendar      |      ✅ Full       | Crop rules DB (~1MB), user profile           |
| Knowledge Base     |      ✅ Full       | Pre-cached articles (~5MB)                   |
| History/Logs       |      ✅ Full       | SQLite database                              |
| Profile Management |      ✅ Full       | SQLite database                              |

### Total On-Device Storage Budget

| Component            | Size        |
| -------------------- | ----------- |
| TFLite Models (all)  | ~65 MB      |
| Treatment Database   | ~2 MB       |
| Crop Rules Database  | ~1 MB       |
| Knowledge Base Cache | ~5 MB       |
| Voice Command Assets | ~40 MB      |
| SQLite Database      | ~10 MB      |
| App Binary           | ~30 MB      |
| **Total**            | **~153 MB** |

---

## 3.8 API Design

### API Convention

- **Base URL**: `https://api.hasad360.com/v1`
- **Authentication**: Bearer token (Firebase JWT)
- **Format**: JSON (request and response)
- **Versioning**: URL path versioning (`/v1/`, `/v2/`)
- **Error Format**: RFC 7807 Problem Details

### Key Endpoints

```
POST   /v1/auth/otp/send          — Send OTP to phone number
POST   /v1/auth/otp/verify        — Verify OTP and return JWT
GET    /v1/auth/profile            — Get current user profile
PUT    /v1/auth/profile            — Update user profile

POST   /v1/diagnosis/analyze       — Upload image for cloud analysis
GET    /v1/diagnosis/history       — Get diagnosis history
GET    /v1/diagnosis/{id}          — Get single diagnosis detail

POST   /v1/pest/analyze            — Upload audio for cloud analysis
GET    /v1/pest/history            — Get pest detection history

GET    /v1/prices/{crop_id}        — Get price prediction
GET    /v1/prices/markets          — List available markets
GET    /v1/prices/crops            — List supported crops

POST   /v1/voice/transcribe        — Transcribe Egyptian Arabic audio
POST   /v1/voice/intent            — Classify user intent
POST   /v1/voice/synthesize        — Generate TTS response

POST   /v1/sync/events             — Batch upload offline events
GET    /v1/sync/updates             — Pull pending updates for device

GET    /v1/knowledge/treatments/{disease_id}  — Get treatment info
GET    /v1/knowledge/crops                     — List crop encyclopedia
GET    /v1/knowledge/pests                     — List pest library
GET    /v1/knowledge/articles                  — Get feed articles

GET    /v1/calendar/{farm_id}      — Get generated farm calendar
POST   /v1/calendar/generate       — Generate new farm plan

GET    /v1/models/manifest         — Get latest model versions
GET    /v1/models/download/{id}    — Download model file

POST   /v1/notifications/register  — Register FCM token
PUT    /v1/notifications/settings  — Update notification preferences
```

### API Response Format (Standard)

```json
{
  "status": "success",
  "data": { ... },
  "meta": {
    "request_id": "uuid",
    "timestamp": "ISO-8601",
    "version": "1.0"
  }
}
```

### API Error Format

```json
{
  "status": "error",
  "error": {
    "code": "DISEASE_MODEL_UNAVAILABLE",
    "message": "The disease diagnosis model is temporarily unavailable",
    "details": { ... }
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "ISO-8601"
  }
}
```

---

## 3.9 Security Architecture

```
┌──────────────────────────────────────────────────────┐
│                  SECURITY LAYERS                      │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │ Transport Security                             │  │
│  │ • TLS 1.3 for all API communication            │  │
│  │ • Certificate pinning in mobile app            │  │
│  │ • HSTS headers on all endpoints                │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │ Authentication                                 │  │
│  │ • Firebase Auth (phone OTP + Google)            │  │
│  │ • JWT tokens (1h access, 30d refresh)           │  │
│  │ • Token refresh flow with rotation              │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │ Authorization                                  │  │
│  │ • Role-based (user, premium_user, admin)        │  │
│  │ • Resource-level (users can only access own data│  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │ Data Protection                                │  │
│  │ • SQLite encryption (SQLCipher) on device       │  │
│  │ • PostgreSQL row-level security in cloud        │  │
│  │ • Image data stripped of EXIF before upload     │  │
│  │ • PII anonymization in analytics               │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │ API Security                                   │  │
│  │ • Rate limiting (100 req/min per user)          │  │
│  │ • Request size limits (10MB max)                │  │
│  │ • Input validation on all endpoints             │  │
│  │ • CORS restricted to known origins              │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

_Next Section: [04 — AI Model Architecture](./04_AI_MODEL_ARCHITECTURE.md)_
