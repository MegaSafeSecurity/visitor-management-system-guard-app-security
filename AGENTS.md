# Coding Agent Instructions — MEGA SAFE Guard / VMS App

Read `docs/design-system/mega-safe-app-ui-ux.md` before changing the interface.

## Brand rules
- Main display title: **MEGA SAFE**.
- Descriptor immediately below: **SECURITY SERVICES SDN BHD**.
- Do not repeat the legal suffix in the main title.
- Preserve the supplied official logo and existing company data.

## Architecture and security
- This project is a static HTML/CSS/JavaScript client with a Google Apps Script backend and Google Sheets data store.
- Do not migrate the backend to Supabase or modify production spreadsheet data as part of a visual refresh.
- Do not change `apps-script/Code.gs`, authentication, 2FA, role permissions, QR signatures, alarms, audit chain, webhook secrets or data schemas without an explicit security change request.
- Never put API keys, script secrets, session tokens or Google credentials in front-end files.
- Edit source files (`index.html`, `css/style.css`, `js/app.js`) and regenerate `apps-script/Index.html` using `npm run build`. Do not hand-edit the generated HTML.
- Keep offline/PWA behavior and relative asset paths intact.

## UI and accessibility
- Keep the interface clear for security guards using small mobile screens and for administrators using desktop dashboards.
- Minimum practical touch target: 40–44px; use visible labels, keyboard focus, readable tables and responsive navigation.
- Respect `prefers-reduced-motion`; do not make essential controls hover-only.
- Preserve Malay operational terminology where it is already used and avoid changing factual security procedures.

## Quality gate
Run `npm ci`, `npx playwright install chromium`, then `npm test`. The test suite includes syntax/build checks, backend security/logic tests and real Chromium browser flows. Fix failures and rerun before reporting completion.
