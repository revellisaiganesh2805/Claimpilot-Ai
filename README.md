# 🛡️ ClaimPilot AI — Intelligent OPD Claims Adjudication Engine

[![FastAPI](https://img.shields.io/badge/FastAPI-0.111.0-009688.svg?logo=fastapi)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-15.0_App_Router-black.svg?logo=next.js)](https://nextjs.org)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB.svg?logo=python)](https://python.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg?logo=typescript)](https://www.typescriptlang.org)
[![Gemini](https://img.shields.io/badge/AI-Gemini_2.5_Flash-8E75B2.svg?logo=google)](https://ai.google.dev)
[![Tests](https://img.shields.io/badge/Tests-10%2F10_Passing-brightgreen.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Submission for the Plum AI Automation Engineer Intern Assignment**  
> Built by **Revelli Sai Ganesh** ([revelliganesh1@gmail.com](mailto:revelliganesh1@gmail.com))  
> Repository: [https://github.com/revellisaiganesh2805/Claimpilot-Ai](https://github.com/revellisaiganesh2805/Claimpilot-Ai)

---

## 📌 Executive Summary & Architecture Philosophy

In modern health insurance operations, Outpatient Department (OPD) claims adjudication is historically bottlenecked by manual human review: claims officers must cross-reference unstructured doctor prescriptions, diagnostic reports, and medical bills against dense policy clauses, financial sub-limits, waiting periods, and fraud rules.

**ClaimPilot AI** solves this with a **decoupled, dual-layer design**:
1. **AI Extraction Layer (Google Gemini 2.5 Flash)**: Ingests raw PDFs/images and extracts structured medical entities (doctor credentials, diagnosis, itemized bill items, pharmacy charges) into validated Pydantic schemas using multimodal structured outputs.
2. **Deterministic Rules Engine (Python 3.12)**: Evaluates extracted data across a 6-stage policy pipeline. Every rule evaluation produces verifiable evidence items. **The AI never decides claim approvals or rejections** — preventing hallucinations, ensuring regulatory compliance, and guaranteeing 100% deterministic, audit-ready decisions (`APPROVED`, `PARTIAL`, `REJECTED`, or `MANUAL_REVIEW`).

---

## 🚀 Live Demo & Deliverables

- **GitHub Repository**: [revellisaiganesh2805/Claimpilot-Ai](https://github.com/revellisaiganesh2805/Claimpilot-Ai)
- **Deployed Frontend (Vercel)**: [https://claimagent-ai-frontend.vercel.app/](https://claimagent-ai-frontend.vercel.app/)
- **Deployed Backend API (Render)**: [https://claimagent-ai.onrender.com](https://claimagent-ai.onrender.com)
- **Interactive API Documentation**: [https://claimagent-ai.onrender.com/docs](https://claimagent-ai.onrender.com/docs)
- **Source Code Archive (Google Drive)**: [Drive Link](https://drive.google.com/drive/folders/1S9HYYGdCu4tB1i4ARjAX4POdfjcg27lU?usp=sharing)
- **Demo Video Walkthrough**: [Drive Link](https://drive.google.com/drive/folders/1Ym6RPt53WBTcjxmfcHvLbZ3o5TFeL_Bd?usp=sharing)

---

## 📐 System Architecture

```mermaid
graph TD
    User([User / Claims Officer]) <--> |HTTP / JSON| NextUI[Next.js 15 Client-Side Portal]

    subgraph "FastAPI Backend Layer (/api/v1)"
        NextUI <--> |Upload PDF/Image| DocAPI[Documents API]
        NextUI <--> |Trigger Extraction| ExtAPI[Extraction API]
        NextUI <--> |Adjudicate Claim| AdjAPI[Adjudication API]
        NextUI <--> |Audit & History| ClaimAPI[Claims API]
        NextUI <--> |Officer Decision Queue| RevAPI[Manual Review API]
        NextUI <--> |Hot-Reload Policy| AdminAPI[Admin Policy API]
        NextUI <--> |Real-Time Metrics| AnalyticsAPI[Analytics API]

        ExtAPI --> |Base64 PDF / Image| Gemini[Google Gemini 2.5 Flash]
        Gemini -.-> |Structured JSON Output| ExtAPI

        AdjAPI --> Engine[6-Stage Deterministic Rules Engine]
    end

    subgraph "Deterministic Rules Engine"
        Engine --> R1[1. Eligibility Verification]
        Engine --> R2[2. Document & Doctor Validation]
        Engine --> R3[3. Coverage & Exclusions]
        Engine --> R4[4. Fraud Detection]
        Engine --> R5[5. Medical Necessity]
        Engine --> R6[6. Limits, Copay & Network Financials]
    end

    subgraph "Persistence & Config"
        Engine --> SQLite[(SQLite DB + SQLAlchemy ORM)]
        AdminAPI <--> PolicyJSON[policy_terms.json in-memory hot-reload]
    end
```

---

## 🧠 Decision Logic & Adjudication Pipeline

When a claim is adjudicated, it flows through 6 sequential steps. Hard policy non-compliances trigger immediate rejection; potential abuse flags route to manual review; compliant claims calculate financial limits and co-payments:

```mermaid
flowchart TD
    Start([Receive Claim Payload]) --> S1{Step 1: Eligibility Check}

    S1 -- Policy Inactive or Waiting Period Active --> R1([REJECTED: Eligibility Failure])
    S1 -- Eligible --> S2{Step 2: Document Verification}

    S2 -- Missing Prescription or Invalid Doctor Reg --> R2([REJECTED: Document / Doctor Invalid])
    S2 -- Valid Credentials --> S3{Step 3: Coverage & Exclusions}

    S3 -- Excluded Condition e.g. Weight Loss --> R3([REJECTED: Excluded Treatment])
    S3 -- MRI without Pre-Authorization --> R4([REJECTED: Pre-Auth Missing])
    S3 -- Cosmetic Line Item e.g. Teeth Whitening --> D1[Carve out cosmetic fee → PARTIAL]
    S3 -- Covered Treatment --> S4{Step 4: Fraud Detection}
    D1 --> S4

    S4 -- >= 3 Claims on Same Calendar Day --> M1([MANUAL_REVIEW: High Fraud Score])
    S4 -- Clean History --> S5{Step 5: Medical Necessity}

    S5 -- Validated --> S6{Step 6: Limits & Financials}

    S6 -- Exceeds Per-Claim Limit ₹5,000 --> R5([REJECTED: Limit Exceeded])
    S6 -- Cashless at Network Hospital --> F1[Apply 20% Network Discount → APPROVED]
    S6 -- Alternative Medicine Ayur --> F2[Waive Copay → APPROVED]
    S6 -- Standard Reimbursement --> F3[Apply 10% Consultation & Diagnostics Copay → APPROVED / PARTIAL]

    R1 --> Audit[Generate Traceable Evidence & Audit Trail]
    R2 --> Audit
    R3 --> Audit
    R4 --> Audit
    R5 --> Audit
    M1 --> Audit
    F1 --> Audit
    F2 --> Audit
    F3 --> Audit
```

---

## ✨ Key Features & Bonus Implementations

| Feature | Category | Description | Status |
|---|---|---|---|
| **Multimodal Document Extraction** | Core | Google Gemini 2.5 Flash extracts doctor name, registration number, diagnosis, itemized bill lines, and pharmacy items into Pydantic models. | ✅ Complete |
| **Deterministic Adjudication Engine** | Core | 6-stage rules engine producing exact mathematical approvals, deductions, and itemized evidence trails. | ✅ Complete |
| **Comprehensive Evidence Trail** | Core | Every evaluated rule produces a status (`passed` / `failed`) with specific statutory notes. | ✅ Complete |
| **AI Confidence Scoring** | **Bonus** | Dynamic confidence calculation (0.00 – 1.00) based on document completeness, OCR quality, and risk indicators. | ✅ Complete |
| **Fraud Detection & Heuristics** | **Bonus** | Automatically detects high-frequency claims on the same day (`>=3` claims) and flags anomalous claims for officer review. | ✅ Complete |
| **Appeals & Manual Review Workflow** | **Bonus** | Rejection appeals and fraud flags are routed into an officer queue with complete document inspection and override actions. | ✅ Complete |
| **Dynamic Admin Policy Dashboard** | **Bonus** | Claims officers can dynamically update co-pays, sub-limits, and exclusions in `policy_terms.json` with hot-reloading. | ✅ Complete |
| **AI Executive Analytics Dashboard** | **Bonus** | Real-time monitoring of approval distribution, average confidence scores, and top fraud frequency indicators. | ✅ Complete |
| **Downloadable Decision Letter (EOB)** | **Bonus** | Generates a clean, print-ready Explanation of Benefits (EOB) PDF with claim breakdown and next steps. | ✅ Complete |

---

## 🧪 Comprehensive Test Suite (10/10 Passing)

All 10 required edge cases are implemented in `test_cases.json` and validated via automated pytest suites:

| Case ID | Scenario Description | Claim Amount | Expected Decision | Approved Amount | Verified Status |
|---|---|:---:|:---:|:---:|:---:|
| **TC001** | Simple OPD consultation for viral fever | ₹1,500 | `APPROVED` | ₹1,350 *(10% copay applied)* | ✅ PASS |
| **TC002** | Dental consultation + cosmetic teeth whitening | ₹7,500 | `PARTIAL` | ₹2,700 *(Whitening excluded, copay applied)* | ✅ PASS |
| **TC003** | Claim exceeding ₹5,000 per-claim limit | ₹25,000 | `REJECTED` | ₹0 *(Exceeds per-claim cap)* | ✅ PASS |
| **TC004** | Consultation bill with no prescription | ₹800 | `REJECTED` | ₹0 *(Missing mandatory prescription)* | ✅ PASS |
| **TC005** | Pre-existing hypertension within 30-day waiting period | ₹3,200 | `REJECTED` | ₹0 *(Waiting period active)* | ✅ PASS |
| **TC006** | Alternative medicine (Ayurvedic consultation) | ₹2,200 | `APPROVED` | ₹2,200 *(AYUSH covered, 0% copay)* | ✅ PASS |
| **TC007** | MRI Brain Scan without mandatory pre-authorization | ₹12,000 | `REJECTED` | ₹0 *(Pre-authorization required for >₹10k)* | ✅ PASS |
| **TC008** | Patient submitting 4th claim on the same day | ₹1,800 | `MANUAL_REVIEW` | ₹0 *(Routed to officer review)* | ✅ PASS |
| **TC009** | Excluded weight loss & bariatric therapy | ₹8,000 | `REJECTED` | ₹0 *(Excluded under policy terms)* | ✅ PASS |
| **TC010** | Cashless claim at network hospital (Apollo) | ₹1,350 | `APPROVED` | ₹1,080 *(20% network discount applied)* | ✅ PASS |

To run the automated test suite locally:
```bash
pytest backend/tests/test_adjudication.py -v
```

---

## 📂 Project Structure

```text
Claimpilot-Ai/
├── backend/
│   ├── alembic/                 # Database migrations (Alembic)
│   ├── app/
│   │   ├── api/                 # REST API Routers
│   │   │   ├── adjudication.py  # Claim evaluation endpoint
│   │   │   ├── admin.py         # Dynamic policy editor
│   │   │   ├── analytics.py     # Aggregated AI & claims metrics
│   │   │   ├── claims.py        # Claim retrieval & audit logs
│   │   │   ├── documents.py     # File uploads & storage
│   │   │   ├── extraction.py    # Gemini 2.5 Flash OCR endpoint
│   │   │   └── review.py        # Manual review queue & overrides
│   │   ├── core/
│   │   │   └── policy.py        # In-memory policy loader & hot-reloader
│   │   ├── db/
│   │   │   ├── database.py      # SQLAlchemy engine & session factory
│   │   │   └── models.py        # Claim, Document, AuditLog ORM models
│   │   ├── schemas/             # Pydantic v2 validation contracts
│   │   ├── services/            # Core business & adjudication logic
│   │   │   ├── coverage.py      # Exclusion & pre-auth checks
│   │   │   ├── document.py      # Doctor registration regex validation
│   │   │   ├── eligibility.py   # Policy tenure & waiting period checks
│   │   │   ├── engine.py        # 6-step deterministic orchestrator
│   │   │   ├── extraction.py    # Google Gemini 2.5 Flash structured client
│   │   │   ├── fraud.py         # Multi-claim velocity detector
│   │   │   ├── limits.py        # Copay, cashless & sub-limit calculator
│   │   │   └── necessity.py     # Medical necessity validation
│   │   └── main.py              # FastAPI server entrypoint
│   ├── tests/                   # Pytest suite & integration runners
│   ├── policy_terms.json        # Configurable insurance policy definition
│   └── requirements.txt         # Backend Python dependencies
├── frontend/
│   ├── app/
│   │   ├── admin/page.tsx       # Live Policy Terms JSON Editor
│   │   ├── analytics/page.tsx   # Real-time metrics dashboard
│   │   ├── claim/[id]/page.tsx  # Decision detail, audit logs & EOB print
│   │   ├── claims/page.tsx      # All claims history
│   │   ├── manual-review/       # Officer review queue & approval actions
│   │   ├── upload/page.tsx      # Document upload & instant extraction
│   │   └── page.tsx             # Overview landing page
│   ├── components/              # Reusable UI widgets (ConfidenceGauge, EvidenceTable, etc.)
│   ├── lib/                     # API client, TypeScript models & mock data
│   └── package.json             # Next.js 15 dependencies
├── sample_documents/            # Synthetic PDF medical prescriptions & bills
├── DOCUMENTATION.md             # Complete in-depth technical documentation
├── SUBMISSION_README.md         # Submission overview & architecture diagrams
├── test_cases.json              # 10 canonical test cases with expected outputs
└── README.md                    # Primary repository guide
```

---

## 🛠️ Local Development & Setup Guide

### Prerequisites
- Python 3.12+
- Node.js 18+ and npm
- Google Gemini API Key ([Get one here](https://aistudio.google.com/))

### 1. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
# Create a .env file with your GEMINI_API_KEY
echo "GEMINI_API_KEY=your_actual_gemini_api_key_here" > .env

# Run database migrations
alembic upgrade head

# Start FastAPI server
uvicorn app.main:app --reload --port 8000
```
API server will be running at `http://localhost:8000`. Swagger documentation available at `http://localhost:8000/docs`.

### 2. Frontend Setup
```bash
# In a new terminal, navigate to frontend directory
cd frontend

# Install npm dependencies
npm install

# Start Next.js development server
npm run dev
```
Web portal will be accessible at `http://localhost:3000`.

---

## ⚖️ Key Assumptions & Production Roadmap

1. **Deterministic Separation**: AI is strictly bounded to data extraction. Adjudication decisions are 100% deterministic to eliminate liability, regulatory risk, and unpredictable LLM outputs.
2. **State Medical Council Validation**: Doctor registration numbers are verified via regex matching Indian state medical council patterns (e.g., `KA/45678/2015` or `AYUR/KL/2345/2019`).
3. **Storage Tiering**: Local SQLite and filesystem storage are utilized for simplicity and zero-configuration testing. In production, this can seamlessly transition to AWS S3 / Cloudflare R2 for document storage and PostgreSQL / Amazon Aurora for claims records.
4. **Clinical Coding Integration**: Future production iterations can integrate SNOMED-CT / ICD-10 to CPT cross-walk validation to automate clinical necessity verification.

---

## 👨‍💻 Candidate Attribution & License

- **Developer:** Revelli Sai Ganesh
- **Email:** [revelliganesh1@gmail.com](mailto:revelliganesh1@gmail.com)
- **GitHub:** [@revellisaiganesh2805](https://github.com/revellisaiganesh2805)
- **License:** [MIT License](LICENSE)
