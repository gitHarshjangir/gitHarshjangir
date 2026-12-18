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

### [Osho Player](https://github.com/gitHarshjangir/Osho-player) · [live app](https://oshoplayer.vercel.app)
Installable audio-streaming PWA that I use every day: accounts, premium access, signed-URL streaming, ambient sound mixer, push notifications and an admin portal.

`React` `Vite` `Supabase` `Cloudflare R2` `Vercel serverless` `Web Push`

### [Ayur-Healbot](https://github.com/gitHarshjangir/Ayur-Healbot)
Symptom-based disease classifier (Naive Bayes, 132 features, 41 classes) with Ayurvedic remedy notes. Learning project, documented with its limits.

`scikit-learn` `pandas` `Streamlit`

### [Song Recommendation System](https://github.com/gitHarshjangir/song-recommendation-system)
Content-based recommender for classic Hindi songs using TF-IDF and cosine similarity.

`scikit-learn` `Streamlit`

---

## Skills

| Area | Tools |
|---|---|
| AI / ML | Python, scikit-learn, NLP, LLM APIs, OCR, document data extraction, model evaluation |
| Data | pandas, NumPy |
| Apps | Streamlit, React, Vite, PWAs |
| Backend & cloud | Node.js, REST APIs, Vercel serverless, Supabase (Postgres, Auth), Cloudflare R2 / S3 |
| Workflow | Git, pytest, AI-assisted development with Claude Code |

## Currently working on

- Adding an **LLM fallback** to the invoice extractor, with an evaluation of rule-based vs LLM vs hybrid (accuracy, cost, speed)
- A **RAG + agent** project that matches job descriptions to a candidate profile

## How I work

I ship working tools, test them on real data, and write down the limits honestly. I use AI coding assistants daily to move fast, and I review and test what they produce.
