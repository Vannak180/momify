# MoMify

**Privacy-first, standalone, single-file audio-to-Minutes-of-Meeting (MoM) generator powered by Google Gemini.**

Live Demo: **[https://vannak180.github.io/momify/](https://vannak180.github.io/momify/)**

---

## Key Features

- **Privacy-First BYOK (Bring Your Own Key)**
  - Store, update, and clear your Google Gemini API key directly in browser `localStorage`.
  - Zero backend server, zero database, zero telemetry — audio goes straight from your browser to the Gemini API.
  - Files uploaded via the Gemini Files API are automatically deleted (best-effort `DELETE`) right after MoM generation finishes.
- **Multi-File Voice Recording Upload & Reordering**
  - Drag-and-drop or click to browse multiple audio files (`.mp3`, `.m4a`, `.wav`, `.ogg`, `.webm`, `.aac`).
  - Reorder parts (`↑` / `↓`) or remove files so multi-part recordings are synthesized in exact chronological order.
- **Automatic Browser-Side Audio Compression**
  - Any file larger than **18 MB** is automatically downsampled to **16 kHz Mono** and compressed to **32 kbps MP3** (`_compressed.mp3`) right in your browser using [`lamejs`](https://github.com/zhuker/lamejs).
  - If `lamejs` fails to load (e.g., offline or blocked CDN), MoMify gracefully falls back to **16 kHz Mono 16-bit PCM WAV** via the Web Audio API (`OfflineAudioContext`).
  - Displays a live progress bar comparing original size vs. compressed size before upload.
- **Smart Gemini Audio-to-MoM Pipeline**
  - Small files (`≤ 18 MB`, cumulative inline budget `≤ 18 MB`) use inline Base64 `inlineData`.
  - Larger files (`> 18 MB` or exceeding the inline budget) use the **Gemini Files API resumable upload** protocol and poll until `ACTIVE`.
  - Generates structured Minutes of Meeting in JSON:
    - Meeting Overview (Title, Date/Time, Venue, Organizers, Attendees)
    - Executive Summary
    - Key Discussion Points
    - Decisions Made
    - Action Items table (Task, Owner, Due Date, Status)
    - Risks, Open Questions, and Next Steps
- **Multilingual Output (Khmer, English, Chinese)**
  - Output options:
    - **Khmer (`ភាសាខ្មែរ`)**
    - **English**
    - **Chinese (`中文`)**
    - **Khmer + English Bilingual** (retaining technical terms in English)
  - Loads **Inter**, **Noto Sans Khmer**, and **Noto Sans SC** from Google Fonts for crisp Khmer ligatures and Chinese rendering in the UI and exports.
- **Clean Multi-Format Exports (`momify_*`)**
  - **Word (`.doc`)** — Office-compatible HTML with UTF-8 BOM, explicit UTF-8 charset, and Khmer/Chinese font declarations so characters never turn into boxes or mojibake.
  - **PDF (`.pdf`)** — Dedicated `@media print` layout with page-break rules and font preservation via browser Save-as-PDF.
  - **Markdown (`.md`)** — Clean UTF-8 GitHub-Flavored Markdown (plus one-click Copy Markdown).
  - **Plain Text (`.txt`)** — Structured plain text prefixed with a UTF-8 BOM (`\uFEFF`) for reliable display in Windows and macOS editors.
- **Demo Mode**
  - Click **Load Demo MoM** anytime to preview the interface and test all four export formats in any language without needing an API key.

---

## Quick Start

1. **Use online:** Open [https://vannak180.github.io/momify/](https://vannak180.github.io/momify/).
2. **Use locally:** Download [`index.html`](./index.html) and open it in any modern browser — no build step, Node.js, or server required.
3. **Configure your key:** Enter your Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), choose a model, and click **Save Key**.
4. **Upload recordings & generate:** Drop one or more audio recordings, arrange them chronologically, select an output language, and click **Generate MoM**.

---

## Supported Models

| Model | Best For |
| --- | --- |
| `gemini-3.8-flash` (default) | Fast, recommended transcription and structured MoM generation (Free Tier available) |
| `gemini-4-hydrogen` | Gemini 4 accuracy for complex multi-speaker meetings and code-switching (Free Tier available) |
| `gemini-3.5-flash-lite` | Ultra-fast, lightweight processing (available in Settings) |
| `gemini-2.5-flash` (legacy) | Available in Settings for existing API users only (`gemini-2.5-pro` is deprecated by Google) |

---

## Self-Hosting on GitHub Pages

1. Fork or clone this repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

---

## License

Released under the [MIT License](./LICENSE).
