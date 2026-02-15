# Section 6 — Team Structure (6 Members)

> **Document:** 06_TEAM_STRUCTURE.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 6.1 Team Overview

| #   | Role                               | Code | Focus Area                           |
| --- | ---------------------------------- | ---- | ------------------------------------ |
| 1   | Tech Lead / Backend Developer      | TL   | System architecture, backend, DevOps |
| 2   | Mobile Developer (Senior)          | MOB1 | Flutter app core, architecture       |
| 3   | Mobile Developer (Junior)          | MOB2 | Flutter UI, offline logic            |
| 4   | AI/ML Engineer (Vision)            | AI1  | Disease + pest models                |
| 5   | AI/ML Engineer (NLP + Forecasting) | AI2  | Voice, NLU, price models             |
| 6   | Designer + QA + Documentation      | DQA  | UI/UX design, testing, docs          |

---

## 6.2 Detailed Role Definitions

### Member 1: Tech Lead / Backend Developer (TL)

| Attribute            | Detail                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| **Title**            | Technical Lead & Backend Engineer                                                                      |
| **Primary Focus**    | System architecture decisions, backend service development, database design, deployment infrastructure |
| **Responsibilities** |                                                                                                        |
|                      | • Define and enforce system architecture standards                                                     |
|                      | • Design and implement all FastAPI microservices                                                       |
|                      | • Set up PostgreSQL schema and Supabase configuration                                                  |
|                      | • Design and implement the REST API (all endpoints)                                                    |
|                      | • Configure Redis caching layer                                                                        |
|                      | • Set up Docker containers and Docker Compose                                                          |
|                      | • Configure CI/CD pipeline (GitHub Actions)                                                            |
|                      | • Deploy backend to Railway/Render/Cloud Run                                                           |
|                      | • Manage Firebase project setup (Auth, Storage, FCM)                                                   |
|                      | • Code review all PRs from other members                                                               |
|                      | • Resolve cross-team integration issues                                                                |
| **Deliverables**     |                                                                                                        |
|                      | ☐ System Architecture Document (Section 3)                                                             |
|                      | ☐ API Gateway implementation with all endpoints                                                        |
|                      | ☐ User Service + Sync Service + Knowledge Service                                                      |
|                      | ☐ Database schema + migrations                                                                         |
|                      | ☐ Docker configuration files                                                                           |
|                      | ☐ CI/CD pipeline configuration                                                                         |
|                      | ☐ Deployment scripts and documentation                                                                 |
|                      | ☐ Firebase project configuration                                                                       |
| **Required Skills**  |                                                                                                        |
|                      | • Python (FastAPI, SQLAlchemy, Pydantic)                                                               |
|                      | • PostgreSQL (schema design, queries, migrations)                                                      |
|                      | • Docker + Docker Compose                                                                              |
|                      | • GitHub Actions                                                                                       |
|                      | • Firebase Admin SDK                                                                                   |
|                      | • Redis basics                                                                                         |
|                      | • Linux server administration                                                                          |
|                      | • API design principles (REST, versioning, error handling)                                             |
| **Collaboration**    |                                                                                                        |
|                      | → **MOB1/MOB2**: Provides API contracts (OpenAPI spec)                                                 |
|                      | → **AI1/AI2**: Provides serving infrastructure for cloud models                                        |
|                      | → **DQA**: Reviews architecture documentation                                                          |

---

### Member 2: Mobile Developer — Senior (MOB1)

| Attribute            | Detail                                                                            |
| -------------------- | --------------------------------------------------------------------------------- |
| **Title**            | Senior Mobile Engineer (Flutter)                                                  |
| **Primary Focus**    | Flutter application architecture, core feature implementation, TFLite integration |
| **Responsibilities** |                                                                                   |
|                      | • Establish Flutter project structure (Clean Architecture)                        |
|                      | • Configure Riverpod state management                                             |
|                      | • Implement Disease Diagnosis feature (camera → TFLite → result)                  |
|                      | • Implement Pest Detection feature (audio recording → TFLite → result)            |
|                      | • Integrate TFLite models into the Flutter app                                    |
|                      | • Implement offline sync engine (event queue + sync logic)                        |
|                      | • Build API client layer (Dio + interceptors)                                     |
|                      | • Manage app navigation (GoRouter)                                                |
|                      | • Implement Firebase Auth integration                                             |
|                      | • Handle model update mechanism (download + swap)                                 |
| **Deliverables**     |                                                                                   |
|                      | ☐ Flutter project skeleton with Clean Architecture                                |
|                      | ☐ Disease Diagnosis screen (camera capture → inference → result)                  |
|                      | ☐ Pest Detection screen (audio recording → inference → result)                    |
|                      | ☐ Offline sync engine implementation                                              |
|                      | ☐ API client with auth interceptor                                                |
|                      | ☐ TFLite integration layer (model loader, interpreter)                            |
|                      | ☐ Firebase Auth integration (phone OTP + Google)                                  |
|                      | ☐ Model update/download manager                                                   |
| **Required Skills**  |                                                                                   |
|                      | • Flutter/Dart (advanced)                                                         |
|                      | • Clean Architecture pattern                                                      |
|                      | • Riverpod state management                                                       |
|                      | • TFLite Flutter plugin                                                           |
|                      | • SQLite / Drift                                                                  |
|                      | • Camera and audio APIs                                                           |
|                      | • Firebase Auth + FCM Flutter SDKs                                                |
|                      | • REST API consumption (Dio)                                                      |
| **Collaboration**    |                                                                                   |
|                      | → **TL**: Consumes API endpoints, reports API issues                              |
|                      | → **MOB2**: Shares codebase, pair programming on complex features                 |
|                      | → **AI1**: Receives TFLite models, reports inference issues                       |
|                      | → **DQA**: Implements designs, fixes reported bugs                                |

---

### Member 3: Mobile Developer — Junior (MOB2)

| Attribute            | Detail                                                                   |
| -------------------- | ------------------------------------------------------------------------ |
| **Title**            | Mobile Engineer — UI/UX & Offline (Flutter)                              |
| **Primary Focus**    | UI implementation, user-facing features, offline experience              |
| **Responsibilities** |                                                                          |
|                      | • Implement all UI screens from Figma designs                            |
|                      | • Build Home screen, Profile screen, History screen                      |
|                      | • Implement Price Prediction viewer (charts + trend display)             |
|                      | • Build Smart Calendar UI (crop calendar widget)                         |
|                      | • Implement Knowledge Base / Feed screen                                 |
|                      | • Build Offline Mode Manager (status indicator, sync queue UI)           |
|                      | • Implement RTL (right-to-left) layout support                           |
|                      | • Build notification handling (local + push)                             |
|                      | • Implement onboarding flow (first-time setup)                           |
|                      | • Localization (Arabic + English string management)                      |
|                      | • Responsive layouts for different screen sizes                          |
| **Deliverables**     |                                                                          |
|                      | ☐ Home screen with feature navigation                                    |
|                      | ☐ User profile + farm management screens                                 |
|                      | ☐ Diagnosis history timeline                                             |
|                      | ☐ Price prediction charts (fl_chart)                                     |
|                      | ☐ Crop calendar widget                                                   |
|                      | ☐ Knowledge base / feed reader                                           |
|                      | ☐ Offline mode indicator + sync queue UI                                 |
|                      | ☐ Onboarding flow (3–5 screens)                                          |
|                      | ☐ Full Arabic localization                                               |
|                      | ☐ Push notification handling                                             |
| **Required Skills**  |                                                                          |
|                      | • Flutter/Dart (intermediate to advanced)                                |
|                      | • UI/UX implementation from Figma specs                                  |
|                      | • fl_chart (Flutter charting library)                                    |
|                      | • Flutter localization (intl package)                                    |
|                      | • RTL layout patterns                                                    |
|                      | • Local notifications (flutter_local_notifications)                      |
|                      | • Responsive design patterns                                             |
| **Collaboration**    |                                                                          |
|                      | → **MOB1**: Follows architectural patterns set by MOB1, pair programming |
|                      | → **DQA**: Receives Figma designs, iterates on feedback                  |
|                      | → **TL**: Reports API integration issues                                 |
|                      | → **AI2**: Integrates price prediction display logic                     |

---

### Member 4: AI/ML Engineer — Vision & Audio (AI1)

| Attribute            | Detail                                                                    |
| -------------------- | ------------------------------------------------------------------------- |
| **Title**            | AI Engineer — Computer Vision & Audio Intelligence                        |
| **Primary Focus**    | Disease classification model, pest detection model, on-device AI pipeline |
| **Responsibilities** |                                                                           |
|                      | • Collect and curate the plant disease dataset                            |
|                      | • Augment PlantVillage dataset with Egyptian crop images                  |
|                      | • Train MobileNetV3 disease classifier (PyTorch)                          |
|                      | • Evaluate and iterate on disease model accuracy                          |
|                      | • Design and implement acoustic pest detection pipeline                   |
|                      | • Collect and process pest audio recordings                               |
|                      | • Train 2D CNN pest classifier on mel spectrograms                        |
|                      | • Convert all models to TFLite (INT8 quantization)                        |
|                      | • Validate TFLite models on real Android devices                          |
|                      | • Create model performance benchmarks                                     |
|                      | • Implement severity scoring (multi-task learning)                        |
|                      | • Document model cards for each model                                     |
| **Deliverables**     |                                                                           |
|                      | ☐ Cleaned and augmented disease dataset                                   |
|                      | ☐ Trained disease classifier (.pth + .tflite)                             |
|                      | ☐ Disease model evaluation notebook (confusion matrix, per-class metrics) |
|                      | ☐ Pest audio dataset (recorded + augmented)                               |
|                      | ☐ Trained pest detector (.pth + .tflite)                                  |
|                      | ☐ Pest model evaluation notebook                                          |
|                      | ☐ Severity scorer model                                                   |
|                      | ☐ Model cards (documentation for each model)                              |
|                      | ☐ TFLite validation report (accuracy on device vs cloud)                  |
| **Required Skills**  |                                                                           |
|                      | • PyTorch (CNN architectures, transfer learning)                          |
|                      | • Computer Vision (image preprocessing, augmentation)                     |
|                      | • Audio Signal Processing (spectrograms, MFCC, librosa)                   |
|                      | • TFLite conversion and quantization                                      |
|                      | • Google Colab (GPU training)                                             |
|                      | • Data collection and cleaning                                            |
|                      | • Python (NumPy, pandas, matplotlib, PIL)                                 |
|                      | • Model evaluation methodology                                            |
| **Collaboration**    |                                                                           |
|                      | → **AI2**: Shares training infrastructure (Colab), dataset management     |
|                      | → **MOB1**: Delivers TFLite models, documents input/output specs          |
|                      | → **TL**: Provides models for cloud serving endpoint                      |
|                      | → **DQA**: Provides accuracy metrics for documentation                    |

---

### Member 5: AI/ML Engineer — NLP & Forecasting (AI2)

| Attribute            | Detail                                                             |
| -------------------- | ------------------------------------------------------------------ |
| **Title**            | AI Engineer — Natural Language Processing & Time-Series            |
| **Primary Focus**    | Voice assistant (ASR/NLU/TTS), price prediction model, Arabic NLP  |
| **Responsibilities** |                                                                    |
|                      | • Fine-tune Whisper model on Egyptian Arabic speech                |
|                      | • Collect and annotate Egyptian agricultural speech corpus         |
|                      | • Implement intent classification pipeline                         |
|                      | • Configure TTS for Egyptian Arabic output                         |
|                      | • Collect historical crop price data (Egyptian markets)            |
|                      | • Train Prophet + LSTM hybrid price forecasting model              |
|                      | • Implement price prediction API endpoint logic                    |
|                      | • Set up automated weekly model retraining pipeline                |
|                      | • Implement voice command processing pipeline                      |
|                      | • Build treatment knowledge base data structure                    |
|                      | • Research and implement ASR on-device fallback                    |
| **Deliverables**     |                                                                    |
|                      | ☐ Fine-tuned Whisper model (Small for cloud, Tiny for device)      |
|                      | ☐ Egyptian speech evaluation report (WER metrics)                  |
|                      | ☐ Intent classifier model with agricultural intents                |
|                      | ☐ TTS configuration/model for Egyptian Arabic                      |
|                      | ☐ Crop price dataset (5+ years, multiple markets)                  |
|                      | ☐ Trained Prophet + LSTM price forecaster                          |
|                      | ☐ Price prediction evaluation notebook (MAPE, RMSE)                |
|                      | ☐ Treatment knowledge base (JSON/SQLite)                           |
|                      | ☐ Voice pipeline integration code                                  |
| **Required Skills**  |                                                                    |
|                      | • NLP (Transformers, HuggingFace, tokenization)                    |
|                      | • ASR (Whisper architecture, fine-tuning)                          |
|                      | • Arabic linguistics (dialect understanding)                       |
|                      | • Time-series analysis (Prophet, LSTM, feature engineering)        |
|                      | • Python (pandas, scikit-learn, statsmodels)                       |
|                      | • Data scraping (BeautifulSoup, Selenium) for price data           |
|                      | • Google Colab (GPU training for Whisper)                          |
| **Collaboration**    |                                                                    |
|                      | → **AI1**: Shares Colab resources, cross-reviews models            |
|                      | → **TL**: Delivers price prediction + NLU service code for backend |
|                      | → **MOB1**: Delivers Whisper Tiny TFLite model for on-device ASR   |
|                      | → **MOB2**: Provides price data format for chart display           |

---

### Member 6: Designer + QA + Documentation (DQA)

| Attribute            | Detail                                                               |
| -------------------- | -------------------------------------------------------------------- |
| **Title**            | Product Designer, QA Lead & Documentation Manager                    |
| **Primary Focus**    | UI/UX design, quality assurance, project documentation, presentation |
| **Responsibilities** |                                                                      |
|                      | • Design complete UI in Figma (all screens, all states)              |
|                      | • Create design system (colors, typography, components)              |
|                      | • Design user flows and interaction patterns                         |
|                      | • Conduct usability testing with target users (farmers)              |
|                      | • Write and execute test cases for all features                      |
|                      | • Perform exploratory testing on each sprint delivery                |
|                      | • Report and track bugs (GitHub Issues)                              |
|                      | • Write unit tests for critical business logic                       |
|                      | • Maintain project documentation (all 12 sections)                   |
|                      | • Prepare graduation presentation/demo                               |
|                      | • Create demo video                                                  |
|                      | • Write user guide (in Arabic)                                       |
| **Deliverables**     |                                                                      |
|                      | ☐ Complete Figma design file (all screens, components, prototypes)   |
|                      | ☐ Design system documentation (Section 12)                           |
|                      | ☐ Test plan with test cases per feature                              |
|                      | ☐ Bug reports (GitHub Issues with labels)                            |
|                      | ☐ Unit + integration test suite                                      |
|                      | ☐ Final project documentation (all 12 sections)                      |
|                      | ☐ Graduation presentation (PowerPoint/Keynote)                       |
|                      | ☐ Demo video (3–5 minutes)                                           |
|                      | ☐ User guide (Arabic PDF)                                            |
| **Required Skills**  |                                                                      |
|                      | • Figma (advanced: auto-layout, components, prototyping)             |
|                      | • Mobile UX design principles                                        |
|                      | • Arabic typography and RTL design                                   |
|                      | • Software testing methodology                                       |
|                      | • Flutter testing (widget tests, integration tests)                  |
|                      | • Technical writing                                                  |
|                      | • Presentation design                                                |
|                      | • Video editing (demo video)                                         |
| **Collaboration**    |                                                                      |
|                      | → **MOB2**: Delivers Figma designs, reviews UI implementation        |
|                      | → **MOB1**: Provides test feedback, bug reports                      |
|                      | → **AI1/AI2**: Documents model performance and limitations           |
|                      | → **TL**: Reviews architecture documentation                         |

---

## 6.3 Collaboration Matrix

| From \ To |      TL      |      MOB1      |         MOB2          |       AI1        |        AI2        |     DQA     |
| --------- | :----------: | :------------: | :-------------------: | :--------------: | :---------------: | :---------: |
| **TL**    |      —       |   API specs    |       API specs       |  Serving infra   |   Serving infra   |   Review    |
| **MOB1**  |  API issues  |       —        | Architecture guidance |   Model specs    |     ASR specs     | Bug reports |
| **MOB2**  |  API issues  |  Pair coding   |           —           |        —         | Price data format | Bug reports |
| **AI1**   | Cloud models | TFLite models  |           —           |        —         | Shared resources  |   Metrics   |
| **AI2**   | NLU service  | Whisper TFLite |     Price format      | Shared resources |         —         |   Metrics   |
| **DQA**   |  Doc review  | Figma designs  |     Figma designs     |    Model docs    |    Model docs     |      —      |

---

## 6.4 Communication Protocols

| Channel             | Tool           | Purpose                              | Frequency            |
| ------------------- | -------------- | ------------------------------------ | -------------------- |
| **Daily Standup**   | WhatsApp Group | Quick status updates (text)          | Daily, 9:00 AM       |
| **Sprint Planning** | Google Meet    | Sprint goal + task assignment        | Bi-weekly (Sunday)   |
| **Code Review**     | GitHub PRs     | All code reviewed before merge       | Continuous           |
| **Demo**            | Google Meet    | Sprint demo to full team             | Bi-weekly (Thursday) |
| **Retro**           | Google Meet    | What went well / what to improve     | Bi-weekly (Thursday) |
| **Emergency**       | Phone call     | Blocking issues, deployment failures | As needed            |

---

## 6.5 Sprint Cadence

- **Sprint length**: 2 weeks
- **Sprint planning**: Sunday of sprint start (2 hours)
- **Daily standup**: 10 minutes via WhatsApp text
- **Mid-sprint check-in**: Wednesday (30 min call)
- **Sprint demo**: Thursday of sprint end (1 hour)
- **Sprint retro**: Thursday of sprint end (30 min after demo)

---

_Next Section: [07 — Development Roadmap](./07_DEVELOPMENT_ROADMAP.md)_
