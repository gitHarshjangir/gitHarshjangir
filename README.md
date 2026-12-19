# Harsh Jangir

**AI Engineer (fresher) · Final-year MSc, AI & Data Science · Guru Jambheshwar University, Hisar, India**

I build AI tools that turn messy real-world input into reliable output, and I measure how often they are wrong.

🟢 **Open to full-time AI Engineer / LLM Application roles** · Remote or India

📄 **[Resume (PDF)](Harsh_Jangir_Resume_AI_Engineer.pdf)** · [LinkedIn](https://www.linkedin.com/in/harsh-jangir-i369)

---

## Featured work

### [Invoice PDF → Excel Extractor](https://github.com/gitHarshjangir/invoice-extractor-demo)
Turns digital and scanned invoices into clean Excel with no per-supplier templates. Every row gets a status (OK / OCR - VERIFY / NEEDS REVIEW / FAILED), so users know what to trust.
- Tested on **77 real invoices** (1980s fax scans, multi-page broadcast bills, German/French multi-tax, Indian GST, corrupted files)
- **591 of 693** header values right, 97 flagged for review, **1** wrong without a warning
- Offline OCR (RapidOCR) with rotation handling, position-aware table parsing, math-based validation, pytest suite

`Python` `pdfplumber` `RapidOCR` `Streamlit` `pytest`

### [Hinglish Voice Receptionist](https://github.com/gitHarshjangir/voice-receptionist) · in progress
Books, moves and cancels clinic appointments in Hindi, English and Hinglish. The LLM talks, the code decides: nothing is saved without a clear yes, and dates and Hindi clock words are parsed in code. Works in text today, speech is next.
- Eval of **50 scripted conversations**, judged by what is in the database, not by what the AI says

`Python` `Gemini` `Tool calling` `SQLite` `pytest`

### [Bug-Fix Agent](https://github.com/gitHarshjangir/bugfix-agent) · in progress
Reads a bug report, finds the code, writes a fix and runs the tests in a locked-down Docker container. A person decides whether to merge.
- Eval of **30 seeded bugs**, each judged by a hidden test the agent never sees. Not yet run with a real model

`Python` `Gemini` `AI agents` `BM25 code search` `Docker`

---

## Skills

| Area | Tools |
|---|---|
| AI / ML | Python, scikit-learn, NLP, LLM APIs, tool calling, AI agents, OCR, document data extraction, model evaluation |
| Data | pandas, NumPy |
| Apps | Streamlit, React, Vite, PWAs |
| Backend & cloud | Node.js, REST APIs, Vercel serverless, Supabase (Postgres, Auth), Cloudflare R2 / S3 |
| Workflow | Git, pytest, AI-assisted development with Claude Code |

## Currently working on

- **Voice Receptionist:** adding speech, and publishing the full eval results
- **Bug-Fix Agent:** running the 30-bug eval and opening draft pull requests

## How I work

I ship working tools, test them on real data, and write down the limits honestly. I use AI coding assistants daily to move fast, and I review and test what they produce.
