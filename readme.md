# SevaVoice (सेवाव्हाइस)

> **Voice-First Financial Assistance Platform for Indian Smallholder Farmers**

[![Live Demo](https://img.shields.io/badge/demo-seva--voice.vercel.app-153f32?style=for-the-badge&logo=vercel)](https://seva-voice.vercel.app/)
[![One-Page Pitch](https://img.shields.io/badge/pitch-one--page_PDF-15803d?style=for-the-badge)](PITCH.pdf)
[![Frontend](https://img.shields.io/badge/frontend-React_19_•_Vite_8_•_Tailwind_v4-61DAFB?style=for-the-badge&logo=react)](frontend/)
[![Backend](https://img.shields.io/badge/backend-Node.js_20+_•_Express_5-339933?style=for-the-badge&logo=nodedotjs)](backend/)
[![Database](https://img.shields.io/badge/database-MongoDB_Atlas_•_Mongoose_9-47A248?style=for-the-badge&logo=mongodb)](backend/src/models/)
[![Voice AI](https://img.shields.io/badge/speech_AI-Gnani_AI_Timbre_&_Prisma-FF6F00?style=for-the-badge)](backend/src/services/voiceService.js)
[![LLM Extraction](https://img.shields.io/badge/LLM-Gemini_1.5_Flash_•_NLP_Fallback-4285F4?style=for-the-badge&logo=google)](backend/src/services/requestExtractor.js)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg?style=for-the-badge)](backend/package.json)


**Live Demo:** [https://seva-voice.vercel.app/](https://seva-voice.vercel.app/)  
**One-Page Solution Pitch:** [PITCH.pdf](PITCH.pdf) 

Frontend deployed on **Vercel**, Backend API on **Render**, and Database hosted on **MongoDB Atlas**.

---

> [!IMPORTANT]
> **MVP Note:** SevaVoice is currently deployed as a demonstration MVP. The platform uses **synthetic identity documents** and **simulated payment gateway transactions**. No real government identity documents (Aadhaar cards, 7/12 land records) are collected, and no real monetary transactions are processed.

---

## Table of Contents

- [Problem Statement & Why Voice-First](#problem-statement--why-voice-first)
- [Key Features by Role](#key-features-by-role)
  - [Farmer](#farmer)
  - [Verifier](#verifier)
  - [Donor](#donor)
  - [Admin](#admin)
- [How It Works (End-to-End Workflow)](#how-it-works-end-to-end-workflow)
- [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
- [AI & Voice Pipeline](#ai--voice-pipeline)
- [Tech Stack](#tech-stack)
- [Architecture & Folder Structure](#architecture--folder-structure)
- [Data Models & Real Schemas](#data-models--real-schemas)
- [API Overview](#api-overview)
- [Getting Started Locally](#getting-started-locally)
- [Environment Variables](#environment-variables)
- [Deployment Guide](#deployment-guide)
- [Security & Privacy](#security--privacy)
- [Try It Live (Demo Accounts & Walkthrough)](#try-it-live)
- [Screenshots](#screenshots)
- [Known Limitations & Future Scope](#known-limitations--future-scope)
- [License & Credits](#license--credits)

---

## Problem Statement & Why Voice-First

Smallholder farmers across rural India face severe barriers when seeking community financial assistance during crop failures, droughts, unseasonal rainfall, or critical sowing windows:

1. **The Digital Form Divide:** Most digital assistance portals rely heavily on multi-page textual web forms in English or formal script. Farmers who are comfortable speaking in their regional dialects find complex web forms intimidating or inaccessible.
2. **Language Exclusion:** India has hundreds of regional dialects. Important agricultural schemes often fail to bridge the language gap for native Marathi or Hindi speakers.
3. **Trust & Fraud Risks:** Open crowdsourcing platforms without rigorous identity verification expose donors to fraud, while legitimate farmers struggle to prove their real agricultural distress.

### Why Voice-First?

SevaVoice removes form friction by letting farmers **speak naturally in their preferred language** (Marathi, Hindi, or English):
- **Conversational Capture:** Instead of navigating dropdowns and typing text, farmers describe their need verbally (e.g., *"We need ₹15,000 for sugarcane seeds due to rain damage"*).
- **Intelligent Information Extraction:** The AI extracts structured fields (category, rupee amount, crop, and purpose) and asks conversational follow-up questions for any missing details.
- **Voice Read-Back Confirmation:** Spoken answers are read back aloud to ensure the recognized information matches the farmer's intent before submission.
- **Human-in-the-Loop Integrity:** The AI **never** makes eligibility decisions. Human verifiers inspect identity and agricultural ownership documents before any request is published to donors.

---

## Key Features by Role

### Farmer
- **Multilingual Voice-Assisted Registration:** Step-by-step guided registration in Marathi (`mr`), Hindi (`hi`), or English (`en`).
- **Voice Read-Back & Spoken Confirmation:** The platform reads back recognized answers (e.g., phone digits, acreage, village) and listens for spoken "Yes" / "No" confirmation.
- **Document Upload:** Uploads required identity (Aadhaar card) and land ownership proof (7/12 extract / land certificate), plus up to 5 optional supporting files (PDF, JPG, PNG up to 8 MB with magic byte validation).
- **Account Verification Gating:** Assistance requests are strictly gated until a human verifier reviews and verifies the farmer's profile and documents.
- **Voice-First Assistance Requests:** Record speech or use typed fallback; automated extraction of category (`seeds`, `fertilizer`, `equipment`, `irrigation`, `livestock`, `medical`, `other`), requested rupee amount, purpose, and urgency.
- **Follow-Up Questions:** Prompts the farmer aloud in their preferred language if crucial details (such as amount or purpose) are missing from their spoken statement.
- **Pre-Submission Review & Edit Screen:** Farmers review all extracted details on a clean screen, edit any field manually, and explicitly confirm before submission.
- **Farmer Workspace:**
  - Real-time status tracking (`pending`, `under_review`, `verified`, `additional_information_required`, `rejected`).
  - Document status inspection with verifier remarks and rejection reasons.
  - One-click document re-upload for rejected files without re-registering.
  - Resubmit rejected assistance requests with revised details.
  - Profile settings management (updating identity or land records automatically flags the account for re-verification).

### Verifier
- **Role-Gated Workspace:** Accessible exclusively to verified staff with role `verifier` or `admin`.
- **Real-Time Statistical Summary:** Dashboard counts for pending reviews, under review, information requested, verified farmers, and rejected applications.
- **Section A — Farmer Document Review Queue:**
  - Filter queue by status (`pending`, `under_review`, `additional_information_required`, `verified`, `rejected`) and search by name, phone, or village.
  - Secure file streaming (`GET /api/verifier/documents/:id/file`) with `nosniff` headers and path-traversal prevention. Raw storage paths and URLs remain hidden.
  - Granular document review: Approve, reject, or request replacement with mandatory remarks.
  - **Strict Mandatory Verification Rule:** The backend rejects approving any farmer unless **both** the Aadhaar card and Land Certificate have been individually inspected and verified.
- **Section B — Assistance Request Approval Queue:**
  - Review farmer assistance requests with status filters and search.
  - **Strict Publication Gate:** The backend blocks approving any request for public donor listing unless the applicant farmer's identity and documents are already verified.
  - View applicant's historical assistance requests, past funding amounts, and registration dates.
- **Full Audit Trail:** All verifier actions (approvals, rejections, remarks) are logged with before/after state snapshots.

### Donor
- **Public Impact Metrics:** Live statistics displaying total registered donors, verified farmers, approved assistance requests, farmers assisted, and total funds raised.
- **Browse Verified Requests:** Search and filter active campaigns by category, state, and district, with sorting by newest, oldest, or funding amount.
- **Transparent Request Details:** View farmer crop type, land size, verified badge, goal amount, amount funded, and remaining balance. Only requests from verified farmers with status `approved` are visible.
- **Direct Contributions:**
  - Preset contribution pills (₹500, ₹1,000, ₹2,500, ₹5,000, ₹10,000) or custom rupee amounts.
  - Option to contribute anonymously or include donor name, email, phone, and words of encouragement.
- **Razorpay Integration:** Integrates with the official Razorpay Checkout SDK and includes a built-in interactive simulated gateway (supporting UPI, Cards, Net Banking) for demo environments.
- **Automatic Status Transition:** When donations equal or exceed the goal amount, the backend automatically transitions the request status from `approved` to `funded`.
- **Donor History Workspace:** Authenticated donors track their contributions, download receipts, and view beneficiary farmer profiles.

### Admin
- **System Metrics & Governance:** High-level platform KPIs covering total users by role, verified vs. pending farmers, request pipeline breakdown, and total donation volume.
- **Global User Directory:** Search and filter accounts across all roles (`farmer`, `donor`, `verifier`, `admin`) and statuses (`active`, `inactive`).
- **User Detail Inspection:** View full user profile, linked identity documents, submitted assistance requests, donation transactions, and audit events.
- **Account Status Management:** Activate or deactivate user accounts (with safeguard preventing an administrator from deactivating their own account).
- **Role Reassignment:** Update user roles (with safeguard preventing an administrator from revoking their own admin privileges).
- **Assistance Request Oversight:** View all requests across the system and override request statuses with audit notes.
- **Donation Ledger:** Complete payment ledger with Razorpay order IDs, payment IDs, amounts, timestamps, and donor privacy flags.
- **System Audit Trail:** Immutable log trail tracking actors, target entities, actions, before/after states, and notes.

---

## How It Works (End-to-End Workflow)

```mermaid
flowchart TD
    subgraph FarmerFlow["1. Farmer Onboarding & Request Submission"]
        A["Farmer Registers (Voice Guidance / Form)"] --> B["Uploads Aadhaar & Land Ownership Proof"]
        B --> C["Account Status: Pending Verification"]
        C -. Gated .- D{"Account Verified?"}
        D -- No --> E["Cannot Submit Request (Gated)"]
        D -- Yes --> F["Speaks Request in Marathi / Hindi / English"]
        F --> G["Speech-to-Text (Gnani AI Prisma)"]
        G --> H["LLM / Heuristic Extraction (Gemini / NLP)"]
        H --> I{"Missing Fields?"}
        I -- Yes --> J["Spoken Follow-Up Question Asked"]
        J --> F
        I -- No --> K["Farmer Reviews & Edits on Screen"]
        K --> L["Farmer Confirms & Submits Request"]
    end

    subgraph VerifierFlow["2. Human Verification (Human-in-the-Loop)"]
        C --> M["Verifier Reviews Identity Documents"]
        M --> N{"Aadhaar & Land Proof Valid?"}
        N -- No --> O["Reject or Request Replacement"]
        O --> B
        N -- Yes --> P["Mark Farmer Account: Verified"]
        P --> D
        L --> Q["Verifier Reviews Assistance Request"]
        Q --> R{"Farmer Verified & Need Valid?"}
        R -- No --> S["Request Rejected / Additional Info Required"]
        R -- Yes --> T["Request Approved & Published to Donors"]
    end

    subgraph DonorFlow["3. Community Funding & Completion"]
        T --> U["Donors Browse Approved Requests"]
        U --> V["Donor Contributes via Razorpay / Simulation"]
        V --> W["Payment Signature Verified Server-Side"]
        W --> X["AssistanceRequest.amountFunded Incremented"]
        X --> Y{"amountFunded >= amountRequested?"}
        Y -- No --> U
        Y -- Yes --> Z["Request Automatically Marked: FUNDED"]
    end

    style FarmerFlow fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px
    style VerifierFlow fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px
    style DonorFlow fill:#fefce8,stroke:#ca8a04,stroke-width:1.5px
```

---

## Role-Based Access Control (RBAC)

SevaVoice uses a **single unified login page** (`/login`) for all user roles. Users sign in using their 10-digit Indian mobile number and password. Upon successful authentication, a JSON Web Token (JWT) is issued containing the user's ID and role, and the frontend automatically directs the user to their designated workspace (`/farmer`, `/verifier`, `/donor`, or `/admin`).

| Role | Access Scope | Gating & Privacy Rules |
|---|---|---|
| **Farmer** (`farmer`) | `/farmer` workspace (dashboard, requests, documents, profile, new request) | Strictly blocked from submitting requests until `farmerVerificationStatus === 'verified'`. Cannot view raw file URLs or storage keys. |
| **Verifier** (`verifier`) | `/verifier` workspace (document queues, request review, farmer profile audit) | Can view and stream private documents. Cannot approve requests from unverified farmers. Cannot access admin governance settings. |
| **Donor** (`donor`) | `/donor` workspace, public browsing (`/`), request details, donation checkout | Can only view requests that are `approved` from verified farmers. Unverified farmer requests are never disclosed. |
| **Admin** (`admin`) | `/admin` control center, verifier workspace, system oversight | Full platform governance, user activation/deactivation, role reassignment, request status override, immutable audit logs. |

### Document Security Architecture

1. **Storage Isolation:** Uploaded documents are stored outside the public web root in a private directory (`backend/private-uploads/` with `0700` directory and `0600` file permissions) or within private Cloudinary storage.
2. **Restricted Streaming:** Only authorized verifiers and administrators can stream document files via `GET /api/verifier/documents/:id/file`.
3. **Information Hiding:** The farmer documents endpoint (`GET /api/farmer/documents`) strictly strips storage keys and remote URLs, returning only sanitized metadata (`id`, `type`, `mimeType`, `size`, `verificationStatus`, `rejectionReason`).
4. **Donor Confidentiality:** Neither donors nor unauthenticated public visitors can ever view or access farmer identity documents.

---

## AI & Voice Pipeline

```mermaid
flowchart LR
    SpokenAudio["Farmer Audio (WAV)"] --> STT["Gnani AI Prisma STT (/stt/v3)"]
    STT --> Transcript["Transcribed Text"]
    Transcript --> Extractor["Request Extractor Service"]
    subgraph ExtractionCore["Extraction Engine"]
        Extractor --> LLM["Google Gemini 1.5 Flash"]
        Extractor -. Fallback .-> Heuristic["Multilingual Heuristic Engine (Devanagari Numerals, Keywords)"]
    end
    ExtractionCore --> Output["Structured Fields: Category, Amount, Purpose, Urgency"]
    Output --> FollowUp{"Missing Fields?"}
    FollowUp -- Yes --> TTS["Gnani AI Timbre TTS (v2.5)"]
    TTS --> VoicePrompt["Spoken Guidance in Farmer's Language"]
```

### 1. Speech-to-Text (STT)
- **Primary Engine:** Gnani AI Prisma STT API (`https://api.vachana.ai/stt/v3`).
- **Fallback Engine:** Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) runs in parallel in supported browsers to prevent interruptions if network conditions degrade or API limits are reached.
- **Audio Constraints:** 16 kHz mono WAV recordings; maximum upload limit of 5 MB.

### 2. Text-to-Speech (TTS)
- **Primary Engine:** Gnani AI Timbre v2.5 (`https://api.vachana.ai/api/v1/tts/inference`).
- **Voices Configured:**
  - Marathi (`mr` / `mr-IN`): **Ishaan**
  - Hindi (`hi` / `hi-IN`): **Nalini**
  - English (`en` / `en-IN`): **Kaveri**
- **Two-Tier Caching:**
  - In-memory LRU cache (up to 200 items) for instantaneous voice guidance.
  - Persistent on-disk audio cache (`backend/.cache/tts/`).
  - In-flight request deduplication and exponential backoff retry on HTTP 429 rate limits.
- **Fallback Engine:** Browser `window.speechSynthesis` (`SpeechSynthesisUtterance`) provides client-side speech synthesis if the backend voice service is unreachable.
- **Voice Guidance Toggle:** Spoken voice prompts are **enabled by default** and can be toggled on/off at any time via the top navigation bar. The preference is persisted in browser storage.

### 3. Conversational Field Extraction
- **LLM Extraction:** When `GEMINI_API_KEY` is configured, statements are sent to Google Gemini 1.5 Flash (`generativelanguage.googleapis.com`) with strict JSON schema instructions.
- **Heuristic NLP Fallback:** If no LLM key is configured (or if the API is unreachable), the service falls back to a deterministic heuristic parser that handles:
  - Devanagari numerals (`०`, `१`, `२`, `३`, `४`, `५`, `६`, `७`, `८`, `९`) and Western digits.
  - Spoken Hindi and Marathi number phrases (e.g., *दहा हजार*, *बीस हजार*, *पन्नास हजार*, *एक लाख*).
  - Multilingual agricultural keyword dictionaries covering English, Hindi, and Marathi terms.
  - Urgency keyword detection (*तत्काल*, *तातडीने*, *emergency*, *urgent*).

### What AI Does and Does NOT Do
- **AI ONLY Assists:** The AI transcribes speech, synthesizes speech, organizes unstructured statements into draft fields, and asks follow-up questions.
- **AI NEVER Decides:** The AI **never** verifies identity, **never** evaluates agricultural distress, and **never** makes approval or funding decisions. All verifications and approvals are strictly conducted by human verifiers.

---

## Tech Stack

Derived directly from `frontend/package.json` and `backend/package.json`:

### Frontend
- **Framework & Build:** [React 19](https://react.dev/) (`19.2.8`), [Vite 8](https://vitejs.dev/) (`8.3.4`)
- **Language:** Plain JavaScript / JSX (ECMAScript Modules, no TypeScript compile step)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) (`@tailwindcss/vite` & `tailwindcss 4.3.3`)
- **Icons:** [Lucide React](https://lucide.dev/) (`1.61.0`)
- **Themes:** Light and Dark mode with System preference detection (`ThemeContext.jsx`)
- **Responsiveness:** Mobile-first layout with desktop tables, collapsible mobile card views, and touch targets exceeding 44px
- **Testing:** Node.js native test runner (`node --test`) and [Playwright](https://playwright.dev/) (`1.64.1`)

### Backend
- **Runtime:** [Node.js](https://nodejs.org/) (>= 20) with ES Modules (`"type": "module"`)
- **Server Framework:** [Express 5](https://expressjs.com/) (`5.3.0`)
- **Database & ODM:** [MongoDB Atlas](https://www.mongodb.com/atlas) with [Mongoose 9](https://mongoosejs.com/) (`9.11.2`)
- **Authentication & Security:** [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken) (`9.0.3`), [bcryptjs](https://github.com/dcodeIO/bcrypt.js) (`3.0.3`), [cors](https://github.com/expressjs/cors) (`2.8.6`), [express-rate-limit](https://github.com/express-rate-limit/express-rate-limit) (`8.7.1`)
- **Input Validation:** [Zod](https://zod.dev/) (`4.6.7`)
- **File Handling:** [Multer](https://github.com/expressjs/multer) (`2.4.0`) with disk/memory storage, MIME validation, and magic byte file header checks
- **Cloud Storage:** [Cloudinary](https://cloudinary.com/) (`2.11.0`) optional cloud backup with local private fallback
- **Payments:** [Razorpay Node SDK](https://razorpay.com/docs/api/) (`2.9.8`) with HMAC-SHA256 signature verification and built-in simulation fallback
- **Speech & LLM APIs:** Gnani AI Vachana APIs (Prisma STT + Timbre TTS) and Google Gemini 1.5 Flash

---

## Architecture & Folder Structure

```
SevaVoice/
├── backend/                        # Node.js + Express backend service
│   ├── private-uploads/            # Isolated local document storage (mode 0700)
│   ├── scripts/
│   │   ├── seed.js                 # Database seed script for demo accounts
│   │   └── seedVerifierDonorData.js# Seed script for sample requests & verifier queue
│   ├── src/
│   │   ├── app.js                  # Express app setup, CORS, and route mounting
│   │   ├── server.js               # Database connection and HTTP server bootstrap
│   │   ├── config/
│   │   │   ├── db.js               # MongoDB Atlas connection handler
│   │   │   └── env.js              # Zod environment variable parsing and validation
│   │   ├── middleware/
│   │   │   └── authenticateToken.js# JWT Bearer token authentication middleware
│   │   ├── models/
│   │   │   ├── AssistanceRequest.js# Assistance request schema and indexes
│   │   │   ├── AuditLog.js         # System audit trail schema
│   │   │   ├── Document.js         # Uploaded document metadata and review status
│   │   │   ├── Donation.js         # Donation records and Razorpay payment tracking
│   │   │   ├── User.js             # User accounts across all roles (Farmer, Donor, Verifier, Admin)
│   │   │   ├── FarmerProfile.js    # Auxiliary farmer profile schema
│   │   │   ├── FarmerRegistration.js# Voice-only registration schema
│   │   │   └── index.js            # Central model export
│   │   ├── routes/
│   │   │   ├── adminRoutes.js      # System stats, user management, audit logs
│   │   │   ├── authRoutes.js       # Donor registration, phone login, /me endpoint
│   │   │   ├── donorRoutes.js      # Impact stats, approved requests, donations, orders
│   │   │   ├── farmerRoutes.js     # Multipart farmer registration and document intake
│   │   │   ├── farmerWorkspaceRoutes.js# Gated farmer dashboard, draft, request submission
│   │   │   ├── verifierRoutes.js   # Verifier stats, document reviews, request approval
│   │   │   └── voiceRoutes.js      # Gnani AI STT and TTS proxy endpoints
│   │   ├── services/
│   │   │   ├── cloudinaryService.js# Cloud document upload and deletion service
│   │   │   ├── paymentService.js   # Razorpay order generation and HMAC verification
│   │   │   ├── requestExtractor.js # Gemini LLM + Heuristic NLP extraction service
│   │   │   └── voiceService.js     # Gnani AI STT/TTS service with disk/memory caching
│   │   └── utils/
│   │       └── constants.js        # Roles, categories, statuses, and supported languages
│   ├── .env.example                # Backend environment variables template
│   └── package.json                # Backend dependencies and scripts
│
├── frontend/                       # React 19 + Vite frontend application
│   ├── public/                     # Static assets (favicons, icons)
│   ├── src/
│   │   ├── App.jsx                 # Client-side router, shell, navigation bar, and footer
│   │   ├── App.css                 # Global styling overrides
│   │   ├── index.css               # Tailwind CSS imports and color token definitions
│   │   ├── main.jsx                # Application root entry point
│   │   ├── components/
│   │   │   ├── FarmerWelcomeModal.jsx# Multilingual voice-first welcome modal
│   │   │   ├── Footer.jsx          # Global site footer
│   │   │   ├── RouteLink.jsx       # Custom navigation component for client routing
│   │   │   ├── ThemeToggle.jsx     # Light / Dark / System theme switch button
│   │   │   └── ui/                 # Reusable UI primitives (Alert, Button, Card, Modal, etc.)
│   │   ├── context/
│   │   │   └── ThemeContext.jsx    # Theme state provider (light, dark, system)
│   │   ├── lib/
│   │   │   ├── apiConfig.js        # API URL configuration and auth header helper
│   │   │   ├── farmerRegistrationSteps.js# Registration steps, question definitions, validations
│   │   │   ├── voiceApi.js         # Voice client: STT, TTS, playback queue, browser synthesis
│   │   │   └── voiceRecorder.js    # Browser MediaRecorder audio capture wrapper
│   │   └── pages/
│   │       ├── about/              # About us page
│   │       ├── admin/              # Admin workspace (metrics, user directory, audit)
│   │       ├── contact/            # Contact information page
│   │       ├── donor/              # Donor workspace, browsing, Razorpay contribution modal
│   │       ├── farmer/             # Farmer dashboard, voice request flow, documents, profile
│   │       ├── home/               # Public landing page with features and how-it-works
│   │       ├── login/              # Unified mobile number + password login page
│   │       ├── register/           # Registration chooser, donor registration, voice farmer registration
│   │       └── verifier/           # Verifier dashboard, document inspection, request approval
│   ├── .env.example                # Frontend environment variables template
│   ├── package.json                # Frontend dependencies and scripts
│   ├── vercel.json                 # Vercel deployment and client-side routing config
│   └── vite.config.js              # Vite configuration with Tailwind CSS plugin
│
├── docs/
│   └── screenshots/                # Placeholder folder for architecture and UI captures
│       └── .gitkeep
├── render.yaml                     # Render deployment blueprint for backend web service
├── .gitignore                      # Git ignore patterns
└── README.md                       # Root documentation (this file)
```

---

## Data Models & Real Schemas

The application defines Mongoose schemas under `backend/src/models/`:

### 1. User (`User.js`)
All accounts share the `User` collection, differentiated by `role`:
- **Core Fields:** `name`, `phone` (unique), `email` (sparse), `passwordHash` (hidden by default), `role` (`'farmer' | 'verifier' | 'donor' | 'admin'`), `preferredLanguage` (`'en' | 'hi' | 'mr'`), `isActive` (boolean).
- **Farmer Profile Fields:** `village`, `district`, `state`, `landSizeAcres` (0–10,000), `cropType`, `farmerRegistrationKey` (UUID, hidden).
- **Verification Fields:**
  - `verificationStatus`: enum (`'pending' | 'verified' | 'rejected'`)
  - `farmerVerificationStatus`: enum (`'pending' | 'under_review' | 'additional_information_required' | 'verified' | 'rejected'`)
  - `verificationAssignedTo`: ObjectId ref `User`
  - `verificationSubmittedAt`, `verifiedAt`, `verificationRemarks`
  - `documents`: array of ObjectId refs to `Document`

### 2. Document (`Document.js`)
Stores metadata for uploaded farmer proof files:
- `ownerId`: ObjectId ref `User`
- `type`: enum (`'identity' | 'aadhaar' | 'land_record' | 'land_certificate' | 'supporting' | 'bank_passbook' | 'other'`)
- `storageKey`: sanitized unique filename
- `mimeType`: MIME string (`application/pdf`, `image/jpeg`, `image/png`)
- `size`: file size in bytes (max 8 MB)
- `url`: optional Cloudinary remote URL
- `publicId`: optional Cloudinary asset ID
- `storageProvider`: `'local' | 'cloudinary'`
- `verificationStatus`: enum (`'pending' | 'verified' | 'rejected' | 'needs_replacement'`)
- `verifiedBy`: ObjectId ref `User`, `verifiedAt`: Date
- `rejectionReason`: text description if rejected
- `replacedBy`: ObjectId ref `Document` (linked when re-uploaded)

### 3. Assistance Request (`AssistanceRequest.js`)
Represents financial assistance appeals created by verified farmers:
- `farmerId`: ObjectId ref `User`
- `title`, `purpose`, `reason`, `intendedUse`: descriptive text
- `category`: enum (`'seeds' | 'fertilizer' | 'equipment' | 'irrigation' | 'livestock' | 'medical' | 'other'`)
- `amountRequested`: number (>= ₹1)
- `amountFunded`: number (default: 0)
- `status`: enum (`'draft' | 'submitted' | 'under_review' | 'additional_info_required' | 'approved' | 'rejected' | 'funded' | 'closed'`)
- `language`: `'en' | 'hi' | 'mr'`
- `transcript`: raw spoken text transcript
- `extractedFields`: mixed object containing urgency and extracted metadata
- `reviewedBy`: ObjectId ref `User`, `reviewedAt`: Date, `reviewNotes`: text, `rejectionReason`: text

### 4. Donation (`Donation.js`)
Tracks donor contributions towards assistance requests:
- `donorId`: ObjectId ref `User` (optional for anonymous/guest donations)
- `requestId`: ObjectId ref `AssistanceRequest`
- `amount`: number in Rupees (min ₹1)
- `currency`: default `'INR'`
- `status`: enum (`'created' | 'pending' | 'completed' | 'failed' | 'simulated'`)
- `razorpayOrderId`: string
- `razorpayPaymentId`: string
- `razorpaySignature`: string
- `notes`: words of encouragement
- `isAnonymous`: boolean
- `donorName`, `donorEmail`, `donorPhone`: optional contact details

### 5. Audit Log (`AuditLog.js`)
Maintains an immutable audit trail of administrative and verification actions:
- `actorId`: ObjectId ref `User`
- `action`: string (e.g., `REVIEW_DOCUMENT`, `FARMER_VERIFICATION_APPROVE`, `REQUEST_REVIEW_APPROVE`, `USER_ROLE_CHANGED`, `DONATION_RECEIVED`)
- `targetType`: string (`User`, `Document`, `AssistanceRequest`)
- `targetId`: ObjectId of target record
- `before`: snapshot object of state prior to mutation
- `after`: snapshot object of state following mutation
- `note`: optional explanation or reason
- `createdAt`: timestamp

---

## API Overview

Derived directly from backend route definitions:

### Auth Endpoints (`/api/auth`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/register/donor` | Public (Rate-limited) | Register a new donor account and return auth token. |
| `POST` | `/api/auth/login` | Public | Sign in using 10-digit mobile number and password for any role. |
| `GET` | `/api/auth/me` | Bearer Token | Fetch authenticated user profile details. |

### Farmer Intake Endpoints (`/api/farmers`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `POST` | `/api/farmers/register` | Public (Rate-limited) | Multipart registration uploading Aadhaar, Land Certificate, and profile details. |

### Farmer Workspace Endpoints (`/api/farmer`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `GET` | `/api/farmer/dashboard` | Farmer | Get verification status, document summary, and active drafts. |
| `GET` | `/api/farmer/requests` | Farmer | List all assistance requests submitted by this farmer. |
| `GET` | `/api/farmer/requests/:id` | Farmer | Get detailed status for an individual request. |
| `POST` | `/api/farmer/requests/draft` | Farmer | Autosave in-progress voice request fields. |
| `POST` | `/api/farmer/requests` | Farmer (Gated: Verified) | Submit an assistance request for human verifier review. |
| `PUT` | `/api/farmer/requests/:id/resubmit` | Farmer | Resubmit a previously rejected request with corrections. |
| `GET` | `/api/farmer/documents` | Farmer | List farmer's documents with verification statuses (no raw URLs). |
| `POST` | `/api/farmer/documents/:id/reupload` | Farmer | Re-upload a rejected document without re-registering. |
| `GET` | `/api/farmer/profile` | Farmer | Fetch current farmer profile information. |
| `PUT` | `/api/farmer/profile` | Farmer | Update profile (re-queues verification if identity/land changes). |
| `POST` | `/api/farmer/extract` | Farmer | Extract structured assistance fields from transcript via LLM/NLP. |

### Voice Pipeline Endpoints (`/api/voice`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `POST` | `/api/voice/stt` | Public (Rate-limited) | Transcribe audio file using Gnani AI Prisma STT. |
| `POST` | `/api/voice/tts` | Public (Rate-limited) | Synthesize speech WAV using Gnani AI Timbre v2.5. |

### Verifier Endpoints (`/api/verifier`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `GET` | `/api/verifier/stats` | Verifier / Admin | Aggregate verification and request review statistics. |
| `GET` | `/api/verifier/farmers` | Verifier / Admin | List farmer verification queue with search, filter, and pagination. |
| `GET` | `/api/verifier/farmers/:id` | Verifier / Admin | Get farmer profile and documents for identity review. |
| `GET` | `/api/verifier/documents/:id/file` | Verifier / Admin | Stream private document file securely (authorized access only). |
| `PATCH` | `/api/verifier/documents/:id/review` | Verifier / Admin | Approve, reject, or request replacement for an individual document. |
| `PATCH` | `/api/verifier/farmers/:id/verify` | Verifier / Admin | Set farmer verification status (requires both Aadhaar and Land approved). |
| `GET` | `/api/verifier/requests` | Verifier / Admin | List assistance requests queue with publication eligibility indicator. |
| `GET` | `/api/verifier/requests/:id` | Verifier / Admin | Get request details, farmer info, and applicant's history. |
| `PATCH` | `/api/verifier/requests/:id/review` | Verifier / Admin | Approve, reject, or request info (blocks approval if farmer unverified). |
| `GET` | `/api/verifier/farmers/:id/profile` | Verifier / Admin | View full farmer profile and all historical assistance requests. |

### Donor Endpoints (`/api/donor`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `GET` | `/api/donor/impact-stats` | Public | Live platform metrics: total donors, verified farmers, funds raised. |
| `GET` | `/api/donor/overview` | Optional Auth | Available requests count, recent requests, donor contribution count. |
| `GET` | `/api/donor/requests` | Optional Auth | Browse approved assistance requests from verified farmers. |
| `GET` | `/api/donor/requests/:id` | Optional Auth | Detailed view of an approved request (blocks unapproved/unverified). |
| `GET` | `/api/donor/history` | Donor | Contribution history for the authenticated donor. |
| `POST` | `/api/donor/create-order` | Optional Auth | Create Razorpay order or simulated order for donation. |
| `POST` | `/api/donor/verify-payment` | Optional Auth | Verify Razorpay HMAC signature, update funded amount, trigger auto-completion. |

### Admin Endpoints (`/api/admin`)
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `GET` | `/api/admin/stats` | Admin | Comprehensive system metrics, demographics, and request pipeline. |
| `GET` | `/api/admin/users` | Admin | Paginated user accounts directory with role, status, and search filters. |
| `GET` | `/api/admin/users/:id` | Admin | Get comprehensive user details, linked documents, requests, and logs. |
| `PATCH` | `/api/admin/users/:id/status` | Admin | Activate or deactivate user account (prevents self-deactivation). |
| `PATCH` | `/api/admin/users/:id/role` | Admin | Change user role (prevents self-demotion). |
| `GET` | `/api/admin/requests` | Admin | Platform-wide assistance requests oversight list. |
| `PATCH` | `/api/admin/requests/:id/status` | Admin | Override assistance request status with audit notes. |
| `GET` | `/api/admin/donations` | Admin | Complete donations ledger with Razorpay tracking details. |
| `GET` | `/api/admin/audit-logs` | Admin | Immutable system audit log trail with actor and before/after diffs. |

### System Health
| Method | Path | Auth / Role | Purpose |
|---|---|---|---|
| `GET` | `/health` | Public | Health check endpoint returning `{ status: "ok" }`. |

---

## Getting Started Locally

### Prerequisites
- **Node.js:** v20.x or higher
- **npm:** v10.x or higher
- **MongoDB:** A running local MongoDB instance or a free MongoDB Atlas cluster connection URI
- **Git**

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/SevaVoice.git
cd SevaVoice
```

### Step 2: Install Dependencies
Install dependencies in both `backend` and `frontend`:

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
cd ..
```

### Step 3: Configure Environment Variables
Create `.env` files in both `backend` and `frontend` using the provided `.env.example` templates:

```bash
# In backend/
cp backend/.env.example backend/.env

# In frontend/
cp frontend/.env.example frontend/.env
```

*See the [Environment Variables](#environment-variables) section below for details on each key.*

### Step 4: Seed the Database
Populate your database with demo accounts across all roles (Admin, Verifier, Farmer, Donor) and sample requests:

```bash
cd backend
npm run seed
node scripts/seedVerifierDonorData.js
cd ..
```

*All seeded accounts are created with password: `Pass@123`.*

### Step 5: Start the Development Servers

Open two terminal windows:

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
# Server runs at http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
# Vite runs at http://localhost:5173
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Running Test Suites

```bash
# Backend unit & integration tests
cd backend
npm test

# Frontend unit & normalization tests
cd frontend
npm test
```

---

## Environment Variables

### Backend Variables (`backend/.env`)

| Variable | Description | Required | Default / Example Placeholder |
|---|---|---|---|
| `PORT` | Local HTTP port for Express | No | `5000` |
| `NODE_ENV` | Runtime environment (`development`, `production`, `test`) | No | `development` |
| `MONGODB_URI` | MongoDB Atlas or local connection string | **Yes** | `mongodb+srv://<user>:<password>@cluster0.example.mongodb.net/SevaVoice?retryWrites=true&w=majority` |
| `JWT_SECRET` | Secret key for signing JWT tokens (min 32 characters) | **Yes** | `replace-with-a-random-secret-at-least-32-characters` |
| `JWT_EXPIRES_IN` | JWT token validity window | No | `1h` (or `7d` in production) |
| `CLIENT_URL` | Allowed frontend origins for CORS (comma-separated) | **Yes (Prod)** | `http://localhost:5173,https://seva-voice.vercel.app` |
| `GNANI_API_KEY` | Gnani AI Vachana API key for STT and Timbre TTS | No (Optional) | `gnani_api_key_placeholder` (Voice features use browser speech fallback when empty) |
| `GEMINI_API_KEY` | Google Gemini API key for LLM assistance extraction | No (Optional) | `gemini_api_key_placeholder` (Heuristic NLP fallback activates when empty) |
| `RAZORPAY_KEY_ID` | Razorpay Key ID | No (Optional) | `rzp_test_placeholder` (Simulated gateway activates when empty/placeholder) |
| `RAZORPAY_KEY_SECRET` | Razorpay Key Secret | No (Optional) | `placeholder_secret` |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name for remote file storage | No (Optional) | `cloudinary_cloud_placeholder` (Local private uploads directory used when empty) |
| `CLOUDINARY_API_KEY` | Cloudinary API Key | No (Optional) | `cloudinary_key_placeholder` |
| `CLOUDINARY_API_SECRET` | Cloudinary API Secret | No (Optional) | `cloudinary_secret_placeholder` |
| `PRIVATE_UPLOAD_DIR` | Absolute path override for private document files | No | Defaults to `backend/private-uploads` |

### Frontend Variables (`frontend/.env`)

| Variable | Description | Required | Default / Example Placeholder |
|---|---|---|---|
| `VITE_API_URL` | Base URL of the backend API service | **Yes (Prod)** | `http://localhost:5000` (Dev) / `https://sevavoice-backend.onrender.com` (Prod) |

---

## Deployment Guide

The production deployment consists of:
- **Frontend:** Vercel (Single-Page App with client-side history routing)
- **Backend:** Render Web Service (Node.js runtime)
- **Database:** MongoDB Atlas (Managed Cloud Cluster)

### Frontend Deployment (Vercel)
1. Import the repository into Vercel and set the **Root Directory** to `frontend`.
2. Framework Preset: **Vite**.
3. Build Command: `npm run build` (outputs to `dist`).
4. Set Environment Variable in Vercel Project Settings:
   - `VITE_API_URL`: `https://<your-render-backend-name>.onrender.com`
5. The included `frontend/vercel.json` ensures all routes route cleanly to `/index.html`:
   ```json
   {
     "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
   }
   ```

### Backend Deployment (Render)
1. Create a new **Web Service** on Render pointing to your repository, or deploy using the included `render.yaml` blueprint.
2. Root Directory: `backend`
3. Environment: `Node`
4. Build Command: `npm install`
5. Start Command: `node src/server.js`
6. Health Check Path: `/health`
7. Set required Environment Variables on Render:
   - `NODE_ENV`: `production`
   - `MONGODB_URI`: Your MongoDB Atlas connection URI
   - `JWT_SECRET`: A secure random string (minimum 32 characters)
   - `JWT_EXPIRES_IN`: `7d`
   - `CLIENT_URL`: `https://seva-voice.vercel.app`
   - *(Optional)* `GNANI_API_KEY`, `GEMINI_API_KEY`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `CLOUDINARY_*`

> [!NOTE]
> **Render Free Tier Cold Starts:** On Render's free tier, the backend service spins down automatically after 15 minutes of inactivity. When a request arrives after sleep, the first request may take **30 to 50 seconds** to boot. Subsequent requests will respond in milliseconds.

### Trust Proxy & CORS Setup
- The backend explicitly configures `app.set("trust proxy", 1);` to correctly handle reverse proxies on Render and Vercel.
- The CORS middleware permits requests matching `CLIENT_URL`, `localhost`, and any Vercel preview domain ending in `*.vercel.app`.

---

## Security & Privacy

SevaVoice enforces defense-in-depth protections across its stack:

- **Password Hashing:** Passwords are never stored in plaintext. They are salted and hashed using `bcryptjs` with 10 rounds of salting.
- **Stateless JWT Tokens:** Authentication utilizes HMAC-SHA256 signed JSON Web Tokens. Token validity is verified on every authenticated API call.
- **Role-Based Authorization:** Express middleware enforces role restrictions at the route level. Farmers cannot access verifier endpoints, and non-admins cannot invoke user role modifications.
- **Isolated Document Storage:** Document files are stored in `private-uploads` with restricted POSIX file permissions (`0700` directory, `0600` files) or within non-public Cloudinary assets. Document links and server file paths are never exposed to farmers or public donors.
- **Strict Upload File Validation:** Multer restricts uploads to 8 MB. In addition to MIME-type checks, the server inspects the initial byte headers (magic numbers) of each file to ensure PDF (`%PDF-`), JPEG (`0xFF 0xD8 0xFF`), and PNG signatures match the declared file format.
- **Rate Limiting:** Protects sensitive endpoints against abuse using `express-rate-limit`:
  - Donor and farmer registration: 10 attempts per 15 minutes.
  - Voice STT and TTS synthesis: 300 requests per 15 minutes.
- **Immutable Audit Logging:** Changes in farmer verification status, document reviews, request approvals, user activations, and incoming donations write audit entries to the `AuditLog` collection.
- **Synthetic Data for MVP:** In adherence to privacy standards, this demonstration environment collects **zero real identity documents** and uses simulated Razorpay transactions.

---

## Try It Live

Visit the live production deployment at:  
👉 **[https://seva-voice.vercel.app/](https://seva-voice.vercel.app/)**

### Demo Credentials

Sign in on the unified login page (`/login`) with any of the pre-configured accounts:

| Role | Phone Number | Password | Workspace | Notes |
|---|---|---|---|---|
| **Admin** | `9000000001` | `Pass@123` | `/admin` | Full system metrics, user directory, audit logs |
| **Verifier** | `9000000011` | `Pass@123` | `/verifier` | Document review queue, request approval gate |
| **Farmer** | `9000000101` | `Pass@123` | `/farmer` | Seeded farmer (*Ramesh Patil*) |
| **Donor** | `9000000202` | `Pass@123` | `/donor` | Seeded donor (*Vikram Mehta*) |

> [!TIP]
> **Suggested Testing Walkthrough:**
> 1. **Sign in as Farmer (`9000000101` / `Pass@123`):** Open the Farmer Workspace. Notice your account status. Click **"Request Assistance"** to test the voice request flow (speak or type a need like *"Need 25000 rupees for jowar seeds"*). Review the extracted fields, make adjustments, and submit.
> 2. **Sign in as Verifier (`9000000011` / `Pass@123`):** Open the Verifier Workspace. Under **Section A**, inspect farmer identity documents and approve verification. Under **Section B**, review the newly submitted assistance request and approve it for donor publication.
> 3. **Sign in as Donor (`9000000202` / `Pass@123`):** Browse active campaigns on the Donor Portal. Find the newly approved request, open the contribution modal, and complete a contribution using the interactive payment gateway simulation. Observe the progress bar reach 100% and watch the status automatically update to **"Funded"**.
> 4. **Sign in as Admin (`9000000001` / `Pass@123`):** Open the Admin Control Center. Check live financial totals, review the donation ledger, inspect the user directory, and verify all actions captured in the immutable **System Audit Trail**.

> [!WARNING]
> **Voice API Credits Notice:** Voice features (Gnani AI STT & Timbre TTS) rely on shared demonstration API credits. If third-party API credits are exhausted, the app automatically falls back to browser-native speech synthesis and speech recognition without interrupting user flows.

---

## Screenshots

Placeholders for application walkthrough screenshots located in `docs/screenshots/`:

| Landing Page | Voice Farmer Registration |
|:---:|:---:|
| ![Landing Page](docs/screenshots/landing-page.png) | ![Voice Registration](docs/screenshots/voice-farmer-registration.png) |

| Farmer Workspace & Review | Verifier Case Management |
|:---:|:---:|
| ![Farmer Dashboard](docs/screenshots/farmer-dashboard.png) | ![Verifier Dashboard](docs/screenshots/verifier-dashboard.png) |

| Donor Portal & Contribution | Administrator Control Center |
|:---:|:---:|
| ![Donor Portal](docs/screenshots/donor-portal.png) | ![Admin Dashboard](docs/screenshots/admin-dashboard.png) |

---

## Known Limitations & Future Scope

### Current MVP Limitations
1. **Third-Party Voice API Quotas:** Gnani AI demonstration API keys have limited monthly request credits. If exceeded, the platform seamlessly falls back to standard browser speech recognition and synthesis.
2. **Simulated Payments:** The payment modal operates in simulated test mode or Razorpay test keys; no real Indian Rupee funds are debited or transferred.
3. **Synthetic Identity Verification:** The platform does not currently connect directly to government UIDAI Aadhaar e-KYC or state land registry APIs. Synthetic files are reviewed by human operators.
4. **Free Tier Hosting Latency:** Due to Render's free tier sleep policy, initial requests to an idle backend service may take 30–50 seconds during cold start.

### Future Scope & Roadmap
- **Direct UPI & BBPS Integration:** Support direct instant UPI intent flows and Bharat Bill Payment System rails for transparent disbursement.
- **Government Land Record APIs:** Direct verification integration with state land portals (e.g., Maharashtra *Mahabhulekh*, UP *Bhulekh*).
- **IVR & Feature Phone Support:** Allow farmers without smartphones or internet connectivity to call a toll-free number and describe assistance needs over an interactive voice response (IVR) phone line.
- **Offline-First PWA:** Progressive Web App caching enabling farmers to draft requests even in low-connectivity rural zones.

---

## License & Credits

| Name | Role | GitHub | LinkedIn |
|------|------|--------|----------|
| Shreyansh Mojidra | Full-Stack Engineer & Verification Systems | [GitHub](https://github.com/Shrey1006) | [LinkedIn](https://www.linkedin.com/in/shreyansh-mojidra-8b2119252/) |
| Yash Deshmukh | Full-Stack Engineer & AI Voice Integration | [GitHub](https://github.com/Yash-SD99) | [LinkedIn](https://www.linkedin.com/in/yash-deshmukh-5a1133378/) |

- **License:** Open source under the [ISC License](https://opensource.org/licenses/ISC) as specified in `backend/package.json`.
