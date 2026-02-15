# Section 4 — AI Model Architecture

> **Document:** 04_AI_MODEL_ARCHITECTURE.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 4.1 Model Inventory

| #   | Model Name                    | Modality    | Deployment        | Priority |
| --- | ----------------------------- | ----------- | ----------------- | -------- |
| 1   | Plant Disease Classifier      | Vision      | On-Device + Cloud | P0       |
| 2   | Acoustic Pest Detector        | Audio       | On-Device         | P1       |
| 3   | Crop Price Forecaster         | Time-Series | Cloud             | P1       |
| 4   | Speech-to-Text (Egyptian ASR) | Audio       | On-Device + Cloud | P1       |
| 5   | Intent Classifier             | NLP         | On-Device + Cloud | P1       |
| 6   | Text-to-Speech (Egyptian TTS) | Audio       | On-Device + Cloud | P2       |
| 7   | Crop Health Severity Scorer   | Vision      | On-Device         | P2       |

---

## 4.2 Model 1: Plant Disease Classifier

### Purpose

Identify plant diseases from leaf/stem/fruit images captured by the farmer's phone camera. This is the primary feature of Hasad 360.

### Specifications

| Attribute               | Detail                                                                                   |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| **Task**                | Multi-class image classification                                                         |
| **Input**               | RGB image, resized to 224×224 pixels, normalized [0, 1]                                  |
| **Output**              | Probability distribution over 28 disease classes + 10 healthy classes                    |
| **Total Classes**       | 38 (28 diseases + 10 healthy states across 10 crop species)                              |
| **Base Architecture**   | MobileNetV3-Large (pretrained on ImageNet)                                               |
| **Transfer Learning**   | Freeze base layers → Train custom classification head → Fine-tune top 30% of base layers |
| **Classification Head** | GlobalAvgPool → Dropout(0.3) → Dense(256, ReLU) → Dropout(0.2) → Dense(38, Softmax)      |
| **Loss Function**       | Categorical Cross-Entropy with label smoothing (ε=0.1)                                   |
| **Optimizer**           | AdamW (lr=1e-3 for head, lr=1e-5 for fine-tuning)                                        |
| **Training Epochs**     | 30 (head) + 20 (fine-tuning) with early stopping (patience=5)                            |
| **Batch Size**          | 32                                                                                       |
| **Regularization**      | Dropout, L2(1e-4), data augmentation                                                     |

### Data Augmentation Pipeline

```python
transforms = [
    RandomHorizontalFlip(p=0.5),
    RandomVerticalFlip(p=0.3),
    RandomRotation(degrees=30),
    ColorJitter(brightness=0.3, contrast=0.3, saturation=0.3, hue=0.1),
    RandomAffine(degrees=0, translate=(0.1, 0.1), scale=(0.8, 1.2)),
    GaussianBlur(kernel_size=3, sigma=(0.1, 2.0)),
    RandomPerspective(distortion_scale=0.2, p=0.3),
    # Simulating field conditions:
    RandomShadow(p=0.2),      # Partial shadow on leaves
    RandomSunFlare(p=0.1),    # Direct sunlight interference
]
```

### Training Data

| Dataset            | Source                                         | Size            | Usage                              |
| ------------------ | ---------------------------------------------- | --------------- | ---------------------------------- |
| **PlantVillage**   | Kaggle (public)                                | 54,306 images   | Primary train                      |
| **PlantDoc**       | Crosspaper (public)                            | 2,598 images    | Validation supplement              |
| **Egyptian Crops** | Field collection (team-gathered)               | 2,000+ images   | Fine-tuning for Egyptian varieties |
| **Augmented Set**  | Generated from above via augmentation pipeline | ~150,000 images | Training                           |

### Field Data Collection Protocol

To ensure the model works on Egyptian crop varieties (which differ visually from PlantVillage's US-centric data):

1. Visit 3+ farms per crop type across different governorates
2. Capture 200+ images per disease class per crop
3. Include: healthy samples, early-stage disease, mid-stage, late-stage
4. Capture conditions: morning light, afternoon light, shade, close-up, full-leaf
5. Metadata per image: GPS, crop variety, farmer's own diagnosis, date

### Deployment

| Target        | Format                  | Model Size | Inference Time           |
| ------------- | ----------------------- | ---------- | ------------------------ |
| **On-Device** | TFLite (INT8 quantized) | ~12 MB     | ~150ms on Snapdragon 680 |
| **Cloud**     | PyTorch (FP32)          | ~25 MB     | ~50ms on T4 GPU          |

### On-Device Conversion Pipeline

```
PyTorch Model (.pth)
    │
    ▼
ONNX Export (.onnx)
    │
    ▼
TensorFlow SavedModel
    │
    ▼
TFLite Conversion (with INT8 post-training quantization)
    │
    ▼
TFLite Model (.tflite) — bundled in APK assets/
```

### Accuracy Targets

| Metric           | Target (MVP) | Target (Production) |
| ---------------- | ------------ | ------------------- |
| Top-1 Accuracy   | ≥ 85%        | ≥ 92%               |
| Top-3 Accuracy   | ≥ 95%        | ≥ 98%               |
| F1 (macro avg)   | ≥ 0.83       | ≥ 0.90              |
| Per-class recall | ≥ 0.75 (all) | ≥ 0.85 (all)        |

---

## 4.3 Model 2: Acoustic Pest Detector

### Purpose

Detect the presence of wood-boring insect larvae (e.g., Red Palm Weevil, Longhorn Beetle) inside tree trunks by analyzing acoustic emissions picked up by the phone's microphone pressed against the bark.

### Scientific Background

Wood-boring larvae produce characteristic acoustic emissions while feeding:

- Frequency range: 300 Hz – 6 kHz (depending on species)
- Amplitude patterns: Irregular bursts with 0.5–2 second intervals
- Research basis: IEEE papers on AE monitoring in palm trees (2018–2024)

### Specifications

| Attribute          | Detail                                                                      |
| ------------------ | --------------------------------------------------------------------------- |
| **Task**           | Binary classification (Infested / Clean) + optional multi-class (pest type) |
| **Input**          | Audio segment: 10–30 seconds, 16 kHz, mono, WAV                             |
| **Preprocessing**  | 1. Bandpass filter (200 Hz – 8 kHz)                                         |
|                    | 2. Noise reduction (spectral gating)                                        |
|                    | 3. Amplitude normalization                                                  |
|                    | 4. Mel spectrogram extraction (128 mel bands, hop=512, window=1024)         |
| **Input to Model** | Mel spectrogram image: 128 × T time-steps (resized to 128×128)              |
| **Architecture**   | Custom 2D CNN (lightweight for on-device)                                   |
| **Output**         | [P(clean), P(infested)] + optional [P(weevil), P(beetle), P(other)]         |

### Model Architecture (Custom CNN)

```
Input: (1, 128, 128) — Single-channel mel spectrogram

Conv2D(1 → 32, kernel=3x3, stride=1, pad=1) → BatchNorm → ReLU → MaxPool(2x2)
Conv2D(32 → 64, kernel=3x3, stride=1, pad=1) → BatchNorm → ReLU → MaxPool(2x2)
Conv2D(64 → 128, kernel=3x3, stride=1, pad=1) → BatchNorm → ReLU → MaxPool(2x2)
Conv2D(128 → 128, kernel=3x3, stride=1, pad=1) → BatchNorm → ReLU → GlobalAvgPool

Flatten → Dropout(0.4) → Dense(64, ReLU) → Dropout(0.3) → Dense(2, Softmax)

Total parameters: ~240K
```

### Training Data

| Source                     | Description                                                 | Size           |
| -------------------------- | ----------------------------------------------------------- | -------------- |
| **Lab recordings**         | Controlled recordings of infested vs. clean wood samples    | ~500 samples   |
| **Field recordings**       | Recordings from real trees (palm, citrus, mango)            | ~300 samples   |
| **Synthetic augmentation** | Time-stretching, pitch-shifting, noise injection            | ~3,000 samples |
| **Negative samples**       | Environmental sounds (wind, birds, traffic, farm equipment) | ~1,000 samples |

**Data Collection Methodology:**

1. Use a high-quality contact microphone (Piezo) pressed against bark as ground truth
2. Simultaneously record with phone microphone (Samsung A-series, Xiaomi budget phones)
3. Label confirmed by visual inspection (bark removal) or expert agronomist confirmation
4. Record at multiple times of day (larvae are more active morning/evening)

### Deployment

| Target        | Format        | Model Size | Inference Time |
| ------------- | ------------- | ---------- | -------------- |
| **On-Device** | TFLite (INT8) | ~3 MB      | ~100ms         |

### Accuracy Targets

| Metric      | Target (MVP) | Notes                               |
| ----------- | ------------ | ----------------------------------- |
| Accuracy    | ≥ 75%        | Binary (infested vs clean)          |
| Sensitivity | ≥ 80%        | Critical: minimize false negatives  |
| Specificity | ≥ 70%        | Some false positives are acceptable |
| AUC-ROC     | ≥ 0.80       |                                     |

### Key Challenge: Phone Microphone Quality

Phone microphones vary wildly. Mitigation strategies:

1. **Recording quality check**: Before analysis, assess SNR. Reject if < 10dB
2. **Phone-specific calibration**: Optional calibration step (tap test)
3. **Training on phone recordings**: Train specifically on phone mic data, not lab equipment
4. **Ensemble with confidence**: Only report "Infested" above 65% confidence threshold

---

## 4.4 Model 3: Crop Price Forecaster

### Purpose

Predict wholesale market prices for major Egyptian crops over 7, 14, and 30-day horizons.

### Specifications

| Attribute           | Detail                                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Task**            | Multivariate time-series forecasting                                                                                                                                |
| **Input**           | Historical daily prices (last 365 days), calendar features (month, day-of-week, holiday), weather data (temperature, rainfall), supply estimates (harvest calendar) |
| **Output**          | Predicted price per kg for: 7d, 14d, 30d ahead + confidence interval                                                                                                |
| **Architecture**    | Hybrid: Facebook Prophet (trend + seasonality) + LSTM (residual learning)                                                                                           |
| **Crops Supported** | Tomato, Potato, Onion, Pepper, Eggplant, Cucumber, Grape, Citrus, Date, Wheat                                                                                       |

### Model Architecture (Hybrid Approach)

```
┌──────────────────────┐
│ PROPHET COMPONENT    │
│ • Trend decomposition│
│ • Yearly seasonality │
│ • Weekly seasonality │
│ • Holiday effects    │
│ • Ramadan effect     │
│ • Eid effect         │
└──────────┬───────────┘
           │ prophet_prediction
           │
           ▼
┌──────────────────────┐     ┌──────────────────┐
│ RESIDUAL = actual -  │────▶│ LSTM COMPONENT   │
│ prophet_prediction   │     │ • 2 LSTM layers  │
│                      │     │   (64 units each)│
│                      │     │ • Input: residual│
│                      │     │   + weather +    │
│                      │     │   supply feats   │
│                      │     │ • Output: refined│
│                      │     │   correction     │
└──────────────────────┘     └──────────┬───────┘
                                        │
                                        ▼
                             ┌──────────────────┐
                             │ FINAL PREDICTION │
                             │ = prophet_pred + │
                             │   lstm_correction│
                             └──────────────────┘
```

### Training Data

| Data Source                       | Description                     | Volume         |
| --------------------------------- | ------------------------------- | -------------- |
| Egyptian Ministry of Agriculture  | Daily wholesale market bulletin | 5+ years daily |
| CAPMAS (Central Agency)           | Agricultural statistics         | Annual reports |
| OpenWeatherMap Historical         | Temperature, rainfall, humidity | 5+ years daily |
| Egyptian Meteorological Authority | Regional climate data           | 5+ years       |

### Feature Engineering

```python
features = {
    'price_lag_1': 'price t-1',
    'price_lag_7': 'price t-7',
    'price_lag_30': 'price t-30',
    'rolling_mean_7': '7-day moving average',
    'rolling_std_7': '7-day volatility',
    'rolling_mean_30': '30-day moving average',
    'month': 'month of year (1-12)',
    'day_of_week': 'day of week (0-6)',
    'is_ramadan': 'binary indicator for Ramadan',
    'is_harvest_season': 'binary indicator per crop',
    'temp_avg': 'average temperature (°C)',
    'rainfall_mm': 'daily rainfall (mm)',
    'supply_index': 'estimated market supply level',
}
```

### Deployment

| Target         | Detail                                                    |
| -------------- | --------------------------------------------------------- |
| **Location**   | Cloud only (requires fresh data for accurate predictions) |
| **Framework**  | Prophet (Python) + PyTorch LSTM                           |
| **Serving**    | FastAPI endpoint with Redis caching (5-minute TTL)        |
| **Retraining** | Weekly automated retraining with latest price data        |

### Accuracy Targets

| Metric             | Target (7d) | Target (14d) | Target (30d) |
| ------------------ | ----------- | ------------ | ------------ |
| MAPE               | ≤ 8%        | ≤ 12%        | ≤ 18%        |
| RMSE (EGP/kg)      | ≤ 0.5       | ≤ 1.0        | ≤ 2.0        |
| Direction Accuracy | ≥ 75%       | ≥ 70%        | ≥ 65%        |

---

## 4.5 Model 4: Egyptian Arabic ASR (Speech-to-Text)

### Purpose

Transcribe spoken Egyptian Arabic (colloquial) into text, with focus on agricultural vocabulary.

### Specifications

| Attribute             | Detail                                                    |
| --------------------- | --------------------------------------------------------- |
| **Task**              | Automatic Speech Recognition (ASR)                        |
| **Input**             | Audio: 16kHz, mono, 1–15 seconds                          |
| **Output**            | Arabic text transcription                                 |
| **Base Model**        | OpenAI Whisper Small (multilingual)                       |
| **Fine-tuning**       | Fine-tune on Egyptian dialect agricultural corpus         |
| **On-Device Variant** | Whisper Tiny (39M params) for basic offline transcription |

### Fine-tuning Data

| Source                         | Size     | Description                                                  |
| ------------------------------ | -------- | ------------------------------------------------------------ |
| **Common Voice Arabic**        | ~200 hrs | General Arabic speech (mixed dialects)                       |
| **MGB-2 Egyptian**             | ~50 hrs  | Egyptian broadcast speech                                    |
| **Custom Agricultural Corpus** | ~20 hrs  | Recorded from farmers speaking about crops, diseases, market |
| **Synthetic TTS Pairs**        | ~10 hrs  | Generated Egyptian speech with known transcriptions          |

### Agricultural Vocabulary Enhancement

Custom vocabulary list injected into the language model head:

```
طماطم، بطاطس، عنب، بلح، موالح، خيار، فلفل، باذنجان، قمح، ذرة
نيماتودا، لفحة متأخرة، بياض دقيقي، سوسة النخيل، ذبابة بيضاء
سماد، مبيد، ري، تقليم، حصاد، كيلو، فدان، سوق العبور
```

### Deployment

| Target        | Model         | Size    | WER Target               |
| ------------- | ------------- | ------- | ------------------------ |
| **Cloud**     | Whisper Small | ~460 MB | ≤ 15% (Egyptian dialect) |
| **On-Device** | Whisper Tiny  | ~40 MB  | ≤ 25% (basic commands)   |

---

## 4.6 Model 5: Intent Classifier

### Purpose

Classify the farmer's spoken intent into actionable commands.

### Specifications

| Attribute  | Detail                                                 |
| ---------- | ------------------------------------------------------ |
| **Task**   | Multi-class text classification (from ASR transcript)  |
| **Input**  | Arabic text string (from ASR output)                   |
| **Output** | Intent label + confidence + extracted entities (slots) |

### Intent Classes

| Intent              | Example Utterance (Egyptian)           | Action             |
| ------------------- | -------------------------------------- | ------------------ |
| `DIAGNOSE_DISEASE`  | "صور لي الورقة دي" / "فيها ايه دي?"    | Open camera        |
| `CHECK_PRICE`       | "الطماطم بكام؟" / "سعر البطاطس هيزيد؟" | Price prediction   |
| `DETECT_PEST`       | "فيه سوس في النخلة؟"                   | Open pest detector |
| `GET_TREATMENT`     | "اعالجها بايه؟" / "ارش ايه عليها؟"     | Treatment lookup   |
| `IRRIGATION_ADVICE` | "ارويها امتى؟"                         | Irrigation calc    |
| `VIEW_CALENDAR`     | "الجدول بتاعي؟" / "ازرع ايه الشهر ده؟" | Show calendar      |
| `VIEW_HISTORY`      | "ورّيني اللي عملته امبارح"             | Show history       |
| `GENERAL_QUESTION`  | "ليه العنب بيولّع؟"                    | Knowledge base     |

### Architecture

```
ASR Transcript → AraBERT (fine-tuned) → Intent + Slot Extraction

Alternative (on-device): Keyword matching + rule-based intent routing
```

### Deployment

| Target        | Method                   | Latency |
| ------------- | ------------------------ | ------- |
| **Cloud**     | AraBERT fine-tuned model | ~100ms  |
| **On-Device** | Keyword + rule-based     | ~10ms   |

---

## 4.7 Model 6: Egyptian Arabic TTS

### Purpose

Convert text responses to natural-sounding Egyptian Arabic speech.

### Specifications

| Attribute    | Detail                                                            |
| ------------ | ----------------------------------------------------------------- |
| **Task**     | Text-to-Speech synthesis (Egyptian dialect)                       |
| **Input**    | Arabic text string                                                |
| **Output**   | Audio WAV/OGG (16kHz)                                             |
| **Approach** | Edge TTS (Microsoft) as primary, Coqui TTS (fine-tuned) as backup |

### Cloud Deployment

- Use Microsoft Edge TTS API (supports Arabic, close to Egyptian)
- Fine-tune Coqui VITS model on Egyptian speech corpus (~5 hours of clean recordings)

### On-Device Deployment

- Pre-generated audio responses for common scenarios (cached)
- Piper TTS (lightweight on-device TTS) for dynamic responses in limited offline mode

---

## 4.8 Model 7: Crop Health Severity Scorer

### Purpose

After disease identification, estimate the severity of infection on a 0–100 scale using the affected leaf area.

### Specifications

| Attribute         | Detail                                                                   |
| ----------------- | ------------------------------------------------------------------------ |
| **Task**          | Regression (severity %) or Ordinal classification (Mild/Moderate/Severe) |
| **Input**         | Same image as disease classifier, cropped to affected region             |
| **Output**        | Severity score (0–100) + grade (Mild < 25, Moderate 25–60, Severe > 60)  |
| **Architecture**  | Lightweight CNN branch added to disease classifier (multi-task learning) |
| **Training Data** | PlantVillage images manually annotated with severity percentages         |

### Deployment

| Target        | Format                                                | Size  |
| ------------- | ----------------------------------------------------- | ----- |
| **On-Device** | Bundled with disease classifier as second output head | +2 MB |

---

## 4.9 Model Management Strategy

### Model Versioning

```
model_name/
  ├── v1.0.0/
  │   ├── model.tflite
  │   ├── metadata.json        # accuracy, date, dataset hash
  │   └── class_labels.json
  ├── v1.1.0/
  │   ├── model.tflite
  │   ├── metadata.json
  │   └── class_labels.json
  └── latest -> v1.1.0
```

### Model Update Flow

```
1. New training data collected
2. Model retrained in cloud (Colab / cloud VM)
3. Evaluated against held-out test set
4. If accuracy ≥ previous version → promote
5. Upload to Model CDN (Firebase Storage / S3)
6. Mobile app checks /models/manifest on each sync
7. If new version available → background download
8. On next app launch → swap to new model (atomic swap)
9. Previous version kept as fallback for 2 releases
```

### A/B Testing

For cloud models, 10% of traffic routes to new model version. If accuracy regression detected (via user feedback or automated metric), traffic rolls back automatically.

---

_Next Section: [05 — Tech Stack](./05_TECH_STACK.md)_
