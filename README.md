<p align="center">
  <img src="docs/safebite-logo.png" alt="SafeBite Logo" width="150" />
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
4. **Trust & Reporting Gaps:** Reporting unsafe food is plagued by fake/spam complaints, spoofed locations, and unfair public shaming, while citizens struggle to find nearby NABL-accredited testing labs or FSSAI offices.

## 🚀 Core Modules

### 1. 🔍 Packaged Food & Product Safety Analyzer
* **Multi-Modal Input:** Search by **product name**, scan **EAN-8 / EAN-13 / UPC barcodes** live via camera (native hardware `BarcodeDetector` API with `Html5Qrcode` fallback), or capture/upload an **ingredient label photo** for Vision AI OCR.
* **FSSAI-Grounded Analysis:** Extracts ingredients, additives, allergens, and Nutri-Score ratings—delivering a plain-English health report with potential risks, who should avoid the product, and safe consumption guidance.

### 2. 🧪 Rapid Home Testing Guide & Vision AI Lab Advisor
* **FSSAI DART-Aligned Library:** Step-by-step home adulteration tests for everyday staples like milk, honey, ghee, turmeric, paneer, and edible oils.
* **Interactive AI Lab Advisor:** A built-in chatbot where users can capture live camera photos or upload images of their home test samples for immediate visual inspection, interpretation, and next steps.

### 3. 🚨 Food Safety Alerts & FSSAI License Verifier
* **Proactive Advisories:** Aggregates active FSSAI recalls, contamination warnings, and regional enforcement updates.
* **License Verification:** Lets consumers verify packaged food brands and 14-digit FSSAI license numbers in seconds before purchase.

### 4. 🗺️ Zero-Trust Complaints & Live Hotspots Map
* **Raise Complaint (Zero-Trust):**
  * Mandatory **single-use, salted SHA-256 OTP** verification with expiration and attempt lockouts (sandbox mode supported for demos).
  * **Locked Live GPS** coordinates reverse-geocoded server-side and auto-routed via pin-code matching or 35 km Haversine distance.
  * **Live Camera-Only Multi-Photo Capture** (1–4 photos) with perceptual **`dHash`** fingerprinting to flag cropped or reused duplicate images.
  * Built-in voice-to-text dictation and device fingerprinting.
* **Track Verification:** 4-stage transparent progress (`Submitted → Digitally Verified → Authority Inspecting → Final Outcome`) with two-way citizen–officer messaging and strict ownership ACL checks.
* **Hotspots & Labs Map:**
  * Three color-coded layers: **Food Safety Hotspots** (Red), **NABL Food Testing Labs** (Blue), and **FSSAI Offices** (Green).
  * **Fairness & Privacy:** Unverified reports stay marked as *Reported Concern* until an officer confirms a violation (*Verified Hotspot*). Public cluster coordinates are rounded to protect complainant privacy.
  * Powered by **Mapbox** with an automatic **HTML5 Canvas Radar Map** fallback (1 km, 3 km, and 5 km rings).

## 🏗️ System Architecture & Tech Stack

![SafeBite System Architecture](docs/system-architecture.png)

### ServiceNow Platform (`x_2352569_safebite`)
* **Frontend:** Service Portal (`/safebite`), custom responsive AngularJS widgets (`Food Analyzer`, `Testing Guide & AI`, `Safety Alerts`, `safebite_complaints`).
* **Backend Logic:** Modular Script Includes (`SafeBiteService`, `SafeBiteComplaintEngine`), Server Scripts, and Scripted REST APIs (`/api/x_2352569_safebite/...`).
* **Data & Security:** Custom tables (`x_2352569_safebite_complaint`, `x_2352569_safebite_otp`, directory/alert caches), 17 ACLs, RBAC (`admin`, `official`, `user`), encrypted System Properties.
* **Automation:** Business Rules (routing/clustering, notifications, state cascades), Events & Email Notifications (`complaint.assigned`, `complaint.updated`, `consumer.replied`).

### External Integrations (`RESTMessageV2` & Web APIs)
* **Groq LLM & Vision AI:** `qwen/qwen3.8-27b` for Vision OCR, label analysis, and AI Lab Advisor chat.
* **Open Food Facts API:** Global packaged product, barcode, and Nutri-Score intelligence.
* **Mapbox & Geocoding API:** Street maps, search, and reverse geocoding (with HTML5 Canvas fallback).
* **SMS Gateway (Webhook):** Optional / sandbox mode for OTP delivery.
* **Browser APIs:** WebRTC `getUserMedia` (Live Camera), Geolocation API, `BarcodeDetector` / `Html5Qrcode`.

## ⚙️ Configuration & Setup

1. **Application Scope:** Switch to **`SafeBite` (`x_2352569_safebite`)** in ServiceNow Studio or App Engine Studio.
2. **System Properties (`sys_properties.list`):**
   * `x_2352569_safebite.groq_api_key` — Your Groq API key (encrypted / Private).
   * `x_2352569_safebite.groq_vision_model` — Set to `qwen/qwen3.8-27b`.
   * `x_2352569_safebite.mapbox_token` — Your Mapbox public/access token (optional; falls back to Canvas Radar if unset).
   * `x_2352569_safebite.otp_secret` — Secret salt for SHA-256 OTP hashing.
3. **Widget Dependencies:** Ensure `html5-qrcode` is attached to the **Food Analyzer** widget dependencies list for desktop barcode scanning fallback.
4. **Access the Portal:** Navigate to `https://<your-instance>.service-now.com/safebite`.

## 📄 License & Attribution

Built for educational and public-interest food safety awareness using ServiceNow, Groq AI, Open Food Facts, and FSSAI consumer guidelines.
