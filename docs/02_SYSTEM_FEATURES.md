# Section 2 — System Features

> **Document:** 02_SYSTEM_FEATURES.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## Feature Classification Legend

| Priority | Label        | Meaning                                   |
| -------- | ------------ | ----------------------------------------- |
| P0       | 🔴 Critical  | Must be in MVP. Project fails without it. |
| P1       | 🟡 Important | Should be in MVP. Strong differentiator.  |
| P2       | 🔵 Nice      | Target for post-MVP. Enhances experience. |
| P3       | ⚪ Future    | Expansion features. Not in current scope. |

---

## 2.1 Core Features

### F-C01: Plant Disease Diagnosis 🔴 P0

| Attribute         | Detail                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description**   | User captures or uploads a photo of an affected plant leaf/stem/fruit. The AI model identifies the disease, confidence score, and severity level. |
| **Input**         | Camera capture or gallery image (JPEG/PNG, min 224×224 px)                                                                                        |
| **Output**        | Disease name (Arabic + English), confidence %, severity grade (mild/moderate/severe), affected area estimation                                    |
| **User Flow**     | Home → Camera → Capture → Processing (1–3s) → Result Card → Treatment Recommendation                                                              |
| **Offline**       | ✅ Full functionality via on-device TFLite model                                                                                                  |
| **Crops Covered** | Tomato, Potato, Grape, Corn, Wheat, Citrus, Date Palm, Eggplant, Pepper, Cucumber (28 disease classes)                                            |

### F-C02: Treatment Recommendation Engine 🔴 P0

| Attribute         | Detail                                                                                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description**   | After disease diagnosis, the system provides actionable treatment advice including: pesticide/fungicide names, organic alternatives, application timing, dosage, and preventive measures. |
| **Data Source**   | Curated knowledge base from Egyptian Ministry of Agriculture guidelines + FAO publications                                                                                                |
| **Localization**  | All recommendations reference products available in Egyptian agricultural supply stores                                                                                                   |
| **Output Format** | Structured card with: Treatment Steps, Products (with local brand names), Dosage, Application Schedule, Warnings                                                                          |
| **Offline**       | ✅ Full treatment database cached on-device (SQLite)                                                                                                                                      |

### F-C03: User Authentication & Profile 🔴 P0

| Attribute       | Detail                                                                                                                                               |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | User registration/login via phone number + OTP (no email dependency). Profile stores: name, location, farm size, primary crops, language preference. |
| **Auth Method** | Phone OTP (primary), Google Sign-In (secondary)                                                                                                      |
| **Offline**     | ✅ Profile cached locally. Auth token persisted. Re-auth on token expiry when online.                                                                |

### F-C04: Diagnosis History & Farm Log 🔴 P0

| Attribute       | Detail                                                                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Description** | All diagnoses are saved with: timestamp, image, result, location (GPS), crop type, treatment applied (user-reported). Acts as a digital farm health journal. |
| **Storage**     | Local SQLite + Cloud sync when online                                                                                                                        |
| **Features**    | Timeline view, Filter by crop/date/disease, Export as PDF report                                                                                             |
| **Offline**     | ✅ Full CRUD on local database. Sync queue for cloud upload.                                                                                                 |

---

## 2.2 AI Features

### F-A01: Acoustic Pest Detection 🟡 P1

| Attribute       | Detail                                                                                                                                                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | User places phone microphone against tree trunk. The app records 10–30 seconds of audio, processes it through a spectrogram-based CNN to detect the presence of wood-boring insect larvae (e.g., Red Palm Weevil, Longhorn Beetle). |
| **Input**       | Audio recording (10–30 sec, 16kHz mono WAV)                                                                                                                                                                                         |
| **Processing**  | Audio → Mel Spectrogram → CNN Classification → Binary (Infested/Clean) + Confidence                                                                                                                                                 |
| **Output**      | Infestation status, confidence %, pest type (if identifiable), recommended action                                                                                                                                                   |
| **Novelty**     | First consumer mobile implementation of acoustic pest detection                                                                                                                                                                     |
| **Offline**     | ✅ On-device TFLite model                                                                                                                                                                                                           |
| **Calibration** | Ambient noise filter + recording quality indicator before analysis                                                                                                                                                                  |

### F-A02: Crop Price Prediction 🟡 P1

| Attribute       | Detail                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------- |
| **Description** | Predicts wholesale market prices for selected crops over the next 7, 14, and 30 days.             |
| **Input**       | Crop type, target market (Obour/6th October/local), current date                                  |
| **Model**       | LSTM/Prophet hybrid trained on 5+ years of Egyptian wholesale price data                          |
| **Output**      | Price trend chart, predicted price range (min–max), confidence interval, sell/hold recommendation |
| **Data Source** | Egyptian Ministry of Agriculture daily market bulletins, CAPMAS data                              |
| **Offline**     | ⚠️ Partial — Shows last cached prediction. Requires internet for fresh forecasts.                 |

### F-A03: Voice Assistant (Egyptian Dialect) 🟡 P1

| Attribute        | Detail                                                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Description**  | Voice-first interaction layer. User speaks commands/questions in Egyptian Arabic. System responds with synthesized Egyptian Arabic speech. |
| **Capabilities** | - "صور الورقة دي" → Opens camera for disease scan                                                                                          |
|                  | - "سعر الطماطم هيبقى كام الاسبوع الجاي?" → Returns price prediction                                                                        |
|                  | - "العنب بتاعي فيه ايه?" → Prompts for image to diagnose                                                                                   |
|                  | - "ارويها امتى?" → Returns irrigation recommendation based on crop profile                                                                 |
| **ASR Engine**   | Whisper (fine-tuned on Egyptian agricultural corpus)                                                                                       |
| **TTS Engine**   | Edge TTS / Coqui TTS (fine-tuned Egyptian voice)                                                                                           |
| **Offline**      | ⚠️ Partial — Basic commands via on-device Whisper Tiny. Full NLU requires cloud.                                                           |

### F-A04: Smart Crop Calendar 🔵 P2

| Attribute           | Detail                                                                                                                                                                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description**     | AI-generated crop calendar based on: user's location (governorate), selected crops, soil type, and local climate patterns. Provides: planting windows, expected growth phases, fertilization schedule, harvest timing. |
| **Personalization** | Adapts to user's historical data (past diagnoses, yields reported)                                                                                                                                                     |
| **Notifications**   | Push notifications for upcoming activities (if online) + local scheduled notifications                                                                                                                                 |
| **Offline**         | ✅ Calendar generated offline using cached rules + user profile                                                                                                                                                        |

### F-A05: Soil & Weather Integration 🔵 P2

| Attribute       | Detail                                                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | Pulls weather forecasts and correlates with soil conditions to provide irrigation advice, frost warnings, and optimal spray timing. |
| **Data Source** | OpenWeatherMap API + Egyptian Meteorological Authority                                                                              |
| **Offline**     | ⚠️ Shows last cached forecast (up to 48 hours). No live updates offline.                                                            |

---

## 2.3 User Features

### F-U01: Multilingual Interface 🔴 P0

| Attribute       | Detail                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------- |
| **Description** | Full UI in Arabic (RTL layout). Optional English toggle. All AI outputs translated to user's selected language. |
| **Default**     | Egyptian Arabic (colloquial for voice, MSA for text display)                                                    |
| **RTL Support** | Complete RTL layout, RTL-aware charts, and RTL text rendering                                                   |

### F-U02: Offline Mode Manager 🔴 P0

| Attribute       | Detail                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------- |
| **Description** | Transparent offline/online state indicator. Queue management for pending syncs. User can manually trigger sync. |
| **Indicators**  | Status bar shows: 🟢 Online, 🟡 Syncing, 🔴 Offline                                                             |
| **Queue UI**    | Shows: X diagnoses pending upload, X plans pending sync                                                         |

### F-U03: Community Knowledge Feed 🔵 P2

| Attribute       | Detail                                                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | Curated feed of farming tips, seasonal advisories, pest alerts specific to the user's region and crops. Not user-generated content (to avoid misinformation). |
| **Source**      | Editorial content from agricultural engineers + auto-generated from AI insights                                                                               |
| **Offline**     | ✅ Pre-cached feed articles available offline                                                                                                                 |

### F-U04: Family/Farm Sharing 🔵 P2

| Attribute       | Detail                                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Description** | Share a farm profile among family members. Multiple users can contribute diagnoses and view the shared farm log. |
| **Limit**       | Up to 5 members per farm                                                                                         |

### F-U05: Emergency SOS 🔵 P2

| Attribute       | Detail                                                                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | One-tap button to contact nearest agricultural cooperative or government extension office. Pre-fills message with latest diagnosis data. |
| **Method**      | WhatsApp deep link or direct phone call                                                                                                  |

---

## 2.4 Smart Automation Features

### F-S01: Smart Notification System 🟡 P1

| Attribute         | Detail                                                                                                                                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description**   | Context-aware notifications triggered by: disease outbreaks in nearby farms (if anonymized data shared), optimal sell windows from price predictions, upcoming calendar events, weather alerts. |
| **Frequency Cap** | Max 3 notifications/day to avoid alert fatigue                                                                                                                                                  |
| **Offline**       | ✅ Local calendar-based notifications work offline                                                                                                                                              |

### F-S02: Automated Report Generation 🔵 P2

| Attribute       | Detail                                                                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | Weekly/monthly PDF reports summarizing: farm health status, diagnoses made, treatments applied, spending, predicted vs actual yields. |
| **Output**      | Downloadable PDF with charts + sharable via WhatsApp                                                                                  |

### F-S03: Intelligent Re-scan Reminder 🟡 P1

| Attribute       | Detail                                                                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Description** | After diagnosing a disease, the system schedules a follow-up reminder (e.g., "Rescan your tomato plants in 5 days to check treatment progress"). |
| **Logic**       | Reminder interval based on disease type and treatment cycle                                                                                      |

---

## 2.5 Future Expansion Features

### F-F01: Drone Integration ⚪ P3

| Attribute       | Detail                                                                             |
| --------------- | ---------------------------------------------------------------------------------- |
| **Description** | Accept aerial images from agricultural drones for large-scale crop health mapping. |
| **Scope**       | Field-level disease heatmap, coverage analysis, automated reporting                |

### F-F02: IoT Sensor Integration ⚪ P3

| Attribute       | Detail                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| **Description** | Connect to soil moisture sensors, weather stations, and water flow meters for real-time farm monitoring. |
| **Protocol**    | MQTT / BLE for sensor connectivity                                                                       |

### F-F03: Marketplace ⚪ P3

| Attribute       | Detail                                                                                                                                                |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | In-app marketplace where farmers can buy agricultural inputs (seeds, fertilizers, pesticides) directly from verified suppliers at competitive prices. |

### F-F04: Satellite Imagery Analysis ⚪ P3

| Attribute       | Detail                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------- |
| **Description** | NDVI analysis from Sentinel-2 satellite imagery for vegetation health assessment at regional scale. |

### F-F05: Multi-Country Localization ⚪ P3

| Attribute       | Detail                                                                                               |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| **Description** | Expand to Sudan, Libya, Saudi Arabia, and Iraq with localized crop databases, markets, and dialects. |

---

## Feature Dependency Map

```
F-C01 (Disease Diagnosis)
  └──→ F-C02 (Treatment Recommendation)
  └──→ F-C04 (Diagnosis History)
  └──→ F-S03 (Re-scan Reminder)
  └──→ F-A03 (Voice — can trigger diagnosis)

F-A02 (Price Prediction)
  └──→ F-S01 (Smart Notifications — sell window alerts)
  └──→ F-A04 (Smart Calendar — harvest timing)

F-C03 (User Profile)
  └──→ F-A04 (Calendar — needs crop/location data)
  └──→ F-A05 (Weather — needs location)
  └──→ F-U04 (Farm Sharing — needs user identity)

F-A01 (Pest Detection)
  └──→ F-C02 (Treatment — pest-specific recommendations)
  └──→ F-S01 (Notifications — pest alerts)
```

---

_Next Section: [03 — System Architecture](./03_SYSTEM_ARCHITECTURE.md)_
