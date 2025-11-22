# Pure Web Cricket Dashboard

Lightweight web application that talks directly to the CricketData API through a tiny Express proxy and renders everything on the client with vanilla JavaScript. No MongoDB, no templating engine, just a static experience that can be hosted anywhere.

## Features
- **Live Matches** - pull the most recent knock-out fixtures directly from CricketData.
- **Scorecards** - show per-innings summaries with status strings returned by the API.
- **Interactive filters** - match/scorecard type pickers plus animated skeleton states between refreshes.
- **Auto refresh controls** - toggle timed refreshes with a live countdown or fetch on demand.
- **Graceful fallbacks** - clear messaging when an API key is missing or the upstream API is unavailable.

## Tech Stack
- Express 5 for static hosting plus the `/api/dashboard` proxy.
- Axios-based `cricketDataService` that injects your API key.
- Vanilla JS (no frameworks) and CSS for the UI.

## Getting Started
1. **Install dependencies**
   ```bash
   npm install
   ```
2. **Configure environment**
   - Copy `.env.example` to `.env`.
   - Fill in `CRICKETDATA_API_KEY` and optionally override `CRICKETDATA_API_BASE`.
3. **Run the dev server**
   ```bash
   npm run dev
   ```
   Navigate to `http://localhost:4000`. The same command works for production via `npm start`.

## Environment Variables
| Name | Description |
| --- | --- |
| `PORT` | Port for Express (defaults to 4000). |
| `CRICKETDATA_API_KEY` | Required to access CricketData. Generate one from [cricketdata.org](https://cricketdata.org/) (or a compatible CricAPI key). |
| `CRICKETDATA_API_BASE` | Base URL for the upstream API. Defaults to `https://cricketdata.org/api`. |

## Project Structure
```
public/
  css/styles.css   # styling shared by the SPA
  js/app.js        # client-side logic that calls /api/dashboard
  index.html       # markup shell
src/
  services/cricketDataService.js
  app.js           # Express app + /api/dashboard route
  server.js        # Entry point
```

## Notes
- All rendering happens in the browser, so the server never stores or caches data. If you need persistence, plug in your own cache layer in `app.js`.
- The `/api/dashboard` route is intentionally simple; extend it with extra endpoints if you need squads, venues, and similar data.
