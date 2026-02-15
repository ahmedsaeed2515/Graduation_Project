# Section 5 — Tech Stack Recommendation

> **Document:** 05_TECH_STACK.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 5.1 Stack Summary

| Layer                     | Technology                         | Alternative Considered      |
| ------------------------- | ---------------------------------- | --------------------------- |
| **Mobile Framework**      | Flutter (Dart)                     | React Native, Kotlin        |
| **State Management**      | Riverpod                           | BLoC, GetX                  |
| **Local Database**        | Drift (SQLite)                     | Hive, Isar                  |
| **Backend Framework**     | FastAPI (Python)                   | Django, Express.js          |
| **Cloud Database**        | PostgreSQL (Supabase)              | MongoDB, Firebase Firestore |
| **Caching**               | Redis                              | Memcached                   |
| **Authentication**        | Firebase Auth                      | Supabase Auth, Auth0        |
| **File Storage**          | Firebase Storage                   | AWS S3, Supabase Storage    |
| **AI Training**           | PyTorch + Google Colab             | TensorFlow, Keras           |
| **AI Inference (Cloud)**  | PyTorch + FastAPI                  | TF Serving, Triton          |
| **AI Inference (Mobile)** | TensorFlow Lite                    | ONNX Runtime, MediaPipe     |
| **Time-Series ML**        | Prophet + PyTorch LSTM             | ARIMA, XGBoost              |
| **Speech (ASR)**          | OpenAI Whisper                     | Google Speech API, Vosk     |
| **Speech (TTS)**          | Edge TTS / Coqui TTS               | Google TTS, Piper           |
| **Push Notifications**    | Firebase Cloud Messaging (FCM)     | OneSignal                   |
| **CI/CD**                 | GitHub Actions                     | GitLab CI, CircleCI         |
| **Containerization**      | Docker + Docker Compose            | Podman                      |
| **Cloud Hosting**         | Railway / Render / GCP (Cloud Run) | AWS, Azure, Heroku          |
| **CDN (Models)**          | Firebase Storage + Cloudflare      | AWS CloudFront              |
| **Monitoring**            | Sentry + Prometheus + Grafana      | DataDog, New Relic          |
| **API Documentation**     | Swagger/OpenAPI (auto-generated)   | Postman Collections         |

---

## 5.2 Detailed Justifications

### 5.2.1 Frontend — Flutter

| Criterion              | Why Flutter                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------- |
| **Cross-platform**     | Single codebase for Android (primary) and iOS (future). Cost savings of ~40% vs native.           |
| **Performance**        | Compiled to native ARM code via dart2native. No JavaScript bridge overhead (unlike React Native). |
| **Offline support**    | Excellent ecosystem for local storage (Drift/SQLite, Hive) and background processing.             |
| **TFLite integration** | `tflite_flutter` plugin provides native TFLite inference with hardware acceleration.              |
| **RTL support**        | Built-in RTL layout support in the Material Design widget library.                                |
| **Camera/Audio**       | Mature plugins: `camera`, `image_picker`, `record`, `audio_waveforms`.                            |
| **Team skill**         | Given the team size (6), a single framework reduces specialization overhead.                      |
| **Community**          | 160K+ GitHub stars, extensive documentation, active Arabic Flutter community.                     |

**Why NOT React Native:** TFLite integration is more complex and performance-critical features (camera, audio processing) require more native bridging.  
**Why NOT Native Kotlin:** Would require separate iOS development later, doubling the mobile effort.

---

### 5.2.2 State Management — Riverpod

| Criterion         | Why Riverpod                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------- |
| **Type safety**   | Compile-time errors for missing providers (unlike Provider's runtime errors).            |
| **Async support** | Built-in `AsyncValue` for loading/error/data states — critical for AI inference results. |
| **Testability**   | `ProviderContainer` allows isolated testing without widget trees.                        |
| **No context**    | Business logic doesn't depend on `BuildContext` — cleaner architecture.                  |
| **Scalability**   | Auto-dispose of unused providers prevents memory leaks in complex apps.                  |

**Why NOT BLoC:** More boilerplate. BLoC's event/state pattern is overkill for read-heavy AI result screens.  
**Why NOT GetX:** Poor testability, implicit dependencies, not suitable for production-grade apps.

---

### 5.2.3 Backend — FastAPI (Python)

| Criterion            | Why FastAPI                                                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Python ecosystem** | AI models are trained in Python (PyTorch, Prophet). Same language for training and serving eliminates serialization friction. |
| **Performance**      | ASGI framework with uvicorn — benchmarks at 9,000+ req/sec for JSON responses (comparable to Node.js).                        |
| **Auto-docs**        | Generates OpenAPI/Swagger documentation automatically from type hints.                                                        |
| **Async native**     | Built on Starlette — native async/await for non-blocking I/O.                                                                 |
| **Validation**       | Pydantic models provide request/response validation with zero extra code.                                                     |
| **ML serving**       | Can load PyTorch models directly into the same process — no gRPC overhead for simple deployments.                             |
| **Learning curve**   | Graduates can be productive in < 1 week with Python + FastAPI.                                                                |

**Why NOT Django:** Full-framework overhead is unnecessary. Django's ORM is slow compared to raw SQL/SQLAlchemy for our simple data patterns.  
**Why NOT Express.js:** Would require maintaining Python (for AI) + JavaScript (for API) — two backend languages.

---

### 5.2.4 Cloud Database — PostgreSQL (via Supabase)

| Criterion              | Why PostgreSQL + Supabase                                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Relational**         | Our data model (users, farms, diagnoses, treatments) is inherently relational.                                          |
| **Supabase**           | Provides managed PostgreSQL + built-in REST API + real-time subscriptions + auth — reducing backend code significantly. |
| **Free tier**          | Supabase free tier includes 500MB database, 1GB storage — sufficient for graduation.                                    |
| **Row-level security** | RLS policies ensure users can only access their own data without backend middleware.                                    |
| **Time-series**        | `timescaledb` extension handles time-series price data efficiently.                                                     |
| **Full-text search**   | Built-in Arabic full-text search for knowledge base queries.                                                            |
| **PostGIS**            | Geospatial queries for location-based features (nearby farms, regional alerts).                                         |

**Why NOT MongoDB:** Our data has clear relationships (user → farm → diagnosis → treatment). Document DB would require denormalization and complex aggregation pipelines.  
**Why NOT Firebase Firestore:** Expensive at scale, limited query flexibility, vendor lock-in.

---

### 5.2.5 AI Training — PyTorch + Google Colab

| Criterion           | Why PyTorch + Colab                                                                                                                                                   |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PyTorch**         | Industry standard for research and production. More intuitive than TensorFlow for debugging (eager mode). Best pretrained model ecosystem (torchvision, HuggingFace). |
| **Google Colab**    | Free T4 GPU access (enough for MobileNetV3 fine-tuning). Pro tier ($10/month) provides A100 access for Whisper fine-tuning. Zero infrastructure setup.                |
| **Wandb**           | Free for academic use. Logs training curves, hyperparameters, model artifacts.                                                                                        |
| **Reproducibility** | Colab notebooks serve as executable documentation for the graduation jury.                                                                                            |

**Why NOT TensorFlow:** While TFLite is used for on-device inference, PyTorch's training experience is superior. The ONNX → TFLite conversion path is well-established.

---

### 5.2.6 AI Inference (Mobile) — TensorFlow Lite

| Criterion           | Why TensorFlow Lite                                                               |
| ------------------- | --------------------------------------------------------------------------------- |
| **Flutter support** | Official `tflite_flutter` plugin with GPU delegate support.                       |
| **Quantization**    | INT8 post-training quantization reduces model size by 4x with < 2% accuracy loss. |
| **Hardware accel**  | NNAPI delegate (Android) leverages NPU/DSP on modern chips.                       |
| **Maturity**        | 5+ years of production deployments on Android. Well-tested on low-end devices.    |
| **Model size**      | INT8 MobileNetV3: ~12MB. Acceptable for bundling in APK.                          |

**Why NOT ONNX Runtime:** ONNX Runtime Mobile has fewer Flutter integrations and less community support for Android.  
**Why NOT MediaPipe:** MediaPipe is designed for predefined tasks (hands, face). Custom model deployment requires significant configuration.

---

### 5.2.7 Authentication — Firebase Auth

| Criterion          | Why Firebase Auth                                                                       |
| ------------------ | --------------------------------------------------------------------------------------- |
| **Phone OTP**      | Built-in phone authentication with SMS OTP — critical for farmers who don't have email. |
| **Free tier**      | 10K phone verifications/month free. Sufficient for MVP + testing.                       |
| **Flutter SDK**    | Official `firebase_auth` plugin with excellent documentation.                           |
| **Offline token**  | JWT tokens work offline once issued. Auto-refresh when online.                          |
| **Google Sign-In** | Secondary auth method for tech-savvy users.                                             |

---

### 5.2.8 Hosting — Railway / Render / GCP Cloud Run

| Criterion    | Railway/Render (Development)            | GCP Cloud Run (Production)              |
| ------------ | --------------------------------------- | --------------------------------------- |
| **Why**      | One-click Docker deployment. Free tier. | Auto-scaling, pay-per-request, managed. |
| **Cost**     | Free (with limits)                      | $0 for first 2M requests/month          |
| **Docker**   | Native Docker support                   | Native Docker support                   |
| **Scaling**  | Vertical only                           | Horizontal auto-scaling                 |
| **SSL**      | Auto-provisioned                        | Auto-provisioned                        |
| **Best for** | Development, demos, graduation jury     | Real production deployment              |

---

### 5.2.9 DevOps — GitHub Actions + Docker

| Component          | Tool                    | Purpose                                    |
| ------------------ | ----------------------- | ------------------------------------------ |
| **Source control** | GitHub (private repo)   | Code hosting, issue tracking, PR reviews   |
| **CI**             | GitHub Actions          | Automated testing on every push            |
| **CD**             | GitHub Actions          | Auto-deploy to staging on merge to develop |
| **Containers**     | Docker + Docker Compose | Reproducible environments, easy deployment |
| **Monitoring**     | Sentry                  | Crash reporting for mobile + backend       |
| **Uptime**         | UptimeRobot (free)      | API health monitoring with alerts          |

---

### 5.2.10 Security

| Layer             | Tool/Technology           | Purpose                             |
| ----------------- | ------------------------- | ----------------------------------- |
| **Transport**     | TLS 1.3 (Let's Encrypt)   | Encrypted communication             |
| **App secrets**   | flutter_dotenv + env vars | No hardcoded keys in source code    |
| **DB encryption** | SQLCipher                 | Encrypted local SQLite database     |
| **API security**  | Firebase JWT validation   | Token verification on every request |
| **Dependencies**  | Dependabot + Snyk         | Automated vulnerability scanning    |
| **Code secrets**  | git-crypt / .gitignore    | Prevent API keys from entering git  |

---

## 5.3 Development Tools

| Category          | Tool                     | Purpose                         |
| ----------------- | ------------------------ | ------------------------------- |
| **IDE**           | VS Code + Android Studio | Primary development environment |
| **Linting**       | `flutter analyze`        | Code quality enforcement        |
| **Formatting**    | `dart format`            | Consistent code style           |
| **Testing**       | `flutter test`           | Unit + widget testing           |
| **API Testing**   | Postman + pytest         | Backend API verification        |
| **Design**        | Figma                    | UI/UX design and prototyping    |
| **Diagrams**      | draw.io / Mermaid        | Architecture diagrams           |
| **Documentation** | Markdown + MkDocs        | Project documentation site      |

---

_Next Section: [06 — Team Structure](./06_TEAM_STRUCTURE.md)_
