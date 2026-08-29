# AI CareerKit

Your AI-powered career advantage — an AI career platform with a resume builder,
ATS resume checker, cover letter generator, interview practice, job description
analyzer, LinkedIn bio generator, and career roadmap tool.

## This project works immediately — no setup required

Every page is a plain `.html` file. There is nothing to install and nothing to
build. All the "AI" features run in a realistic **demo mode** out of the box
(see "How the AI works" below), so you — or anyone — can open the site and use
every tool right away, with zero API keys.

## How to view it right now

**Easiest:** double-click `index.html` and it opens in your browser. A couple
of things (like `fetch` calls) work best served over a local server rather
than opened as a raw file, so if something looks off, use one of these instead:

- **VS Code:** install the "Live Server" extension, right-click `index.html` → "Open with Live Server"
- **Python installed:** open a terminal in this folder and run `python3 -m http.server 5500`, then visit `http://localhost:5500`
- **Node installed:** run `npx serve .` in this folder

## How to deploy it for free (get a real public link)

Any static hosting works since there's no build step:

1. **Netlify (drag & drop):** go to app.netlify.com/drop and drag this whole
   folder onto the page. You'll get a live URL in seconds.
2. **Vercel:** create a free account, "Add New Project", import this folder
   (or connect it to a GitHub repo), deploy with default settings.
3. **GitHub Pages:** push this folder to a GitHub repo, then in the repo's
   Settings → Pages, set the source to the `main` branch root.

No environment variables or build commands are needed for these steps.

## Project structure

```
index.html              Homepage
ats-checker.html         ATS Resume Checker
resume-builder.html      AI Resume Builder
cover-letter.html        Cover Letter Generator
interview.html           Interview Practice
job-analyzer.html        Job Description Analyzer
linkedin-bio.html        LinkedIn Bio Generator
career-roadmap.html      Career Roadmap
dashboard.html           Dashboard (demo data)
pricing.html             Pricing page
privacy.html / terms.html / contact.html
css/style.css            Design system (all styling)
js/main.js               Shared UI (nav, toasts, modals, score rings)
js/ai-service.js         AI service layer — routes to live backend or demo mode
js/ai-mock.js            Realistic demo "AI" logic (works with zero API keys)
js/config.js             Set your backend URL here later (optional)
server/                  OPTIONAL Node backend to connect a real AI provider
.env.example             Template for the optional backend's API key
robots.txt / sitemap.xml SEO configuration
```

## How the AI works (demo mode vs. live mode)

Right now, every tool uses `js/ai-mock.js` — rule-based logic that reads your
resume/job description text and produces realistic scores, keyword matches,
rewritten bullet points, cover letters, interview feedback, etc. It is not a
placeholder that just says "coming soon" — it genuinely analyzes what you type.

When you're ready to connect a **real AI model** later:

1. Deploy the optional backend in `/server` (Render, Railway, Fly.io, or any
   Node host all have free tiers). It keeps your real API key on the server,
   never in the browser.
2. Copy `.env.example` to `server/.env` and add your Anthropic API key.
3. Open `js/config.js` and set `AI_BACKEND_URL` to your deployed backend's URL.

That's it — no other file needs to change. If the backend is ever unreachable
or unset, the site automatically falls back to demo mode instead of breaking.

## Accounts / login

There's no login yet — every tool works without an account, per the freemium
design (3 free analyses/day, shown in the navbar/dashboard). The code is
structured so a real auth provider (e.g. Clerk, Auth0, Firebase Auth, or a
custom backend) can be dropped in later to let people save resumes and
analyses to a real account — the Dashboard page already shows what that will
look like.

## Payments

The Pricing page displays Free / Pro / Yearly plans, but the "Upgrade" button
intentionally does not charge anyone yet — it's wired to show a message
instead. When you're ready to accept real payments, connect a provider like
Stripe or Razorpay to that button.

## Notes

- No copyrighted images, fonts, or third-party brand assets are used — icons
  are hand-drawn SVGs, fonts are open-source (Google Fonts: Fraunces, Inter,
  JetBrains Mono).
- Uploaded/pasted resumes are not stored anywhere unless you build out the
  "save" feature with a real backend — right now results only live in the
  browser tab.
- Built mobile-first and tested down to 360px width; no horizontal scrolling.


## V2 launch-ready upgrades

- Premium SaaS visual system and responsive layouts.
- 3-step ATS checker flow with drag/drop upload UI, results dashboard, strengths, gaps and Fix My Resume flow.
- 8-step resume builder with live preview, Modern / Classic / Minimal templates, add/delete entries and AI wording improvement.
- Interview practice with per-answer scoring dimensions and session summary.
- Job analyzer with optional resume matching and job snapshot.
- Personalized cover letter inputs with resume/background and tone controls.
- Shared 3 AI analyses/day free usage counter persisted per browser day.
- Pro pricing is displayed at ₹99/month, but billing is intentionally not enabled in the MVP.
- Clean production URLs are supported through `_redirects` (Netlify) and `vercel.json` (Vercel).
- API keys remain server-side; frontend config contains only a backend URL.
- AI prompts explicitly prohibit invented achievements, metrics, skills or experience.
