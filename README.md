# Ledger: Bookkeeping for Small Food Businesses

A mobile-first web app that lets small food businesses (caterers, market stalls, home kitchens) keep their own books: sales, overhead, ingredient stock, recipe costing and per-event profit, without needing accounting knowledge.

**Live demo:** _add your Netlify URL here_

<!-- Add 2-3 phone screenshots here, e.g. ![Home](docs/home.png) -->

## Why I built it

Most bookkeeping tools assume you know accounting. Small food sellers usually track things in notebooks, and their real questions are practical: *What did that event actually cost me? Is this dish profitable? Do I need to buy more flour?* This app is built around those questions.

## Features

- **Sales:** log individual sales, or a single **day total** when it's too busy to record each one.
- **Expenses with guided overhead categories:** fuel & delivery, rent, utilities, wages, ingredients & packaging, equipment, insurance, marketing, fees, bank charges, taxes. Each category shows hints so owners know what belongs where.
- **Ingredients:** stock levels, cost per unit, low-stock warnings, and **pack-size conversion** (buy 400g bags, enter the pack price and the app works out the cost per gram, restock by entering "2 packs", recipes use grams). Waste/spoilage logging keeps stock honest.
- **Recipe costing:** build a dish from ingredients, see cost per serving and margin, and get a non-blocking suggestion of how many portions current stock allows and which ingredient is the bottleneck.
- **Events:** track the cost and income of a single job (wedding, market day) to see its real profit or loss.
- **Accounts with private data:** email + password or magic link; each user's ledger is isolated at the database level.
- **Theming:** 9 coordinated themes (including 2 dark) plus accent colors and a custom color picker. Money-in/money-out colors stay fixed so they always read the same way.
- **Built for iPhone:** fixed header and persistent Home bar (no scrolling to navigate), safe-area handling for notch and home indicator, 16px inputs to prevent iOS zoom-on-focus.

## Tech stack

| Layer | Choice |
| --- | --- |
| Frontend | React 18, Vite, lucide-react |
| Backend | Supabase (Postgres, Auth, Row Level Security) |
| Hosting | Netlify (continuous deploy from GitHub) |

## Engineering notes

- **Row Level Security:** the `ledger_data` table has policies so `auth.uid() = user_id`. Isolation is enforced in the database, not just hidden in the UI.
- **Money handling:** transaction amounts are rounded to the cent when saved (`round2`) to avoid floating-point drift. Per-unit ingredient costs keep 6 decimals (`round6`), since a gram of flour costs a fraction of a cent, and are displayed with extra precision when under 1.
- **Theming via CSS variables:** the whole palette is driven by custom properties set from a theme object, so switching themes repaints everything without per-component logic.
- **Debounced autosave:** edits are written to Supabase ~400 ms after the last change.

## Trade-offs and what I'd do next

- Each user's data is stored as **one JSONB document**. That kept the build simple, but it means last-write-wins if the same account edits from two devices at once, and no relational queries or reporting in SQL. Next step: normalize into `transactions`, `ingredients`, `recipes`, `events` tables.
- The UI lives in a single large `App.jsx`; I'd split it into components and add tests around the costing and stock logic.
- No offline support yet; a service worker/PWA manifest would suit a market-stall use case.
- Planned: CSV export, date-range reports, per-dish profitability view.

## Run it locally

```bash
npm install
cp .env.example .env    # add your Supabase URL and anon key
npm run dev
```

Run `supabase.sql` in your Supabase project's SQL Editor to create the table and policies. In Supabase > Authentication > URL Configuration, set your site URL so magic links redirect correctly.

## Deploy

Push to GitHub, import the repo in Netlify (build `npm run build`, publish `dist`), and add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as environment variables.
