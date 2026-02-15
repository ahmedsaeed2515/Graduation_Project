# Section 7 — Development Roadmap

> **Document:** 07_DEVELOPMENT_ROADMAP.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 7.1 Timeline Overview

| Phase       | Name                | Duration | Dates (Estimated) | Key Milestone            |
| ----------- | ------------------- | -------- | ----------------- | ------------------------ |
| **Phase 0** | Research & Planning | 3 weeks  | Week 1 – Week 3   | Architecture approved    |
| **Phase 1** | Prototype           | 4 weeks  | Week 4 – Week 7   | Working proof-of-concept |
| **Phase 2** | MVP Development     | 6 weeks  | Week 8 – Week 13  | Feature-complete MVP     |
| **Phase 3** | Testing & Polish    | 3 weeks  | Week 14 – Week 16 | Beta-ready build         |
| **Phase 4** | Production-Ready    | 2 weeks  | Week 17 – Week 18 | Final presentation build |

**Total Duration: 18 weeks (~4.5 months)**

---

## 7.2 Phase 0 — Research & Planning (Weeks 1–3)

### Objective

Validate feasibility of all AI models, finalize architecture, set up infrastructure, and align the team.

### Week 1: Research Deep-Dive

| Team Member | Tasks                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **TL**      | Research backend hosting options. Set up GitHub repo + project structure. Configure CI/CD skeleton.                                |
| **MOB1**    | Research TFLite Flutter integration. Prototype camera capture + dummy inference.                                                   |
| **MOB2**    | Research Arabic RTL design patterns. Survey competitor apps (Plantix, Agrio).                                                      |
| **AI1**     | Download and analyze PlantVillage dataset. Research MobileNetV3 architecture. Run baseline training notebook.                      |
| **AI2**     | Research Egyptian Arabic ASR options. Collect sample price data from Ministry bulletins. Analyze Whisper fine-tuning requirements. |
| **DQA**     | Conduct stakeholder interviews (3 farmers minimum). Begin Figma wireframes. Create this documentation.                             |

### Week 2: Feasibility Validation

| Team Member | Tasks                                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| **TL**      | Design database schema (ERD). Set up Supabase project. Define API contracts (OpenAPI draft).                  |
| **MOB1**    | Build Flutter project skeleton (Clean Architecture folders). Test TFLite sample model on device.              |
| **MOB2**    | Study Riverpod patterns. Build sample RTL layout. Test fl_chart library.                                      |
| **AI1**     | Train baseline disease model on PlantVillage. Report initial accuracy. Start collecting Egyptian crop images. |
| **AI2**     | Test Whisper on Egyptian speech samples. Start scraping historical price data.                                |
| **DQA**     | Complete wireframes for all core screens. Begin design system definition.                                     |

### Week 3: Architecture Lock-In

| Team Member | Tasks                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| **TL**      | Finalize system architecture document. Set up Docker Compose for local backend dev. Review and approve all wireframes. |
| **MOB1**    | Finalize Flutter project architecture. Set up Riverpod providers structure. Implement authentication flow skeleton.    |
| **MOB2**    | Begin implementing design system in Flutter (theme, colors, typography).                                               |
| **AI1**     | Report disease model v0.1 accuracy. Confirm TFLite conversion works on device.                                         |
| **AI2**     | Report ASR feasibility results. Report price data availability and quality.                                            |
| **DQA**     | Finalize high-fidelity mockups for Phase 1 screens. Present design system to team.                                     |

### Phase 0 Milestone Gate

| ✅ Criteria                                              | Owner |
| -------------------------------------------------------- | ----- |
| Architecture document approved by all team members       | TL    |
| Disease model baseline ≥ 70% accuracy on PlantVillage    | AI1   |
| TFLite inference confirmed working on Android device     | MOB1  |
| At least 500 Egyptian crop images collected              | AI1   |
| Price data for ≥ 3 crops across ≥ 3 years obtained       | AI2   |
| Whisper produces intelligible transcription for Egyptian | AI2   |
| High-fidelity mockups for 5+ core screens completed      | DQA   |
| GitHub repo with CI/CD running, all members have access  | TL    |

---

## 7.3 Phase 1 — Prototype (Weeks 4–7)

### Objective

Build a working proof-of-concept that demonstrates: disease diagnosis (camera → result), pest detection (audio → result), and basic price display. No polish, no offline sync — just prove the core AI works end-to-end.

### Sprint 1 (Weeks 4–5)

| Team Member | Tasks                                                                                                                       |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- |
| **TL**      | Implement User Service (registration, profile CRUD). Set up Firebase Auth + phone OTP. Deploy to staging.                   |
| **MOB1**    | Implement Disease Diagnosis feature end-to-end: camera → preprocess → TFLite → result screen.                               |
| **MOB2**    | Build Home Screen. Build Profile Screen. Implement navigation (GoRouter).                                                   |
| **AI1**     | Train disease model v0.5 (with augmentation). Target: ≥ 80% accuracy. Deliver .tflite to MOB1. Start pest audio collection. |
| **AI2**     | Build price data pipeline (scraper → cleaner → feature engineer). Train Prophet baseline. Start Whisper fine-tuning.        |
| **DQA**     | Deliver all Phase 1 Figma screens. Write test cases for disease diagnosis flow. Start testing early builds.                 |

### Sprint 2 (Weeks 6–7)

| Team Member | Tasks                                                                                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **TL**      | Implement Disease AI Service (cloud inference endpoint). Implement Knowledge Service (treatment lookup).                            |
| **MOB1**    | Implement Pest Detection feature: audio recording → mel spectrogram → TFLite → result. Integrate treatment display after diagnosis. |
| **MOB2**    | Build Diagnosis History screen. Build Treatment Detail screen. Implement basic offline caching (SQLite).                            |
| **AI1**     | Train pest detection model v0.3. Deliver .tflite to MOB1. Continue data collection. Iterate disease model to v0.7.                  |
| **AI2**     | Train LSTM augmentation for Prophet. Deliver price prediction API logic to TL. Continue Whisper fine-tuning.                        |
| **DQA**     | Execute test cases for Sprint 1 features. Report bugs. Prepare Phase 1 demo.                                                        |

### Phase 1 Milestone Gate

| ✅ Criteria                                             | Owner     |
| ------------------------------------------------------- | --------- |
| Disease diagnosis works on real phone (camera → result) | MOB1      |
| Disease model accuracy ≥ 80%                            | AI1       |
| Pest detection prototype works (audio → basic result)   | MOB1      |
| Price prediction API returns forecast for 1 crop        | TL+AI2    |
| User can register via phone OTP and view profile        | MOB1+TL   |
| Treatment recommendations display after diagnosis       | MOB1+MOB2 |
| Home screen + navigation functional                     | MOB2      |
| Phase 1 demo presented to team                          | DQA       |

---

## 7.4 Phase 2 — MVP Development (Weeks 8–13)

### Objective

Build the **Minimum Viable Product**: all P0 features complete, P1 features functional, offline mode working, voice commands (basic). This is the version demonstrated at graduation.

### Sprint 3 (Weeks 8–9)

| Team Member | Tasks                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| **TL**      | Implement Sync Service (event ingestion from mobile). Implement Price Service (full endpoint). Set up Redis caching.     |
| **MOB1**    | Implement full offline sync engine (event queue, batch upload, conflict resolution). Integrate cloud diagnosis fallback. |
| **MOB2**    | Build Price Prediction screen with charts (fl_chart). Build Smart Calendar UI. Implement offline mode indicator.         |
| **AI1**     | Train disease model v1.0 (target ≥ 85%). Train pest model v0.7. Add severity scoring head.                               |
| **AI2**     | Complete Whisper fine-tuning. Implement intent classifier. Deliver voice pipeline to backend.                            |
| **DQA**     | Design remaining screens (voice, calendar, settings). Execute regression testing. Track bugs.                            |

### Sprint 4 (Weeks 10–11)

| Team Member | Tasks                                                                                                                 |
| ----------- | --------------------------------------------------------------------------------------------------------------------- |
| **TL**      | Implement NLU Service (Whisper + intent + response). Implement model registry (version manifest + download endpoint). |
| **MOB1**    | Integrate Voice Assistant UI (record → transcribe → action). Implement model update mechanism.                        |
| **MOB2**    | Build Knowledge Base / Feed screen. Implement onboarding flow. Implement push notification handling.                  |
| **AI1**     | Deliver disease model v1.0 (.tflite, final). Deliver pest model v1.0 (.tflite). Run on-device benchmarks.             |
| **AI2**     | Deliver Whisper models (Small for cloud, Tiny for device). Complete price forecaster with LSTM component.             |
| **DQA**     | Full E2E testing of all features. Usability test with 2 farmers. Bug triage + retesting.                              |

### Sprint 5 (Weeks 12–13)

| Team Member | Tasks                                                                                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **TL**      | Implement Notification Service (FCM + scheduled). Implement automated price data refresh pipeline. Security audit of all endpoints. |
| **MOB1**    | Bug fixes from testing. Performance optimization (app size, inference latency). Implement re-scan reminders.                        |
| **MOB2**    | Arabic localization completion. RTL bug fixes. Responsive layout testing on 5 different devices.                                    |
| **AI1**     | Model refinement based on real-world feedback. Document model cards. Prepare comparison tables.                                     |
| **AI2**     | Voice pipeline refinement. Improve WER on agricultural vocabulary. Optimize price prediction accuracy.                              |
| **DQA**     | Regression testing after bug fixes. Prepare MVP demo script. Start writing final documentation.                                     |

### Phase 2 Milestone Gate

| ✅ Criteria                                        | Owner  |
| -------------------------------------------------- | ------ |
| All P0 features complete and tested                | ALL    |
| All P1 features functional (may have minor issues) | ALL    |
| Offline disease diagnosis works without internet   | MOB1   |
| Offline pest detection works without internet      | MOB1   |
| Price prediction shows forecast for 5+ crops       | AI2+TL |
| Voice commands work for 3+ intents                 | AI2    |
| Full Arabic localization                           | MOB2   |
| Sync engine tested (offline → online data sync)    | MOB1   |
| Disease model accuracy ≥ 85%                       | AI1    |
| Pest model accuracy ≥ 75%                          | AI1    |
| Price MAPE ≤ 15% on 7-day forecast                 | AI2    |
| No P0/P1 bugs open                                 | DQA    |

---

## 7.5 Phase 3 — Testing & Polish (Weeks 14–16)

### Objective

Harden the application: fix all bugs, optimize performance, polish UI animations, conduct thorough testing, and prepare for demonstration.

### Sprint 6 (Weeks 14–15)

| Activity                                        | Owner      |
| ----------------------------------------------- | ---------- |
| Comprehensive device testing (5+ devices)       | DQA + MOB2 |
| Performance profiling (memory, CPU, battery)    | MOB1       |
| Load testing on backend (100+ concurrent users) | TL         |
| Edge case testing (bad images, noisy audio)     | DQA + AI1  |
| UI polish (animations, transitions, shadows)    | MOB2       |
| API response time optimization                  | TL         |
| Model accuracy final report                     | AI1 + AI2  |
| Fix all P0/P1 bugs from testing                 | ALL        |

### Sprint 7 (Week 16)

| Activity                        | Owner |
| ------------------------------- | ----- |
| Final regression testing        | DQA   |
| Staging deployment verification | TL    |
| Demo script rehearsal (dry run) | ALL   |
| Presentation preparation        | DQA   |
| User guide completion (Arabic)  | DQA   |
| Code freeze (no new features)   | TL    |

### Phase 3 Milestone Gate

| ✅ Criteria                                    | Owner |
| ---------------------------------------------- | ----- |
| Zero P0 bugs remaining                         | DQA   |
| ≤ 3 P1 bugs remaining (documented, known)      | DQA   |
| App cold start < 4 seconds on mid-range device | MOB1  |
| Backend responds < 500ms for all endpoints     | TL    |
| Tested on ≥ 5 different Android devices        | DQA   |
| Demo script complete and rehearsed             | DQA   |
| All documentation sections complete            | DQA   |

---

## 7.6 Phase 4 — Production-Ready (Weeks 17–18)

### Objective

Final preparations for graduation presentation: release build, demo video, presentation slides, documentation binding.

### Week 17

| Activity                                  | Owner     |
| ----------------------------------------- | --------- |
| Build production APK (signed, obfuscated) | MOB1      |
| Deploy production backend                 | TL        |
| Record demo video (3–5 minutes)           | DQA       |
| Create graduation presentation (slides)   | DQA + ALL |
| Final documentation review and formatting | DQA       |

### Week 18

| Activity                                 | Owner   |
| ---------------------------------------- | ------- |
| Presentation rehearsal (full team)       | ALL     |
| Backup APK on multiple devices           | MOB1    |
| Prepare fallback demo (screen recording) | DQA     |
| Print documentation (if required)        | DQA     |
| **GRADUATION PRESENTATION**              | **ALL** |

---

## 7.7 Gantt Chart (Text Representation)

```
Week:    1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18
         ├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤
Phase 0  ████████████
Phase 1              ████████████████
Phase 2                              ████████████████████████
Phase 3                                                      ████████████
Phase 4                                                                  ████████

Backend  ───────███████████████████████████████████████──────────────────
Mobile   ───────███████████████████████████████████████████████──────────
AI/CV    ████████████████████████████████████████────────────────────────
AI/NLP   ████████████████████████████████████████████████────────────────
Design   ██████████████████████████████████──────────────████████████████
Testing  ──────────────────────────────────████████████████████──────────
```

---

_Next Section: [08 — File Structure](./08_FILE_STRUCTURE.md)_
