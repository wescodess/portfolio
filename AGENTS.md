# Repository Guidelines

## Project Structure
- **Pages & Layout:** `pages/index.vue`, `pages/projects.vue`, `app.vue`, `error.vue`, and `layouts/default.vue`.
- **UI & State:** `components/global/`, `components/home/`, `components/shared/`, `composables/`, `shared/`, `types/`, and `utils/`.
- **Server:** Nitro routes and helpers live in `server/` (`server/api/contact.post.ts`, `server/routes/healthz.get.ts`, `server/utils/`).
- **CMS:** Sanity schemas and studio config live in `schemas.ts`, `sanity.config.js`, and `sanity.cli.js` (`.sanity/` is generated and ignored).
- **Tests:** Vitest unit specs live in `tests/unit/` and Playwright browser/accessibility specs live in `tests/e2e/`.

## Verification Commands
```bash
npm run lint
npm run typecheck
npm run test:coverage
npm run audit:prod
npm run build
npm run check:budgets
npm run test:e2e
```

## Security & Configuration Notes
- Keep secrets server-only (`NUXT_RECAPTCHA_SECRET_KEY`, `NUXT_EMAILJS_*`, `NUXT_SANITY_API_READ_TOKEN`, `NUXT_MONITORING_WEBHOOK_URL`). Never expose secrets under `NUXT_PUBLIC_*`.
- Update the CSP headers in `nuxt.config.ts` whenever adding or removing third-party origins.
- Do not commit generated artifacts (`.nuxt/`, `.output/`, `.sanity/`, `playwright-report/`, `test-results/`).
