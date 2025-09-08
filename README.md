# JobFit AI — Resume ↔ JD Matcher

A client‑side AI app that helps job seekers evaluate how well their resume matches a job description, highlights missing skills, and generates a tailored cover letter. Built entirely with **HTML, TailwindCSS, JavaScript, and TensorFlow.js**, so it runs 100% in the browser — perfect for **GitHub Pages** deployment.

---

## 🚀 Features
- **Semantic similarity scoring** between resume and JD using TensorFlow.js Universal Sentence Encoder.
- **Keyword coverage analysis** — highlights present vs. missing skills.
- **Tailored cover letter generation**:
  - Offline template (runs fully in browser).
  - Optional integration with any **OpenAI‑compatible API** (supply your own key in settings).
- **PDF export** — one‑click print/save report.
- **Privacy‑first**: no server, no tracking, all processing is local.

---

## 🛠️ Tech Stack
- **Frontend**: HTML5, TailwindCSS (CDN)
- **AI/NLP**: TensorFlow.js + Universal Sentence Encoder (browser)
- **Optional LLM**: OpenAI‑compatible APIs (e.g., OpenAI, Groq, Mistral, local models with an API wrapper)

---

## 📂 Project Structure
```
jobfit-ai/
├── index.html   # Main app (all-in-one)
└── README.md    # Project info (this file)
```

---

## 🔧 Setup & Deployment
### Local Run
1. Clone the repo:
   ```bash
   git clone https://github.com/Darshana-Khedkar/jobfit-ai.git
   cd jobfit-ai
   ```
2. Open `index.html` in your browser. That’s it!

### Deploy on GitHub Pages
1. Push the repo to GitHub under the name **`jobfit-ai`** (not `.github.io`).
2. Go to **Settings → Pages**.
3. Under **Build and Deployment**, set:
   - Source: `main`
   - Folder: `/ (root)`
4. Save → Wait a minute → App will be live at:
   ```
   https://Darshana-Khedkar.github.io/jobfit-ai/
   ```

---

## 📊 Usage
1. Paste your **resume text** into the left panel.
2. Paste a **job description** into the right panel.
3. Click **Analyze Match** → view score, present vs. missing keywords.
4. Click **Generate Cover Letter**:
   - If no API key is set → uses offline smart template.
   - If API key is set → generates with LLM.
5. Click **Export PDF** to save your report.

---

## 🔐 API Settings (Optional)
- Click **API settings** → enter:
  - Base URL (default: `https://api.openai.com/v1`)
  - API Key (`sk-...`)
  - Model (e.g., `gpt-4o-mini`)
- Saved in **localStorage only** (never uploaded).

---

## 🧩 Future Enhancements
- Add **project presets** (auto-fill resume with projects).
- Add **STAR bullet generator** for resumes.
- Support **multiple resumes / JDs** comparison.
- Option to host a small **Spring Boot backend** for storing results.

---

## 📜 License
MIT — free to use, modify, and share.

---

### 🙌 Credits
Built with ❤️ by [Darshana Khedkar](https://Darshana-Khedkar.github.io) — showcasing AI + web integration for career tools.
