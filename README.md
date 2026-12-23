# Christmas HQ

Mobile-first Christmas and general event tracker.

- Frontend: plain HTML/CSS/JavaScript
- Hosting: GitHub Pages
- Backend: Supabase
- Storage: Supabase Storage
- App style: mobile-first, app-like bottom navigation

## Included

- Home dashboard with active orders, low-stock warnings and thank-you count
- SumUp-style one-person drink POS
- Configurable drinks and drink options
- Alcohol confirmation on every alcoholic order
- Order workflow: Ordered → Making → Ready → Delivered
- Cancellation at any stage
- Stock tracking with quick +/- controls
- Automatic stock deduction at Ready for linked stock items
- Manual-stock reminder counter
- Presents received tracker with photos and thank-you dates
- Supabase Storage for present photos
- Reusable event system
- Event rotation with one-year archive retention
- GitHub Pages deployment workflow
- PWA manifest/service worker for an app-like phone experience

## Supabase setup

The app uses the project's publishable key in `config.js`; this key is intended for browser use and is protected by Supabase RLS.

The current login is a local phone-level lock plus a Supabase Auth anonymous session. The local password is never written into this repository. For stronger access control, switch the app to a permanent Supabase Auth account before using the site for anything sensitive.

Anonymous sign-ins must be enabled in Supabase Auth for the current build.

## GitHub Pages

The repository contains `.github/workflows/pages.yml`. In GitHub, set Pages' build/deployment source to **GitHub Actions** if it is not already selected. A push to `main` will then deploy the site.

## Supabase event rotation

The database contains an `event_stock` snapshot table and a `start_new_event` function. Starting a new event archives the current event, removes the older archived event, creates fresh event stock, and resets current stock quantities.

