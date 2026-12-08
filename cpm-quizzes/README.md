# Construction Project Management — Course Quizzes (Lessons 1–5)

Two self-grading, multiple-choice quizzes built from Lessons 1–5.

| File | What it is |
|------|------------|
| `index.html` | Landing page — links to both quiz sets. **This is the page you share with students.** |
| `quiz-set-a.html` | Quiz Set A — 25 questions across Lessons 1–5 |
| `quiz-set-b.html` | Quiz Set B — a different 25 questions across the same lessons |
| `vercel.json` | Vercel config (clean URLs) |
| `screenshots/` | Drop your Google Docs screenshots here (`step-1.png` … `step-6.png`) for the "How to use a Google Doc" guide on the landing page — see `screenshots/README.txt` |

Features: instant per-question feedback, live score/progress, final results card, unlimited retakes, and answer options that **shuffle on every load** (so the correct answer isn't always in the same spot).

---

## Deploy to Vercel

### Option 1 — Drag & drop (no install, easiest)
1. Go to **https://vercel.com** and sign in (free Hobby plan; sign up with GitHub/Google/email).
2. Click **Add New… → Project → Deploy** (or use https://vercel.com/new).
3. Drag the **`cpm-quizzes` folder** onto the upload area.
4. Click **Deploy**. In ~20 seconds you get a public URL like
   `https://cpm-quizzes.vercel.app`.

### Option 2 — Vercel CLI (from this folder)
```bash
npm i -g vercel        # one-time install
cd cpm-quizzes
vercel                 # follow prompts; first run links the project
vercel --prod          # promote to the production URL
```

### Option 3 — GitHub + Vercel (best if you'll edit later)
1. Put this folder in a GitHub repo.
2. In Vercel: **Add New → Project → Import** the repo → **Deploy**.
3. Every push auto-redeploys.

> No build step is needed — it's plain static HTML, so framework preset = **Other**.

---

## Share with students
- Send them the **base URL** (e.g. `https://cpm-quizzes.vercel.app`) — that opens `index.html`, where they pick Set A or Set B.
- Direct links also work: `…/quiz-set-a` and `…/quiz-set-b` (clean URLs are enabled).
- Works on phones, tablets, and laptops; nothing to install.
- Optionally make a QR code of the URL for slides/handouts.

## Editing questions
Open a quiz file and edit the `questions` array near the bottom (`<script>`). Each entry:
```js
{ section: "Lesson 1 — …", q: "Question text?",
  options: ["A","B","C","D"], answer: 1,   // answer = 0-based index of the correct option
  feedback: "Shown after answering." }
```
Set `answer` to the index of the correct option **as written** — the app shuffles display order automatically.
