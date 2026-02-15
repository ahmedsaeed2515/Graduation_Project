# Section 10 — MVP Definition

> **Document:** 10_MVP_DEFINITION.md  
> **Last Updated:** February 15, 2026  
> **Status:** `[UPDATED FOR WEB SUPPORT]`  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 10.1 MVP Philosophy

The Minimum Viable Product for Hasad 360 must satisfy three audiences simultaneously: `[UPDATED FOR WEB SUPPORT]`

1. **Graduation Jury**: Must demonstrate technical innovation, engineering quality, and real-world viability
2. **Target Users (Farmers)**: Must solve at least one problem better than any existing solution
3. **Stakeholders & Administrators (Web)**: Must provide visibility into system health, user activity, and AI performance through a web interface

The MVP is **NOT** a stripped-down toy demo. It is a **focused, polished subset** of the full system that proves the core thesis: _multimodal AI can meaningfully assist Egyptian farmers across mobile and web platforms_.

### Multi-Platform MVP Strategy `[UPDATED FOR WEB SUPPORT]`

```
Platform          MVP Scope                    Priority
─────────────────────────────────────────────────────────────
Mobile App        Full core features            P0 (Primary)
Web Dashboard     Farmer data view + history    P1 (Secondary)
Admin Panel       Basic monitoring + user mgmt  P1 (Secondary)
Backend API       Shared API for all clients    P0 (Primary)
```

---

## 10.2 MVP Feature Scope

### ✅ IN MVP — Mobile App (Must Ship)

| Feature                         | Priority | Status in MVP                                                  |
| ------------------------------- | -------- | -------------------------------------------------------------- |
| Plant Disease Diagnosis         | P0       | Full: camera + on-device inference + result card               |
| Treatment Recommendations       | P0       | Full: treatment display after diagnosis                        |
| Diagnosis History               | P0       | Full: local storage + cloud sync                               |
| User Authentication (Phone OTP) | P0       | Full: registration + login + profile                           |
| Acoustic Pest Detection         | P1       | Functional: audio → spectrogram → classification               |
| Crop Price Prediction           | P1       | Functional: 3 crops, 7-day forecast, chart display             |
| Voice Commands (Basic)          | P1       | Basic: 3 intents (diagnose, price, history) in Egyptian Arabic |
| Offline Disease Diagnosis       | P0       | Full: works completely without internet                        |
| Offline Pest Detection          | P1       | Full: works completely without internet                        |
| Arabic UI (RTL)                 | P0       | Full: complete Arabic interface                                |
| Offline Mode Indicator          | P0       | Full: visual indicator + sync queue                            |

### ✅ IN MVP — Web Dashboard (Must Ship) `[UPDATED FOR WEB SUPPORT]`

| Feature                          | Priority | Status in MVP                                                    |
| -------------------------------- | -------- | ---------------------------------------------------------------- |
| Web Authentication (Email/OAuth) | P0       | Full: login with email + Google OAuth                            |
| Farmer Dashboard Home            | P0       | Full: overview of farm health, recent diagnoses, price summary   |
| Diagnosis History (Web View)     | P1       | Full: browse, search, and filter all diagnosis records           |
| Disease Result Detail (Web)      | P1       | Full: view diagnosis image, result, treatment on larger screen   |
| Price Charts & Trends            | P1       | Full: interactive charts for crop prices with 7-day forecast     |
| Responsive Design (RTL)          | P0       | Full: Arabic RTL layout, works on tablet + desktop               |
| Profile & Settings (Web)         | P1       | Basic: view/edit profile, farm details, notification preferences |

### ✅ IN MVP — Admin Panel (Must Ship) `[UPDATED FOR WEB SUPPORT]`

| Feature                    | Priority | Status in MVP                                              |
| -------------------------- | -------- | ---------------------------------------------------------- |
| Admin Authentication (2FA) | P0       | Full: secure login with email + TOTP two-factor auth       |
| User Management Dashboard  | P0       | Basic: view users, search, disable accounts                |
| System Health Overview     | P1       | Full: API uptime, error rates, active users count          |
| AI Model Performance Stats | P1       | Basic: accuracy metrics, inference counts, error log       |
| Diagnosis Analytics        | P1       | Basic: total diagnoses, top diseases, geographic breakdown |
| Content Management (Basic) | P2       | Basic: manage treatment recommendations text               |

### ❌ NOT IN MVP (Post-MVP / Future)

| Feature                  | Priority | Platform     | Reason for Exclusion                         |
| ------------------------ | -------- | ------------ | -------------------------------------------- |
| Smart Crop Calendar      | P2       | Mobile + Web | Requires extensive crop rule database        |
| Weather Integration      | P2       | Mobile + Web | Requires API integration + location services |
| Community Knowledge Feed | P2       | Web          | Requires editorial content pipeline          |
| Farm Sharing             | P2       | Mobile + Web | Complex conflict resolution logic            |
| Emergency SOS            | P2       | Mobile       | Requires partnership with cooperatives       |
| Automated Reports        | P2       | Web          | Nice-to-have, not innovation-demonstrating   |
| Drone Integration        | P3       | Mobile       | Hardware dependency                          |
| IoT Sensors              | P3       | All          | Hardware dependency                          |
| Marketplace              | P3       | Web          | Requires merchant partnerships               |
| Advanced Analytics       | P2       | Admin        | Requires data pipeline maturity              |
| Push Notifications (Web) | P2       | Web          | Nice-to-have for MVP                         |

---

## 10.3 MVP User Journey

### Journey 1: Disease Diagnosis (Primary Demo Scenario)

```
1. OPEN APP → Home screen with feature cards
2. TAP "Diagnose Disease" → Camera opens
3. CAPTURE leaf photo → Loading indicator (1–3 seconds)
4. VIEW RESULT → Disease name, confidence %, severity grade
5. TAP "View Treatment" → Treatment steps, products, dosage
6. RESULT SAVED → Automatically saved to local history
7. [OFFLINE] → Entire flow works without internet ✅
8. [ONLINE] → Result syncs to cloud automatically ✅
```

### Journey 2: Pest Detection (Innovation Demo Scenario)

```
1. TAP "Detect Pest" → Recording guide screen
2. FOLLOW INSTRUCTIONS → "Place phone against tree trunk"
3. TAP RECORD → 15-second audio recording with live waveform
4. RECORDING QUALITY CHECK → "Good quality! Analyzing..."
5. VIEW RESULT → "Infestation detected (78% confidence)"
6. TAP "What to do?" → Treatment recommendations
7. [OFFLINE] → Entire flow works without internet ✅
```

### Journey 3: Price Prediction (Market Intelligence Demo)

```
1. TAP "Price Prediction" → Crop selector screen
2. SELECT "Tomato" + "Obour Market" → Loading from cloud
3. VIEW CHART → 7-day price forecast with confidence band
4. VIEW RECOMMENDATION → "Prices expected to rise 12% next week. Consider holding."
5. [REQUIRES INTERNET] → Shows cached last prediction if offline
```

### Journey 4: Voice Command (NLP Demo)

```
1. TAP MICROPHONE BUTTON → Listening indicator
2. SAY "الطماطم بتاعتي فيها ايه؟" → Transcription appears
3. INTENT DETECTED: DIAGNOSE_DISEASE → Camera opens automatically
4. (Continue Journey 1 from step 3)
```

### Journey 5: Web Dashboard Overview (Web Demo) `[UPDATED FOR WEB SUPPORT]`

```
1. OPEN WEB APP → Login page (email + Google OAuth)
2. LOGIN → Dashboard home with farm health summary
3. VIEW DIAGNOSIS HISTORY → Filterable table with all past diagnoses
4. CLICK DIAGNOSIS → Full detail view: image, disease, confidence, treatment
5. NAVIGATE TO PRICES → Interactive chart with 7-day forecast for 3 crops
6. RESPONSIVE → Works on desktop and tablet browsers ✅
```

### Journey 6: Admin Monitoring (Admin Demo) `[UPDATED FOR WEB SUPPORT]`

```
1. OPEN ADMIN PANEL → Secure login with 2FA
2. VIEW DASHBOARD → System health: uptime, active users, API calls/hour
3. VIEW USERS → User list with search, registration date, last active
4. VIEW AI STATS → Model accuracy, total inferences, error rate
5. VIEW ANALYTICS → Top diseases detected, geographic heatmap, trends
```

---

## 10.4 MVP Technical Requirements

### Android Requirements

| Requirement                 | Specification                                    |
| --------------------------- | ------------------------------------------------ |
| **Minimum Android Version** | Android 8.0 (API 26)                             |
| **Target Android Version**  | Android 14 (API 34)                              |
| **Minimum RAM**             | 3 GB                                             |
| **Minimum Storage**         | 500 MB free space                                |
| **Camera**                  | Rear camera ≥ 8 MP                               |
| **Microphone**              | Standard phone microphone                        |
| **Reference Device**        | Samsung Galaxy A14 (most popular phone in Egypt) |

### Performance Requirements

| Metric                       | Target                                   |
| ---------------------------- | ---------------------------------------- |
| **App cold start**           | < 4 seconds (Samsung Galaxy A14)         |
| **Disease inference**        | < 3 seconds (on-device)                  |
| **Pest inference**           | < 2 seconds (on-device, after recording) |
| **Camera to result**         | < 5 seconds (total flow)                 |
| **Memory usage (idle)**      | < 150 MB                                 |
| **Memory usage (inference)** | < 300 MB                                 |
| **APK download size**        | < 80 MB (before first model download)    |
| **Total installed size**     | < 150 MB (with all models)               |

### Backend Requirements (MVP)

| Metric                      | Target                                       |
| --------------------------- | -------------------------------------------- |
| **API response time (P95)** | < 500ms (excluding AI inference)             |
| **AI inference response**   | < 5 seconds (cloud disease analysis)         |
| **Concurrent users**        | Support 50 simultaneous users (mobile + web) |
| **Uptime (demo period)**    | 99% (during graduation presentation window)  |

### Web Dashboard Requirements (MVP) `[UPDATED FOR WEB SUPPORT]`

| Requirement                 | Specification                                             |
| --------------------------- | --------------------------------------------------------- |
| **Minimum Browser Support** | Chrome 90+, Firefox 88+, Safari 14+, Edge 90+             |
| **Target Resolution**       | 1280×720 minimum, optimized for 1920×1080                 |
| **Responsive Breakpoints**  | Mobile (< 768px), Tablet (768–1024px), Desktop (> 1024px) |
| **Language Support**        | Arabic (RTL) primary, English secondary                   |
| **First Contentful Paint**  | < 1.5 seconds                                             |
| **Time to Interactive**     | < 3 seconds on 4G connection                              |
| **Lighthouse Score**        | ≥ 80 (Performance), ≥ 90 (Accessibility)                  |
| **Bundle Size (initial)**   | < 200KB gzipped                                           |

### Admin Panel Requirements (MVP) `[UPDATED FOR WEB SUPPORT]`

| Requirement                | Specification                                  |
| -------------------------- | ---------------------------------------------- |
| **Authentication**         | Email + 2FA (TOTP)                             |
| **Session Timeout**        | 30 minutes inactivity auto-logout              |
| **Audit Logging**          | All admin actions logged with timestamp + user |
| **Role-Based Access**      | Minimum 2 roles: Admin, Super Admin            |
| **Dashboard Refresh Rate** | Auto-refresh every 60 seconds for live metrics |

---

## 10.5 MVP Quality Criteria (Definition of Done)

### Functional Criteria

| ✅  | Criterion                                                    |
| --- | ------------------------------------------------------------ |
| ☐   | Disease diagnosis correctly identifies ≥ 85% of test images  |
| ☐   | Pest detection correctly classifies ≥ 75% of test recordings |
| ☐   | Price prediction displays forecast for ≥ 3 crops             |
| ☐   | Voice command recognizes ≥ 3 intents in Egyptian Arabic      |
| ☐   | User can register via phone OTP and create profile           |
| ☐   | User can view diagnosis history (list + detail)              |
| ☐   | User can view treatment recommendations after diagnosis      |
| ☐   | Offline mode: disease diagnosis works without internet       |
| ☐   | Offline mode: pest detection works without internet          |
| ☐   | Data syncs from device to cloud when connection is available |
| ☐   | Complete Arabic (RTL) interface                              |

### Non-Functional Criteria

| ✅  | Criterion                                                |
| --- | -------------------------------------------------------- |
| ☐   | No crashes during 30-minute continuous use test (mobile) |
| ☐   | App installs and runs on Samsung Galaxy A14              |
| ☐   | App installs and runs on ≥ 3 different Android devices   |
| ☐   | Backend deployed and accessible via HTTPS                |
| ☐   | No P0 bugs remaining                                     |
| ☐   | Code has ≥ 50% unit test coverage on critical paths      |
| ☐   | All API endpoints documented in OpenAPI spec             |
| ☐   | Web dashboard loads in < 3 seconds on 4G `[WEB]`         |
| ☐   | Web dashboard works on Chrome, Firefox, Safari `[WEB]`   |
| ☐   | Admin panel secured with 2FA `[WEB]`                     |
| ☐   | CORS properly configured for all web clients `[WEB]`     |

### Documentation Criteria

| ✅  | Criterion                                  |
| --- | ------------------------------------------ |
| ☐   | All 12 documentation sections complete     |
| ☐   | Model cards written for all AI models      |
| ☐   | Graduation presentation ready (30+ slides) |
| ☐   | Demo video recorded (3–5 minutes)          |
| ☐   | User guide (Arabic) written                |
| ☐   | Web dashboard user guide written `[WEB]`   |

---

## 10.6 Innovation Claims (What Makes This MVP Special)

For the graduation jury, these are the key innovation points to emphasize:

### 🏆 Innovation 1: First Mobile Acoustic Pest Detection

- No existing consumer app does this
- Combining smartphone microphone + spectrogram CNN for pest detection
- Research-grade technique brought to consumer mobile

### 🏆 Innovation 2: Egyptian Dialect Voice AI for Agriculture

- Arabic NLP is underserved; Egyptian dialect is even more so
- Fine-tuned Whisper model on agricultural vocabulary
- Voice-first design for low-literacy users

### 🏆 Innovation 3: Offline Multimodal AI

- Multiple AI models (vision + audio) running simultaneously on-device
- No internet required for core features
- Designed for rural realities, not urban assumptions

### 🏆 Innovation 4: End-to-End Agricultural Decision Support

- Not just "what disease is this?" but "what do I do about it?" + "when do I sell?" + "what do I plant next?"
- Integrated feedback loop between diagnosis, treatment, and market intelligence

### 🏆 Innovation 5: Cross-Platform Agricultural Dashboard `[UPDATED FOR WEB SUPPORT]`

- Unified platform spanning mobile (field) and web (office/home) for complete farm management
- Real-time data sync: diagnose in the field on mobile, review on desktop at home
- Admin intelligence dashboard showing aggregated agricultural trends
- First Egyptian agricultural platform with true multi-platform experience

---

## 10.7 Demo Day Checklist

| ✅  | Item                                                                   |
| --- | ---------------------------------------------------------------------- |
| ☐   | 2 Android phones with app installed (primary + backup)                 |
| ☐   | Airplane mode demo (offline disease + pest detection)                  |
| ☐   | WiFi connected demo (voice + price prediction)                         |
| ☐   | Pre-prepared disease images (printed + on screen) for live demo        |
| ☐   | Pre-recorded pest audio sample for demo                                |
| ☐   | Screen mirroring setup (scrcpy or HDMI adapter)                        |
| ☐   | Demo video backup (in case of technical failure)                       |
| ☐   | Presentation slides loaded on laptop                                   |
| ☐   | Backend pre-warmed (hit health check 30 min before demo)               |
| ☐   | All team members know their speaking roles                             |
| ☐   | Web dashboard loaded on laptop browser `[WEB]`                         |
| ☐   | Admin panel pre-loaded with real data `[WEB]`                          |
| ☐   | Second laptop/tablet for web demo if main laptop mirrors phone `[WEB]` |
| ☐   | Web demo script prepared showing responsive mobile → desktop `[WEB]`   |

---

_Next Section: [11 — Future Scalability](./11_FUTURE_SCALABILITY.md)_
