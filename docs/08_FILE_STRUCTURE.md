# Section 8 — File Structure

> **Document:** 08_FILE_STRUCTURE.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 8.1 Repository Organization

The project uses a **monorepo** structure with clear separation between mobile, backend, AI, and documentation.

```
hasad360/
├── .github/
│   ├── workflows/
│   │   ├── flutter_ci.yml           # Flutter build + test on PR
│   │   ├── backend_ci.yml           # Backend lint + test on PR
│   │   ├── deploy_staging.yml       # Auto-deploy to staging on merge to develop
│   │   └── deploy_production.yml    # Manual deploy to production on release tag
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── model_update.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── mobile/                          # Flutter Mobile Application
├── backend/                         # Python FastAPI Backend
├── ai/                              # AI/ML Models, Training, Notebooks
├── datasets/                        # Data files (gitignored, large files)
├── docs/                            # Project Documentation
│
├── .gitignore
├── .gitattributes
├── README.md                        # Project overview + quickstart
├── LICENSE
├── CONTRIBUTING.md                  # Contribution guidelines
└── docker-compose.yml               # Full-stack local development
```

---

## 8.2 Mobile Application (`mobile/`)

```
mobile/
├── android/                          # Android native configuration
│   ├── app/
│   │   ├── build.gradle.kts
│   │   ├── google-services.json      # Firebase config (gitignored)
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── res/                   # App icons, splash screen
│   └── build.gradle.kts
│
├── ios/                              # iOS native configuration (future)
│
├── assets/
│   ├── models/                       # TFLite models bundled with app
│   │   ├── disease_classifier_v1.tflite
│   │   ├── pest_detector_v1.tflite
│   │   ├── whisper_tiny.tflite
│   │   └── model_manifest.json       # Version metadata
│   ├── images/                       # Static images (icons, illustrations)
│   │   ├── onboarding/
│   │   ├── crops/                    # Crop type icons
│   │   └── placeholders/
│   ├── fonts/                        # Custom Arabic fonts
│   │   ├── Cairo-Regular.ttf
│   │   ├── Cairo-Bold.ttf
│   │   └── Cairo-SemiBold.ttf
│   ├── l10n/                         # Localization files
│   │   ├── app_ar.arb                # Arabic translations
│   │   └── app_en.arb                # English translations
│   └── data/
│       ├── treatments.json           # Treatment knowledge base
│       ├── crops.json                # Crop encyclopedia
│       ├── pests.json                # Pest library
│       └── disease_labels.json       # Model class → display name mapping
│
├── lib/
│   ├── main.dart                     # App entry point
│   ├── app.dart                      # MaterialApp configuration
│   │
│   ├── core/                         # Shared core utilities
│   │   ├── constants/
│   │   │   ├── app_constants.dart    # API URLs, timeouts, limits
│   │   │   ├── app_colors.dart       # Color palette
│   │   │   └── app_text_styles.dart  # Typography styles
│   │   ├── theme/
│   │   │   ├── app_theme.dart        # ThemeData configuration
│   │   │   └── dark_theme.dart       # Dark mode theme
│   │   ├── utils/
│   │   │   ├── image_utils.dart      # Image preprocessing helpers
│   │   │   ├── audio_utils.dart      # Audio recording + processing
│   │   │   ├── network_utils.dart    # Connectivity checker
│   │   │   ├── date_utils.dart       # Date formatting (Arabic)
│   │   │   └── logger.dart           # App-wide logging
│   │   ├── errors/
│   │   │   ├── exceptions.dart       # Custom exception classes
│   │   │   └── failures.dart         # Failure types (network, cache, etc.)
│   │   ├── network/
│   │   │   ├── api_client.dart       # Dio HTTP client with interceptors
│   │   │   ├── api_endpoints.dart    # Endpoint URL constants
│   │   │   ├── auth_interceptor.dart # JWT injection interceptor
│   │   │   └── connectivity_service.dart # Online/offline detection
│   │   └── di/
│   │       └── injection.dart        # Riverpod provider definitions (global)
│   │
│   ├── features/                     # Feature modules (Clean Architecture)
│   │   │
│   │   ├── auth/                     # Authentication feature
│   │   │   ├── data/
│   │   │   │   ├── datasources/
│   │   │   │   │   ├── auth_remote_datasource.dart
│   │   │   │   │   └── auth_local_datasource.dart
│   │   │   │   ├── models/
│   │   │   │   │   └── user_model.dart
│   │   │   │   └── repositories/
│   │   │   │       └── auth_repository_impl.dart
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   │   └── user.dart
│   │   │   │   ├── repositories/
│   │   │   │   │   └── auth_repository.dart
│   │   │   │   └── usecases/
│   │   │   │       ├── login_with_phone.dart
│   │   │   │       ├── verify_otp.dart
│   │   │   │       └── logout.dart
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   ├── login_screen.dart
│   │   │       │   └── otp_screen.dart
│   │   │       ├── viewmodels/
│   │   │       │   └── auth_viewmodel.dart
│   │   │       └── widgets/
│   │   │           ├── phone_input_field.dart
│   │   │           └── otp_input_field.dart
│   │   │
│   │   ├── diagnosis/                # Disease Diagnosis feature
│   │   │   ├── data/
│   │   │   │   ├── datasources/
│   │   │   │   │   ├── diagnosis_remote_datasource.dart
│   │   │   │   │   ├── diagnosis_local_datasource.dart
│   │   │   │   │   └── disease_ml_datasource.dart    # TFLite inference
│   │   │   │   ├── models/
│   │   │   │   │   └── diagnosis_model.dart
│   │   │   │   └── repositories/
│   │   │   │       └── diagnosis_repository_impl.dart
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   │   ├── diagnosis.dart
│   │   │   │   │   └── treatment.dart
│   │   │   │   ├── repositories/
│   │   │   │   │   └── diagnosis_repository.dart
│   │   │   │   └── usecases/
│   │   │   │       ├── diagnose_disease.dart
│   │   │   │       ├── get_treatment.dart
│   │   │   │       └── get_diagnosis_history.dart
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   ├── camera_screen.dart
│   │   │       │   ├── diagnosis_result_screen.dart
│   │   │       │   ├── treatment_detail_screen.dart
│   │   │       │   └── diagnosis_history_screen.dart
│   │   │       ├── viewmodels/
│   │   │       │   ├── diagnosis_viewmodel.dart
│   │   │       │   └── history_viewmodel.dart
│   │   │       └── widgets/
│   │   │           ├── disease_result_card.dart
│   │   │           ├── confidence_indicator.dart
│   │   │           ├── severity_badge.dart
│   │   │           └── treatment_step_card.dart
│   │   │
│   │   ├── pest_detection/           # Acoustic Pest Detection feature
│   │   │   ├── data/
│   │   │   │   ├── datasources/
│   │   │   │   │   ├── pest_ml_datasource.dart       # TFLite + spectrogram
│   │   │   │   │   └── pest_local_datasource.dart
│   │   │   │   ├── models/
│   │   │   │   │   └── pest_result_model.dart
│   │   │   │   └── repositories/
│   │   │   │       └── pest_repository_impl.dart
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   │   └── pest_result.dart
│   │   │   │   ├── repositories/
│   │   │   │   │   └── pest_repository.dart
│   │   │   │   └── usecases/
│   │   │   │       └── detect_pest.dart
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   ├── pest_recording_screen.dart
│   │   │       │   └── pest_result_screen.dart
│   │   │       ├── viewmodels/
│   │   │       │   └── pest_viewmodel.dart
│   │   │       └── widgets/
│   │   │           ├── audio_waveform_widget.dart
│   │   │           ├── recording_guide_card.dart
│   │   │           └── pest_result_card.dart
│   │   │
│   │   ├── price_prediction/         # Crop Price Prediction feature
│   │   │   ├── data/
│   │   │   │   ├── datasources/
│   │   │   │   │   ├── price_remote_datasource.dart
│   │   │   │   │   └── price_local_datasource.dart
│   │   │   │   ├── models/
│   │   │   │   │   └── price_forecast_model.dart
│   │   │   │   └── repositories/
│   │   │   │       └── price_repository_impl.dart
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   │   └── price_forecast.dart
│   │   │   │   ├── repositories/
│   │   │   │   │   └── price_repository.dart
│   │   │   │   └── usecases/
│   │   │   │       └── get_price_prediction.dart
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   └── price_prediction_screen.dart
│   │   │       ├── viewmodels/
│   │   │       │   └── price_viewmodel.dart
│   │   │       └── widgets/
│   │   │           ├── price_chart_widget.dart
│   │   │           ├── crop_selector_widget.dart
│   │   │           └── price_trend_card.dart
│   │   │
│   │   ├── voice/                    # Voice Assistant feature
│   │   │   ├── data/
│   │   │   │   ├── datasources/
│   │   │   │   │   ├── voice_remote_datasource.dart  # Cloud ASR/TTS
│   │   │   │   │   └── voice_local_datasource.dart   # On-device ASR
│   │   │   │   └── repositories/
│   │   │   │       └── voice_repository_impl.dart
│   │   │   ├── domain/
│   │   │   │   ├── entities/
│   │   │   │   │   ├── voice_command.dart
│   │   │   │   │   └── intent.dart
│   │   │   │   ├── repositories/
│   │   │   │   │   └── voice_repository.dart
│   │   │   │   └── usecases/
│   │   │   │       ├── transcribe_speech.dart
│   │   │   │       ├── classify_intent.dart
│   │   │   │       └── synthesize_speech.dart
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   └── voice_assistant_screen.dart
│   │   │       ├── viewmodels/
│   │   │       │   └── voice_viewmodel.dart
│   │   │       └── widgets/
│   │   │           ├── voice_button_widget.dart
│   │   │           ├── voice_waveform_widget.dart
│   │   │           └── voice_response_bubble.dart
│   │   │
│   │   ├── calendar/                 # Smart Crop Calendar
│   │   │   └── ... (same clean architecture pattern)
│   │   │
│   │   ├── knowledge/                # Knowledge Base / Feed
│   │   │   └── ... (same clean architecture pattern)
│   │   │
│   │   ├── profile/                  # User Profile & Farm Management
│   │   │   └── ... (same clean architecture pattern)
│   │   │
│   │   ├── home/                     # Home Screen
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   └── home_screen.dart
│   │   │       └── widgets/
│   │   │           ├── feature_card.dart
│   │   │           ├── quick_action_button.dart
│   │   │           └── weather_banner.dart
│   │   │
│   │   ├── onboarding/               # First-time Setup
│   │   │   └── presentation/
│   │   │       ├── screens/
│   │   │       │   └── onboarding_screen.dart
│   │   │       └── widgets/
│   │   │           └── onboarding_page.dart
│   │   │
│   │   └── sync/                     # Offline Sync Engine
│   │       ├── data/
│   │       │   ├── sync_engine.dart        # Core sync logic
│   │       │   ├── event_queue.dart        # Durable event queue
│   │       │   └── conflict_resolver.dart  # LWW conflict resolution
│   │       └── domain/
│   │           └── sync_event.dart         # Event types
│   │
│   └── router/
│       └── app_router.dart           # GoRouter configuration
│
├── test/
│   ├── unit/
│   │   ├── features/
│   │   │   ├── diagnosis/
│   │   │   │   ├── diagnosis_viewmodel_test.dart
│   │   │   │   └── diagnose_disease_usecase_test.dart
│   │   │   ├── pest_detection/
│   │   │   │   └── detect_pest_usecase_test.dart
│   │   │   └── price_prediction/
│   │   │       └── price_viewmodel_test.dart
│   │   └── core/
│   │       └── network/
│   │           └── api_client_test.dart
│   ├── widget/
│   │   ├── disease_result_card_test.dart
│   │   └── price_chart_widget_test.dart
│   └── integration/
│       ├── diagnosis_flow_test.dart
│       └── sync_engine_test.dart
│
├── pubspec.yaml
├── analysis_options.yaml
└── README.md
```

---

## 8.3 Backend (`backend/`)

```
backend/
├── app/
│   ├── main.py                       # FastAPI application entry point
│   ├── config.py                     # Environment configuration (pydantic-settings)
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py                   # Dependency injection (DB session, auth)
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py             # API v1 router aggregation
│   │       ├── auth.py               # Auth endpoints (OTP, verify, profile)
│   │       ├── diagnosis.py          # Diagnosis endpoints
│   │       ├── pest.py               # Pest detection endpoints
│   │       ├── prices.py             # Price prediction endpoints
│   │       ├── voice.py              # Voice ASR/TTS endpoints
│   │       ├── sync.py               # Mobile sync endpoints
│   │       ├── knowledge.py          # Knowledge base endpoints
│   │       ├── calendar.py           # Calendar endpoints
│   │       ├── models_registry.py    # Model version/download endpoints
│   │       └── notifications.py      # Push notification endpoints
│   │
│   ├── models/                       # SQLAlchemy ORM models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── farm.py
│   │   ├── diagnosis.py
│   │   ├── pest_result.py
│   │   ├── price_data.py
│   │   ├── treatment.py
│   │   ├── crop.py
│   │   └── sync_event.py
│   │
│   ├── schemas/                      # Pydantic request/response schemas
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── diagnosis.py
│   │   ├── pest.py
│   │   ├── price.py
│   │   ├── voice.py
│   │   ├── sync.py
│   │   └── common.py                # Shared pagination, error schemas
│   │
│   ├── services/                     # Business logic layer
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   ├── diagnosis_service.py
│   │   ├── pest_service.py
│   │   ├── price_service.py
│   │   ├── voice_service.py
│   │   ├── sync_service.py
│   │   ├── knowledge_service.py
│   │   ├── calendar_service.py
│   │   └── notification_service.py
│   │
│   ├── ml/                           # ML model loading and inference
│   │   ├── __init__.py
│   │   ├── disease_model.py          # PyTorch disease inference
│   │   ├── price_model.py            # Prophet + LSTM inference
│   │   ├── whisper_model.py          # Whisper ASR inference
│   │   ├── intent_model.py           # Intent classifier
│   │   └── model_registry.py         # Model version management
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── database.py               # SQLAlchemy engine + sessionmaker
│   │   ├── redis.py                  # Redis connection pool
│   │   └── migrations/               # Alembic migrations
│   │       ├── env.py
│   │       ├── alembic.ini
│   │       └── versions/
│   │           └── 001_initial_schema.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── security.py               # JWT validation, Firebase token verify
│   │   ├── middleware.py              # CORS, rate limiting, logging
│   │   └── exceptions.py             # Custom HTTP exception handlers
│   │
│   └── utils/
│       ├── __init__.py
│       ├── image_processing.py        # Server-side image preprocessing
│       ├── audio_processing.py        # Server-side audio preprocessing
│       └── firebase_admin.py          # Firebase Admin SDK initialization
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py                    # Pytest fixtures (test DB, test client)
│   ├── test_auth.py
│   ├── test_diagnosis.py
│   ├── test_prices.py
│   ├── test_sync.py
│   └── test_voice.py
│
├── Dockerfile                        # Multi-stage Docker build
├── docker-compose.yml                # Backend + PostgreSQL + Redis
├── requirements.txt                  # Python dependencies
├── requirements-dev.txt              # Dev dependencies (pytest, black, ruff)
├── .env.example                      # Environment variables template
├── pyproject.toml                    # Black + Ruff + pytest config
└── README.md
```

---

## 8.4 AI Models (`ai/`)

```
ai/
├── notebooks/                        # Jupyter/Colab notebooks
│   ├── 01_disease_data_exploration.ipynb
│   ├── 02_disease_model_training.ipynb
│   ├── 03_disease_model_evaluation.ipynb
│   ├── 04_disease_tflite_conversion.ipynb
│   ├── 05_pest_data_exploration.ipynb
│   ├── 06_pest_model_training.ipynb
│   ├── 07_pest_model_evaluation.ipynb
│   ├── 08_pest_tflite_conversion.ipynb
│   ├── 09_price_data_analysis.ipynb
│   ├── 10_price_model_training.ipynb
│   ├── 11_whisper_finetuning.ipynb
│   ├── 12_intent_classifier_training.ipynb
│   └── 13_model_comparison_report.ipynb
│
├── src/
│   ├── disease/
│   │   ├── train.py                  # Training script (CLI)
│   │   ├── evaluate.py               # Evaluation script
│   │   ├── convert_tflite.py         # TFLite conversion script
│   │   ├── dataset.py                # PyTorch Dataset class
│   │   ├── model.py                  # Model architecture definition
│   │   ├── augmentations.py          # Data augmentation pipeline
│   │   └── config.yaml               # Training hyperparameters
│   │
│   ├── pest/
│   │   ├── train.py
│   │   ├── evaluate.py
│   │   ├── convert_tflite.py
│   │   ├── dataset.py
│   │   ├── model.py
│   │   ├── audio_preprocessing.py    # Mel spectrogram generation
│   │   └── config.yaml
│   │
│   ├── price/
│   │   ├── train.py
│   │   ├── evaluate.py
│   │   ├── data_pipeline.py          # Data scraping + cleaning
│   │   ├── feature_engineering.py    # Feature extraction
│   │   ├── prophet_model.py          # Prophet component
│   │   ├── lstm_model.py             # LSTM component
│   │   └── config.yaml
│   │
│   ├── voice/
│   │   ├── finetune_whisper.py       # Whisper fine-tuning script
│   │   ├── intent_classifier.py      # Intent model training
│   │   ├── evaluate_asr.py           # WER evaluation
│   │   └── config.yaml
│   │
│   └── utils/
│       ├── metrics.py                # Common evaluation metrics
│       ├── visualization.py          # Confusion matrix, loss curves
│       └── model_card_template.md    # Template for model documentation
│
├── models/                           # Trained model artifacts (gitignored)
│   ├── disease/
│   │   ├── v1.0.0/
│   │   │   ├── model.pth
│   │   │   ├── model.tflite
│   │   │   ├── class_labels.json
│   │   │   └── model_card.md
│   │   └── latest -> v1.0.0
│   ├── pest/
│   │   └── ...
│   ├── price/
│   │   └── ...
│   └── voice/
│       └── ...
│
├── requirements.txt                  # AI-specific Python dependencies
└── README.md                         # AI module documentation
```

---

## 8.5 Datasets (`datasets/`)

```
datasets/                             # ALL FILES GITIGNORED (large data)
├── disease/
│   ├── raw/
│   │   ├── plantvillage/             # Downloaded PlantVillage dataset
│   │   ├── plantdoc/                 # Downloaded PlantDoc dataset
│   │   └── egyptian_crops/           # Team-collected field images
│   │       ├── tomato/
│   │       │   ├── healthy/
│   │       │   ├── early_blight/
│   │       │   └── late_blight/
│   │       └── ...
│   ├── processed/                    # Cleaned, resized, ready for training
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── metadata.csv                  # Image metadata (source, label, date, GPS)
│
├── pest/
│   ├── raw/
│   │   ├── infested/                 # Audio recordings from infested trees
│   │   ├── clean/                    # Audio recordings from healthy trees
│   │   └── noise/                    # Environmental noise samples
│   ├── processed/
│   │   ├── spectrograms/             # Generated mel spectrogram images
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── metadata.csv
│
├── prices/
│   ├── raw/
│   │   ├── ministry_bulletins/       # Scraped daily price bulletins
│   │   └── weather/                  # Historical weather data
│   ├── processed/
│   │   ├── tomato_prices.csv
│   │   ├── potato_prices.csv
│   │   └── ...
│   └── collection_log.md             # Data collection dates and sources
│
├── voice/
│   ├── raw/
│   │   ├── recordings/               # Egyptian Arabic speech recordings
│   │   └── transcriptions/           # Manual transcriptions
│   └── processed/
│       ├── train.json                # HuggingFace format
│       └── test.json
│
└── README.md                         # Dataset documentation and download links
```

---

## 8.6 Documentation (`docs/`)

```
docs/
├── 00_MASTER_BLUEPRINT.md
├── 01_PRODUCT_VISION.md
├── 02_SYSTEM_FEATURES.md
├── 03_SYSTEM_ARCHITECTURE.md
├── 04_AI_MODEL_ARCHITECTURE.md
├── 05_TECH_STACK.md
├── 06_TEAM_STRUCTURE.md
├── 07_DEVELOPMENT_ROADMAP.md
├── 08_FILE_STRUCTURE.md               # (this document)
├── 09_RISKS_AND_MITIGATIONS.md
├── 10_MVP_DEFINITION.md
├── 11_FUTURE_SCALABILITY.md
├── 12_DESIGN_SYSTEM.md
│
├── api/
│   └── openapi.yaml                  # OpenAPI 3.0 specification
│
├── diagrams/
│   ├── system_architecture.drawio
│   ├── data_flow.drawio
│   ├── erd.drawio                    # Entity Relationship Diagram
│   └── deployment.drawio
│
├── model_cards/
│   ├── disease_classifier_v1.md
│   ├── pest_detector_v1.md
│   └── price_forecaster_v1.md
│
├── user_guide/
│   └── user_guide_ar.md              # Arabic user guide
│
├── presentation/
│   ├── graduation_presentation.pptx
│   └── demo_script.md
│
└── meeting_notes/
    └── ...
```

---

_Next Section: [09 — Risks & Mitigations](./09_RISKS_AND_MITIGATIONS.md)_
