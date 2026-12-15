<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/profile-header-mobile-dark.png">
  <source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="./assets/profile-header-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header-light.png">
  <img alt="Tô Khánh Linh — AI Engineer and Software Engineer focused on applied AI, RAG systems, full-stack development, mobile, and edge AI" src="./assets/profile-header-light.png" width="100%">
</picture>

<p align="center">
  <a href="https://khanh-linh-portfolio.vercel.app/"><strong>Portfolio</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/khanhlinhcode"><strong>GitHub</strong></a>
  &nbsp;·&nbsp;
  <a href="https://nlp-academic-search-api.onrender.com/docs"><strong>RAG API</strong></a>
  &nbsp;·&nbsp;
  <a href="https://fartamarket.company"><strong>Commerce demo</strong></a>
</p>

<p align="center">
  <em>Evidence-grounded AI systems, built with production-minded engineering.</em>
</p>

---

## About

I build evidence-grounded AI applications and the software systems around them:
retrieval pipelines, APIs, web and mobile products, and edge integrations. My
work favors explicit contracts, security boundaries, reproducible tests, and
honest failure states over unsupported claims.

| | |
| :-- | :-- |
| **Role** | AI Engineer · Software Engineer |
| **Background** | Computer Science Engineer |
| **Focus** | Applied AI, RAG systems, full-stack development, mobile, edge AI |
| **Based in** | Ho Chi Minh City, Vietnam |
| **Open to** | AI Engineering, Mobile, and Software Engineering opportunities |
| **Portfolio** | [khanh-linh-portfolio.vercel.app](https://khanh-linh-portfolio.vercel.app/) |

---

## Technical capabilities

| Area | Technologies |
| :-- | :-- |
| **AI Engineering** | `Python` `PyTorch` `FastAPI` `NLP` `Hybrid retrieval` `Vector search` `RAG` `Semantic claim verification` `Recommendation systems` |
| **Backend & system design** | `Laravel` `PHP` `Node.js` `NestJS` `TypeScript` `REST APIs` · authentication, authorization, idempotency, rate limiting, transactional data integrity |
| **Frontend & mobile** | `React` `Next.js` `TypeScript` `Vite` `Flutter` `Dart` `Riverpod` · accessible interfaces, client-side state management |
| **Data & infrastructure** | `MySQL` `PostgreSQL` `MongoDB` `Redis` `Qdrant` `Docker` `Linux` `GitHub Actions` · automated browser/API testing |
| **Edge AI & IoT** | `Raspberry Pi` `ESP32` `MediaPipe` `OpenCV` `MQTT` `PlatformIO` `Firebase` · embedded C++ integration |
| **Blockchain integration** | `Solidity` `Hardhat` `ethers.js` `IPFS` · QR-based verification, smart-contract-backed state |

---

## Featured engineering projects

### 1. [NLP Academic Search & RAG Engine](https://github.com/khanhlinhcode/NLP-Academic-Search-RAG-Engine)

> Hybrid academic search and grounded question answering over research-paper metadata.

- Combines **lexical and dense retrieval** (BM25, Qdrant, RRF fusion).
- **Streams answers over SSE** and **validates citations**.
- **Maps factual claims back to retrieved evidence** (semantic claim verification).

```mermaid
flowchart LR
    Q[Question] --> L[Lexical retrieval<br/>BM25]
    Q --> D[Dense retrieval<br/>Qdrant]
    L --> F[RRF fusion]
    D --> F
    F --> A[Grounded answer<br/>streamed over SSE]
    A --> C[Citation validation]
    A --> V[Claim-to-evidence<br/>verification]
```

`Python` `FastAPI` `Qdrant` `BM25` `RRF` `Streamlit` ·
[Repository](https://github.com/khanhlinhcode/NLP-Academic-Search-RAG-Engine) ·
[API documentation](https://nlp-academic-search-api.onrender.com/docs)

**Status:** research/demo system; semantic verification reduces grounding risk
but does not guarantee factual correctness.

---

### 2. Farta commerce ecosystem

> A multi-client commerce system with server-authoritative APIs.

| Component | Link |
| :-- | :-- |
| Flutter customer app | [Farta_Mobile](https://github.com/khanhlinhcode/Farta_Mobile) |
| React storefront | [Farta_Market](https://github.com/khanhlinhcode/Farta_Market) |
| Laravel API | [BE_Farta-Market-](https://github.com/khanhlinhcode/BE_Farta-Market-) |
| TypeScript system | [farta-commerce](https://github.com/khanhlinhcode/farta-commerce) |
| Live demo | [fartamarket.company](https://fartamarket.company) |

- Sanctum authentication and capability-based authorization.
- Inventory controls and idempotent checkout.
- COD / SePay payment boundaries.
- Automated browser tests with Playwright.

`Flutter` `React` `Laravel` `TypeScript` `MySQL` `Playwright`

**Status:** staging/demo; real SePay Test Mode validation remains a release gate.

---

### 3. [Drowsiness Detection & Edge AI](https://github.com/khanhlinhcode/Drowsy_IOT)

> An edge-computing system for driver-state monitoring.

- A **Raspberry Pi** processes camera input with MediaPipe and OpenCV.
- Driver state is published over **MQTT** to an **ESP32** alert device.
- Monitoring data is exposed to a **Flutter** application.

```mermaid
flowchart LR
    Cam[Camera] --> Pi[Raspberry Pi<br/>MediaPipe + OpenCV]
    Pi -- MQTT --> ESP[ESP32<br/>alert device]
    Pi --> App[Flutter<br/>monitoring app]
```

`Raspberry Pi` `ESP32` `MediaPipe` `OpenCV` `MQTT` `Flutter`

---

## More projects

| Project | Summary | Stack |
| :-- | :-- | :-- |
| [**CertChain**](https://github.com/khanhlinhcode/BlockChain) | Certificate issuance, revocation, and public verification backed by a Solidity registry, with QR verification, IPFS document storage, MongoDB metadata, and Next.js administration workflows. | `Next.js` `TypeScript` `Node.js` `Solidity` `Hardhat` `IPFS` `MongoDB` |
| [**TinyVietLM**](https://github.com/khanhlinhcode/TinyVietLM) | Reproducible research foundation for a small Vietnamese decoder-only language model: corpus governance, deterministic data artifacts, Byte-Level BPE tooling, portable compute checks, and human approval gates. **Status:** paused, approval-gated research; no language model has been trained. | `Python` `PyTorch` `Byte-Level BPE` `Data provenance` `CI` |
| [**Book Recommendation System**](https://github.com/khanhlinhcode/HTGY) | Full-stack environment for comparing collaborative filtering, matrix factorization, content-based retrieval, and weighted hybrid recommendations, with offline evaluation, a FastAPI service, and a tested React interface. | `Python` `scikit-learn` `FastAPI` `React` `SQLAlchemy` `Playwright` |

---

## Engineering approach

| Principle | How it shows up in my work |
| :-- | :-- |
| **Ground AI output in traceable evidence** and expose uncertainty honestly | Citation validation and claim-to-evidence mapping in the RAG engine, with explicit limits stated in each project's status |
| **Keep money, inventory, and payment state at trusted server boundaries** | Server-authoritative APIs, capability authorization, and idempotent checkout in Farta |
| **Treat retries, offline states, stale responses, and abuse controls as normal operating conditions** | Idempotency and rate limiting as first-class API concerns |
| **Treat tests, observability, data provenance, and release limitations as part of the implementation** | Playwright browser tests, auditable data artifacts and approval gates in TinyVietLM, and honest status notes |

---

## Connect

[Portfolio](https://khanh-linh-portfolio.vercel.app/) ·
[GitHub](https://github.com/khanhlinhcode)

Professional contact details are available through the portfolio.
