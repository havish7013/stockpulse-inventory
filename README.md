# StockPulse — Intelligent Retail Inventory & Stock Shortage Prevention

**StockPulse** is a lightweight, zero-friction inventory co-pilot built for small retailers, local hardware stores, and pharmacies. Powered by **Google Cloud Firestore** and **Gemini 3.5 Flash-Lite**, it replaces slow manual ledgers with 1-tap counter updates, voice/natural-language logging, multimodal delivery bill scanning, and automated restock alerts.

🔗 **Live Demo:** https://stockpulse-hackathon.web.app/

---

## Core Features

* **Role-Based Access (Owner vs. Counter Worker):**
  * **Retail Owner (`Demo PIN: 1234`):** Full dashboard with cash-in-excess-stock analytics, dealer management, AI demand insights, and downloadable reports.
  * **Counter Worker:** Simplified, distraction-free counter interface for rapid sales logging, missing-item flagging, and daily tallying.
* **4 Frictionless Stock Update Modes:**
  1. **1-Tap Counter Buttons (`+` / `-`):** Instant single-item sales and restock logging with 1-click **Undo**.
  2. **Gemini Voice & Natural Text Bar (`🎤`):** Understands English, Hinglish, and Telugu-English (e.g., *"Sold 4 LED bulbs, 2 PVC pipes, received 20 door locks"*).
  3. **Gemini Multimodal Bill Photo Scanner (`📸`):** Extracts items and quantities from supplier delivery receipts with a **Confirm Stock-In** preview.
  4. **End-of-Day Rapid Tally (`📋`):** Notebook-style bulk entry sheet for closing-time reconciliation.
* **Automated Shortage, Excess & Reorder Engine:**
  * Calculates 7-day daily burn rate and days of cover remaining.
  * Flags `OUT OF STOCK`, `LOW STOCK`, `HEALTHY`, and `OVERSTOCK` items automatically.
  * Computes exact reorder quantities factoring supplier lead times, paired with **1-Click WhatsApp Supplier Orders**.
* **Daily, Weekly & Custom Date-Range Reports:** Generates item-wise sales and restock summaries with **CSV Export** and **Print** support.

---

## Google Tech Stack

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES Modules)
* **Database:** Google Cloud Firestore (Real-time `onSnapshot` listeners across `products`, `movements`, and `suppliers`)
* **AI Engine:** Google Gemini API (`gemini-3.5-flash-lite` with structured JSON output and multimodal vision)
* **Hosting:** Firebase Hosting

---

## Quick Setup for Judges & Evaluators

1. Open the live Firebase Hosting URL: https://stockpulse-hackathon.web.app/
2. Log in as **Retail Owner** using PIN **`1234`** (or select **Counter Worker**).
3. Click **`⚙️ Keys`** in the top navigation bar to enter a Google AI Studio Gemini API key and Firebase Web Config (or explore immediately in **Local Demo Mode** using **`⚡ Sample Data`**).
