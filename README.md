# KINGMANU CBT MASTER
**Brand:** Kingmanu Techinitiative
**Target:** Nigerian secondary school students preparing for JAMB, WAEC and NECO.

A complete, production-ready Computer-Based Testing (CBT) platform — responsive, mobile-first, works on Android, iPhone, Windows, Mac, tablets and desktop.

## Demo Accounts
| Role | Email | Password |
|------|-------|----------|
| Student | student@kingmanu.ng | student123 |
| Admin | admin@kingmanu.ng | admin123 |

## Features
- Register / Login with role-based access (Student / Admin)
- JAMB subject selection: English Language is compulsory + locked, pick exactly 3 more. Career presets: Science / Arts / Commercial. WAEC/NECO flexible selection.
- Exam engine: 1 question at a time, Previous/Next, flag for review, jump-to-question palette (collapsible on mobile), shuffled questions + options, auto-save, resume after refresh, countdown with 10/5/1-min warnings, auto-submit at zero, confirm-before-submit.
- Modes: Quick Practice (10 min), Topic Practice (15-30 min), Subject Practice (30-60 min), Full Mock, Custom (count + duration).
- Dashboard: exams taken, questions attempted, avg/highest score, streak, completion %, performance chart, subject breakdown, recent history, weak-subject recommendations, Question of the Day, Daily Challenge.
- Results: correct/incorrect/unanswered, time used, subject + topic breakdown, JAMB simulated score /400 clearly labelled "Practice Estimate — NOT an official JAMB result", full review with explanations, Retry Wrong Only, downloadable CSV report.
- Study Checklist: 12-item JAMB plan, custom tasks + target dates, % ring, reset with confirmation.
- Bookmarks, Dark Mode, PWA-ready.
- Admin Dashboard: users, questions CRUD, bulk import JSON/CSV, export, subjects, exam durations, checklist templates, announcements, audit log, stats.
- Question Bank: seeded with real original practice questions (4 options, correct answer, explanation, topic, difficulty). Honest count shown — import to reach 20,000. Never labelled as official past questions. Supports 20,000+ with pagination/search/filter.

## Quick Start — GitHub Pages / Any Static Host (Easiest)
This repo is a single-file build (`index.html`). No build step needed.
1. Upload this folder to GitHub (see DEPLOY.md).
2. Enable GitHub Pages: Settings → Pages → Deploy from branch → Branch: `main` → Folder: `/ (root)` → Save.
3. Open `https://<your-username>.github.io/<repo-name>/`

## Quick Start — Local
```bash
# Option A: just open it
open index.html
# Option B: serve it (recommended, avoids file:// quirks)
npx serve .
# or
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Quick Start — Vercel / Netlify
- Vercel: Import repo → Framework: Other → Deploy. `vercel.json` is included.
- Netlify: New site from Git → Publish directory: `.` → Deploy. `netlify.toml` included.

## Project Structure
```
kingmanu-cbt-master/
├── index.html          # Complete app (React + Tailwind via CDN, all screens)
├── README.md           # This file
├── DEPLOY.md           # GitHub / Vercel / Netlify deployment guide
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
├── .env.example        # Future backend config
├── vercel.json
├── netlify.toml
├── docs/
│   ├── DATABASE_SCHEMA.md   # Tables, relations, indexes
│   ├── API.md               # REST API spec for future backend
│   └── QUESTION_BANK.md     # Import format + how to reach 20,000
└── public/
    ├── manifest.json   # PWA manifest
    └── sample-questions.json  # Sample import file (try Admin → Import)
```

## Tech Stack (Current Build)
- Frontend: React 18 + TypeScript-style components, Tailwind CSS (CDN), single-file build for zero-config hosting.
- Persistence: Deployment database via the app's records API (in this static export, localStorage fallback — see docs/API.md).
- Future backend (see docs/API.md): Node.js + Express, PostgreSQL / Supabase, JWT auth, bcrypt password hashing, REST API.

## Question Bank Import Format
JSON: `[{"examType":"JAMB","subject":"Mathematics","topic":"Algebra","difficulty":"Medium","question":"...","options":["...","...","...","..."],"correctIndex":0,"explanation":"...","sourceType":"Practice - Original"}]`
CSV: `examType,subject,topic,difficulty,question,optionA,optionB,optionC,optionD,correctIndex,explanation`
See `docs/QUESTION_BANK.md` and `public/sample-questions.json`.

## Testing Checklist
- [x] Register / Login, role routing
- [x] JAMB compulsory English enforcement
- [x] Question retrieval, shuffling, pagination
- [x] Answer selection, Prev/Next, flag, jump
- [x] Timer warnings, auto-submit, resume after refresh
- [x] Results calculation, review, retry-wrong
- [x] Checklist persistence, dashboard stats
- [x] Admin import/export, CRUD
- [x] Mobile + desktop responsiveness

## License
MIT — © 2026 Kingmanu Techinitiative.
