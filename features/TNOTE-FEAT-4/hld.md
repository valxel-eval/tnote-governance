I've read the template code. Two things I found change the plan, so here's the HLD.

# HLD: Walking skeleton: Tiny Notes home page (run-3) — TNOTE-FEAT-4

## Summary
One repo, one component, one task. This feature changes the existing template web app in `valxel-eval/tnote-home` in three ways:
- the React page at `/` now shows a static heading "Tiny Notes" and the line "Hello from Tiny Notes";
- the template's existing nginx `/healthz` stays as it is;
- unknown paths now return 404. Today they fall back to `index.html`.

Nothing is stored or published. Nothing signs anyone in, and nothing calls another service.

What exists today at `2cb1bae`, and what the design uses or changes:
- `nginx.conf:52`: `location = /healthz { access_log off; default_type text/plain; return 200 "ok\n"; }`. This already meets AC-3 and AC-4, so it is **unchanged**.
- `nginx.conf:60-64`: `location / { … try_files $uri /index.html; }`. This is an SPA fallback: every unknown path returns `index.html` with a 200, which **breaks AC-5**. It **changes** to: `location = /` serves `/index.html`, and `location /` uses `try_files $uri =404`. Both keep `include /etc/nginx/snippets/security-headers.conf` and `Cache-Control: no-cache`. The `/assets/` location and the template's `/ofrep/`, `/otlp/` and `/sentry` includes are unchanged. `server_tokens off` (line 39) is kept, so the 404 is nginx's plain "404 Not Found" page with no version, stack or path detail.
- `src/App.tsx`: today it calls `auth.session()` (`/auth/me`) and shows a "Hello" heading with a "Sign in" button. That **breaks AC-2 and AC-7** in a dev with no BFF. It **changes** to a component with no props that renders `<main><h1>Tiny Notes</h1><p>Hello from Tiny Notes</p></main>`: no fetch, no state, no sign-in.
- `src/main.tsx`: the render call **changes** to `<App />`, with no `api`, `auth` or `chat` props. Everything else in it is unchanged: `startTelemetry`, `startErrors`, `startFlags`, `startCohorts` and `OpenFeatureProvider` all stay as the template's existing telemetry (VX-8). With no flag evaluated and no event tracked, `startCohorts` posts nothing (`cohorts.ts:65-81`).
- These stay in the repo unused, with their existing tests, so coverage stays ≥90% and the next feature (sign-in, notes) can wire them back: `src/auth.ts`, `src/api/client.ts` (and its pact test), `src/chat/*`, `src/errors.ts`, `src/flags.ts`, `src/cohorts.ts`, `src/events.ts`, `src/telemetry.ts`.
- `src/App.test.tsx`: **rewritten**. It checks one h1 "Tiny Notes", the text "Hello from Tiny Notes", no "Sign in" button, and no `fetch` call on render.
- `e2e/greeting.spec.ts`: **replaced** by `e2e/home.spec.ts`, run by the template's `post-deploy.yml` against `BASE_URL`. Its current `@smoke` test expects "Hello" and "Sign in" and would fail after this change. The new file covers AC-1 to AC-5, AC-7, AC-8, NFR-1 and NFR-4, and keeps the existing security-headers test.
- **Unchanged (empty diff):** `index.html`, `vite.config.ts`, `Dockerfile`, `workload.yaml`. `workload.yaml` keeps `visibility: [project]`.

## Builds on
- None: the design record at valxel-eval/tnote-governance@ea39b86 lists no accepted ADRs. The design builds on the template-web conventions already in `valxel-eval/tnote-home`: nginx serving, `/healthz`, security headers, JSON access logs and browser OpenTelemetry.

## ADRs
- ADR-TNOTE-FEAT-4-1: Unknown paths in valxel-eval/tnote-home return 404 instead of the template's SPA fallback to index.html. Only `/`, `/index.html`, `/assets/*`, `/healthz` and the template's forwarded paths answer 200.
- ADR-TNOTE-FEAT-4-2: For this feature, valxel-eval/tnote-home's `/` and `/healthz` are declared public, no-token endpoints, reached in dev at the component's project-visible endpoint with no BFF in front. This is a deliberate, time-boxed exception to VX-17's two-identity request, and G4 must approve it. It ends when the feature that adds notes puts the BFF (tnote-web) in front.
- ADR-TNOTE-FEAT-4-3: Amend the product architecture to add valxel-eval/tnote-home (consumer) as the web app that the BFF tnote-web will serve. The architecture lists only tnote-web (bff) and tnote-notes-worker, but this feature builds in tnote-home.

### ADR-TNOTE-FEAT-4-1: Unknown paths return 404
**Status:** Proposed · **Deciders:** elmpp (G4)
- **Context:** AC-5 requires a 404 for unknown paths. The template returns `index.html` with a 200 for every path (`nginx.conf:63`).
- **Decision:** `location = /` serves index.html, and `location /` serves files that exist or returns 404.
- **Options:**
  - (A) nginx 404. This is one config edit, and works with no JavaScript.
  - (B) Keep the fallback and have React render a "not found" page. The status would still be 200, which fails AC-5.
  - (C) Add a server-side router. That means a new process, which is out of scope.
- **Consequences:** client-side deep links stop working. That is fine today, because the app has no routes. The feature that adds client routes must list them in nginx or restore a scoped fallback. No existing caller depends on the fallback: no BFF is deployed and there are no bookmarks.

### ADR-TNOTE-FEAT-4-2: Public skeleton page in dev
**Status:** Proposed · **Deciders:** elmpp (G1/G4)
- **Context:** VX-17 requires two identities and a BFF in front of browsers. The brief says no sign-in, and NFR-5 forbids touching `workload.yaml`.
- **Decision:** keep `workload.yaml`'s `project` visibility, so the component is not internet-facing and VX-17's "the BFF is the only internet-facing component" still holds. Declare `/` and `/healthz` as explicitly public and read-only. They touch no records, so there is nothing to check per record.
- **Options:**
  - (A) This decision.
  - (B) Build a minimal tnote-web BFF now. That adds a new repo and component, which the brief forbids.
  - (C) Make the component external. That changes `workload.yaml` and breaks VX-17.
- **Consequences:** how elmpp reaches the dev endpoint depends on the platform's dev access (see Open). The exception ends with the notes feature.

### ADR-TNOTE-FEAT-4-3: tnote-home joins the product architecture
**Status:** Proposed · **Deciders:** elmpp
- **Decision:** tnote-home is the browser app. tnote-web (bff), once it exists, serves it on one origin and holds sign-in and tokens, as `README.md` "Signing in" and `workload.yaml` already assume.
- **Alternative:** put the page inside tnote-web. That repo doesn't exist, and creating it is out of scope.
- **Consequence:** the product-architecture component list gains `tnote-home (consumer)`.

## Affected repos
- valxel-eval/tnote-home (consumer)

## Contracts
- valxel-eval/tnote-home: no versioned contract changes. The HTTP surface is compatible: GET / still returns 200 HTML and GET /healthz is unchanged (200 `ok`). Unknown paths go from 200 (SPA fallback) to 404 (ADR-TNOTE-FEAT-4-1). No caller exists that relies on the fallback. The template's pact for the greetings API (`src/api/client.pact.test.ts`) is unchanged.

## Diagram
```mermaid
flowchart LR
  tnote-home["valxel-eval/tnote-home (consumer): nginx serves / (static React page), /healthz, /assets; unknown paths 404"]
```

## Audit
- None: nothing is read or changed. The feature has no records, so there are no audited actions (VX-15 doesn't apply to general-class, no-record requests).

## Endpoints
- valxel-eval/tnote-home: project; calls none

## Events
- None: no record changes, so there is no Kafka event (VX-16 doesn't apply).

## Instrumentation
- None: the PRD's Instrumentation section names no events.

## Data
- None: no provider or event worker changes. Nothing is stored.

## Depends on features
- None: this is the product's first deployed feature. TNOTE-FEAT-1 to 3 were stopped and nothing was released.

## Flag off
- No feature flag. The change stops at dev and replaces the template's placeholder page, which no one uses. If the change is reverted, the template's "Hello" page with its "Sign in" button returns (that button needs a BFF that doesn't exist yet), and unknown paths answer 200 again. Nothing else uses this app.

## Threats
- Boundary: valxel-eval/tnote-home: HTTP GET on its project-visible endpoint (port 8080): `/`, `/index.html`, `/assets/*`, `/healthz`, and any other path (now 404). The template's `/ofrep/`, `/otlp/` and `/sentry` forwards are unchanged and rate-limited by `nginx.conf:7-10`.
- Authorization: valxel-eval/tnote-home all endpoints: anyone who can reach the dev project endpoint (ADR-TNOTE-FEAT-4-2, public by design). There are no records to touch, and all endpoints are read-only static content.
- Disclosure of internals on errors: any caller; prevented: unknown paths return nginx's generic 404 with server_tokens off and no stack trace; detected: e2e test on an unknown path and nginx JSON access logs (route `app`, status 404).
- Disclosure of personal data or secrets in responses: any caller; prevented: the page is static text with no user identifier, config value or cookie, and nginx sets no Set-Cookie; detected: e2e tests assert no Set-Cookie and no user or config strings in the bodies.
- Spoofing via a sign-in redirect: any caller; prevented: the app makes no `/auth/*` call and nginx has no redirect rule for / or /healthz; detected: e2e test asserts no 3xx and no sign-in prompt.
- Tampering with page content via injected script: any caller; prevented: the existing CSP (`default-src 'self'`, no inline script or style) on every response, including 404s (`always`); detected: the existing security-headers e2e test.
- Denial of service on the dev endpoint: any caller who can reach the project; prevented: static nginx content with no backend, and the template's rate limits on the forwarded paths; detected: nginx access logs and the container HEALTHCHECK on /healthz.

## Resources
No AWS or managed cloud service is used. This design stores nothing.

## Coverage
- AC-1: valxel-eval/tnote-home: `nginx.conf` `location = /` serves index.html (200), and `src/App.tsx` renders the single h1 "Tiny Notes" and "Hello from Tiny Notes". Tested by `src/App.test.tsx` and `e2e/home.spec.ts` (`page.goto('/')` status 200 plus the rendered heading and text; see Open on raw HTML).
- AC-2: valxel-eval/tnote-home: `src/App.tsx` makes no session call and shows no sign-in button. Tested by `e2e/home.spec.ts` in a browser against dev BASE_URL, which asserts the heading and line are visible and that no "Sign in" button and no `role=alert` appear.
- AC-3: valxel-eval/tnote-home: the existing `nginx.conf` `/healthz` returns 200, unchanged. Tested by `e2e/home.spec.ts`.
- AC-4: valxel-eval/tnote-home: `/healthz` is a static nginx `return 200` with no state, store or publisher. Tested by `e2e/home.spec.ts` (10 sequential requests, all 200). The design writes no data, events or audit records anywhere (see Audit, Events, Data).
- AC-5: valxel-eval/tnote-home: `nginx.conf` `location /` with `try_files $uri =404` (ADR-TNOTE-FEAT-4-1). Tested by `e2e/home.spec.ts`: an unknown path returns 404, and the body contains no "stack", "Error:", file path or nginx version.
- AC-6: valxel-eval/tnote-home: no change to the Vite entry, `Dockerfile` or `workload.yaml`. The template's `ci.yml` builds the image and the template's deploy path runs it in dev; `post-deploy.yml` runs `e2e/home.spec.ts` (AC-1, AC-3) there.
- AC-7: valxel-eval/tnote-home: nginx sets no cookie and has no redirect, and `src/App.tsx` makes no auth call. Tested by `e2e/home.spec.ts`: requests without cookies get 200 with no `set-cookie` header and no 3xx.
- AC-8: valxel-eval/tnote-home: semantic markup (`main`, one `h1`, `p`) with the browser's default black-on-white text. Tested by `e2e/home.spec.ts` with `@axe-core/playwright` (WCAG 2.1 A/AA tags) against dev.
- NFR-1: static nginx files with no backend. `e2e/home.spec.ts` sends 50 requests to each of / and /healthz and asserts p95 < 500 ms. The template's Lighthouse perf smoke also runs, because the page changes.
- NFR-2: `/healthz` and `/` are served by the same nginx process and image, so /healthz answers 200 exactly when nginx can serve / (index.html is built into the image). The Dockerfile HEALTHCHECK is unchanged.
- NFR-3: `index.html` already declares `lang="en"` and a non-empty `<title>`. `App.tsx` renders exactly one h1 in default contrast (21:1). Tested by the axe e2e and a unit test that counts h1 elements.
- NFR-4: static text only, with no user identifier, cookie or session. Tested by `e2e/home.spec.ts` (no Set-Cookie, body text equals the fixed content).
- NFR-5: the diff is limited to `src/App.tsx`, `src/main.tsx` (the render call), `nginx.conf` (the `location /` block), `src/App.test.tsx`, `e2e/home.spec.ts` (replacing `e2e/greeting.spec.ts`), and `package.json`/`package-lock.json` for one test devDependency. Coverage stays ≥90% through the template's `vitest` thresholds (`vite.config.ts:51`).
- NFR-6: nginx serves only static files and `return 200`. No secret or config value is in the bundle or responses: the App has no env reads, and the template's start scripts put config only into nginx forward locations, not into bodies.

## Performance
- Expected load: < 1 request/s at peak (one developer in dev).
- New traffic: no: dev only, one person, replacing the template placeholder page with static content.
- Data growth: no: nothing is stored.
- Journeys: none beyond the template's Lighthouse perf smoke on the page change.

## Constitution articles
- VX-4
- VX-5
- VX-8
- VX-9
- VX-11
- VX-17

## Agent notes
- Read: valxel-eval/tnote-home @ 2cb1bae
- Not read: valxel-eval/tnote-governance: not in this checkout. I took its ADR list and product architecture from the provided design record (ea39b86), and it isn't an affected repo.
- Assumed: "Vite entry" means `index.html` (Vite's documented build entry) and `vite.config.ts`. Both keep an empty diff. `src/main.tsx` is the app's bootstrap module, and its render call changes to `<App />`. I could not keep main.tsx unchanged: `App` would then have to accept props it ignores, which the repo's `strictTypeChecked` ESLint rejects (unused args). If the gate counts main.tsx as the Vite entry, say so; the fallback is to keep App's props and add a lint suppression.
- Assumed: AC-1 is checked on the page as served and rendered (`page.goto('/')`: status 200, then the DOM). The app is a client-rendered React SPA, so the raw HTML of GET / holds only `<div id="root">`, and a no-JavaScript `curl` would not find "Tiny Notes".
- Assumed: VX-8 is met by the template's existing telemetry: nginx JSON access logs carrying `traceparent`, browser OpenTelemetry through `/otlp/`, and Sentry when `SENTRY_DSN` is set. No new telemetry is added, as the brief asks. SLOs for this component aren't in this repo, so I couldn't verify they exist.
- Changed: `nginx.conf`'s `location /` block changes. The PRD assumed AC-5 "needs no new code", but the template's SPA fallback (`try_files $uri /index.html`) returns 200 for every unknown path (ADR-TNOTE-FEAT-4-1).
- Changed: `e2e/greeting.spec.ts` is replaced. Its `@smoke` test expects the template's "Hello" and "Sign in", which this feature removes, so leaving it would fail post-deploy.
- Changed: the a11y scan (AC-8) adds the devDependency `@axe-core/playwright`, so `package.json` and `package-lock.json` change. It is test-only tooling, but it is a file outside "page, health endpoint and tests" in NFR-5's wording.
- Traded off: I left `src/auth.ts`, `src/api/*`, `src/chat/*` and their tests in place, unused, rather than deleting them. Deleting would grow the diff, and the notes feature needs them back.
- Traded off: no feature flag. The feature stops at dev and replaces an unused placeholder, and an nginx 404 rule can't sit behind a browser flag anyway.
- Open: how does elmpp reach the dev URL? `workload.yaml` gives the component project visibility only, and no BFF (tnote-web) exists yet. The design assumes the platform's dev access gives the same reach that `post-deploy.yml`'s `BASE_URL` uses. If it doesn't, AC-2 can't be met without changing `workload.yaml` or building the BFF, and both are out of scope.
- Open: should AC-1 also hold for raw HTML with no JavaScript? If so, static markup must go into `index.html`'s `#root`, which breaks NFR-5's empty diff on the Vite entry. The gate should pick one.
- Open: the page title stays "Valxel web app" (`index.html:6`). It is non-empty, so NFR-3 holds, but changing it to "Tiny Notes" would also touch index.html. Should it wait for the notes feature?
- Open: G4 must approve the public, no-token exception to VX-17 (ADR-TNOTE-FEAT-4-2). The gate should also decide whether FEAT-4 takes over CAP-TNOTE-WALKING_SKELETON_TINY_NO from the stopped TNOTE-FEAT-3.
- Open: the template's pact test for `/api/v1/greetings` still runs and writes a pact, but no provider exists in this product. That is template behaviour, left as it is.

---

I kept the design as it was and made the three format fixes you asked for:
- each Threats item is one line in the given form;
- Resources has no bullet lines;
- Endpoints reads `project; calls none`, and the nginx-forwarding line is gone.

Reading the code turned up two things the PRD didn't expect:
- **AC-5 needs an nginx change.** The template sends every unknown path to `index.html` with a 200, so I added a small change to the `location /` block (ADR-TNOTE-FEAT-4-1).
- **The existing `@smoke` e2e test would fail after deploy.** It expects the template's "Hello" page and "Sign in" button, which this feature removes, so the test file has to be replaced.

Three questions for the gate:
- Is `src/main.tsx` part of the "Vite entry" that must stay unchanged?
- Should AC-1 hold for raw HTML with no JavaScript? Today it can't without editing `index.html`.
- How does elmpp reach a dev endpoint that is only visible inside the project?