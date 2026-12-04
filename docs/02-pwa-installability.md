# 2. Making CleanConnect installable (iPhone and Android), and when to go native

Main sources: [MDN – Making PWAs installable](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable), [MDN – Trigger installation](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt), [Apple – Web push in web apps](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers).

## 2.1 What every browser needs

- **HTTPS** (Netlify provides it), or `localhost` during development.
- **A web app manifest** linked from **every page**: `<link rel="manifest" href="/manifest.webmanifest">`.
- Chromium browsers (Chrome, Edge, Samsung Internet) require these manifest members:
  - `name` or `short_name`
  - `icons` with a **192px** and a **512px** icon
  - `start_url`
  - `display` and/or `display_override`
  - `prefer_related_applications` must be `false` or absent
- A **service worker** is not required for installation, according to MDN, but CleanConnect should still have one for an offline screen and fast loads.

Recommended manifest:

```json
{
  "name": "CleanConnect – South Florida cleaning",
  "short_name": "CleanConnect",
  "id": "/",
  "start_url": "/?source=pwa",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0e7490",
  "lang": "en",
  "description": "Book trusted cleaners for homes, Airbnb rentals and properties in Miami-Dade, Broward and Palm Beach.",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icons/maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ],
  "screenshots": [
    { "src": "/screens/book-narrow.png", "sizes": "1080x1920", "type": "image/png", "form_factor": "narrow" }
  ]
}
```

`description` and `screenshots` show in the install prompt on Android only.

## 2.2 Android

- Chrome (on devices with Google Play services) and Samsung Internet install PWAs as **WebAPKs**: a real launcher entry, app switcher entry and settings page. Other Android browsers add a browser-badged shortcut instead.
- Chromium fires `beforeinstallprompt` when the app is installable. Catch it, call `preventDefault()`, show a CleanConnect "Install app" button, and call `prompt()` when the user taps it. Listen for `appinstalled` to hide the button.
- Web push works in the browser and in the installed app.
- Optional: list the PWA in Google Play as a Trusted Web Activity (PWABuilder can package it).

## 2.3 iPhone and iPad

- **No `beforeinstallprompt` on iOS.** Users install through the Share menu → *Add to Home Screen*. Show a short illustrated instruction sheet to iOS visitors who are not already running standalone (check `window.matchMedia('(display-mode: standalone)')` or `navigator.standalone`).
- On iOS 16.4 and later, installation works from Safari, Chrome, Edge, Firefox and Orion (all use WebKit on iOS). On 16.3 and earlier, only Safari.
- **Web push on iOS works only for Home Screen web apps, iOS 16.4 or later.** Badge counts are also supported there. So booking reminders ("Your cleaner arrives at 10:00") reach iPhone users only after they install. The permission request must come from a user tap.
- Users report that recent iOS versions moved *Add to Home Screen* further into the Share menu. Test the instruction sheet on the current iOS release and update the screenshots.
- Add the iOS meta tags for a good launch: `<link rel="apple-touch-icon" href="/icons/apple-touch-icon-180.png">` and `<meta name="apple-mobile-web-app-title" content="CleanConnect">`.
- Storage in Safari can be cleared after a period of non-use for sites that are not installed; keep the source of truth in Supabase, not in the browser.

## 2.4 Service worker strategy

| Request | Strategy |
|---|---|
| App shell (HTML, CSS, JS, icons) | Precache at install; versioned file names; update on next visit with a "New version available – reload" banner |
| Supabase API calls, `/api/*` Netlify Functions | Network only. Never cache personal data, bookings, payments or anything from the Agent Console |
| Images of cleaners and services | Stale-while-revalidate with a size limit |
| Offline | A friendly offline page; optionally queue a review or a checklist tick and send it when back online |

Rules: the service worker must not cache responses that carry auth, must not intercept Stripe Checkout, and must exclude `/console` and `/api/agents/*` entirely.

## 2.5 Payments inside an installed web app

Stripe Checkout and Apple Pay / Google Pay through Stripe work in the browser and in the installed PWA. Cleaning is a service delivered outside the app, so it is not an in-app purchase.

## 2.6 When to add a native wrapper (Capacitor)

Stay a PWA unless one of these becomes a real requirement:

| Need | PWA | Native wrapper (Capacitor) |
|---|---|---|
| Appear in the App Store / Google Play search | Play only (via TWA); not the App Store | Yes |
| Push to iPhone users who have not installed to Home Screen | No | Yes (native push) |
| Background location / geofenced cleaner check-in and check-out | No | Yes |
| Reliable background sync, long background tasks | Limited, especially on iOS | Yes |
| Camera for before/after photos | Yes (`<input type="file" capture>` / getUserMedia) | Yes |
| Biometric login | Yes, with passkeys (WebAuthn) | Yes |

If CleanConnect goes native later, use Capacitor and **bundle the web code in the app** with real native features (push, location check-in). Apple's App Store Guideline 4.2 (minimum functionality) rejects apps that are mostly a website in a frame; bundled apps with native features have a much better chance ([Capgo – passing App Store review](https://capgo.app/blog/how-to-pass-app-store-review-2026/)). Keeping the app a clean SPA with the API behind `/api/*` makes this switch cheap later.

Likely path: **PWA at launch → Capacitor app for cleaners first** (they need location check-in and reliable push), customers stay on the PWA.
