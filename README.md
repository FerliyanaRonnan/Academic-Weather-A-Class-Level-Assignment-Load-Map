# Academic Weather: A Class-Level Assignment Load Map

STACK 2026 (GDGoC ITB), Semifinal Phase. Case 1: Smarter Campus and Learning.
Team: whenyaaa (FMIPA, State University of Surabaya, Data Science program).

Academic Weather turns the assignment load of a class into a weekly forecast
(sunny, cloudy, stormy) that students can see early and lecturers can check
when they set a deadline.

## Demo access

- Live demo (Vercel): [PASTE VERCEL URL]
- Accounts: no real login. On the first screen, choose one of three demo roles
  (student, lecturer, program coordinator).
- No credentials, API keys, or secrets are needed or stored in this repository.

## Run locally

Requirements: any modern browser (Chrome, Edge, Firefox, Safari). No build step,
no dependencies to install.

    git clone [PASTE REPO URL]
    cd [REPO FOLDER]
    # Option 1: open index.html in a browser
    # Option 2: serve it locally
    python3 -m http.server 8000   # then open http://localhost:8000

Internet access is only needed to load Google Fonts; the page still works with
fallback fonts if offline.

## Current state

The prototype is a single-page web app (HTML, CSS, JavaScript) that runs in the
browser. All data is simulated and saved in the browser's localStorage only.
There is no server, database, or real authentication.

Working: three role views, weekly weather map, deadline entry with automatic
merging, lecturer check (suggests a lighter week), coordinator summary
(simulated), opportunities feed with fit score, calendar, habits, goals,
schedule planner.

## Known limitations and simulated parts

- All class data is simulated; eleven simulated classes, only one holds entries
  typed in the prototype.
- Demo accounts only; no campus sign-in and no server-side access control.
- Entries are stored per browser, so they are not shared between users.
- The coordinator weekly summary is simulated; nothing is sent.
- Weather thresholds (1 course or fewer sunny, 2 cloudy, 3 or more stormy) are
  provisional and not validated with real users.
- No usability testing with real users has been done yet.
- Schedule planner: in the Vercel deployment the AI is not active, and the
  planner produces a simple rule-based plan (built, not yet validated). The
  AI version works only in the copy hosted on the claude.ai artifact platform;
  if an AI request fails there, an error message is shown.

## Third-party resources

- Lucide icons (ISC License), inline SVG.
- Google Fonts: Baloo 2 and Plus Jakarta Sans (SIL Open Font License).
- Hosting: Vercel (demo); claude.ai artifact platform (earlier version with AI planner).
- SSO UNESA portal: layout and colour inspiration only; no assets or code used.

## Material AI assistance

- Claude (Anthropic), chat assistant: [STATE ACCURATELY: evaluating feature
  ideas, proofreading the proposal, and any code or features it wrote].
- Gemini in Google Colab: help with debugging code.
- Claude (Anthropic) inside the product: optional AI schedule planner, active
  only in the claude.ai-hosted version.

The team reviews, tests, and takes responsibility for the work.

## Versions and Final Day changes

- Starting version (Build Session check-in): [COMMIT HASH OR TAG, DATE]
- Final version: [COMMIT HASH OR TAG, DATE]
- Changes during Final Day: [SUMMARIZE AT CUTOFF]

## Member contributions

- Muhammad Khanza Fauqal Fathan Latuharhary (team leader): team coordination
  and submissions; proposal; declaration of originality.
- Ferliyana Ronnan: web prototype development; proposal and abstract writing.
- Letisia Victoria Pasaribu: visual design; team video.
- Ricky: proposal.
