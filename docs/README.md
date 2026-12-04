# CleanConnect research docs

Research for **CleanConnect**: a mobile-first, installable web app (PWA) on Netlify where homeowners, Airbnb hosts and property managers in South Florida find and book cleaning professionals. Backend: Supabase (database and auth), Stripe Connect (payments), Netlify Functions (server code), and an Agent Console that uses the Claude API.

This folder is context for the team of agents that will build the app. Researched 2026-12-04 from official docs (Netlify, Supabase, Stripe, MDN, Claude API, GitHub REST API) and public market pages. Each file cites its sources.

| # | File | Topic |
|---|---|---|
| 1 | [01-business-model.md](01-business-model.md) | Customers, services, South Florida prices, competitors' fees, recommended fees and memberships, Stripe Connect flow, Florida tax and legal questions |
| 2 | [02-pwa-installability.md](02-pwa-installability.md) | Install requirements on Android and iPhone, manifest, service worker rules, iOS push limits, when to use Capacitor |
| 3 | [03-architecture.md](03-architecture.md) | Static site + Netlify Functions + Supabase + Stripe; function time and size limits; Blobs; environment variables; data model and RLS; `netlify.toml` |
| 4 | [04-agent-console.md](04-agent-console.md) | Agent list, chat via a Function, propose → approve → commit → redeploy, security (password gate, one-repo token, path allow-list, no browser secrets, rate limits), long jobs with background functions |
| 5 | [05-testing-accessibility.md](05-testing-accessibility.md) | Test layers and tools, Agent Console security tests, WCAG 2.2 AA checklist, definition of done |

## Key decisions

1. **PWA first.** Installable on Android (WebAPK, custom install button) and iPhone (Share → Add to Home Screen). Add Capacitor later, cleaners' app first, only if location check-in or App Store presence is needed.
2. **Browser talks to Supabase directly** with the publishable key, protected by Row Level Security. Money, secrets and admin actions go through Netlify Functions.
3. **Stripe Connect destination charges**: customer booking fee (~5%) plus cleaner commission (~12%); memberships later. Booking status changes only from Stripe webhooks.
4. **Agent Console**: chat runs in a streaming Function (60 s limit); code jobs run in a background Function (15 min limit) with state in Netlify Blobs; nothing is committed until the owner clicks Approve; the commit to `main` triggers the Netlify deploy.
5. **Agents may not edit** Netlify Functions, `netlify.toml`, `package.json`, `.github/` or `.claude/`. The GitHub token is fine-grained, limited to this repository, Contents read/write only, no Workflows permission.

## Corrections to the brief

- **Supabase does need keys for the app.** The "no key needed" note on mcp-api.netlify.app is about the Supabase MCP connector (you sign in with your account). The app needs the project URL and the **publishable key** in the browser, and the **secret key** only in Netlify Functions. See 03 §3.1.
- **Supabase Free projects pause after 1 week of inactivity** and have 500 MB per database. Fine for development; plan the $25/month Pro plan for production.
- **Netlify function limits**: synchronous and streaming functions stop at 60 seconds; background functions at 15 minutes. Long agent work must use background jobs.
- **Netlify code-based rate limiting** allows only 2 rules per project on Free/Personal plans (5 on Pro).
- Stripe is not free: card processing fees plus Connect fees ($2 per monthly active account; 0.25% + 25¢ per payout).

## Open questions for the owner

1. Launch area: which cities or ZIP codes first?
2. Cleaners: independent contractors only, or also cleaning companies with crews?
3. Fees: confirm the starting booking fee and commission (suggested 5% + 12%).
4. Sales tax on Airbnb turnovers and commercial jobs: confirm with a Florida tax advisor.
5. Agent Console: commit straight to `main` (as requested), or to a branch with a Deploy Preview first (safer)?
6. Front-end framework: React or Svelte (both work with this plan)?
