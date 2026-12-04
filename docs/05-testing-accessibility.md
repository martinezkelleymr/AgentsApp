# 5. Testing and accessibility

Standards: [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA as the target; MDN PWA guides for installability (see 02).

## 5.1 Test layers

| Layer | Tool | What to cover |
|---|---|---|
| Unit | **Vitest** | Price calculation (fees, add-ons, tax category), booking state machine, date/time in `America/New_York`, model alias map, **path allow-list**, password hashing, cookie signing |
| Database | **Supabase CLI** (local Postgres) + **pgTAP** | Every RLS policy: a customer cannot read another customer's booking; a cleaner sees access notes only after confirmation; users cannot change their own `role` |
| Functions | Vitest calling the handler with a `Request` | Auth required on every console endpoint; 401/403/429 paths; Stripe webhook rejects bad signatures; Anthropic and GitHub mocked |
| End-to-end | **Playwright** (`--trace off` normally; `--trace on` to debug one test) | Search → book → pay (Stripe test mode) → cleaner accepts → complete → review; host adds property and schedules a turnover; console login → chat → job → approve (GitHub mocked) |
| Mobile | Playwright device emulation (iPhone and Pixel profiles) **plus real devices** | Layout, tap targets, install flows. Emulation does not reproduce iOS install or push: test on a real iPhone (current iOS) and a real Android phone with Chrome |
| Accessibility | **@axe-core/playwright** on every page in e2e runs, plus manual checks (5.3) | No serious/critical axe violations |
| PWA | Chrome DevTools → Application (Manifest, Service workers, installability errors) | Manifest valid, icons 192/512 + maskable, offline page works, service worker never caches `/api/*` |
| Performance | Lighthouse (DevTools or CI) on a throttled mobile profile | Fast first load on 4G; small JS bundle. Recent Lighthouse versions no longer have a separate PWA category, so use DevTools for installability |
| Payments | Stripe test mode + **Stripe CLI** (`stripe listen --forward-to`) | Success, decline, 3-D Secure, refund, dispute, Connect onboarding incomplete |

Run unit, database and function tests on every push; run e2e against each Netlify **Deploy Preview** (it has its own URL). Use a separate Supabase project and Stripe test keys for previews.

## 5.2 Security tests for the Agent Console

Write these as automated tests, because a regression here can change production:
- Every `/api/agents/*` and `/api/console/*` endpoint returns 401 without a valid cookie, and 403 with a bad `Origin`.
- Login lockout after 5 failures; cookie is `HttpOnly`, `Secure`, `SameSite=Strict`.
- Allow-list rejects: `../netlify.toml`, `/etc/passwd`, `netlify/functions/x.mts`, `.github/workflows/ci.yml`, `.claude/agents/x.md`, `package.json`, `src/..\\..\\netlify.toml`, Unicode look-alike slashes, binary content, oversized files, more than 20 files.
- Approve re-validates the stored proposal (tamper with the Blob and expect refusal).
- Approve refuses when `main` moved and touched the same files.
- No response body or log line contains env var values (scan test output for `sk-ant-`, `sb_secret_`, `sk_live_`, `github_pat_`).
- Background job is idempotent: run the handler twice with the same job ID, expect one proposal.
- Chat input limits (message count, length, unknown agent name) return 400.

## 5.3 Accessibility checklist (WCAG 2.2 AA)

Users include older homeowners, busy hosts on the go, and cleaners who may read English as a second language.

- **Language**: `<html lang="en">` or `lang="es"`, switched with the UI language; mark mixed-language text with `lang` too. Plain language; short sentences.
- **Target size**: interactive targets at least 24×24 CSS px (WCAG 2.5.8); aim for 44×44 for primary buttons on phones.
- **Focus**: visible focus outline everywhere; focus not hidden behind sticky headers or the install banner (2.4.11); logical tab order; dialogs trap focus and return it on close.
- **Forms**: every field has a visible label; errors are described in text next to the field and announced; don't ask for the same information twice in one flow (3.3.7 redundant entry); allow paste and password managers (3.3.8).
- **Date and time pickers**: keyboard and screen-reader usable; also allow typing; always show the time zone (Eastern).
- **Color**: text contrast at least 4.5:1 (3:1 for large text and UI parts); booking status is shown by text and icon, not color alone.
- **Motion**: respect `prefers-reduced-motion`.
- **Zoom**: works at 200% zoom and in 320 px width without horizontal scrolling; don't disable pinch zoom.
- **Images**: cleaner photos and before/after photos need alt text (the uploader asks for a short description, or a sensible default like "Kitchen after cleaning").
- **Screen readers**: test with **VoiceOver on iPhone** and **TalkBack on Android**, in the installed app as well as the browser.
- **Streaming chat in the console**: use an `aria-live="polite"` region that announces a finished message, not every streamed token; a "Stop" button; keyboard shortcut to send.
- **Diff view on the approve screen**: added/removed lines marked with text (`+`/`-` or "added"/"removed"), not only red/green.
- **Install instructions on iOS**: text plus images, with alt text.
- **Notifications**: never the only channel for important information; the same info is in the app and by email.

## 5.4 Definition of done for any feature

1. Unit and RLS tests pass; new code paths have tests.
2. e2e passes on the Deploy Preview, iPhone and Pixel profiles.
3. axe reports no serious or critical issues; keyboard-only walkthrough done.
4. Works offline gracefully (shows the offline page, no broken screens).
5. English and Spanish strings present.
6. No secret in the client bundle (search the built `dist/` for key prefixes).
