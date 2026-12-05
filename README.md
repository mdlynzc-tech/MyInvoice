# MyInvoice Copilot

**MyInvoice Copilot** is a transaction management and invoice-drafting assistant for Malaysian micro and small businesses. It turns informal sales information—typed Malay/English/Manglish notes, voice memos, paper receipts, and WhatsApp chat screenshots—into reviewable transaction records and clean, downloadable PDF invoice drafts.

> **Disclaimer:** MyInvoice Copilot prepares informal invoice drafts and optional e-Invoice draft metadata for convenience only. Generated invoices are **not** LHDN-compliant, validated, or submitted to LHDN MyInvois.

## Key Features

- **Dashboard**: Shows your business name, Today's Sales, This Month's Sales, Outstanding Balance, Needs Review count, and recent activity.
- **Add & Extract (`Malay / English / Manglish`)**:
  - Typed notes (including mixed-language examples like *"Semalam Ah Beng ambil dua kotak, satu RM30, satu RM25. Dia bayar separuh dulu."*)
  - Voice recording (browser `MediaRecorder` + live Web Speech API dictation when supported) and audio file upload
  - Receipt photo and WhatsApp chat screenshot upload with image preview
  - One-click sample presets
- **Review Before Saving**:
  - Provenance badges (`Extracted`, `Edited by you`, `Confirmed`)
  - Code-level arithmetic validation (line totals, subtotal, total, balance due, and mismatch alerts)
  - Missing-field prompts and ambiguity callouts (never silently invents missing prices, customers, or payment methods)
- **Searchable Transaction History**: Filter by payment status, source type, or keyword; record follow-up payments; edit or delete; or convert into an invoice draft.
- **Editable Invoice Drafts + PDF Export**: Edit seller/customer details, dates, line items, discounts, and optional e-Invoice draft metadata; preview live A4 layout; print or download a clean PDF.
- **SQLite Persistence**: Uses Node.js built-in `node:sqlite` (`data/myinvoice.db`) so your business profile, transactions, and invoice drafts persist across refreshes.

## Running Locally

Requires **Node.js 22+** (verified on Node.js `v24.21.0`).

```bash
npm install
npm run build
npm run start
```

Or for development:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Enabling Real AI, OCR & Audio Transcription (Optional)

By default (without API keys), MyInvoice Copilot runs with:
1. A deterministic local parser for typed Malay/English/Manglish notes.
2. A clearly labeled **Demo Extraction Mode** for uploaded receipts, chat screenshots, and audio files.

To enable real server-side AI extraction, Vision OCR, and audio transcription, copy `.env.example` to `.env.local` and set one of the following server-only keys:

```bash
# Option 1: Google Gemini (text, image OCR, and audio)
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-3-flash-preview

# Option 2: OpenAI (text, Vision OCR, and Whisper audio transcription)
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-4o-mini
```

Restart the server after updating `.env.local`. API keys are strictly read on the server and are never exposed to the browser.

## Demo Mode Limitations

- Without `GEMINI_API_KEY` or `OPENAI_API_KEY`, uploaded receipt/chat images and audio files (unless dictated live in a browser supporting Web Speech API) use simulated demo extraction or user-provided context notes, and are clearly marked as **Demo Extraction**.
- Local SQLite persistence (`data/myinvoice.db`) is designed for a single-user local/hackathon demo without user accounts or multi-tenant authentication.
- Invoice drafts and optional e-Invoice fields do not connect to LHDN MyInvois.
