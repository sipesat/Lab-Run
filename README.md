# PACEUP — Your Personal Running Coach (Static HTML Edition)

PACEUP is a responsive, single-page running companion built around **`index.html`** with plain HTML, CSS, and JavaScript. It does not require Next.js, React, Node.js, npm, a build step, or an API key for its core features.

## Features

- Personal running assessment and four-week starter training plan
- Dashboard with weekly/monthly mileage, average pace, run streak, and weekly chart
- Training plan with completion toggles
- Pace calculator with approximate race-time estimates
- Manual run log with automatic pace calculation, edit, and delete
- Professional coaching workspace with next-session briefing and warm-up/main-set/cool-down guidance
- Recovery check-in summary using recent self-reported sleep, fatigue, and soreness
- Seven-day training volume comparison and data-aware coaching observations
- Coaching chat with contextual rule-based responses and suggested prompts
- Performance analytics using real user-entered run data
- Recovery and wellness check-ins
- Achievement milestones and XP
- LocalStorage persistence, JSON export, and JSON import
- Responsive layout for desktop and mobile

## Project structure

```text
paceup/
├── index.html       # Main application (HTML + CSS + JavaScript)
├── vercel.json      # Static hosting configuration
└── README.md        # Setup and deployment guide
```

## Run locally

You can open `index.html` directly in a modern browser. For a local web server, use VS Code Live Server or run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to Vercel

1. Create a GitHub repository.
2. Upload `index.html`, `vercel.json`, and `README.md` to the repository root.
3. In Vercel, select **Add New → Project** and import the repository.
4. Select **Other** as the Framework Preset.
5. Leave Build Command and Output Directory empty; no build is required.
6. Deploy. Vercel serves the root `index.html` file.

## Data and privacy

The app stores the profile, runs, training plan, recovery check-ins, and coach chat in the current browser's LocalStorage. Data is not synced between browsers or devices. Use Settings → Export backup to save a JSON copy. Clearing browser storage may remove local data.

## Notes and limitations

- The coach uses local rule-based responses. It is not connected to a live AI model and does not send user data to a server.
- Coach observations are based only on information the user has entered. Missing data is not inferred.
- Recovery indicators are self-reported wellness summaries, not medical readiness scores or diagnoses.
- The training plan is a general starter template, not an individualized prescription from a certified coach.
- Pace zones are not laboratory-measured training zones. Race estimates are approximate projections.
- No GPS/live tracking, Garmin/Strava import, account login, or cloud synchronization is included in this static edition.
- Stop exercising and seek medical assessment for chest pain, faintness, severe or unusual shortness of breath, sharp/worsening pain, or other concerning symptoms.
