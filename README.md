# 🎯 AI Job-Hunting Platform

An autonomous job-search pipeline with a real-time dashboard. A background daemon finds and scores fresh software roles against my profile with Google Gemini, prepares an application pack for each one, and pings me when something is worth acting on. The dashboard is where I review, apply and track everything.

**[▶ Try the live demo](https://job-hunting-eosin.vercel.app/?demo=1)** · runs the full interface on invented sample data, no sign-in, nothing real or saved

| Dashboard | Job board |
| :-: | :-: |
| ![Dashboard with live telemetry and today's top moves](docs/screenshots/dashboard.webp) | ![Job board with an apply-today ranking, closing-soon and follow-up panels](docs/screenshots/job-board.webp) |
| **Application tracker** | **On mobile** |
| ![Application tracker with status distribution](docs/screenshots/application-tracker.webp) | <img src="docs/screenshots/mobile.webp" alt="Dashboard on a phone" width="220"> |

## What it does

- **Finds jobs.** A scraper runs on a schedule (a GitHub Action daily, plus the local daemon) across job boards, and keeps only current listings.
- **Scores them.** Each posting is evaluated by Google Gemini against my CV for fit and skill gaps.
- **Prepares the application.** Every promising job gets an *apply pack*: a tailored cover note, answers to common form questions, and a private CV download.
- **Ranks my day.** "Apply today: your top 5" is ranked by fit, deadline and competition. Closing-soon and follow-up-due panels keep me from missing anything.
- **Tracks the pipeline.** Application tracker, networking CRM, interview coach and mock interviews, salary and company intelligence, offer negotiation helper.
- **Reaches me where I am.** A WhatsApp daily digest, and a chat panel wired to the local agent through Supabase Realtime.

## Architecture

```
 Job boards ──► Scraper (Node.js, cron / GitHub Actions)
                      │
                      ▼
        Daemon (Node.js) ── Gemini evaluation ── WhatsApp digest
                      │
                      ▼
          Supabase (PostgreSQL + Realtime + Auth, row-level security)
                      ▲
                      │
        React dashboard (Vite, Recharts) on Vercel
```

| Part | Folder | Notes |
| --- | --- | --- |
| Daemon and scrapers | `inbox-agent/` | Node.js, Puppeteer, `node-cron`, Gemini SDK |
| Dashboard | `dashboard/` | React 19, Vite, Recharts, Supabase client |
| Database | `supabase/migrations/` | Tables, row-level-security lock-down |
| Scheduled scrape | `.github/workflows/scraper.yml` | Daily at 08:00 UTC, also runnable by hand |

## The recruiter demo

Open the dashboard with `?demo=1` and it runs the whole real interface on an **in-memory fake database**: no network requests, no sign-in, no personal data. Everything you see is invented sample data, and the AI commander is switched off (it talks to my local agent in the real app). The code is in `dashboard/src/demo/`.

## Run it yourself

**Requirements:** Node.js 18+, a Supabase project, a Google Gemini API key.

1. **Database.** Run the files in `supabase/migrations/` in the Supabase SQL editor, in order.
2. **Daemon.**
   ```bash
   cd inbox-agent
   npm install
   cp .env.example .env   # add SUPABASE_URL, SUPABASE_KEY, GEMINI_API_KEY
   node index.js
   ```
3. **Dashboard.**
   ```bash
   cd dashboard
   npm install
   echo "VITE_SUPABASE_URL=..." > .env   # plus VITE_SUPABASE_ANON_KEY
   npm run dev
   ```

Personal files (`candidate_profile.json`, `resumes/`, the WhatsApp session) are git-ignored. You supply your own.

## Security notes

This project handles personal data, so it is built defensively:

- The dashboard sits behind **Supabase Auth**; row-level security is on every table (`supabase/migrations/…_lock_down.sql`).
- CV and cover-letter downloads **fail closed** when there is no verified identity.
- A command-injection bug in the chat daemon was fixed, the chat-to-WhatsApp relay is disabled, and posting links are rendered only if they are `http(s)`.
- Secrets live in `.env` files and are never committed.

## Tech stack

React · Vite · Recharts · Node.js · Puppeteer · `node-cron` · Google Gemini · Supabase (PostgreSQL, Realtime, Auth) · GitHub Actions · Vercel · optional local Ollama for the quick-answer panel

---

Built by [Laila Mohamed Fikry](https://my-portfolio-mm2c.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/laila-mohamed23/)
