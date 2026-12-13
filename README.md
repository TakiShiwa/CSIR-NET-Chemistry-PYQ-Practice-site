<h1 align="center"> # CSIR-UGC NET Chemical Sciences PYQ CBT Simulator
</h1>

A minimalist, client-side Computer-Based Test (CBT) simulator and automated scorer for **CSIR-UGC NET Chemical Sciences (Subject Code 701)**. Built as a self-contained single-file web application (`CSIR PYQ PREP.html`), it parses official NTA/CSIR-HRDG Question Paper PDFs and Final Answer Key PDFs directly in the browser without requiring a backend server.

---
## Looks

<h1 align="center">
   <img src="image.png" width="100"/><br/>
</h1>

---

## Quick Start: Run Locally (Preferred)

1. Download `CSIR PYQ PREP.html` from this repository (click `CSIR PYQ PREP.html` and select **Download raw file**, or download the repository ZIP).
2. Open `CSIR PYQ PREP.html` directly in a **Chromium-based browser (preferred)** such as Google Chrome, Brave, or Microsoft Edge for best PDF rendering and IndexedDB performance.
3. No installation, build tools, or local server is required.

---

## Features

- **100% Client-Side PDF Parsing**: Uses PDF.js to map NTA Question IDs, Option 1–4 IDs, PDF page locations, and Final Answer Key entries (including `DROP` questions) locally in your browser.
- **Distraction-Free CBT Workspace**: Features a full-width top question palette strip above a resizable, side-by-side Question Paper PDF viewer and Choice Selection panel.
- **Full Exam & Speedrun Modes**: Simulate standard 180-minute exam conditions across Parts A, B, and C, or run timed sprints (`Full Paper`, `Part A`, `Part B`, or `Part C`) with a live pacing HUD.
- **Official NTA Scoring Engine**: Enforces sequential section attempt caps—first **15 of 20** in Part A (`+2 / -0.5`), **35 of 40** in Part B (`+2 / -0.5`), and **25 of 60** in Part C (`+4 / -1.0`)—flags over-limit responses as *Ignored*, awards bonus marks for official `DROP` entries, and exports a question-by-question CSV scorecard.
- **Offline Local Vault**: Caches uploaded PDFs and parsed answer keys in IndexedDB for instant offline retakes.

---

## How to Use

1. **Obtain Official Documents**: Download the official Chemical Sciences Question Paper PDF and matching Final Answer Key PDF from the [CSIR-HRDG Question Papers & Answer Keys Archive](https://csirhrdg.res.in/Home/Index/1/Default/3545/81).
2. **Step 1 — Upload Question Paper PDF**: Enter a session title and load the official Question Paper PDF.
3. **Step 2 — Attach Official Final Answer Key**: Upload the Answer Key PDF (or paste raw text lines from the key document).
4. **Step 3 — Choose Simulation Mode**: Select **Full Official Exam (180 min)** or **Speedrun Sprint**.
5. **Step 4 — Save & Launch**: Start solving in the split-screen CBT interface and submit to generate your official scorecard.

---

## Keyboard Shortcuts (During Exam)

| Key | Action |
| :--- | :--- |
| `1` – `4` | Select Option 1 to 4 |
| `Left` / `Right` | Previous / Next Question |
| `M` | Mark for Review & Next |
| `C` | Clear Current Response |

---

## Optional: Host on GitHub Pages

1. Upload `CSIR PYQ PREP.html` and `README.md` to the root of your GitHub repository.
2. Open your repository **Settings** and navigate to **Pages** in the left sidebar.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Your live simulator will be accessible at `https://<your-username>.github.io/<repository-name>/CSIR%20PYQ%20PREP.html` (or directly at the root URL if you also keep a copy named `index.html`).

---

## Tech Stack

- **Structure & Logic**: HTML5, Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **PDF Rendering & Text Extraction**: PDF.js (`v3.11.174`)
- **Client Persistence**: Browser IndexedDB

---

## License & Attribution

Licensed under the **Apache License 2.0** (see the `LICENSE` file in this repository).

- **Personal Use**: You are free to download, run, and use this software for your own personal exam preparation.
- **Modification, Hosting & Redistribution (Attribution Required)**: Under the terms of the Apache License 2.0, if you fork, modify, host publicly, or distribute this project beyond personal use, you **must** retain the original copyright and attribution notice, clearly state any modifications made, and link back to the original source repository:

```text
Copyright (c) 2026 Taki_Shiwa
Original Source: https://github.com/TakiShiwa/CSIR-NET-Chemistry-PYQ-Practice-site

```
