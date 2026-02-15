# Section 1 — Product Vision

> **Document:** 01_PRODUCT_VISION.md  
> **Last Updated:** February 15, 2026  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 1.1 Mission Statement

**To democratize agricultural intelligence for smallholder farmers across Egypt and the MENA region by delivering an AI-powered, voice-first, offline-capable mobile assistant that transforms how farmers diagnose, plan, and profit from their crops.**

Hasad 360 exists because the $4.7 billion Egyptian agricultural sector — employing 25% of the national workforce — still relies overwhelmingly on word-of-mouth, outdated practices, and delayed government advisory. We aim to place a "digital agronomist" in every farmer's pocket.

---

## 1.2 Problem Statement

### The Farmer's Reality

| Problem                        | Impact                                                       | Current "Solution"                                |
| ------------------------------ | ------------------------------------------------------------ | ------------------------------------------------- |
| Late disease detection         | 20–35% crop loss annually in Egypt                           | Visual guessing or waiting for symptoms to spread |
| Invisible pest infestations    | Trunk borers destroy trees from inside with zero visual cues | No practical solution available in the field      |
| Unpredictable market prices    | Farmers sell at loss during harvest gluts                    | Word-of-mouth from local traders                  |
| Language & literacy barriers   | 30% of rural farmers have limited literacy                   | Paper brochures in formal Arabic                  |
| No internet in farming regions | 60%+ of agricultural zones have poor or no connectivity      | Cloud-only apps are useless                       |
| Fragmented advice              | No single source combines diagnosis, pricing, and planning   | Multiple unrelated government hotlines            |

### The Systemic Gap

Existing digital agriculture tools (e.g., Plantix, Agrio) fail in the Egyptian market because:

1. **Language**: They operate in English or formal Arabic — not the Egyptian dialect farmers speak
2. **Connectivity**: They require constant internet — unavailable in most farming areas
3. **Scope**: They solve one problem (usually disease ID) — farmers need integrated guidance
4. **Context**: They lack knowledge of Egyptian-specific crops, local pests, and regional market dynamics
5. **Modality**: They are text-and-image only — excluding voice-dependent, low-literacy users

---

## 1.3 Target Users

### Primary Users

| User Segment                        | Description                                                                                   | Estimated Size        |
| ----------------------------------- | --------------------------------------------------------------------------------------------- | --------------------- |
| **Smallholder Farmers**             | Own or lease < 5 feddans (acres). Grow vegetables, fruits, or cereals. Limited tech literacy. | ~3.5 million in Egypt |
| **Agricultural Workers**            | Hired laborers who manage crops daily. Need quick diagnostic tools.                           | ~2 million            |
| **Rural Agricultural Cooperatives** | Groups of farmers who share resources. Need market intelligence.                              | ~8,000 cooperatives   |

### Secondary Users

| User Segment               | Description                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------- |
| **Agricultural Engineers** | Government-employed field advisors who visit farms. Need a modern diagnostic companion. |
| **Agribusiness Students**  | University students studying agricultural engineering. Need practical AI tools.         |
| **Agricultural Investors** | Landowners who don't farm personally. Need crop planning and market prediction.         |

### User Persona — Primary

> **Name:** Abu Ahmad  
> **Age:** 48  
> **Location:** Al-Minya Governorate (Upper Egypt)  
> **Farm:** 3 feddans of tomatoes and eggplant  
> **Phone:** Samsung Galaxy A14 (Android 13)  
> **Internet:** Available only at weekly market in town (10 km away)  
> **Literacy:** Can read and write basic Arabic, struggles with English  
> **Pain Points:** Lost 40% of his tomato crop last season to late blight. Sold the rest below cost because all neighboring farmers harvested simultaneously. Heard about a government pest advisory — 3 weeks after it was relevant.

---

## 1.4 Unique Value Proposition (UVP)

### One Sentence

> **"The only AI farming assistant that listens to your trees, sees your plants, predicts your market, and speaks your language — even without internet."**

### UVP Breakdown

| Dimension                      | What Hasad 360 Does                                                              | Why It Matters                                               |
| ------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Multimodal AI**              | Combines vision, sound, time-series, and NLP models                              | No single-modality tool can cover the full farming lifecycle |
| **Egyptian Dialect**           | Voice interaction in colloquial Egyptian Arabic (صعيدي + بحراوي support)         | Farmers don't speak formal Arabic or English                 |
| **Offline-First**              | Core features (disease ID + pest detection + cached plans) work without internet | 60%+ of farmland has no reliable connectivity                |
| **End-to-End**                 | Diagnosis → Treatment → Market timing → Farm planning in one app                 | Replaces 4–5 separate tools or manual processes              |
| **Sound-Based Pest Detection** | World's first consumer-grade acoustic pest detection for tree borers             | Zero existing mobile solutions for hidden pest detection     |

---

## 1.5 Competitive Analysis

### Direct Competitors

| App/Platform   | Disease ID | Pest Sound | Price Forecast | Voice (Arabic) | Offline | Integrated Planning |
| -------------- | :--------: | :--------: | :------------: | :------------: | :-----: | :-----------------: |
| **Plantix**    |     ✅     |     ❌     |       ❌       |       ❌       |   ❌    |         ❌          |
| **Agrio**      |     ✅     |     ❌     |       ❌       |       ❌       |   ❌    |       Partial       |
| **Cropin**     |     ✅     |     ❌     |       ✅       |       ❌       |   ❌    |    ✅ (B2B only)    |
| **Nuru (FAO)** |     ✅     |     ❌     |       ❌       |       ❌       |   ✅    |         ❌          |
| **Hasad 360**  |     ✅     |     ✅     |       ✅       |       ✅       |   ✅    |         ✅          |

### Competitive Advantages

1. **First-Mover in Acoustic Pest Detection**  
   No existing mobile application offers sound-based trunk borer detection. Academic research exists (IEEE publications on acoustic emission monitoring of wood-boring insects), but no consumer product has been built. Hasad 360 will be the first to productize this.

2. **Egyptian Dialect NLU**  
   Arabic NLP is dominated by Modern Standard Arabic (MSA). Egyptian dialect — especially Upper Egyptian variants — is severely underserved. Hasad 360 will fine-tune ASR/TTS models specifically on agricultural vocabulary in Egyptian colloquial Arabic.

3. **Offline-First Architecture**  
   Unlike competitors that bolt on "offline mode" as an afterthought, Hasad 360 is architectured offline-first. The core inference models (disease ID, pest detection) run on-device via TensorFlow Lite. Data syncs opportunistically when connectivity is available.

4. **Integrated Decision Support**  
   Competitors solve isolated problems. Hasad 360 connects the dots: a disease diagnosis leads to a treatment plan which factors into a revised harvest timeline which adjusts the market timing recommendation. This feedback loop is the core innovation.

5. **Localization Depth**
   - Crop database for Egyptian-specific varieties (e.g., Baladi tomato, Nili eggplant, Fayoumi date palm)
   - Regional pest calendars calibrated to Egyptian climate zones
   - Market price data from Egyptian wholesale markets (Obour, 6th of October)
   - Units in feddans (not hectares), prices in EGP (not USD)

---

## 1.6 Business Model (Graduation Context)

While this is an academic project, the business model is designed to demonstrate viability:

| Revenue Stream           | Description                                                                                      | Phase    |
| ------------------------ | ------------------------------------------------------------------------------------------------ | -------- |
| **Freemium App**         | Core features free. Premium features (advanced forecasts, detailed farm plans) via subscription. | Post-MVP |
| **B2B API**              | Sell disease diagnosis and pest detection APIs to agricultural companies.                        | Future   |
| **Government Contracts** | Provide data analytics dashboards to Ministry of Agriculture.                                    | Future   |
| **Data Insights**        | Anonymized, aggregated crop health data sold to agricultural research bodies.                    | Future   |

### Graduation Deliverable Focus

For the graduation project, the focus is on **technical excellence and innovation demonstration**, not revenue. The business model section exists to prove commercial viability to evaluators.

---

## 1.7 Success Metrics

| Metric                               | Target (MVP) | Target (Production) |
| ------------------------------------ | ------------ | ------------------- |
| Disease diagnosis accuracy           | ≥ 85%        | ≥ 92%               |
| Pest detection accuracy              | ≥ 75%        | ≥ 85%               |
| Price prediction MAPE                | ≤ 15%        | ≤ 10%               |
| Voice command recognition (Egyptian) | ≥ 80%        | ≥ 90%               |
| App cold start time                  | < 4 seconds  | < 2 seconds         |
| Offline inference latency            | < 3 seconds  | < 1.5 seconds       |
| User task completion rate            | ≥ 70%        | ≥ 90%               |

---

_Next Section: [02 — System Features](./02_SYSTEM_FEATURES.md)_
