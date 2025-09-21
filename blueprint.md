# Gradient Labs Attribution System — Build Blueprint & TDD Prompt Pack

Below is a complete, implementation-ready plan derived from your v1.1 spec. It moves from high-level blueprint → progressively smaller iterations → right-sized steps → a chain of **copy-paste TDD prompts** for a code-generation LLM. Each prompt builds on the last, integrates code as it goes, and ends with wiring—no orphaned code.

---

## 0) Project Context (from your spec, distilled)

* Route all public links via **Cloudflare Worker** (`links.gradientlabs.co/{slug}`).
* Issue **UUIDv7** `gl_cid_first` / `gl_cid_last` cookies on `.gradientlabs.co`.
* Log **raw click events** + **downstream webhooks** (Cal.com, ConvertKit, later Stripe) into **Supabase**.
* Netlify-hosted offer pages load a **tiny JS snippet** that rewrites CTA destinations to attribution router links.
* Admin dashboard reads Supabase + YouTube Analytics for conversion reporting.

---

## 1) Architecture & Tech Stack (concrete choices)

* **Repo**: monorepo (pnpm workspaces).
* **Languages**: TypeScript across all services.
* **Packages/Apps**

  * `packages/uuidv7` — small util (or use `@oslojs/crypto`/`uuidv7`, but local keeps Workers-friendly).
  * `packages/cookie` — cookie read/write helpers (SameSite, domain, maxAge).
  * `packages/attr-core` — shared types, slug map, UTM helpers, event schema Zod validators.
  * `services/router-worker` — Cloudflare Worker (Hono or vanilla) for click logging + redirect.
  * `services/webhook-worker` — Worker for Cal.com/ConvertKit webhooks (idempotency).
  * `packages/snippet` — minified browser script that rewrites CTAs.
  * `apps/admin` — Next.js (Netlify) dashboard (serverless).
  * `db/migrations` — Supabase SQL migrations.
* **Infra/Tooling**

  * Cloudflare **Wrangler** + **Miniflare** for local Workers.
  * **Vitest** for unit/integration, **Playwright** for E2E.
  * **ESLint/Prettier** + TypeScript `strict`.
  * **GitHub Actions** CI (lint → unit → integration → E2E on PR).
* **Secrets**

  * Supabase `SERVICE_ROLE_KEY` (Workers only), `ANON_KEY` (admin app).
  * Cal.com webhook secret(s), ConvertKit secret.
  * YouTube OAuth creds (admin app only).
* **Observability**

  * Structured logs (JSON) in Workers.
  * Supabase row auditing via append-only `raw_events`.
  * CI artifacts: test reports, coverage.

---

## 2) Data Model & Event Flows (operational)

**Tables (Supabase):**

* `raw_events` (append-only) with indices as in spec.
* `processed_webhooks(event_id PK)` for idempotency.

**Event types:**

* `click`, `booking_created`, `booking_canceled`, `signup_confirmed`, `signup_unsubscribed`.

**Cookie policy:**

* `.gradientlabs.co`, `Secure`, `SameSite=Lax`, 180 days, non-HttpOnly (needed client-side).

**Slug → destination map**: as in spec; UTMs inferred from slug prefix & destination.

---

## 3) Testing Strategy (first principles)

* **Unit**: pure helpers (UUIDv7 validity; cookie serialize/parse; slug→UTM).
* **Integration**: Workers with Miniflare hitting a test Postgres (via Supabase Test container or `pg-tap` alternative) or mocking Supabase HTTP insert (preferred: hit a **local test function** that asserts payloads; we’ll unit-test the Supabase client separately).
* **Contract tests**: webhook payload validation with signed samples.
* **E2E (Playwright)**:

  1. Simulate YouTube link → router → offer page → CTA rewrite visible → (webhook simulated) → DB rows present.
  2. Return visitor path updates `gl_cid_last` only.

---

## 4) First Pass: Iterative Breakdown (Epics → Milestones → Tasks)

### Epic A — Foundations

* A1: Repo scaffold (pnpm, TS strict, ESLint/Prettier, Vitest).
* A2: UUIDv7 + cookie utils + shared types (attr-core).
* A3: Supabase SQL migrations + local dev DB; migration runner script.

### Epic B — Router Worker

* B1: Minimal Worker routes, healthcheck.
* B2: Slug map + UTM derivation; validator.
* B3: Cookie logic (first/last touch).
* B4: Insert `click` into `raw_events`; redirect.
* B5: Integration tests (Miniflare).

### Epic C — Offer Snippet

* C1: Build tiny script; detect & rewrite CTAs.
* C2: Read cookies + add query params if fallback needed.
* C3: DOM mutation observer (late-loaded buttons).
* C4: JSDOM tests; bundle & size budget.

### Epic D — Webhook Worker

* D1: Verify signatures (Cal.com, ConvertKit); Zod schemas.
* D2: Idempotency (`processed_webhooks`).
* D3: Upsert events into `raw_events`.
* D4: Integration tests.

### Epic E — Admin Dashboard

* E1: Auth gate (password env).
* E2: Queries to Supabase (aggregations).
* E3: YouTube Analytics fetch by video ids.
* E4: Date filtering; simple charts.

### Epic F — E2E

* F1: Local orchestration (Miniflare+Netlify dev).
* F2: Scenarios for new/returning visitor.
* F3: GA4 config doc (manual checklist).

---

## 5) Second Pass: Split where needed (right-sizing)

* **A1** splits into: package.json+pnpm; tsconfig; lint; test; CI.
* **B2/B3** split: first just map+UTM pure functions; then cookie behavior; then headers; then redirect.
* **C3** split: initial static rewrite, then add MutationObserver.
* **D1** split: Cal.com first; ConvertKit next; secrets injection tested separately.
* **E2** split: read aggregates w/ SQL; UI table; then charts.

---

## 6) Final Right-Sized Steps (sequence)

1. Repo scaffold + CI.
2. Supabase migrations + local runner.
3. `attr-core`: types, validators, slug map, UTM util.
4. `uuidv7` util + tests.
5. `cookie` util (serialize/parse; SameSite/Lax) + tests.
6. Router Worker: healthcheck + ping test.
7. Router Worker: pure `deriveAttributionFromSlug(slug)` w/ tests.
8. Router Worker: cookie issuance/update logic (pure) + tests.
9. Router Worker: apply cookies to response headers + tests (Miniflare).
10. Router Worker: Supabase insert wrapper (retry, timeout) + unit tests (mock).
11. Router Worker: `/r/:slug` implements full flow (302 redirect) + integration tests.
12. Snippet: URL builder + tests.
13. Snippet: static DOM rewrite for known selectors + JSDOM tests.
14. Snippet: MutationObserver support + tests (late buttons).
15. Webhook Worker: Cal.com signature verify + schema + tests.
16. Webhook Worker: idempotency table access + tests.
17. Webhook Worker: `booking_created`/`booking_canceled` inserts + integration tests.
18. Webhook Worker: ConvertKit signature/verify + `subscriber.*` inserts + tests.
19. Admin app: password gate; smoke page.
20. Admin app: Supabase read (env wiring) + aggregates API route + tests.
21. Admin app: UI table + filters.
22. Admin app: YouTube Analytics call (stub first, then real) + integration.
23. E2E: new visitor flow.
24. E2E: returning visitor flow.
25. Deployment scripts & checklists (Cloudflare, Netlify, GA4).

These are small enough for safe TDD, big enough to move the ball.

---

# TDD Prompt Pack (copy-paste into your code-gen LLM)

> Notes:
>
> * Use **TypeScript strict** everywhere.
> * Prefer **Hono** for Workers routing (tiny, typed), or vanilla if you like—prompts assume Hono for speed.
> * Use **Zod** for input validation.
> * Use **Vitest**; **Miniflare** for Workers integration tests.
> * Filenames are suggestions; feel free to adjust but keep tests green.

---

## Prompt 1 — Monorepo Scaffold & CI

```text
You are implementing Step 1: Repo scaffold.

Goal:
- Create a pnpm monorepo with workspace packages and services.
- Add TypeScript strict, ESLint, Prettier, Vitest.
- Add GitHub Actions CI (lint, test).

Tasks:
1) Initialize repo with:
   - package.json (pnpm workspaces): ["packages/*","services/*","apps/*","db"]
   - .editorconfig
   - .nvmrc (v20)
2) Add base dev deps at root: typescript, eslint, prettier, vitest, ts-node, @types/node.
3) Configure tsconfig.base.json: "strict": true, "moduleResolution": "Bundler", target "ES2022".
4) ESLint config for TS + Prettier; add scripts: "lint", "format".
5) Vitest config at root (coverage enabled).
6) Create empty package folders: packages/attr-core, packages/uuidv7, packages/cookie, packages/snippet; services/router-worker, services/webhook-worker; apps/admin; db/migrations.
7) GitHub Actions: .github/workflows/ci.yml runs pnpm install, lint, test with node 20.

Acceptance criteria:
- `pnpm -w lint` and `pnpm -w test` run successfully (with no tests yet).
- CI file exists; no ESLint errors on empty files.

Output:
- Provide the created file tree and key file contents.
```

---

## Prompt 2 — Supabase Migrations & Local Runner

```text
Step 2: Supabase SQL migrations + local runner.

Goal:
- Add db/migrations SQL for raw_events and processed_webhooks (from the spec).
- Provide a Node script to apply migrations to a local Postgres (using env var DATABASE_URL).

Tasks:
1) Create db/migrations/0001_init.sql containing both CREATE TABLEs + indexes + RLS enable + policies (service_role and analytics_role as per spec).
2) Add scripts:
   - db/runner.ts: reads DATABASE_URL, applies migrations in order (basic migration tool: track applied files in "_migrations" table).
   - package.json scripts: "db:migrate": "ts-node db/runner.ts".
3) Add a Vitest test that spins up a Docker Postgres (or skip container but validate SQL with pg client) and asserts tables exist.

Acceptance:
- Running `DATABASE_URL=postgres://... pnpm db:migrate` succeeds idempotently.
- Test verifies table presence and indices (query pg_catalog for index names).
- SQL matches fields and indexes from the specification.

Output:
- SQL file content and runner script.
```

---

## Prompt 3 — `attr-core`: Types, Slugs, UTM Derivation

```text
Step 3: packages/attr-core.

Goal:
- Centralize shared types, slug mapping, UTM derivation.

Tasks:
1) Add Zod schemas for Event:
   - ClickEvent, BookingCreatedEvent, BookingCanceledEvent, SignupConfirmedEvent, SignupUnsubscribedEvent.
   - Common fields: occurred_at (Date or string ISO), gl_cid_first, gl_cid_last (UUID), video_id, utm_* fields, destination, slug, event_name.
2) Export TypeScript types from Zod.
3) Implement DESTINATIONS map and SLUGS:
   - youtube-ai-coaching → calcom_ai_coaching, etc. (from spec).
4) Implement function deriveUtmFromSlug(slug: string): {source, medium, campaign, content}
   - source from slug prefix (youtube/linkedin), medium default "organic", campaign from destination, content from placement default (youtube_description/linkedin_profile).
   - Zod-validate slug is known; throw otherwise.
5) Unit tests for known slugs, and for unknown slug throwing.

Acceptance:
- Tests green.
- Package builds.

Output:
- Source code and tests for attr-core.
```

---

## Prompt 4 — `uuidv7` Utility

```text
Step 4: packages/uuidv7.

Goal:
- Provide Workers-safe UUIDv7 generator + validator.

Tasks:
1) Implement generateUuidV7(): string using crypto.getRandomValues and per spec bit layout (or a reliable implementation port).
2) Implement isUuidV7(str): boolean (regex + version nibble check).
3) Vitest: generate 10k uuids, assert uniqueness; assert format and version=7.

Acceptance:
- 10k generation test passes quickly.
- No external heavy deps.

Output:
- Code + tests.
```

---

## Prompt 5 — `cookie` Utility

```text
Step 5: packages/cookie.

Goal:
- Serialize/parse cookies with SameSite=Lax, Secure, domain=.gradientlabs.co, maxAge days.

Tasks:
1) serializeCookie(name, value, {days, domain, secure, sameSite}).
2) parseCookies(header: string): Record<string,string>.
3) defaultCookieOptions constant for our project (domain ".gradientlabs.co", days 180, secure true, sameSite "Lax").
4) Tests: round-trip, multiple cookies, edge cases (quoted values, spaces).

Acceptance:
- Unit tests green.

Output:
- Code + tests.
```

---

## Prompt 6 — Router Worker Skeleton

```text
Step 6: services/router-worker scaffold.

Goal:
- Hono app with /health route; Wrangler config; Miniflare test.

Tasks:
1) wrangler.toml for routes (local), vars placeholders for SUPABASE_URL, SUPABASE_SERVICE_KEY.
2) src/index.ts: Hono app, GET /health returns {ok:true}.
3) Vitest + Miniflare integration test: fetch /health gets 200 and json.

Acceptance:
- `pnpm -w test` runs integration test.
- Miniflare configured.

Output:
- Code, config, tests.
```

---

## Prompt 7 — Derive Attribution (Pure)

```text
Step 7: deriveAttributionFromSlug (pure).

Goal:
- Given slug + optional video_id override, produce a validated attribution object.

Tasks:
1) Implement in router-worker/src/lib/derive.ts:
   - Input: {slug: string, video_id?: string}
   - Look up destination via attr-core SLUGS
   - Compute UTMs via deriveUtmFromSlug
   - Return {destination, utm_source, utm_medium, utm_campaign, utm_content, video_id?:string}
2) Tests: known slugs, unknown slug throws, with/without video_id.

Acceptance:
- Pure tests green.
```

---

## Prompt 8 — Cookie First/Last-Touch (Pure)

```text
Step 8: cookie logic (pure).

Goal:
- Decide new gl_cid_first and gl_cid_last based on incoming cookies.

Tasks:
1) router-worker/src/lib/cids.ts:
   - computeCids({cookies:Record, now:Date, gen:()=>string}) returns {first, last, setFirst:boolean, setLast:boolean}
   - Rules: if no gl_cid_first, set both to new; else keep first, set last=new.
2) Tests: new visitor, returning visitor; ensure first remains stable.

Acceptance:
- Pure unit tests green.
```

---

## Prompt 9 — Apply Cookies to Response

```text
Step 9: cookie headers.

Goal:
- Given computeCids result, generate Set-Cookie headers for 180d, SameSite=Lax, Secure, domain .gradientlabs.co.

Tasks:
1) router-worker/src/lib/headers.ts -> buildSetCookieHeaders({first,last,setFirst,setLast}).
2) Tests: presence/absence of headers per scenario; flags present.

Acceptance:
- Tests green.
```

---

## Prompt 10 — Supabase Insert Wrapper

```text
Step 10: supabase insert wrapper.

Goal:
- Small client to insert a raw event with retry (2 attempts) and 1s timeout.

Tasks:
1) router-worker/src/lib/db.ts:
   - insertRawEvent(env, payload) uses fetch to Supabase REST (or serverless function) with SERVICE_ROLE key.
   - AbortController for timeout; retry on 5xx.
2) Zod-validate payload against ClickEvent schema (attr-core).
3) Unit tests: mock fetch; success, 5xx retry then success, timeout then fail (but caller can ignore).

Acceptance:
- Tests green.
```

---

## Prompt 11 — Router `/r/:slug` End-to-End

```text
Step 11: implement /r/:slug.

Goal:
- Parse query params (video_id optional).
- Compute cids; derive attribution; insert click event; set cookies; 302 to destination URL.

Tasks:
1) Hono route GET /r/:slug
2) Build event payload:
   - occurred_at=now ISO
   - event_name="click"
   - gl_cid_first, gl_cid_last
   - video_id (from query or "")
   - utm_*, destination, slug
3) insertRawEvent (non-blocking fallback): if insert fails, still redirect; log error.
4) Destination URL from attr-core DESTINATIONS map.
5) Miniflare integration tests:
   - New visitor: two Set-Cookie headers; 302; Location to correct URL.
   - Return visitor: one Set-Cookie (last only).

Acceptance:
- Integration tests green.
```

---

## Prompt 12 — Snippet: URL Builder (Pure)

```text
Step 12: packages/snippet url builder.

Goal:
- Build router URL including slug + video_id + preserve UTMs if present.

Tasks:
1) export function buildRouterUrl({slug, video_id?, utms?}): string
2) If cookies exist, do nothing special here (router sets cookies).
3) Tests: query construction; encoding; undefined excluded.

Acceptance:
- Unit tests green.
```

---

## Prompt 13 — Snippet: Static DOM Rewrite

```text
Step 13: snippet DOM rewrite.

Goal:
- Replace targets matching:
  - a[href*="cal.com"]
  - button[onclick*="stripe.com"]
- With router URLs for the correct slug (pass slug as data-attr on <script> tag or via global config).

Tasks:
1) Provide UMD build `dist/snippet.min.js` that reads:
   - window.GL_ATTR = { slug: "youtube-ai-assessment", video_id: "...optional..." }
2) On DOMContentLoaded, query selectors above, rewrite href or onclick accordingly (preserve target=_blank).
3) JSDOM tests: initial DOM rewritten correctly.

Acceptance:
- Bundle size < 6 KB minified (test roughly by byte length).
- Tests green.
```

---

## Prompt 14 — Snippet: MutationObserver

```text
Step 14: add MutationObserver.

Goal:
- Handle late-inserted CTAs (e.g., framework hydration).

Tasks:
1) Observe document.body for childList subtree mutations.
2) Re-run rewrite for added nodes (debounced).
3) Tests: simulate late append in JSDOM, verify rewrite applied.

Acceptance:
- Tests green; no infinite loops.
```

---

## Prompt 15 — Webhook Worker: Cal.com Signature Verify

```text
Step 15: services/webhook-worker (Cal.com).

Goal:
- POST /webhooks/calcom verifying signature and parsing event.

Tasks:
1) wrangler.toml with CALCOM_SECRET.
2) Hono route: verify hmac signature (doc convention: 'x-cal-signature' or per Cal.com docs), 400 on fail.
3) Zod schema for booking.created/booking.canceled minimal fields (id, createdAt, status, metadata).
4) Unit tests: signature pass/fail; schema validation errors.

Acceptance:
- Tests green.
```

---

## Prompt 16 — Webhook Idempotency

```text
Step 16: processed_webhooks.

Goal:
- Ensure each webhook event_id is processed once.

Tasks:
1) lib/db.ts for webhook-worker: insertProcessed(event_id) catching unique violation; hasProcessed(event_id).
2) Route logic: if processed -> 200 OK (no-op).
3) Tests: double POST same payload: first inserts event, second skips.

Acceptance:
- Integration tests green (Miniflare + mocked Supabase).
```

---

## Prompt 17 — Webhook → raw\_events (Cal.com)

```text
Step 17: insert booking events.

Goal:
- Map Cal.com event → `booking_created` / `booking_canceled` rows.

Tasks:
1) Extract attribution metadata from booking payload.metadata:
   gl_cid_first, gl_cid_last, video_id, utm_*.
2) Insert into raw_events with event_name and cal_booking_id.
3) Tests: valid payload inserts correct row; missing metadata leads to partial insert with empty strings (but log a warning).

Acceptance:
- Tests green.
```

---

## Prompt 18 — ConvertKit Webhook

```text
Step 18: ConvertKit integration.

Goal:
- POST /webhooks/convertkit verifying secret or IP allowlist (choose simple shared secret in header), parse events:
  - subscriber.created → signup_confirmed
  - subscriber.unsubscribed → signup_unsubscribed

Tasks:
1) wrangler.toml var CONVERTKIT_SECRET.
2) Zod schemas for minimal fields (subscriber id, custom_fields).
3) Insert rows with kit_subscriber_id and attribution fields from custom fields.
4) Tests: both event types insert; bad secret 401; missing fields 400.

Acceptance:
- Tests green.
```

---

## Prompt 19 — Admin App: Password Gate

```text
Step 19: apps/admin scaffold.

Goal:
- Next.js 14 app dir; Netlify adapter; simple password screen.

Tasks:
1) Create Next app with TypeScript; env ADMIN_PASSWORD.
2) Middleware checks cookie "admin_auth=1" else show login form (POST sets cookie HttpOnly, SameSite=Lax).
3) Simple / page that renders "Dashboard shell".

Tests:
- Playwright: cannot access dashboard without login; can access after login.

Acceptance:
- E2E auth test green.
```

---

## Prompt 20 — Admin: Supabase Aggregations

```text
Step 20: analytics API route.

Goal:
- Server route `/api/metrics?from=YYYY-MM-DD&to=YYYY-MM-DD&video=...` that queries Supabase for:
  - clicks by video_id, utm_content
  - bookings and signups joined by cids (count grouped)

Tasks:
1) SQL: aggregate counts per (video_id, utm_content, event_name).
2) Return JSON; handle date parsing; Zod validate query.
3) Unit tests: mock fetch to Supabase; shape correct.

Acceptance:
- Tests green.
```

---

## Prompt 21 — Admin UI: Table & Filters

```text
Step 21: metrics table.

Goal:
- Client page with date range picker, video id multi-select, and data table of counts.

Tasks:
1) Fetch from /api/metrics; render table grouped by video_id and utm_content with columns (clicks, bookings, signups).
2) Export CSV button.
3) Tests: component renders from mocked API; CSV generated.

Acceptance:
- Tests green.
```

---

## Prompt 22 — YouTube Analytics Integration

```text
Step 22: YouTube Analytics.

Goal:
- Server action to fetch view counts for list of video IDs in date range.

Tasks:
1) Setup OAuth credential placeholders; use service account if allowed, else OAuth manual token storage (dev note).
2) Implement server action getViews(videoIds: string[], from, to): Promise<Record<videoId, number>>.
3) UI: add a Views column and a Conversion Rate (Bookings/Views) column.

Tests:
- For now, mock API client; integration test uses stubbed responses.

Acceptance:
- Tests green; UI shows Conversion Rate.
```

---

## Prompt 23 — E2E: New Visitor Flow

```text
Step 23: Playwright E2E (new visitor).

Goal:
- Simulate clicking /r/youtube-ai-assessment?video_id=VID, ensure:
  - Cookies set for first+last
  - Redirect to offer page
  - Snippet rewrites CTA

Tasks:
1) Launch Miniflare for router + serve a static test offer page that loads snippet with GL_ATTR.slug set.
2) Playwright: visit router URL; follow redirect; inspect document to ensure link href now points to router.
3) Assert Set-Cookie headers present for both cids.

Acceptance:
- Test passes end-to-end.
```

---

## Prompt 24 — E2E: Returning Visitor Flow

```text
Step 24: Playwright E2E (returning).

Goal:
- After previous cookies, click a different slug. Verify:
  - Only gl_cid_last updated Set-Cookie
  - gl_cid_first unchanged
  - raw_events receives click

Tasks:
1) Reuse browser context with cookies from Step 23.
2) Navigate to /r/linkedin-ai-coaching; assert one Set-Cookie (last).
3) Verify captured event by intercepting Supabase insert mock endpoint or test double.

Acceptance:
- Test passes.
```

---

## Prompt 25 — Deploy Scripts & Checklists

```text
Step 25: deployment glue.

Goal:
- Add npm scripts and docs to deploy Workers & Admin; GA4 checklist.

Tasks:
1) package.json:
   - "deploy:router": "wrangler deploy services/router-worker"
   - "deploy:webhooks": "wrangler deploy services/webhook-worker"
   - "deploy:admin": "netlify deploy --prod"
2) README.md: secrets required (SUPABASE_URL, SERVICE_KEY, CALCOM_SECRET, CONVERTKIT_SECRET, ADMIN_PASSWORD); DNS steps for links.gradientlabs.co; GA4 cross-domain checklist.
3) CI job "deploy-on-main" gated to main branch with manual approval.

Acceptance:
- Scripts exist; README is explicit; CI workflow created.
```

---

# Wiring & Integration Notes (no stragglers)

* The **snippet** always consumes a **provided slug** (`window.GL_ATTR.slug`). Offer pages set that via an inline `<script>` block; no guessing.
* Router persists both CIDs and emits **UTMs + slug** into `raw_events`.
* Webhooks **require** the attribution metadata baked into Cal.com/ConvertKit:

  * For Cal.com, ensure booking link generation (in offer pages or intermediate redirect) includes `metadata[gl_cid_first]` etc., or store via Cal.com custom fields. (If metadata is not supported directly, add hidden fields or session store in Cal.com’s booking page via querystring; this is implementation-specific and can be validated once you choose your Cal.com method. The prompt leaves hooks for either.)
* Admin aggregates by `video_id` + `utm_content`, joining on event fields (no extra joins needed because data is denormalized).

---

## Risk Controls & Best Practices (baked into steps)

* **Idempotency** on webhooks prevents duplicate rows.
* **Append-only** events eliminates destructive updates.
* **Timeouts & retries** on Supabase insert prevent slow redirects.
* **Strict Zod validation** prevents schema drift.
* **Small, testable units** guarantee safe accretion.
* **Playwright E2E** proves real browser behaviors (cookies, redirects, DOM rewrites).

---

# Final Review: Are steps right-sized?

* Each step yields running code + tests with visible progress (healthcheck → redirect → DOM rewrite → webhook → dashboard).
* No step introduces multiple new concerns at once.
* The largest steps (router full flow, admin UI) are preceded by pure helpers & integration tests that de-risk them.
* All late wiring occurs **inside** steps that already have their dependencies implemented and tested.

✅ Result: Steps are small enough for safe TDD and big enough to move the project forward.

---

## Appendix — Offer Page Integration Snippet (how you’ll include it)

```html
<!-- In each Netlify page head or before </body> -->
<script>
  window.GL_ATTR = {
    slug: "youtube-ai-assessment", // page-specific
    video_id: new URLSearchParams(location.search).get("video_id") || undefined
  };
</script>
<script src="https://cdn.gradientlabs.co/snippet.min.js" defer></script>
```

(Selector coverage per your spec: `a[href*="cal.com"]`, `button[onclick*="stripe.com"]`.)