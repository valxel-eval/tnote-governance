# Plan: Walking skeleton: Tiny Notes home page (run-3)

One task in one repo, `valxel-eval/tnote-home`, carries the whole feature. It is a single pull request that leaves the template's `/healthz` and build untouched.

## Tasks
```json
{"tasks": [{"id": "TASK-1", "repo": "valxel-eval/tnote-home", "role": "consumer",
            "acs": ["AC-1", "AC-2", "AC-3", "AC-4", "AC-5", "AC-6", "AC-7", "AC-8"],
            "adrs": ["ADR-TNOTE-FEAT-4-1", "ADR-TNOTE-FEAT-4-2"],
            "files": ["src/App.tsx", "src/main.tsx", "nginx.conf", "src/App.test.tsx", "e2e/home.spec.ts", "e2e/greeting.spec.ts", "package.json", "package-lock.json"],
            "screens": []}]}
```

Details for the coder:
- **`src/App.tsx`**: a component with no props that renders `<main><h1>Tiny Notes</h1><p>Hello from Tiny Notes</p></main>`. It makes no fetch, keeps no state and has no sign-in.
- **`src/main.tsx`**: only the render call changes, to `<App />`. The telemetry, errors, flags, cohorts and `OpenFeatureProvider` startup stays as it is.
- **`nginx.conf`**: `location = /` serves `/index.html`, and `location /` uses `try_files $uri =404` (ADR-TNOTE-FEAT-4-1). Both keep the security-headers include and `Cache-Control: no-cache`. `/healthz`, `/assets/`, the forwarded paths and `server_tokens off` are unchanged.
- **`e2e/home.spec.ts`**: replaces `e2e/greeting.spec.ts` (delete that file). Keep the existing security-headers test. Add `@axe-core/playwright` as a devDependency, which is why `package.json` and `package-lock.json` change.
- **Unchanged, empty diff**: `index.html`, `vite.config.ts`, `Dockerfile`, `workload.yaml` (`visibility: [project]`, ADR-TNOTE-FEAT-4-2).
- **Left in place, unused**: `src/auth.ts`, `src/api/*`, `src/chat/*` and their tests, so coverage stays at or above 90%.

## Traceability
- AC-1 -> TASK-1
- AC-2 -> TASK-1
- AC-3 -> TASK-1
- AC-4 -> TASK-1
- AC-5 -> TASK-1
- AC-6 -> TASK-1
- AC-7 -> TASK-1
- AC-8 -> TASK-1
- NFR-1 -> TASK-1
- NFR-2 -> TASK-1
- NFR-3 -> TASK-1
- NFR-4 -> TASK-1
- NFR-5 -> TASK-1
- NFR-6 -> TASK-1

## Test cases
- TC-1 (AC-1, happy): in a browser against `BASE_URL`, GET / returns 200, shows one h1 "Tiny Notes" and the text "Hello from Tiny Notes" -> TASK-1 e2e/home.spec.ts::home_serves_heading_and_greeting
- TC-2 (AC-1, error): `App` renders the heading and greeting and makes no fetch, so no failing backend can break the page -> TASK-1 src/App.test.tsx::renders_heading_and_greeting_without_fetch_or_sign_in
- TC-3 (AC-2, happy): the page shows the heading and line, with no "Sign in" button and no `role=alert` -> TASK-1 e2e/home.spec.ts::home_serves_heading_and_greeting
- TC-4 (AC-2, error): `App` renders no "Sign in" button and no error element -> TASK-1 src/App.test.tsx::renders_heading_and_greeting_without_fetch_or_sign_in
- TC-5 (AC-3, happy): GET /healthz returns 200 with body `ok` -> TASK-1 e2e/home.spec.ts::healthz_returns_200_ten_times
- TC-6 (AC-4, reliability): 10 sequential GET /healthz calls all return 200, and the design stores nothing, publishes nothing and writes no audit record -> TASK-1 e2e/home.spec.ts::healthz_returns_200_ten_times
- TC-7 (AC-5, error): an unknown path returns 404, and the body has no "stack", "Error:", file path or nginx version -> TASK-1 e2e/home.spec.ts::unknown_path_returns_plain_404
- TC-8 (AC-6, happy): after merge, `post-deploy.yml` runs the new e2e file against the dev deployment, so AC-1 and AC-3 are checked on the built image -> TASK-1 e2e/home.spec.ts::home_serves_heading_and_greeting
- TC-9 (AC-7, permission): GET / and GET /healthz with no cookie or token return 200, with no `set-cookie` header and no 3xx -> TASK-1 e2e/home.spec.ts::no_cookie_and_no_redirect
- TC-10 (AC-8, accessibility): the axe scan with WCAG 2.1 A/AA tags reports no violations on / -> TASK-1 e2e/home.spec.ts::home_has_no_axe_violations
- TC-11 (NFR-1, performance): 50 requests each to / and /healthz, p95 under 500 ms -> TASK-1 e2e/home.spec.ts::p95_under_500ms
- TC-12 (NFR-2, availability): in the same run, /healthz and / both return 200 from the same nginx process and image -> TASK-1 e2e/home.spec.ts::healthz_returns_200_ten_times
- TC-13 (NFR-3, accessibility): `App` renders exactly one h1 -> TASK-1 src/App.test.tsx::renders_heading_and_greeting_without_fetch_or_sign_in
- TC-14 (NFR-3, accessibility): axe checks contrast, document language and a non-empty title -> TASK-1 e2e/home.spec.ts::home_has_no_axe_violations
- TC-15 (NFR-4, privacy): there is no `set-cookie`, and the body text equals the fixed content with no user identifier -> TASK-1 e2e/home.spec.ts::no_cookie_and_no_redirect
- TC-16 (NFR-5, maintainability): unit-test line coverage stays at or above 90% under the template's vitest thresholds -> suite vitest-coverage
- TC-17 (NFR-5, maintainability): the diff leaves `index.html`, `vite.config.ts`, `Dockerfile` and `workload.yaml` empty, and the file list matches the task (checked at PR review; no test enforces it) -> manual: no automated check of file-level diff scope exists in the template
- TC-18 (NFR-6, security): both endpoints answer GET only, and the response bodies and headers carry no secret or config value -> TASK-1 e2e/home.spec.ts::no_cookie_and_no_redirect

## Acceptance tests
The product has no acceptance repo and the feature does not span repos, so there are no acceptance tests. The e2e tests in `e2e/home.spec.ts` run by `post-deploy.yml` serve that purpose.

## Risk
The riskiest part is the `nginx.conf` `location /` change, because it removes the template's SPA fallback for every path. Three things reduce the risk:
- the change is two small blocks, and the security-headers include and `server_tokens off` are kept;
- `unknown_path_returns_plain_404` and `home_serves_heading_and_greeting` run post-deploy against the real image;
- no caller depends on the fallback today (no BFF, no routes), and reverting is a one-file revert.

The second risk is whether elmpp and `post-deploy.yml` can reach the project-visible dev endpoint (see Open).

## Agent notes
- Assumed: no UX spec exists, so `screens` is empty. The page is one static view with no design-record screens to build.
- Assumed: the repo's existing vitest layout and 90% threshold apply. The unit test sits next to `App.tsx` in `src/App.test.tsx`.
- Assumed: NFR-2's "does not return 200 while it cannot serve /" holds by construction, because `/healthz` and `/` are the same nginx process and image. No test can induce that state in a deployment, so TC-12 checks only the positive case. The same applies to AC-4's "no data, event or audit record is created": nothing in the design can create one, so TC-6 checks only the repeated 200s.
- Changed: AC-6 has no test of its own. TC-8 reuses the post-deploy e2e run, which proves the built image runs in dev. That the pipeline builds from the unchanged entry, Dockerfile and `workload.yaml` is shown by CI passing and by TC-17.
- Changed: TC-17 is `manual:` because nothing in the template checks which files changed. It is the one case that needs a person at release. If you would rather not have a manual case, drop it, and NFR-5 is then covered by coverage only.
- Changed: ADR-TNOTE-FEAT-4-3 (add `tnote-home` to the product architecture) is not tagged to TASK-1. It is a documentation amendment in `valxel-eval/tnote-governance`, which is not an affected repo, and a task there would be scope creep. Someone at the gate needs to make that amendment separately.
- Changed: the HLD lists `e2e/greeting.spec.ts` as replaced. The task lists it so the coder deletes it. Leaving it would fail post-deploy.
- Traded off: one task rather than splitting the nginx change from the page change. A split would leave the page and its post-deploy e2e out of step, and the whole diff is small enough for one review. The risk is carried by the e2e tests listed above.
- Traded off: about seven tests carry 18 TC lines, as asked. One e2e test covers several criteria, so one failure can fail several lines.
- Open: how do elmpp and `post-deploy.yml` reach a dev endpoint with `project` visibility only (see the HLD's Open)? If they can't, AC-2 and AC-6 cannot be met in this repo.
- Open: G4 must approve the public, no-token exception in ADR-TNOTE-FEAT-4-2. Until it does, TASK-1 should not merge.
- Open: should the page title in `index.html` ("Valxel web app") change to "Tiny Notes"? The plan leaves it, because it is non-empty and NFR-5 wants an empty diff there.