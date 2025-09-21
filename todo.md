# Gradient Labs Attribution System — TODO Checklist
**Version:** 1.1  
**Date:** 2025-09-20  
**Owner:** Dylan Davis

> Use this as a living checklist. Each section has **acceptance criteria** and **commands** where helpful. Keep PRs small and TDD-first.

---

## 0) Project Setup & Governance
- [ ] Create GitHub repo (private) and enable branch protection on `main` (require PR, status checks).
- [ ] Define code owners for critical paths (`/services/**`, `/packages/**`, `/db/**`).
- [ ] Add issue templates: `feature.md`, `bug.md`, `chore.md`.
- [ ] Add PR template (requires: scope, tests, risk, rollout/rollback plan).
- [ ] Decide semantic versioning strategy (tags for deployable services).

**Acceptance:** Protected `main`, template files in `.github/`, CODEOWNERS merged.

---

## 1) Monorepo & Tooling
- [ ] Initialize pnpm workspaces: `packages/*`, `services/*`, `apps/*`, `db`.
- [ ] Root configs: `.editorconfig`, `.nvmrc (v20)`, `.gitignore`.
- [ ] TypeScript strict: `tsconfig.base.json` with `"strict": true`, target ES2022, moduleResolution `Bundler`.
- [ ] ESLint + Prettier configured; add `lint`, `format` scripts.
- [ ] Vitest configured with coverage; `setup.ts` for common test utils.
- [ ] GitHub Actions CI: install → lint → test; Node 20; pnpm cache.

**Acceptance:** `pnpm -w lint` and `pnpm -w test` pass locally and in CI.

**Commands:**
```bash
pnpm -w lint
pnpm -w test
```

---

## 2) Database (Supabase) — Schema & Migrations
- [ ] Write migration `0001_init.sql` for tables:
  - [ ] `raw_events` (fields + indexes per spec).
  - [ ] `processed_webhooks (event_id PK)`.
- [ ] Enable RLS on both tables.
- [ ] Policies:
  - [ ] `service_role`: ALL on `raw_events`.
  - [ ] `analytics_role`: SELECT on `raw_events`.
- [ ] Add local migration runner (`db/runner.ts`) + `_migrations` bookkeeping table.
- [ ] Provision roles/keys in Supabase; store secrets (no hardcoding).

**Acceptance:** `db:migrate` idempotent; tables + indexes exist; RLS enabled; policies installed.

**Commands:**
```bash
DATABASE_URL=postgres://user:pass@localhost:5432/gl pnpm db:migrate
```

---

## 3) Shared Packages
### 3.1 `packages/attr-core`
- [ ] Zod schemas for events (`click`, `booking_created`, `booking_canceled`, `signup_confirmed`, `signup_unsubscribed`).
- [ ] Export TS types from schemas.
- [ ] `DESTINATIONS` map; `SLUGS` map.
- [ ] `deriveUtmFromSlug(slug)` with validations and defaults.
- [ ] Unit tests for happy/edge paths.

**Acceptance:** All tests pass; unknown slug throws.

### 3.2 `packages/uuidv7`
- [ ] `generateUuidV7()` Workers-safe implementation.
- [ ] `isUuidV7()` validator.
- [ ] Tests: 10k uniqueness, format, version nibble.

**Acceptance:** Generation is fast and correct; tests pass.

### 3.3 `packages/cookie`
- [ ] `serializeCookie()` and `parseCookies()`.
- [ ] Defaults: domain `.gradientlabs.co`, 180d, `Secure`, `SameSite=Lax`.
- [ ] Tests: round-trip, multiple cookies, edge cases.

**Acceptance:** All cookie tests pass.

### 3.4 `packages/snippet` (core utilities)
- [ ] `buildRouterUrl({slug, video_id?, utms?})` (pure).
- [ ] Unit tests for query composition and encoding.

**Acceptance:** Tests pass; small footprint.

---

## 4) Router Worker (`services/router-worker`)
### 4.1 Scaffolding
- [ ] `wrangler.toml` (local + prod), bind secrets: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`.
- [ ] Hono app skeleton: `GET /health`.

**Acceptance:** Miniflare test hits `/health` (200).

### 4.2 Pure Logic
- [ ] `deriveAttributionFromSlug(slug, video_id?)` (uses `attr-core`).
- [ ] `computeCids({cookies, now, gen})` → `{first,last,setFirst,setLast}`.
- [ ] `buildSetCookieHeaders()` from CID result.

**Acceptance:** Unit tests for each pure module.

### 4.3 Supabase Insert Wrapper
- [ ] `insertRawEvent(env, payload)` with 1s timeout + 1 retry on 5xx.
- [ ] Zod-validate ClickEvent before sending.
- [ ] Log structured errors; never block redirect on failure.

**Acceptance:** Mock tests for success/retry/timeout.

### 4.4 Route `/r/:slug`
- [ ] Parse `video_id` from query; unknown slug → 404.
- [ ] Compute CIDs; set cookies (first/last on first hit, last only otherwise).
- [ ] Compose click payload; attempt insert.
- [ ] 302 Location → destination URL.
- [ ] Observability: log event outcome (success/fail) with correlation id.

**Acceptance:** Miniflare integration tests:
- [ ] New visitor: two Set-Cookie headers; 302 → correct Location.
- [ ] Returning visitor: only `gl_cid_last` updated.
- [ ] Insert failure still redirects.

**Commands:**
```bash
pnpm --filter services/router-worker dev   # local
pnpm --filter services/router-worker test
```

---

## 5) Offer Page Snippet (`packages/snippet` runtime)
- [ ] UMD bundle `dist/snippet.min.js` (< 6 KB minified).
- [ ] Global config `window.GL_ATTR = { slug: "...", video_id?: "..." }`.
- [ ] On DOMContentLoaded:
  - [ ] Rewrite `a[href*="cal.com"]` href via router.
  - [ ] Rewrite `button[onclick*="stripe.com"]` onclick to router URL.
  - [ ] Preserve `target="_blank"`/`rel`.
- [ ] Add `MutationObserver` to catch late nodes (debounced).
- [ ] JSDOM tests for static and late-inserted elements.
- [ ] Publish script URL (CDN/Netlify) and SRI hash (optional).

**Acceptance:** Tests pass; manual demo page shows successful rewrites.

**Embed (per-page):**
```html
<script>
  window.GL_ATTR = { slug: "youtube-ai-assessment", video_id: new URLSearchParams(location.search).get("video_id") || undefined };
</script>
<script src="https://cdn.gradientlabs.co/snippet.min.js" defer></script>
```

---

## 6) Webhook Worker (`services/webhook-worker`)
### 6.1 Cal.com
- [ ] Route: `POST /webhooks/calcom`.
- [ ] Verify HMAC signature (secret in `CALCOM_SECRET`).
- [ ] Zod schemas for `booking.created`/`booking.canceled` (id, timestamps, metadata.*).
- [ ] Idempotency check with `processed_webhooks`.
- [ ] Insert into `raw_events` with `cal_booking_id` and attribution fields from `metadata`.
- [ ] Error handling: 401 bad signature; 400 bad payload; 5xx transient.

**Acceptance:** Unit + integration tests (Miniflare + mocked Supabase).

### 6.2 ConvertKit
- [ ] Route: `POST /webhooks/convertkit`.
- [ ] Verify shared secret header `x-kit-secret == CONVERTKIT_SECRET` (or IP allowlist).
- [ ] Zod schemas: `subscriber.created`, `subscriber.unsubscribed`.
- [ ] Idempotency; insert with `kit_subscriber_id` and attribution from `custom_fields`.
- [ ] Tests: both event types pass/401/400.

**Acceptance:** Tests pass.

**Commands:**
```bash
pnpm --filter services/webhook-worker dev
pnpm --filter services/webhook-worker test
```

---

## 7) Admin Dashboard (`apps/admin`)
- [ ] Next.js 14 app dir; Netlify adapter.
- [ ] Password gate (env `ADMIN_PASSWORD`); cookie `admin_auth=1` HttpOnly, SameSite=Lax.
- [ ] API route `/api/metrics`:
  - [ ] Inputs: `from`, `to`, `video` (array).
  - [ ] Output: counts grouped by `(video_id, utm_content, event_name)`.
- [ ] UI:
  - [ ] Date range picker + multi-select videos.
  - [ ] Table (video, placement, clicks, bookings, signups).
  - [ ] Views (YouTube) + conversion rate columns.
  - [ ] CSV export.
  - [ ] Basic charts (optional).
- [ ] Tests: server route unit; UI component tests; Playwright auth test.

**Acceptance:** After login, dashboard loads metrics and displays conversion rates.

---

## 8) YouTube Description Link Updater (Script)
- [ ] Node script using YouTube Data API v3 (`videos.update`).
- [ ] OAuth credentials store; token persistence.
- [ ] Dry-run mode prints planned changes.
- [ ] Replace old links with router links including `?video_id={videoId}`.
- [ ] Batch in chunks of 50; exponential backoff on quota limits.

**Acceptance:** Dry-run sample; then live update on a small set; spot-check on YouTube.

---

## 9) GA4 Cross-Domain Measurement
- [ ] Confirm GA4 tag on all subdomains and offer pages.
- [ ] Configure cross-domain linking for:
  - [ ] `gradientlabs.co` and `*.gradientlabs.co`
  - [ ] `cal.com` if embedded or redirect flows require.
- [ ] Verify session continuity and UTMs in GA4 DebugView.
- [ ] Document GA4 property + measurement ID in repo `.env.example`.

**Acceptance:** DebugView shows single-session path across router → offer → booking.

---

## 10) DNS & Deploy
- [ ] Create `links.gradientlabs.co` as Cloudflare route to router worker.
- [ ] Netlify sites for offer pages and admin app.
- [ ] Secrets set in Cloudflare (Workers) and Netlify (env UI).
- [ ] Deploy commands:
  - [ ] `pnpm deploy:router`
  - [ ] `pnpm deploy:webhooks`
  - [ ] `pnpm deploy:admin`
- [ ] Post-deploy smoke tests:
  - [ ] `/health` 200.
  - [ ] `/r/youtube-ai-assessment?video_id=test` redirects correctly.
  - [ ] Offer page rewrites CTAs (manual check).

**Acceptance:** All deploys succeed; smoke checks pass.

---

## 11) E2E Scenarios (Playwright)
- [ ] **New visitor**: click router → cookies set (first & last) → redirect → CTA rewrite visible.
- [ ] **Returning visitor**: second click different slug → only last updated; first unchanged.
- [ ] **Insert failure**: simulate Supabase 5xx → user still redirected.
- [ ] **Cookie-disabled**: ensure URL param fallback for attribution (document behavior).

**Acceptance:** All E2E tests green in CI; artifacts saved (screenshots/logs).

---

## 12) Observability & Ops
- [ ] Structured JSON logs (Workers) with correlation ids.
- [ ] Daily job (cron or Netlify scheduled function) to compute sanity metrics:
  - [ ] Clicks yesterday vs 7-day avg (+/-%).
  - [ ] Webhook inserts count; idempotency duplicates count.
- [ ] Alerting policy (email) if inserts drop to zero for 6 hours.
- [ ] Backfill script: re-send missed webhook payloads from provider dashboards if available.

**Acceptance:** Logs visible; daily summary produced; alert fires on forced failure in staging.

---

## 13) Security & Compliance
- [ ] Secrets managed via platform env; never committed.
- [ ] CORS: webhook endpoints allow providers only.
- [ ] Input validation with Zod; reject unknown fields if strict.
- [ ] Cookie flags: `Secure`, `SameSite=Lax`, domain `.gradientlabs.co`.
- [ ] PII minimization: store only necessary fields; no full personal data.
- [ ] README privacy note about attribution cookies and duration.

**Acceptance:** Checklist audited in PR; no secrets in repo.

---

## 14) Documentation
- [ ] Top-level `README.md` with architecture diagram and quickstart.
- [ ] `docs/`:
  - [ ] Data dictionary (fields, meaning, examples).
  - [ ] Runbook: how to rotate secrets, recover from webhook outages.
  - [ ] GA4 configuration guide with screenshots.
  - [ ] YouTube updater usage guide.
- [ ] `.env.example` covering all required env vars.

**Acceptance:** New developer can bootstrap in < 30 minutes following docs.

---

## 15) Rollout & Rollback
- [ ] Staging environment for router/webhooks/admin.
- [ ] Phased rollout: update 1–2 YouTube descriptions first.
- [ ] Monitoring for 24h; if errors > threshold, rollback by toggling links back.
- [ ] Document rollback steps for each component (Workers, Netlify, YouTube links).

**Acceptance:** Simulated rollback executed successfully in staging.

---

## 16) Future Enhancements (Backlog)
- [ ] Stripe webhook (`checkout.session.completed`) → `stripe_session_id` in `raw_events`.
- [ ] GA4 server-side events from Workers to reduce attribution loss.
- [ ] Enrich dashboard with cohort charts and per-placement breakdowns.
- [ ] Add caching layer for metrics queries (Postgres materialized views).
- [ ] Optional: Signed router links to prevent tampering (HMAC of utms).

---

## Quick Reference — Commands
```bash
# Lint & test
pnpm -w lint
pnpm -w test

# DB migrate
DATABASE_URL=postgres://user:pass@localhost:5432/gl pnpm db:migrate

# Dev Workers
pnpm --filter services/router-worker dev
pnpm --filter services/webhook-worker dev

# Deploy
pnpm deploy:router
pnpm deploy:webhooks
pnpm deploy:admin
```

---

## Acceptance Gate (Definition of Done)
- [ ] End-to-end flow validated on staging, including cookies, redirect, CTA rewrite, webhook inserts, and dashboard metrics.
- [ ] Docs up to date; on-call runbook exists.
- [ ] Alerts in place; dashboards show last 7 days.
- [ ] Risk review completed; rollback procedure rehearsed.
