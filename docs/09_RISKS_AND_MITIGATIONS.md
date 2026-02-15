# Section 9 — Risks & Mitigations

> **Document:** 09_RISKS_AND_MITIGATIONS.md  
> **Last Updated:** February 15, 2026  
> **Status:** `[UPDATED FOR WEB SUPPORT]`  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## Risk Severity Matrix

| Severity    | Probability | Impact  | Definition                                           |
| ----------- | ----------- | ------- | ---------------------------------------------------- |
| 🔴 Critical | High        | High    | Will derail the project if not addressed immediately |
| 🟠 High     | Medium–High | High    | Significant impact, requires mitigation plan         |
| 🟡 Medium   | Medium      | Medium  | Notable concern, should be monitored                 |
| 🟢 Low      | Low         | Low–Med | Minor concern, good to have contingency              |

---

## 9.1 Technical Risks

### T1: TFLite Model Accuracy Drop After Quantization 🟠 High

| Attribute       | Detail                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| **Risk**        | INT8 quantization of disease/pest models may degrade accuracy by 3–8%, pushing below target thresholds. |
| **Probability** | Medium (60%)                                                                                            |
| **Impact**      | High — core feature quality degrades on device                                                          |
| **Mitigation**  |                                                                                                         |
|                 | 1. Use Quantization-Aware Training (QAT) instead of post-training quantization                          |
|                 | 2. Evaluate with FP16 quantization as middle ground (2x size, better accuracy)                          |
|                 | 3. Maintain cloud fallback: if confidence < 60% on device, automatically upload to cloud model          |
|                 | 4. Set acceptance threshold: TFLite accuracy must be within 2% of PyTorch FP32 accuracy                 |

---

### T2: Egyptian Crop Images Insufficient for Transfer Learning 🟠 High

| Attribute       | Detail                                                                                                                                                                                  |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | PlantVillage images are mostly US/European crop varieties. Egyptian Baladi tomatoes, Nili eggplant, and local date palm varieties may look significantly different, causing domain gap. |
| **Probability** | High (75%)                                                                                                                                                                              |
| **Impact**      | High — model performs well on test set but fails on real Egyptian crops                                                                                                                 |
| **Mitigation**  |                                                                                                                                                                                         |
|                 | 1. Collect minimum 200 images per class from Egyptian farms (field data collection campaign)                                                                                            |
|                 | 2. Use few-shot learning techniques (Prototypical Networks) to adapt with limited data                                                                                                  |
|                 | 3. Implement graduated confidence: "This looks like Late Blight (72% confidence). Upload for expert review?"                                                                            |
|                 | 4. Add user feedback loop: farmer confirms/corrects diagnosis → feeds back into training                                                                                                |

---

### T3: Phone Microphone Quality Varies Drastically 🟠 High

| Attribute       | Detail                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Budget phones (Samsung A series, Xiaomi Redmi) have poor microphone quality. Pest acoustic signals may be masked by microphone noise floor. |
| **Probability** | High (80%)                                                                                                                                  |
| **Impact**      | High — pest detection feature may not work on target devices                                                                                |
| **Mitigation**  |                                                                                                                                             |
|                 | 1. Train model exclusively on recordings from budget phone microphones (not lab equipment)                                                  |
|                 | 2. Implement recording quality assessment: reject recordings with SNR < 10dB and prompt re-recording                                        |
|                 | 3. Provide recording guidance: "Press phone firmly against bark. Record in a quiet moment."                                                 |
|                 | 4. Offer optional USB-C contact microphone accessory (~$5) for serious users                                                                |
|                 | 5. Set conservative expectations: market as "experimental" feature during MVP                                                               |

---

### T4: Whisper Fine-tuning on Egyptian Dialect Requires Expensive GPU 🟡 Medium

| Attribute       | Detail                                                                                                                |
| --------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Fine-tuning Whisper Small requires significant GPU memory (≥16GB VRAM). Google Colab free tier may not be sufficient. |
| **Probability** | Medium (50%)                                                                                                          |
| **Impact**      | Medium — delays voice feature, but not a blocker                                                                      |
| **Mitigation**  |                                                                                                                       |
|                 | 1. Start with Whisper Tiny (39M params) — trainable on Colab free tier                                                |
|                 | 2. Use LoRA (Low-Rank Adaptation) for memory-efficient fine-tuning                                                    |
|                 | 3. Upgrade to Colab Pro ($10/month) for A100 access if needed                                                         |
|                 | 4. Alternative: use Google Cloud $300 free credits for one-time training                                              |

---

### T5: Offline Sync Conflicts When Multiple Family Members Edit 🟡 Medium

| Attribute       | Detail                                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| **Risk**        | If two family members use the app offline and both modify the same farm profile, data conflicts occur on sync. |
| **Probability** | Low (20% — Farm Sharing is P2)                                                                                 |
| **Impact**      | Medium — data loss or confusion                                                                                |
| **Mitigation**  |                                                                                                                |
|                 | 1. Implement Last-Write-Wins (LWW) strategy with server timestamp as authority                                 |
|                 | 2. For critical fields (farm name, crop list), prompt user to resolve conflict manually                        |
|                 | 3. Log all conflict resolutions for audit                                                                      |
|                 | 4. Delay Farm Sharing feature to post-MVP if conflict handling is too complex                                  |

---

### T6: Backend Response Time Under Load 🟡 Medium

| Attribute       | Detail                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Cloud inference endpoints (disease AI, voice) may slow down under concurrent load, especially on free-tier hosting. |
| **Probability** | Medium (40%)                                                                                                        |
| **Impact**      | Medium — poor user experience, but offline features unaffected                                                      |
| **Mitigation**  |                                                                                                                     |
|                 | 1. Cache frequent predictions (Redis, 5-min TTL)                                                                    |
|                 | 2. Queue heavy inference requests (Redis or Celery) with webhook callback                                           |
|                 | 3. Auto-scale with Cloud Run (0 → N instances)                                                                      |
|                 | 4. For graduation demo: pre-warm instances before presentation                                                      |

---

## 9.2 Data Risks

### D1: Price Data Availability and Quality 🟠 High

| Attribute       | Detail                                                                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Egyptian Ministry of Agriculture price bulletins may be inconsistent, unreliable, or unavailable as structured data. Manual scraping may be needed. |
| **Probability** | High (70%)                                                                                                                                          |
| **Impact**      | High — price prediction feature fails without reliable data                                                                                         |
| **Mitigation**  |                                                                                                                                                     |
|                 | 1. Start data collection in Phase 0 (3 weeks ahead of model training)                                                                               |
|                 | 2. Build a robust scraping pipeline with fallback sources (FAO, World Bank agricultural data)                                                       |
|                 | 3. Manually input data from PDF bulletins if no API exists                                                                                          |
|                 | 4. Reduce scope: start with 3 crops instead of 10 if data is scarce                                                                                 |
|                 | 5. Use synthetic data augmentation for missing periods                                                                                              |

---

### D2: Pest Audio Data — Insufficient Real Samples 🔴 Critical

| Attribute       | Detail                                                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Risk**        | Collecting real recordings of infested trees requires finding actually infested trees, which is rare and seasonal. Lab-grown samples may not represent field conditions. |
| **Probability** | High (80%)                                                                                                                                                               |
| **Impact**      | Critical — pest detection model cannot be trained without positive samples                                                                                               |
| **Mitigation**  |                                                                                                                                                                          |
|                 | 1. Partner with Egyptian Agricultural Research Center (ARC) to access infested specimens                                                                                 |
|                 | 2. Contact date palm farms in Siwa/Bahariya known for Red Palm Weevil issues                                                                                             |
|                 | 3. Use published academic audio datasets (limited but available)                                                                                                         |
|                 | 4. Augment heavily: time-stretch, pitch-shift, mix with environmental noise                                                                                              |
|                 | 5. Use transfer learning from general audio event detection (AudioSet → fine-tune)                                                                                       |
|                 | 6. **Fallback**: If data is truly insufficient, present pest detection as "research prototype" with clearly stated limitations                                           |

---

### D3: Egyptian Dialect Speech Data Scarcity 🟡 Medium

| Attribute       | Detail                                                                                                                                    |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Publicly available Egyptian Arabic speech corpora are small and often broadcast-quality (not phone-quality, not agricultural vocabulary). |
| **Probability** | Medium (50%)                                                                                                                              |
| **Impact**      | Medium — voice feature accuracy limited, but basic commands can work                                                                      |
| **Mitigation**  |                                                                                                                                           |
|                 | 1. Record team members speaking agricultural commands (minimum 20 hours target)                                                           |
|                 | 2. Record farmers during field visits (with consent)                                                                                      |
|                 | 3. Use data augmentation: speed perturbation, room impulse response simulation                                                            |
|                 | 4. Leverage Whisper's strong multilingual pretraining — needs less data than training from scratch                                        |

---

### D4: Data Privacy (Farmer Location + Farm Data) 🟢 Low

| Attribute       | Detail                                                                                             |
| --------------- | -------------------------------------------------------------------------------------------------- |
| **Risk**        | GPS data, farm images, and crop information could be sensitive. Farmers may be reluctant to share. |
| **Probability** | Low (20%)                                                                                          |
| **Impact**      | Medium — trust issues, potential regulatory concerns                                               |
| **Mitigation**  |                                                                                                    |
|                 | 1. GPS precision reduced to governorate level in analytics (not exact coordinates)                 |
|                 | 2. Images stripped of EXIF metadata before cloud upload                                            |
|                 | 3. Clear consent dialog explaining what data is collected and why                                  |
|                 | 4. All data processing compliant with Egypt's Personal Data Protection Law (2020)                  |
|                 | 5. Anonymized data only for any aggregated insights                                                |

---

## 9.3 Performance Risks

### P1: App Size Too Large for Budget Phones (Storage) 🟡 Medium

| Attribute       | Detail                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | With multiple TFLite models (~65MB) + app binary (~30MB) + cached data, total installation could exceed 150MB. Budget phones often have ≤ 16GB storage. |
| **Probability** | Medium (40%)                                                                                                                                            |
| **Impact**      | Medium — some users cannot install or must uninstall other apps                                                                                         |
| **Mitigation**  |                                                                                                                                                         |
|                 | 1. Use Android App Bundles (AAB) for dynamic delivery — only download needed models                                                                     |
|                 | 2. Defer model downloads: ship app with disease model only, download pest/voice on demand                                                               |
|                 | 3. Implement model cleanup: remove old versions after update                                                                                            |
|                 | 4. Target total installed size < 100MB (comfortable for 32GB devices)                                                                                   |

---

### P2: Battery Drain from On-Device Inference 🟢 Low

| Attribute       | Detail                                                                              |
| --------------- | ----------------------------------------------------------------------------------- |
| **Risk**        | Running TFLite inference and audio recording could drain battery on older phones.   |
| **Probability** | Low (20%)                                                                           |
| **Impact**      | Low–Medium — farmers are in the field, may not have charger                         |
| **Mitigation**  |                                                                                     |
|                 | 1. Inference is event-driven (only on user action), not continuous — minimal impact |
|                 | 2. Audio recording limited to 30 seconds max                                        |
|                 | 3. Use NNAPI delegate for hardware-accelerated inference (lower power)              |
|                 | 4. Monitor battery usage in testing; optimize if > 5% per session                   |

---

### P3: Slow Cold Start on Low-End Devices 🟡 Medium

| Attribute       | Detail                                                                                                |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| **Risk**        | Loading TFLite models into memory on app start could cause 5+ second delays on phones with 2–3GB RAM. |
| **Probability** | Medium (50%)                                                                                          |
| **Impact**      | Medium — poor first impression, user frustration                                                      |
| **Mitigation**  |                                                                                                       |
|                 | 1. Lazy-load models: only load when feature is first used, not on app start                           |
|                 | 2. Show engaging splash screen / tip-of-the-day during load                                           |
|                 | 3. Keep models in memory after first load (singleton pattern)                                         |
|                 | 4. Target cold start < 4 seconds on Snapdragon 680 (minimum spec)                                     |

---

## 9.4 Team Risks

### TM1: Uneven Skill Levels Across Team 🟡 Medium

| Attribute       | Detail                                                                                                                |
| --------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Some team members may lack experience in their assigned technology (e.g., Flutter, PyTorch, FastAPI), causing delays. |
| **Probability** | Medium (50%)                                                                                                          |
| **Impact**      | Medium — tasks take longer, quality may suffer                                                                        |
| **Mitigation**  |                                                                                                                       |
|                 | 1. Phase 0 includes 3 weeks of research/learning time                                                                 |
|                 | 2. Pair programming sessions between experienced and junior members                                                   |
|                 | 3. Weekly knowledge-sharing sessions (each member presents their area)                                                |
|                 | 4. Curated learning paths for each role (YouTube playlists, docs, tutorials)                                          |
|                 | 5. TL acts as technical mentor for all members                                                                        |

---

### TM2: Member Drop-out or Extended Absence 🟢 Low

| Attribute       | Detail                                                                                    |
| --------------- | ----------------------------------------------------------------------------------------- |
| **Risk**        | A team member drops the course, has a medical issue, or becomes consistently unavailable. |
| **Probability** | Low (15%)                                                                                 |
| **Impact**      | High — work redistribution, timeline impact                                               |
| **Mitigation**  |                                                                                           |
|                 | 1. Document everything: any member should be able to understand another's work            |
|                 | 2. Code reviews ensure at least 2 people understand each module                           |
|                 | 3. Critical path work (disease model, core mobile) has backup member identified           |
|                 | 4. If AI1 drops: TL or AI2 can take over disease model training                           |
|                 | 5. If MOB2 drops: MOB1 takes over UI, DQA helps with simpler screens                      |

---

### TM3: Communication Gaps 🟡 Medium

| Attribute       | Detail                                                                 |
| --------------- | ---------------------------------------------------------------------- |
| **Risk**        | Team members work in silos, integration failures at sprint boundaries. |
| **Probability** | Medium (40%)                                                           |
| **Impact**      | Medium — integration delays, rework                                    |
| **Mitigation**  |                                                                        |
|                 | 1. Mandatory daily standups (text-based, < 5 min)                      |
|                 | 2. API contracts defined upfront (OpenAPI spec)                        |
|                 | 3. Integration testing at the end of every sprint                      |
|                 | 4. Shared GitHub board with task dependencies visible                  |
|                 | 5. Mid-sprint sync meetings (30 min)                                   |

---

## 9.5 Deployment Risks

### DP1: Free-Tier Hosting Limitations 🟡 Medium

| Attribute       | Detail                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------ |
| **Risk**        | Railway/Render free tiers have cold start delays, limited compute, and may shut down after inactivity. |
| **Probability** | Medium (50%)                                                                                           |
| **Impact**      | Medium — demo failures during graduation, poor user experience                                         |
| **Mitigation**  |                                                                                                        |
|                 | 1. Use a health-check cron job (UptimeRobot) to keep services warm                                     |
|                 | 2. Have a pre-warmed staging instance specifically for demo day                                        |
|                 | 3. Prepare offline demo fallback (screen recordings)                                                   |
|                 | 4. Budget $20–50 for Render Pro or GCP credits for demo period                                         |

---

### DP2: Firebase Phone Auth SMS Delivery in Egypt 🟡 Medium

| Attribute       | Detail                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| **Risk**        | Firebase phone authentication relies on SMS delivery. Egyptian carriers may block or delay OTP messages. |
| **Probability** | Medium (30%)                                                                                             |
| **Impact**      | High — users cannot register/login                                                                       |
| **Mitigation**  |                                                                                                          |
|                 | 1. Implement WhatsApp OTP as backup channel                                                              |
|                 | 2. Add bypass mode for testing (hardcoded test numbers: +20 100 000 0001)                                |
|                 | 3. Allow Google Sign-In as secondary auth method                                                         |
|                 | 4. For demo: pre-register demo accounts before presentation                                              |

---

### DP3: Model CDN Download Failures in Rural Areas 🟢 Low

| Attribute       | Detail                                                                                                |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| **Risk**        | Model update downloads may fail repeatedly on poor connections, leaving devices with outdated models. |
| **Probability** | Low (20%)                                                                                             |
| **Impact**      | Low — old model still works, just less accurate                                                       |
| **Mitigation**  |                                                                                                       |
|                 | 1. Resumable downloads with chunked transfer                                                          |
|                 | 2. Model updates are background-only (never block user)                                               |
|                 | 3. Fallback to bundled model (shipped with APK)                                                       |
|                 | 4. Model updates are optional enhancements, not requirements                                          |

---

## 9.6 Web Platform Risks `[UPDATED FOR WEB SUPPORT]`

### W1: Cross-Site Scripting (XSS) Attacks 🟠 High

| Attribute       | Detail                                                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Web dashboard accepting user input (farm names, crop notes, search queries) could be vulnerable to stored or reflected XSS attacks. |
| **Probability** | Medium (40%)                                                                                                                        |
| **Impact**      | High — session hijacking, data theft, admin panel compromise                                                                        |
| **Mitigation**  |                                                                                                                                     |
|                 | 1. Use React/Next.js default JSX escaping (auto-escapes rendered content)                                                           |
|                 | 2. Implement Content Security Policy (CSP) headers: `script-src 'self'`                                                             |
|                 | 3. Sanitize all user inputs server-side with a library like DOMPurify                                                               |
|                 | 4. Never use `dangerouslySetInnerHTML` without sanitization                                                                         |
|                 | 5. Enable `HttpOnly` and `Secure` flags on all cookies                                                                              |

---

### W2: Cross-Site Request Forgery (CSRF) 🟡 Medium

| Attribute       | Detail                                                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Admin panel actions (user management, data deletion) could be triggered by malicious third-party sites if CSRF is not prevented. |
| **Probability** | Low (25%)                                                                                                                        |
| **Impact**      | High — unauthorized administrative actions                                                                                       |
| **Mitigation**  |                                                                                                                                  |
|                 | 1. Implement CSRF tokens on all state-changing requests                                                                          |
|                 | 2. Use `SameSite=Strict` cookie attribute                                                                                        |
|                 | 3. Validate `Origin` and `Referer` headers on backend                                                                            |
|                 | 4. Use token-based authentication (JWT) instead of cookie-only auth for API calls                                                |

---

### W3: CORS Misconfiguration 🟡 Medium

| Attribute       | Detail                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Risk**        | Improperly configured CORS policies could either block legitimate web requests or expose API to unauthorized cross-origin use. |
| **Probability** | Medium (50%)                                                                                                                   |
| **Impact**      | Medium — web app cannot communicate with backend, or security exposure                                                         |
| **Mitigation**  |                                                                                                                                |
|                 | 1. Whitelist specific domains only (no wildcard `*` in production)                                                             |
|                 | 2. Separate CORS configs for development (`localhost:3000`) and production                                                     |
|                 | 3. Restrict allowed methods to only what each endpoint needs (`GET`, `POST`, etc.)                                             |
|                 | 4. Test CORS configuration in CI/CD pipeline                                                                                   |

---

### W4: Browser Compatibility Issues 🟡 Medium

| Attribute       | Detail                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Risk**        | Web dashboard may not render correctly on older browsers or mobile browsers commonly used by Egyptian farmers and admin staff. |
| **Probability** | Medium (40%)                                                                                                                   |
| **Impact**      | Medium — loss of usability for some user segments                                                                              |
| **Mitigation**  |                                                                                                                                |
|                 | 1. Define browser support matrix: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+                                                |
|                 | 2. Use `browserslist` configuration for appropriate polyfills                                                                  |
|                 | 3. Test on BrowserStack with Egyptian market top browsers (Chrome Android, UC Browser)                                         |
|                 | 4. Use progressive enhancement: core features work everywhere, advanced features degrade gracefully                            |

---

### W5: Web Application Bundle Size 🟡 Medium

| Attribute       | Detail                                                                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | JavaScript bundle could grow too large (>500KB), causing slow initial load on Egyptian internet connections (avg 20–40 Mbps, rural <5 Mbps). |
| **Probability** | Medium (45%)                                                                                                                                 |
| **Impact**      | Medium — poor user experience, high bounce rate on farmer dashboard                                                                          |
| **Mitigation**  |                                                                                                                                              |
|                 | 1. Code splitting with dynamic imports for route-based chunks                                                                                |
|                 | 2. Tree shaking to eliminate dead code                                                                                                       |
|                 | 3. Lazy load non-critical components (charts, maps, heavy visualizations)                                                                    |
|                 | 4. Target initial bundle <200KB gzipped                                                                                                      |
|                 | 5. Use CDN caching with long cache TTLs for static assets                                                                                    |

---

### W6: Web Session Management & Token Security 🟠 High

| Attribute       | Detail                                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | JWT tokens stored in `localStorage` are vulnerable to XSS theft. Long-lived sessions on shared/public computers pose data risk. |
| **Probability** | Medium (35%)                                                                                                                    |
| **Impact**      | High — unauthorized access to farmer data and admin panel                                                                       |
| **Mitigation**  |                                                                                                                                 |
|                 | 1. Store JWT in `HttpOnly` cookies (not accessible via JavaScript)                                                              |
|                 | 2. Implement refresh token rotation with short-lived access tokens (15 min)                                                     |
|                 | 3. Auto-logout after 30 min inactivity on admin panel                                                                           |
|                 | 4. Session invalidation on password change                                                                                      |
|                 | 5. Add "active sessions" view for admin users                                                                                   |

---

### W7: Admin Panel Unauthorized Access 🔴 Critical

| Attribute       | Detail                                                                                                               |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Admin panel exposed on the web could be targeted by brute-force attacks, credential stuffing, or social engineering. |
| **Probability** | Medium (40%)                                                                                                         |
| **Impact**      | Critical — full system compromise, data breach, service disruption                                                   |
| **Mitigation**  |                                                                                                                      |
|                 | 1. Admin panel on separate subdomain with IP whitelist or VPN requirement                                            |
|                 | 2. Mandatory 2FA (TOTP) for all admin accounts                                                                       |
|                 | 3. Rate limiting on login endpoint (5 attempts per 15 min)                                                           |
|                 | 4. Account lockout after 10 failed attempts with email notification                                                  |
|                 | 5. Audit log for all admin actions (who did what, when, from where)                                                  |
|                 | 6. Role-based access control (RBAC): Viewer → Editor → Admin → Super Admin                                           |

---

### W8: SEO & Web Crawling Exposure 🟢 Low

| Attribute       | Detail                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------- |
| **Risk**        | Internal admin routes or sensitive dashboard data could be indexed by search engines if not properly protected. |
| **Probability** | Low (15%)                                                                                                       |
| **Impact**      | Low–Medium — information leakage, confused users finding internal pages                                         |
| **Mitigation**  |                                                                                                                 |
|                 | 1. Add `robots.txt` blocking `/admin/*` and `/dashboard/*` paths from crawlers                                  |
|                 | 2. Use `noindex, nofollow` meta tags on all authenticated pages                                                 |
|                 | 3. Server-side authentication checks before rendering any protected page                                        |
|                 | 4. Public-facing pages (landing, about) properly optimized for SEO                                              |

---

## 9.7 Risk Registry Summary

| ID  | Risk                                 | Severity    | Platform     | Status              |
| --- | ------------------------------------ | ----------- | ------------ | ------------------- |
| T1  | TFLite quantization accuracy drop    | 🟠 High     | Mobile       | Monitoring          |
| T2  | Egyptian crop image domain gap       | 🟠 High     | All          | Active mitigation   |
| T3  | Phone microphone quality variability | 🟠 High     | Mobile       | Active mitigation   |
| T4  | Whisper fine-tuning GPU requirements | 🟡 Medium   | Backend      | Monitoring          |
| T5  | Offline sync conflicts               | 🟡 Medium   | Mobile + Web | Deferred            |
| T6  | Backend response time under load     | 🟡 Medium   | All          | Monitoring          |
| D1  | Price data availability              | 🟠 High     | All          | Active mitigation   |
| D2  | Pest audio data scarcity             | 🔴 Critical | All          | Active mitigation   |
| D3  | Egyptian dialect speech data         | 🟡 Medium   | Mobile       | Active mitigation   |
| D4  | Farmer data privacy                  | 🟢 Low      | All          | Planned             |
| P1  | App size too large                   | 🟡 Medium   | Mobile       | Planned             |
| P2  | Battery drain                        | 🟢 Low      | Mobile       | Monitoring          |
| P3  | Slow cold start                      | 🟡 Medium   | Mobile       | Planned             |
| TM1 | Uneven skill levels                  | 🟡 Medium   | All          | Active mitigation   |
| TM2 | Member drop-out                      | 🟢 Low      | All          | Contingency planned |
| TM3 | Communication gaps                   | 🟡 Medium   | All          | Active mitigation   |
| DP1 | Free-tier hosting limits             | 🟡 Medium   | Backend      | Contingency planned |
| DP2 | SMS delivery in Egypt                | 🟡 Medium   | Mobile       | Contingency planned |
| DP3 | Model CDN download failures          | 🟢 Low      | Mobile       | Planned             |
| W1  | XSS attacks on web dashboard         | 🟠 High     | Web          | Planned             |
| W2  | CSRF on admin panel                  | 🟡 Medium   | Web          | Planned             |
| W3  | CORS misconfiguration                | 🟡 Medium   | Web          | Planned             |
| W4  | Browser compatibility issues         | 🟡 Medium   | Web          | Planned             |
| W5  | Web bundle size too large            | 🟡 Medium   | Web          | Planned             |
| W6  | Web session/token security           | 🟠 High     | Web          | Planned             |
| W7  | Admin panel unauthorized access      | 🔴 Critical | Web (Admin)  | Active mitigation   |
| W8  | SEO & crawling exposure              | 🟢 Low      | Web          | Planned             |

---

_Next Section: [10 — MVP Definition](./10_MVP_DEFINITION.md)_
