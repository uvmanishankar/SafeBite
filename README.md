<p align="center">
  <img src="safebite-logo.png" alt="SafeBite Logo" width="150" />
</p>

<h1 align="center">🛡️ SafeBite — AI-Assisted Food Safety & Consumer Protection Portal</h1>

<p align="center">
  <em>People shouldn't need to be food scientists to understand the food they eat.</em>
</p>

---

**SafeBite** is an end-to-end, AI-powered food intelligence, purity testing, and consumer protection platform built natively on **ServiceNow** (Scope: `x_2352569_safebite`).

## 📌 Problem Statement

Every day, consumers buy packaged foods and kitchen staples without truly knowing what is inside them:

1. **Confusing Labels:** Ingredient panels are packed with cryptic chemical names, preservatives, and INS numbers.
2. **Undetected Home Adulteration:** Everyday staples like milk, ghee, honey, paneer, and spices are prone to adulteration, yet consumers lack accessible testing guidance.
3. **Delayed Awareness:** Local FSSAI recalls, advisories, and food safety raids rarely reach the public in time.
4. **Trust & Reporting Gaps:** Reporting unsafe food is plagued by fake/spam complaints, spoofed locations, ticket-enumeration privacy leaks, and unfair public shaming, while citizens struggle to find nearby NABL-accredited testing labs or FSSAI offices.

## 🚀 Core Modules

### 1. 🔍 Packaged Food & Product Safety Analyzer
- **Multi-Modal Input:** Search by **product name**, scan **EAN-8 / EAN-13 / UPC barcodes** live via camera (native hardware `BarcodeDetector` API with `Html5Qrcode` fallback), or capture/upload an **ingredient label photo** for Vision AI OCR.
- **FSSAI-Grounded Analysis:** Extracts ingredients, additives, allergens, and Nutri-Score ratings—delivering a plain-English health report with potential risks, who should avoid the product, and safe consumption guidance.

### 2. 🧪 Rapid Home Testing Guide & Vision AI Lab Advisor
- **FSSAI DART-Aligned Library:** Step-by-step home adulteration tests for everyday staples like milk, honey, ghee, turmeric, paneer, and edible oils.
- **Interactive AI Lab Advisor:** A built-in chatbot where users can capture live camera photos or upload images of their home test samples for immediate visual inspection, interpretation, and next steps.

### 3. 🚨 Food Safety Alerts & FSSAI License Verifier
- **Proactive Advisories:** Aggregates active FSSAI recalls, contamination warnings, and regional enforcement updates.
- **License Verification:** Lets consumers verify packaged food brands and 14-digit FSSAI license numbers in seconds before purchase.

### 4. 🗺️ Zero-Trust Complaints, Verification Tracker & Live Hotspots Map
Designed as a clean **3-tab citizen portal** (`/safebite?id=safebite_complaints`), strictly decoupled from the internal **Officer Command Center** (`/safebite?id=safebite_ops_command`):

- **Tab 1 — Raise Complaint (Zero-Trust Intake):**
  - **Mandatory Mobile OTP (`+91`):** Single-use, salted SHA-256 OTP verification (`x_2352569_safebite_otp`) with expiration, attempt lockouts, duplicate mobile detection across accounts, and immediate server-side token consumption (`consumeOtp()`) upon submission (sandbox mode supported for demos).
  - **Balanced 2×2 Structured Form:**
    - **Your Full Name \*** — Pre-filled from the signed-in account (editable), whitespace-normalized, validated client- and server-side (2–100 characters), and persisted to `consumer_name`.
    - **Your Gmail / Email Address \*** — Regex-validated for official updates and verified server-side against the account email to set `email_verified`.
    - **Food Category \*** & **Establishment / Product Name \*** — Structured categorization with optional 14-digit FSSAI license capture (sanitized to digits server-side).
  - **Detailed Observation & Voice-to-Text:** Supports live browser dictation alongside typed context, automatically generating a concise `short_description`.
  - **Locked Live GPS & Server-Side Re-Verification:** Captures live coordinates and re-geocodes `latitude`/`longitude` server-side via Mapbox Geocoding v6 so tampered `city` or `pin_code` values are overridden before auto-routing (pin-code match or 35 km Haversine distance).
  - **Live Camera-Only Multi-Photo Capture & AI Triage:** Captures 1–4 live photos (`JPEG`/`PNG`/`WEBP`, up to ~700 KB each; primary stored in `evidence_photo`, photos 2–4 persisted as `GlideSysAttachment` records), computes perceptual **`dHash`** and **`device_fingerprint`** signals, and runs Vision AI validation to reject invalid/non-food photos before insert.
- **Tab 2 — Track Verification (Privacy-Hardened):**
  - **4-Stage Transparent Progress:** `1. Complaint Submitted → 2. Digitally Verified → 3. Officer Inspecting → 4. Final Outcome`, keeping unverified allegations distinct from confirmed violations.
  - **IDOR-Protected Lookup:** Supports both **Your Submissions** quick chips (strictly scoped to the logged-in creator, hidden from guests, capped at the latest 3 tickets) and manual **Complaint ID + Registered Email** lookup (with automatic hyphen normalization so both `SBC-0001001` and `SBC0001001` resolve cleanly).
  - **Masked PII & Two-Way Messaging:** Masks `consumer_email` (e.g., `ab***@gmail.com`) in tracker payloads and enforces the same ownership/email guard on citizen–officer replies (locked automatically on `completed`/`cancelled` cases).
- **Tab 3 — Hotspots & Labs Map:**
  - Three color-coded layers: **Food Safety Hotspots** (Red), **NABL Food Testing Labs** (Blue), and **FSSAI Offices** (Green).
  - **Fairness & Privacy:** Unverified reports remain *Reported Concern* until an officer confirms a violation (*Verified Hotspot*). Public cluster coordinates are rounded and citizen identities remain anonymized.
  - Powered by **Mapbox GL JS** with an automatic **HTML5 Canvas Radar Map** fallback (1 km, 3 km, and 5 km rings).
- **Dedicated Officer Command Center (`/safebite?id=safebite_ops_command`):**
  - Internal Food Safety Officer (FSO) workspace linked directly via full `https://` action URLs inside assignment, citizen follow-up, and SLA breach escalation emails.
  - Displays OTP/capture integrity signals, Trust Engine `trust_risk_score` / `coordination_flags`, and strict allowlisted inspection outcomes (`pending`, `substantiated`, `inconclusive`, `unsubstantiated`, `malicious`).

---

## 🔒 Security Problems Solved in the Complaint System

| Security Risk / Vulnerability | Fix Implemented | Affected Component |
| :--- | :--- | :--- |
| **IDOR & Sequential Ticket Enumeration** (`SBC0001001`, `SBC0001002`, …) | Enforced `canAccessComplaint(gr, suppliedEmail)` on both `lookup_ticket` and `consumer_reply`. Access requires official/admin role (`data.isOfficial`), record ownership (`sys_created_by === gs.getUserName()`), or an exact match against `consumer_email`. Returns an identical generic error (`"No matching complaint found. Check your Complaint ID and registered email."`) for nonexistent and unauthorized tickets to prevent probing. | `safebite_complaints` (Server Script) |
| **Raw Email PII Exposure in Tracker API** | Masked `consumer_email` inside `serializeIncident()` (e.g., `ab***@gmail.com`) before serializing complaint data to the browser. | `safebite_complaints` (Server Script) |
| **Public / Internal Separation of Duties** | Removed the 4th **Officer Workbench** tab (`is-4col` grid class, tab button, and inspection queue HTML) from the public `safebite_complaints` widget, isolating citizen workflows from `/safebite?id=safebite_ops_command`. | `safebite_complaints` (HTML Template / CSS) |
| **Client-Side Intake & Location Tampering** | Server-side `create_complaint` enforces authenticated sessions, verifies and immediately consumes OTP tokens (`consumeOtp()`), re-geocodes `latitude`/`longitude` via Mapbox v6 to override spoofed `city`/`pin_code`, enforces `live_camera` base64 MIME/size bounds (~700 KB), blocks `ai_image_status === 'invalid'`, sanitizes `consumer_name` and `fssai_license`, and computes `email_verified` strictly against the account email. | `safebite_complaints` (Server Script) |
| **Unscoped Submission History Chips** | Strictly scoped `data.myTickets` to `sys_created_by === gs.getUserName()` (completely hidden for guests) and capped output to the 3 most recent submissions. | `safebite_complaints` (Server Script) |
| **Silent Reply Failures & Blank Guest Labels** | Passed the verified lookup email on `consumer_reply`, surfaced `res.data.error` without clearing the user's drafted message on failure, and defaulted non-logged-in verified senders to `Citizen`. | `safebite_complaints` (Server & Client Script) |
| **Unauthorized Inspection State Changes** | Validated `submit_inspection` outcomes against a strict server-side allowlist and enforced `engine.canOfficerAct(caseGr)` authorization before recording officer decisions. | `safebite_complaints` / `SafeBiteComplaintEngine` |
| **Broken Relative Links in Officer Alerts** | Updated email notifications (`Official Assignment Alert`, `Consumer Follow-Up Reply`, `DFSO SLA Breach & Escalation Alert`) to use full `https://` portal URLs pointing directly to the appropriate workspace. | Email Notifications (`sysevent_email_action`) |

---

## 🏗️ System Architecture & Tech Stack

![SafeBite System Architecture](system-architecture.png)

### End-to-End Complaint Raising & Enforcement Flow

```mermaid
flowchart TD
    %% ==========================================
    %% 1. CITIZEN PORTAL INTAKE
    %% ==========================================
    subgraph CLIENT["1. Citizen Service Portal (/safebite?id=safebite_complaints)"]
        U["Citizen (Signed-In Session)"] --> OTP_UI["Step 1: Mobile OTP (+91)<br/>10-digit verification"]
        OTP_UI --> FORM_UI["Step 2: 2x2 Intake Form<br/>Full Name, Gmail, Food Category,<br/>Establishment/Product, Optional FSSAI,<br/>Observation (Voice-to-Text)"]
        FORM_UI --> GPS_UI["Step 3: Capture Live GPS<br/>Browser Lat / Lon"]
        GPS_UI --> CAM_UI["Step 4: Mandatory Live Camera<br/>1 to 4 photos (JPEG/PNG/WEBP <= 700 KB)<br/>+ Client dHash & Device Fingerprint"]
    end

    %% ==========================================
    %% 2. PRE-SUBMIT SERVICES
    %% ==========================================
    subgraph PRE["2. Real-Time Pre-Submit Verification"]
        OTP_UI <-->|"send_otp / verify_otp"| OTP_TBL[("x_2352569_safebite_otp")]
        GPS_UI -->|"reverse_geocode"| MB_REV["Mapbox Geocoding v6 API"]
        CAM_UI -->|"validate_image"| GROQ_V["Groq Multimodal Vision AI<br/>(SafeBiteComplaintEngine)"]
        GROQ_V --> AI_DEC{"AI Photo Verdict"}
        AI_DEC -->|"invalid"| REJECT_IMG["Block & Prompt Retake"]
        AI_DEC -->|"valid / needs_manual_review"| SUBMIT["Submit Complaint<br/>(action: create_complaint)"]
    end

    %% ==========================================
    %% 3. SERVER-SIDE SECURITY GATE
    %% ==========================================
    subgraph GATE["3. Server-Side Validation & Anti-Tampering Gate"]
        SUBMIT --> AUTH_CHK{"Logged In + Active OTP<br/>(isMobileVerifiedForUser)?"}
        AUTH_CHK -->|"No"| ERR_RES["Return Error Banner"]
        AUTH_CHK -->|"Yes"| VAL_CHK["Sanitize & Validate Inputs<br/>- Full Name (2-100 chars)<br/>- Email Regex & Account Match (email_verified)<br/>- FSSAI (digits, max 14)<br/>- Live Camera Base64 & AI Status != invalid"]
        VAL_CHK --> GPS_VERIFY["Server-Side GPS Re-Verification<br/>Mapbox v6 overrides tampered City & PIN"]
    end

    %% ==========================================
    %% 4. PERSISTENCE & BACKEND AUTOMATION
    %% ==========================================
    subgraph BACKEND["4. ServiceNow Persistence & Automation (x_2352569_safebite)"]
        GPS_VERIFY --> INSERT_COMP[("Insert: x_2352569_safebite_complaint<br/>consumer_name, primary evidence_photo,<br/>verified GPS, dHash, fingerprint")]
        INSERT_COMP --> CONSUME_OTP["consumeOtp()<br/>Prevent OTP Reuse"]
        INSERT_COMP --> EXTRA_ATT["GlideSysAttachment<br/>Save Photos 2 to 4"]
        INSERT_COMP --> BR_ROUTE["Business Rule:<br/>Route & Cluster New Complaint"]
        BR_ROUTE --> TRUST["Trust Engine & Triage<br/>trust_risk_score, coordination_flags,<br/>Officer Assignment & SLA Due"]
        BR_ROUTE --> PROB_TBL[("Update Hotspot Rollup:<br/>x_2352569_safebite_problem")]
        INSERT_COMP --> SLA_JOB["Scheduled SLA Monitor<br/>Checks Breaches & Escalations"]
    end

    %% ==========================================
    %% 5. NOTIFICATIONS, OPS & PUBLIC MAP
    %% ==========================================
    subgraph OPS["5. Notifications, Enforcement & Public Intelligence"]
        TRUST -->|"Event"| EMAIL_ASSIGN["Official Assignment Alert<br/>(Full https:// Portal Link)"]
        SLA_JOB -->|"Breach Event"| EMAIL_SLA["DFSO SLA Breach & Escalation Alert"]
        EMAIL_ASSIGN --> CMD["Officer Command Center<br/>(/safebite?id=safebite_ops_command)"]
        EMAIL_SLA --> CMD
        CMD --> INSPECT["canOfficerAct() &<br/>recordOfficerInspection()<br/>Outcomes: pending / substantiated /<br/>inconclusive / unsubstantiated / malicious"]
        INSPECT -->|"Updates Stage & Status"| INSERT_COMP
        PROB_TBL --> MAP_TAB["Tab 3: Hotspots & Labs Map<br/>Anonymized DB Hotspots + News +<br/>Mapbox GL JS + NABL/FSSAI Labs"]
    end
```

### Secure Verification Tracker & IDOR Protection Flow

```mermaid
flowchart LR
    subgraph TRACK_UI["Tab 2: Track Verification"]
        CHIP["Your Submissions Chips<br/>(Logged-in Owner Only, Max 3)"] --> LOOKUP["lookup_ticket<br/>Normalize ID (strip hyphens)"]
        MANUAL["Manual Lookup<br/>Complaint ID + Registered Email"] --> LOOKUP
    end

    subgraph IDOR_GATE["Server Access Guard: canAccessComplaint(gr, suppliedEmail)"]
        LOOKUP --> REC_FIND{"Record Found?"}
        REC_FIND -->|"No"| GEN_ERR["Generic Error:<br/>'No matching complaint found...'"]
        REC_FIND -->|"Yes"| ACCESS_CHK{"data.isOfficial<br/>OR sys_created_by == me<br/>OR email == consumer_email?"}
        ACCESS_CHK -->|"No"| GEN_ERR
        ACCESS_CHK -->|"Yes"| SERIALIZE["serializeIncident()<br/>Masks PII (e.g. ab***@gmail.com)"]
    end

    subgraph REPLY_FLOW["Two-Way Citizen–Officer Thread"]
        SERIALIZE --> TRACK_VIEW["Render 4-Stage Tracker &<br/>Communication Log"]
        TRACK_VIEW -->|"State != completed/cancelled"| SEND_REP["consumer_reply<br/>Re-checks canAccessComplaint()"]
        SEND_REP -->|"Authorized"| APPEND["appendMessage() + Update Record<br/>Event: consumer.replied"]
        APPEND --> EMAIL_REP["Consumer Follow-Up Reply<br/>Notification to Assigned Officer"]
        SEND_REP -->|"Rejected"| REP_ERR["Show Error Banner<br/>(Preserve Typed Message)"]
    end
```

### ServiceNow Platform (`x_2352569_safebite`)
- **Frontend:** Service Portal (`/safebite`), custom responsive AngularJS widgets (`Food Analyzer`, `Testing Guide & AI`, `Safety Alerts`, `safebite_complaints`, `safebite_ops_command`).
- **Backend Logic:** Modular Script Includes (`SafeBiteService`, `SafeBiteComplaintEngine`, `SafeBiteAdminService`), Server Scripts, and Scripted REST APIs (`/api/x_2352569_safebite/...`).
- **Data & Security:** Custom tables (`x_2352569_safebite_complaint`, `x_2352569_safebite_problem`, `x_2352569_safebite_otp`, directory/alert caches), 17 ACLs, RBAC (`admin`, `official`, `user`), encrypted System Properties.
- **Automation:** Business Rules (`Route & Cluster New Complaint`, notifications, state cascades), Scheduled SLA Monitoring Jobs, and Events & Email Notifications (`Official Assignment Alert`, `Consumer Follow-Up Reply`, `DFSO SLA Breach & Escalation Alert`).

### External Integrations (`RESTMessageV2` & Web APIs)
- **Groq LLM & Vision AI:** `qwen/qwen3.8-27b` for Vision OCR, label analysis, evidence photo triage, and AI Lab Advisor chat.
- **Open Food Facts API:** Global packaged product, barcode, and Nutri-Score intelligence.
- **Mapbox & Geocoding v6 API:** Street maps, server-side GPS verification, facility search, and reverse geocoding (with HTML5 Canvas fallback).
- **SMS Gateway (Webhook):** Optional / sandbox mode for OTP delivery.
- **Browser APIs:** WebRTC `getUserMedia` (Live Camera), Geolocation API, Web Speech API (Voice-to-Text), `BarcodeDetector` / `Html5Qrcode`.

## ⚙️ Configuration & Setup

1. **Application Scope:** Switch to **`SafeBite` (`x_2352569_safebite`)** in ServiceNow Studio or App Engine Studio.
2. **System Properties (`sys_properties.list`):**
   - `x_2352569_safebite.groq_api_key` — Your Groq API key (encrypted / Private).
   - `x_2352569_safebite.groq_vision_model` — Set to `qwen/qwen3.8-27b`.
   - `x_2352569_safebite.mapbox_token` — Your Mapbox public/access token (optional; falls back to Canvas Radar if unset).
   - `x_2352569_safebite.otp_secret` — Secret salt for SHA-256 OTP hashing.
3. **Widget Dependencies:** Ensure `html5-qrcode` is attached to the **Food Analyzer** widget dependencies list for desktop barcode scanning fallback.
4. **Access the Portal:**
   - **Citizen Portal:** `https://<your-instance>.service-now.com/safebite`
   - **Officer Command Center:** `https://<your-instance>.service-now.com/safebite?id=safebite_ops_command`

## 📄 License & Attribution

Built for educational and public-interest food safety awareness using ServiceNow, Groq AI, Open Food Facts, and FSSAI consumer guidelines.
