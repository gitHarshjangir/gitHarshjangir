# Harsh Jangir

**AI Engineer (fresher) · Final-year MSc, AI & Data Science · Guru Jambheshwar University, Hisar, India**

I build AI tools that turn messy real-world input into reliable output, and I measure how often they are wrong.

🟢 **Open to full-time AI Engineer / LLM Application roles** · Remote or India

📄 **[Resume (PDF)](Harsh_Jangir_Resume_AI_Engineer.pdf)** · [LinkedIn](https://www.linkedin.com/in/harsh-jangir-i369)

---

## Featured work

### [GP++](https://github.com/gitHarshjangir/gp-plus-plus)
Runs a whole Windows PC with a game controller and your voice. Hold a button, speak, and the prompt is typed into Claude, ChatGPT or any other program. A cheap USB gamepad is enough.
- Speech is understood **on the PC itself**, in English and Hinglish: a small model writes at once, a large one corrects it a few seconds later
- **362 unit tests**, and a self-test that runs the whole app on the real screen: **134 of 134** checks passed
- Free and open source, [download for Windows](https://github.com/gitHarshjangir/gp-plus-plus/releases/latest). Built with Claude Code

`Python` `PySide6 (Qt Quick)` `OpenGL` `whisper.cpp` `CTranslate2` `Windows API`

### [Invoice PDF → Excel Extractor](https://github.com/gitHarshjangir/invoice-extractor-demo)
Turns digital and scanned invoices into clean Excel with no per-supplier templates. Every row gets a status (OK / OCR - VERIFY / NEEDS REVIEW / FAILED), so users know what to trust.
- Tested on **77 real invoices** (1980s fax scans, multi-page broadcast bills, German/French multi-tax, Indian GST, corrupted files)
- **591 of 693** header values right, 97 flagged for review, **1** wrong without a warning
- Offline OCR (RapidOCR) with rotation handling, position-aware table parsing, math-based validation, pytest suite

`Python` `pdfplumber` `RapidOCR` `Streamlit` `pytest`

---

## Skills

| Area | Tools |
|---|---|
| AI / ML | Python, scikit-learn, NLP, LLM APIs, tool calling, AI agents, OCR, document data extraction, model evaluation |
| Data | pandas, NumPy |
| Apps | Streamlit, React, Vite, PWAs |
| Backend & cloud | Node.js, REST APIs, Vercel serverless, Supabase (Postgres, Auth), Cloudflare R2 / S3 |
| Workflow | Git, pytest, AI-assisted development with Claude Code |

## How I work

I ship working tools, test them on real data, and write down the limits honestly. I use AI coding assistants daily to move fast, and I review and test what they produce.
