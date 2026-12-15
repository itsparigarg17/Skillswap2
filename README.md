[README.md](https://github.com/user-attachments/files/36375767/README.md)
# SkillSwap — Peer Skill Exchange & Time-Credit Platform

SkillSwap lets students teach skills they know and learn skills from other students without paying money. Members exchange **time credits** instead. There is no login: switch between five fictional demo members from the header dropdown.

**Roll number:** 2601030016 (shown on the landing page; change it in `src/config.js`)

## Features
- **Skill Marketplace** — 13 demo offers; search by skill or mentor, category and level filters, and four sorts (lowest/highest cost, highest/lowest rating), all working together. Offers with no free slots show FULLY BOOKED.
- **Credit Wallet** — balance, starting credits, total earned and spent, and the full transaction ledger. Balance is always starting credits plus the signed ledger.
- **Session Booking** — rejects insufficient credits, unavailable or past slots, a fourth active booking, overlapping sessions and booking your own offer. Credits are deducted at booking; the mentor is paid only on completion.
- **My Sessions** — Booked, Completed and Cancelled sessions. Cancelling at least 2 hours before the start refunds 100%; later cancellations refund 50% rounded down. Completed sessions can be rated once (1–5).
- **Mentor Desk** — create validated offers with future, non-duplicate slots; see bookings on your offers; mark a session completed only after its start time.
- Data persists in browser Local Storage (`skillswap.state.v1`); corrupted data falls back to the seed data. A **Reset demo data** button (with confirmation) restores it.

## Technologies
React 18, Vite 5, JavaScript, plain CSS, Local Storage. No backend, database, API key or login.

## Project structure
```
src/
  config.js      roll number
  logic.js       all business logic (booking, cancel, complete, rate, offers, balance, search)
  App.jsx        UI and pages
  main.jsx       entry point
  styles.css     styling
test/logic.test.js   automated tests (node:test)
netlify.toml         Netlify build + SPA redirect
```

## Run locally
```
npm install
npm run dev        # development server
npm test           # business-logic tests
npm run build      # production build into dist/
npm run preview    # preview the production build
```

## Deploy to Netlify
1. Push this repository to GitHub.
2. On Netlify choose **Add new site → Import an existing project → GitHub** and select the repository.
3. Build command: `npm run build`. Publish directory: `dist` (already set in `netlify.toml`, which also adds the SPA redirect).
4. Click **Deploy**. The site opens without any login.

## Known limitations
- Local Storage is not secure or tamper-proof; this is an educational demo with fictional members.
- Seed time slots are generated relative to the first load. Use **Reset demo data** to regenerate them.
- Times use the browser's time zone.
- Dark mode, CSV export, a mentor leaderboard and a calendar view are not included.
