# 3. Architecture: static Netlify site + Netlify Functions + Supabase + Stripe

Main sources: [Netlify Functions overview](https://docs.netlify.com/build/functions/overview/), [Functions configuration and limits](https://docs.netlify.com/build/functions/configuration/), [Functions API (streaming)](https://docs.netlify.com/build/functions/api/), [Background Functions](https://docs.netlify.com/build/functions/background-functions/), [Netlify Blobs](https://docs.netlify.com/build/data-and-storage/netlify-blobs/), [Environment variables](https://docs.netlify.com/build/environment-variables/overview/), [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys), [Supabase pricing](https://supabase.com/pricing), [Supabase billing](https://supabase.com/docs/guides/platform/billing-on-supabase).

## 3.1 A correction about "no API key needed" for Supabase

The page at mcp-api.netlify.app describes the **Supabase MCP connector**, which lets Claude manage a Supabase project after you sign in with your Supabase account. That needs no key. **The CleanConnect app itself does need keys**:

| Key | Format | Where it goes | Why |
|---|---|---|---|
| Project URL | `https://<ref>.supabase.co` | Browser (public) | Where to send requests |
| **Publishable key** | `sb_publishable_...` | Browser (public) | Safe to ship; it can only reach what **Row Level Security** allows |
| **Secret key** | `sb_secret_...` | Netlify Functions env var only | Bypasses Row Level Security; full access. Never in the browser or in Git |

Supabase is deprecating the legacy `anon` and `service_role` JWT keys in early 2027; use the new publishable and secret keys from the start. If a tutorial tells you to copy a long key starting with `eyJ`, it is the legacy kind.

**Supabase Free plan** (check before launch): 2 active projects, 500 MB database per project, 50,000 monthly active users, 1-day log retention, and **projects pause after 1 week of inactivity**. A paused database during a quiet week would break bookings, so plan to move production to Pro ($25/month) at launch and keep Free for development.

## 3.2 Overview

```
 Phone / desktop browser (installed PWA)
   │  static files: HTML, CSS, JS, manifest, service worker   ← Netlify CDN
   │
   ├── Supabase JS client (publishable key + user's session JWT)
   │      └─► Supabase: Postgres + Row Level Security, Auth, Storage (photos), Realtime (booking status)
   │
   └── fetch("/api/...")  ──►  Netlify Functions (Node/TypeScript, secrets in env vars)
            ├─ payments:  create Checkout session, Stripe webhooks, Connect onboarding links
            ├─ admin:     actions that need the Supabase secret key (e.g. assign a cleaner)
            ├─ agents:    Agent Console (see 04-agent-console.md) → Claude API, GitHub API
            └─ storage:   Netlify Blobs for agent job state and rate-limit counters
                         │
                         ├─► Stripe API (Connect, Checkout, Billing)
                         ├─► Claude API (Messages)
                         └─► GitHub REST API (commit approved changes → Netlify redeploys)
```

Rules:
- **Reads and simple writes** go straight from the browser to Supabase, protected by Row Level Security.
- **Anything with money, secrets or elevated rights** goes through a Netlify Function: Stripe, the Supabase secret key, the Claude API, GitHub.
- **Webhooks** (Stripe) land on a Function, verify the signature, and update Supabase with the secret key. Booking status changes only from the webhook, never from the browser's "payment succeeded" redirect.

## 3.3 Front end

- A single-page app built with **Vite** (React or Svelte with TypeScript). Output in `dist/` is static and served by Netlify's CDN.
- Mobile-first layout; English and Spanish strings from day one.
- Routes: `/` (search by ZIP and service), `/book/:cleanerId`, `/bookings`, `/host/properties`, `/cleaner/jobs`, `/cleaner/onboarding`, `/account`, `/console` (Agent Console, password-gated).
- The SPA fallback (`/* → /index.html 200`) must come **after** `/api/*`.

## 3.4 Netlify Functions: limits that shape the design

From Netlify's configuration reference (defaults; not configurable unless noted):

| Setting | Default |
|---|---|
| Region | `cmh` (US East, Ohio); configurable |
| Memory | 1024 MB; configurable |
| **Synchronous execution limit** | **60 seconds** |
| **Streaming functions** | **60 seconds**, 20 MB response |
| Scheduled function limit | 30 seconds |
| **Background function limit** | **15 minutes**; client gets `202` immediately; no streaming; retried after 1 minute and again 2 minutes later if it errors |
| Buffered request/response payload | 6 MB (binary uploads are Base64-encoded, so effectively ~4.5 MB) |
| Background request/response payload | 256 KB |

Consequences:
- Chat responses stream to the browser and must finish within 60 seconds.
- Anything longer (an agent writing code) runs in a **background function** that saves its result to Netlify Blobs; the browser polls or reconnects.
- Photo uploads go straight from the browser to **Supabase Storage**, not through a Function.
- Background functions may run more than once (retries): make them idempotent.

Modern function shape (web `Request`/`Response`, route in `config`):

```ts
// netlify/functions/create-checkout.mts
import type { Config, Context } from "@netlify/functions";
export default async (req: Request, context: Context) => { /* ... */ return Response.json({ url }); };
export const config: Config = { path: "/api/checkout", method: "POST" };
```

## 3.5 Netlify Blobs

Key-value storage available inside Functions with `getStore(name)`; values up to 5 GB, keys up to 600 bytes, metadata up to 2 KB. **Default consistency is eventual** (updates reach all edge locations within 60 seconds); use `{ consistency: "strong" }` for job status and rate-limit counters, which are read right after they are written. `setJSON(key, value, { onlyIfMatch, onlyIfNew })` gives compare-and-set, useful for locks.

Use Blobs for: agent jobs and proposals, chat transcripts (if kept), rate-limit counters, login lockout counters. Keep business data (users, bookings, payments) in Supabase.

## 3.6 Environment variables

Set secrets in the Netlify UI (or CLI), **not** in `netlify.toml`, and scope them to **Functions**. Netlify's Secrets Controller lets you mark values as secret and limit them to specific deploy contexts and scopes ([Secrets Controller](https://docs.netlify.com/build/environment-variables/secrets-controller/)).

| Variable | Scope | Notes |
|---|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_STRIPE_PUBLISHABLE_KEY` | Builds | Public by design; `VITE_` prefix exposes them to the browser bundle |
| `SUPABASE_SECRET_KEY` | Functions | Secret |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Functions | Secret; test keys in Deploy Previews, live keys only in production |
| `ANTHROPIC_API_KEY` | Functions | Secret |
| `GITHUB_TOKEN` | Functions | Secret; fine-grained, one repository (see 04) |
| `CONSOLE_PASSWORD_HASH`, `CONSOLE_SESSION_SECRET` | Functions | Secret |

Never put a secret behind the `VITE_` prefix: anything with it ends up in public JavaScript.

## 3.7 Data model (Supabase Postgres)

| Table | Key columns |
|---|---|
| `profiles` | `id` (= `auth.users.id`), `role` (`customer`, `host`, `manager`, `cleaner`, `admin`), name, phone, `language` |
| `cleaner_profiles` | `profile_id`, bio, `service_zip_codes[]`, rates, `stripe_account_id`, `verified_at`, `insurance_expires_at`, rating |
| `properties` | `owner_id`, address, ZIP, bedrooms, bathrooms, `type` (home, short-term rental, unit, office), access notes (restricted), `ical_url` |
| `services` | name, base price rules, add-ons, `tax_category` |
| `bookings` | `property_id`, `customer_id`, `cleaner_id`, `service_id`, `starts_at`, `status` (`requested` → `confirmed` → `in_progress` → `completed` / `cancelled` / `disputed`), price lines, `payment_intent_id` |
| `checklists`, `booking_photos` | per-booking tasks and before/after photos (Supabase Storage paths) |
| `reviews` | `booking_id`, rating, text, both directions |
| `memberships` | `profile_id`, plan, `stripe_subscription_id`, status |

**Row Level Security on every table**, for example:
- A customer reads and edits only their own properties and bookings.
- A cleaner reads bookings assigned to them and open requests in their ZIP codes, and never sees access codes until a booking is confirmed.
- Only Functions (secret key) set `status = 'completed'` payouts, `verified_at`, and Stripe IDs.

Booking assignment and status changes that involve money go through Functions or Postgres functions, not direct table updates.

## 3.8 Auth

Supabase Auth with email magic links or email + password; add phone OTP later (needs an SMS provider). Passkeys are a good fit for an installed PWA. Roles live in `profiles.role` and are checked by RLS; users cannot change their own role.

The Agent Console has its **own** password gate (see 04), separate from customer accounts.

## 3.9 Repository layout

```
/
├─ src/                    front end (Vite)
├─ public/                 manifest.webmanifest, icons, sw.js
├─ netlify/functions/      server code (Functions)
├─ supabase/migrations/    SQL schema and RLS policies
├─ .claude/agents/         agent definitions (read by the Agent Console)
├─ docs/                   this research
├─ tests/                  unit, e2e, accessibility
└─ netlify.toml
```

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[functions]
  directory = "netlify/functions"
  included_files = [".claude/agents/**"]   # lets Functions read agent files at runtime

[[headers]]
  for = "/*"
  [headers.values]
    Strict-Transport-Security = "max-age=63072000; includeSubDomains; preload"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Permissions-Policy = "geolocation=(self), camera=(self), microphone=()"
    Content-Security-Policy = "default-src 'self'; script-src 'self' https://js.stripe.com; frame-src https://js.stripe.com https://checkout.stripe.com; connect-src 'self' https://*.supabase.co wss://*.supabase.co https://api.stripe.com; img-src 'self' data: blob: https://*.supabase.co; style-src 'self' 'unsafe-inline'"

[[headers]]
  for = "/sw.js"
  [headers.values]
    Cache-Control = "no-cache"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

## 3.10 Deploys

- Netlify builds from GitHub: every push to `main` deploys production; every pull request gets a **Deploy Preview** with its own URL.
- Use Stripe test keys and a separate Supabase project in Deploy Previews.
- Rollback is one click in Netlify (instant rollbacks of immutable deploys).
