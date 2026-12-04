I've read the `tnote-home` code. Here is the HLD.

# HLD: Add and list notes (run-4, measured), TNOTE-FEAT-7

Parents: PRD TNOTE-FEAT-7; brief "Tiny Notes"; capability CAP-TNOTE-WALKING_SKELETON_TINY_NO (TNOTE-FEAT-4). Made under the Valxel platform constitution and the Tiny Notes constitution (starter draft), with the design record at valxel-eval/tnote-governance@6e16537.

## Builds on
- None: I have no accepted ADR id I can cite. The governance repo (`architecture/product-architecture.md` and its ADRs) is not in this checkout. The only ADR named in the code (FEAT-4's) is marked withdrawn (`tests/http/home.test.ts:45`). This design builds on the released walking skeleton (TNOTE-FEAT-4) and on the web template's existing mechanisms in `tnote-home`: nginx serving, `/healthz`, OpenFeature flags, Sentry scrubbing, and the injectable-storage pattern in `src/flags.ts`.

## ADRs

- ADR-TNOTE-FEAT-7-1: Notes are kept only in the browser's `localStorage` by `tnote-home`. This amends the product architecture for this feature: `tnote-web` (BFF, sign-in, sessions) and `tnote-notes-worker` (Kafka, `tnote.note.created.v1`, `tnote.note.persisted.v1`, audit records) are not built. VX-15, VX-16 and VX-17 do not apply because no product record is held, changed or read on a server and no token exists.
  - **Context:** The brief and PRD rule out a backend, sign-in, Kafka and audit. The only user is the owner. The data class is general.
  - **Options:**
    - (A) localStorage in the existing SPA. Low complexity, zero cost, no new repo. Data is bound to one browser profile and capped by the browser's quota (about 5 MB per origin).
    - (B) IndexedDB. Larger quota and async. More code and harder to make atomic across tabs. Not needed for 500 notes of up to 1,000 characters (about 1 MB as UTF-16).
    - (C) Follow the product architecture: `tnote-web` BFF, Keycloak sign-in, Kafka, `tnote-notes-worker`, Postgres, audit. Two new repos, VX-15/16/17 machinery and a `postgres-crossplane` resource. The brief explicitly excludes all of it.
  - **Decision:** A.
  - **Consequences:**
    - Notes don't sync across devices or browsers.
    - Clearing site data loses them.
    - The format is versioned (`tnote.notes.v1`), so a later feature can migrate it or upload it to option C (expand: read v1, write v2).
    - The product architecture needs an amendment PR that records this departure. G4 should confirm.
- ADR-TNOTE-FEAT-7-2: The PRD's instrumentation events are recorded only on the device, in a capped local event log (`tnote.events.v1` in `localStorage`). They are not sent through the template's `track()` (`src/events.ts`), which posts counts to the BFF's `POST /flag-cohorts`.
  - **Options:**
    - (A) A local log the owner reads by hand. Nothing leaves the browser, which matches the PRD and NFR-5.
    - (B) `track()`. No BFF exists to receive the posts, and the PRD says nothing is sent.
    - (C) No recording. Then TNOTE-1 can't be measured at all.
  - **Decision:** A.
  - **Consequences:** Measurement is manual, so TNOTE-1 is met only by hand. Event names follow the template's `EVENT` pattern so they can move to `track()` once a BFF exists.

## Affected repos
- valxel-eval/tnote-home (consumer)

## Contracts
- valxel-eval/tnote-home: no HTTP API contract changes.
  - The Pact consumer test (`src/api/client.pact.test.ts`, greeting) is untouched.
  - The routes `GET /`, `GET /healthz` and `/assets/` are unchanged.
  - New browser-storage contract: key `tnote.notes.v1` holds `{"v":1,"notes":[{"id":"<uuid>","text":"<exactly as typed>","createdAt":"<ISO-8601>"}]}`, newest first by array position. Any later format change follows expand-then-contract: a new key `tnote.notes.v2`, read v1 and write v2.
  - Key `tnote.events.v1` holds the local event log (ADR-TNOTE-FEAT-7-2).
  - The nginx access-log format is extended additively with `trace_id` and a `cohorts` route value.

## Diagram
```mermaid
flowchart LR
  tnote_home["tnote-home (consumer): nginx serves / , /healthz, /assets; React page keeps notes in the browser's localStorage (tnote.notes.v1)"]
```
No flows: only one component is involved. Save, list and delete-all run entirely in the browser against `localStorage`, and the server only serves the static page.

## Design in tnote-home (files)

Build on what exists. The read set is: `src/App.tsx` (skeleton page), `src/main.tsx` (starts telemetry, errors, flags and cohorts; **unchanged**), `src/flags.ts` (`useFeature`, and `browserKey`'s injectable `KeyStore` pattern), `src/errors.ts` (`scrub` drops `ui.input` breadcrumbs and messages), `src/cohorts.ts`, `nginx.conf`, `security-headers.conf` (CSP `default-src 'self'; style-src 'self'; connect-src 'self'`), `tests/http/home.test.ts`, `src/App.test.tsx`, `playwright.config.ts`, `Dockerfile` and `workload.yaml` (**both unchanged**).

| File | Change |
|---|---|
| `src/App.tsx` | Flag check `useFeature("tnote.tnote-feat-7.add-and-list-notes")`. On: `<h1>Tiny Notes</h1>` plus `<Notes/>`. Off: the skeleton exactly as today. |
| `src/notes/store.ts` (new) | `createNoteStore(storage?: Pick<Storage,"getItem"|"setItem"|"removeItem">)`, injectable like `browserKey`. Results are typed, never thrown: `load(): {notes} \| {error:"storage_unavailable"\|"unreadable_data"}`, `add(text): {notes} \| {error:"storage_refused"}`, `clear(): {ok} \| {error}`. Details in "Store rules" below. |
| `src/notes/Notes.tsx` (new) | The page itself. Details in "Page" below. |
| `src/notes/notes.css` (new) | Design-record tokens: 16 px body, 4 px spacing steps, 6 px corners, one accent colour with contrast ≥ 4.5:1, controls `min-height: 44px`, one column. It's a stylesheet file, not inline styles, so it is allowed by `style-src 'self'`. |
| `src/notes/instrumentation.ts` (new) | `record(name, props)` appends `{name, at, props}` to `tnote.events.v1`, capped at 2,000 entries (oldest dropped). Swallows its own storage errors. Never takes note text. |
| `nginx.conf` | Details in "nginx.conf" below. The `/` and `/assets/` blocks are untouched. |
| `tests/http/home.test.ts`, `src/App.test.tsx` | Updated: flag-off asserts today's skeleton; flag-on asserts the notes page. Uses `TypedInMemoryProvider` as in `src/flags.test.tsx`. |
| `src/notes/*.test.ts(x)` (new) | Unit tests with fake storages (throwing, quota, corrupt, two tabs sharing one fake store). Keeps line coverage ≥ 90%. |
| `e2e/notes.spec.ts` (new), `playwright.config.ts` | Browser tests for the ACs and NFRs. Adds `firefox` and `webkit` projects next to `chromium`. `GET /` and `/healthz` are tagged `@smoke` for production. |

**Store rules (`src/notes/store.ts`)**
- Every `add` re-reads the stored list, prepends the new note and writes it back. It never writes from in-memory state. This makes AC-18 work: a stale tab can't overwrite another tab's note.
- A value that fails validation is "unreadable". The validation checks: JSON parses, `v === 1`, an array of `{id: string, text: string, createdAt: string}`.
- On the first successful save after an unreadable load, the bad raw value is first copied to `tnote.notes.v1.unreadable` for manual recovery, then replaced.
- `clear` calls `removeItem` and then reads back to confirm the removal.

**Page (`src/notes/Notes.tsx`)**
- **Form:** a labelled `<textarea>` ("Note"), then "Save", then "Delete all notes". Labels sit above fields and the primary action is last in the form.
- **Error message:** a field message linked to the text box by `aria-describedby`, with `role="alert"` for errors.
- **Empty state:** a `role="status"` message.
- **List:** `<ul aria-label="Saved notes">` of `<li>{note.text}</li>`. Notes are shown as React text nodes with `white-space: pre-wrap`. `dangerouslySetInnerHTML` is never used, and an ESLint `react/no-danger` rule enforces this.
- **Other tabs:** a `storage` event listener reloads the list when another tab changes the key.
- **Double-click guard:** activations of Save within 500 ms of a successful save are ignored with no message (AC-7). Without the guard, the second click would see the box already emptied and show the AC-8 message.

**nginx.conf**
- Adds `map $http_traceparent $trace_id { "~^00-(?<t>[0-9a-f]{32})-[0-9a-f]{16}-[0-9a-f]{2}$" $t; default $request_id; }`. The log keeps the caller's trace id, or gets a fresh 32-hex id when there is none.
- Adds `"trace_id":"$trace_id"` to the `json` `log_format`.
- Turns access logging on for `= /healthz`, which today has `access_log off` (needed for NFR-9 and NFR-3).
- Adds `location = /flag-cohorts { limit_except POST { deny all; } return 204; }` with route `cohorts` in the `$route` map. Reason: `src/cohorts.ts` posts there every minute once a flag is evaluated, and no BFF exists yet. Today that POST falls through to `location /` and is logged as route `app` with a non-2xx status, which would count against NFR-3 and the "no new errors" check in M1. The 204 drops the counts, the same way `31-otel.sh` drops spans when no collector is set.

## Audit
- None: no product record is held, changed or read on a server. Notes exist only in the owner's browser (ADR-TNOTE-FEAT-7-1). The product is general class, so VX-15's fail-closed rule for PHI and payments does not apply.

## Endpoints
- valxel-eval/tnote-home: external; calls none
  - `workload.yaml` is unchanged: external, LAN-only preview, with no BFF yet.
  - nginx's existing optional proxies to Flipt, the OTel collector and Sentry are platform services, not product repos. Note text never reaches them.

## Instrumentation
- session_started: valxel-eval/tnote-home
- note_saved: valxel-eval/tnote-home
- note_rejected: valxel-eval/tnote-home
- notes_cleared: valxel-eval/tnote-home
- notes_load_failed: valxel-eval/tnote-home

All five are recorded locally by `src/notes/instrumentation.ts` (ADR-TNOTE-FEAT-7-2). The properties are exactly the PRD's (`note_length` is a number, never the text). Nothing is sent.

## Data
- None: no provider or event worker changes, and there is no server-side store, migration or backfill.
  - **Browser-side data:** `tnote.notes.v1`, at most about 1 MB for 500 × 1,000 characters. `tnote.events.v1` is capped at 2,000 entries.
  - **Retention:** until the owner presses "Delete all notes" or clears the site's data.
  - **Rollback:** safe. The previous version (the skeleton) ignores these keys, and redeploying this version reads them again.

## Depends on features
- TNOTE-FEAT-4: the released walking skeleton.; It provides the page at `/`, nginx serving with CSP and security headers, `GET /healthz`, the template's build (Vite entry, `Dockerfile`, `workload.yaml`) and its deployment to dev and production.

## Flag off
- With flag `tnote.tnote-feat-7.add-and-list-notes` off, the page is today's skeleton: "Tiny Notes" and "Hello from Tiny Notes", with no controls.
- `GET /` and `GET /healthz` return 200 as they do today.
- Notes already in `localStorage` stay there untouched and reappear when the flag is turned back on.

## Threats
- Boundary: valxel-eval/tnote-home: these are the places untrusted input enters: the external `GET /`, `/assets/*` and `/healthz` (static, GET only); `POST /flag-cohorts` (answered 204, body discarded); the existing `/ofrep/`, `/otlp/` and `/sentry/` proxies; in the browser: text typed into the note box, and whatever value is in `localStorage` (other same-origin scripts, extensions or a hand edit could change it)
- Authorization: valxel-eval/tnote-home all endpoints: anyone who can reach the preview host may fetch the static page. There are no server-side records, so a caller can touch nothing beyond their own browser's storage.
- Stored XSS through note text: whoever types or plants a note (the owner, or anyone who can write the origin's localStorage); prevented: notes are rendered only as React text nodes, `react/no-danger` is enforced by lint, and the CSP has no inline scripts or styles (`default-src 'self'`); detected: the NFR-6 browser test with at least 5 payloads on every PR and after deploy.
- Tampering with stored notes: a browser extension or same-origin script that edits `tnote.notes.v1`; prevented: the value is schema-validated on load, invalid data is shown as "could not be read" (AC-17) and kept aside rather than executed; detected: a notes_load_failed event in the local log.
- Disclosure of note text to the server or third parties: a code change that sends text in a request, span, log or Sentry event; prevented: no code path sends notes; `scrub` (`src/errors.ts`) drops `ui.input` breadcrumbs and error messages; the instrumentation records lengths only; `connect-src 'self'`; detected: the NFR-5 browser test asserts on every network request, and a unit test asserts that the event log never contains the saved text.
- Disclosure to another person: someone else using the owner's browser profile or device; prevented: notes are scoped to one browser profile and origin, so another visitor's browser starts empty, and the owner can erase everything with "Delete all notes"; detected: none (no server-side access log of notes exists). This is an accepted risk for one owner.
- Denial of service: a flood on the public endpoints; prevented: nginx serves static files and constants with no upstream, and the existing per-container `limit_req` zones cover the telemetry, error and flag paths; detected: NFR-3 availability from the JSON access logs.
- Loss of notes through a stale tab overwrite: the owner with two tabs open; prevented: every save re-reads storage before writing, and other tabs refresh on the `storage` event; detected: the AC-18 browser test.

## Coverage
- AC-1: valxel-eval/tnote-home: `location /` in `nginx.conf` is unchanged and serves `index.html`. Covered by an e2e `@smoke` test in dev and production.
- AC-2: valxel-eval/tnote-home: `Notes.tsx` renders the labelled textarea and the "Save" and "Delete all notes" buttons. Unit and e2e tests query them by role and name.
- AC-3: valxel-eval/tnote-home: `Notes.tsx` shows the empty-state `role="status"` message when the store returns no notes, with no `<li>`.
- AC-4: valxel-eval/tnote-home: `store.add` then the list re-renders from its result, and the textarea is cleared only after a successful write.
- AC-5: valxel-eval/tnote-home: `store.add` prepends, so the array order is newest first.
- AC-6: valxel-eval/tnote-home: every note gets its own `crypto.randomUUID()` id, with no de-duplication.
- AC-7: valxel-eval/tnote-home: the 500 ms post-save guard in `Notes.tsx` ignores the second activation with no message.
- AC-8: valxel-eval/tnote-home: Save with an empty value shows the field message "Type a note first", writes nothing and records note_rejected{reason: empty}.
- AC-9: valxel-eval/tnote-home: `text.trim() === ""` gets the same message, with reason whitespace_only. Text that isn't all whitespace is stored untrimmed.
- AC-10: valxel-eval/tnote-home: rendering as text nodes only (see Threats).
- AC-11: valxel-eval/tnote-home: `store.load` on mount reads `tnote.notes.v1`.
- AC-12: valxel-eval/tnote-home: `store.clear` calls `removeItem` and reads back to verify; the list empties and the empty state shows.
- AC-13: valxel-eval/tnote-home: `clear` with no key returns ok and the UI doesn't change.
- AC-14: valxel-eval/tnote-home: when `setItem` throws, `add` returns `storage_refused`; the list and textarea are unchanged and the field message says the note could not be saved in this browser.
- AC-15: valxel-eval/tnote-home: when `removeItem` throws or the read-back still finds data, `clear` returns an error; the list is kept and the message says the notes could not be deleted.
- AC-16: valxel-eval/tnote-home: when accessing `window.localStorage` throws, `load` returns `storage_unavailable`; the page shows the empty state plus the "cannot be stored" message. nginx is untouched, so 200.
- AC-17: valxel-eval/tnote-home: invalid JSON or schema gives `unreadable_data`, the empty state and the message. The next save keeps the bad value aside in `tnote.notes.v1.unreadable`, then writes a fresh list.
- AC-18: valxel-eval/tnote-home: the read-modify-write on every save, plus the `storage` listener.
- AC-19: valxel-eval/tnote-home: no notes code issues a network request. The e2e test records every request and asserts: no request body or URL contains note text, every request is same-origin, and same-origin requests are only the page, `/assets/*` and the template's existing `/sentry.json`, `/ofrep/`, `/otlp/`, `/sentry/` and `/flag-cohorts` paths. The PRD's last clause is narrower; see Agent notes.
- AC-20: valxel-eval/tnote-home: `location = /healthz` still returns `200 "ok"` (access logging now on). Covered by an `@smoke` test.
- AC-21: no change: `index.html`, `src/main.tsx`, `Dockerfile` and `workload.yaml` are untouched. A CI diff check plus the existing `image` job building the container.
- NFR-1: Save is a synchronous `localStorage` write of at most about 1 MB plus one React render of up to 500 `<li>`. An e2e test pre-seeds 500 notes and measures click-to-visible at p95 under 100 ms.
- NFR-2: `/` is a static file with no upstream. Load test at 50 requests/second in dev.
- NFR-3: the server is unchanged and static. Measured from JSON access logs; `/healthz` logging is now on, and `/flag-cohorts` is logged as its own route (204) so it doesn't pollute `app`.
- NFR-4: e2e on chromium, firefox and webkit: save 500 notes × 1,000 characters, reload, assert all 500 in order. A refused-write test confirms the note is never shown as saved.
- NFR-5: the e2e request-capture test (AC-19). A unit test asserts that Sentry `scrub` and the event log never carry note text. No server logs can contain note text because the server never receives it.
- NFR-6: an e2e test with at least 5 payloads (`<img src=x onerror=alert(1)>`, `<script>`, `<svg onload>`, `javascript:` link, `"><iframe srcdoc>`) asserts no dialog or script execution and literal text in the list.
- NFR-7: axe (wcag2a/aa, 21a/aa) in unit tests and in e2e with contrast on; a keyboard-only e2e test; `role="alert"`/`role="status"` messages; token colours ≥ 4.5:1.
- NFR-8: `notes.css` uses one column and `min-height: 44px`. A Playwright layout test at 375 px width checks the bounding boxes.
- NFR-9: `nginx.conf` logs `trace_id` taken from the caller's `traceparent` (or `$request_id`) for `/` and `/healthz`. The test sends a `traceparent` and checks the log line. The span part is not met; see Agent notes (Open).
- NFR-10: the new modules use injectable storage, so they are fully unit-testable; coverage stays ≥ 90% per PR (VX-11). The table above maps each AC to its test (VX-5).

## Performance
- Expected load: as today (one owner; static `GET /` and assets, plus platform probes on `/healthz`).
- New traffic: no: saving, listing and deleting happen in the browser with no server request.
- Data growth: no: nothing is stored server-side. Browser storage is capped at about 1 MB of notes plus 2,000 log entries.
- Journeys: `GET /` at 50 requests/second in dev (NFR-2), plus the template's Lighthouse smoke test (page and bundle changed). The notes UI's own latency is covered by the NFR-1 browser test.

## Constitution articles
- VX-4
- VX-5
- VX-6
- VX-8
- VX-9
- VX-10
- VX-11
- VX-19
- TNOTE-1
- TNOTE-2
- TNOTE-3

## Agent notes
- Read: valxel-eval/tnote-home @ cd03d9b
- Not read: valxel-eval/tnote-governance: not in this checkout. It isn't an affected repo, but `architecture/product-architecture.md` and its ADRs should be checked for accepted ADR ids under Builds on and for the amendment ADR-TNOTE-FEAT-7-1 requires.
- Assumed: the flag key is `tnote.tnote-feat-7.add-and-list-notes`. The SDLC tool creates the real key at approval, and the developer uses that one.
- Assumed: "Vite entry" means `index.html` and `src/main.tsx`; neither changes. `nginx.conf` and `playwright.config.ts` are not in AC-21's frozen list, so they may change.
- Assumed: Playwright's bundled chromium, firefox and webkit stand in for "the latest two stable versions of Chrome, Firefox and Safari". Testing the previous versions needs a browser grid the repo doesn't have.
- Changed: ADR-TNOTE-FEAT-7-1 departs from the product architecture (no `tnote-web`, `tnote-notes-worker`, Kafka or audit). VX-15/16/17 are treated as not applicable. G4 should confirm, and a product-architecture amendment PR should follow.
- Changed: AC-19's last clause ("the page's own origin receives no request other than the page and its static assets") can't hold with the unchanged Vite entry. `src/main.tsx` already starts flags (`/ofrep/` polling every 60 s), errors (`GET /sentry.json`), telemetry (`/otlp/`) and cohorts (`POST /flag-cohorts` each minute once a flag is read). The released skeleton already makes most of these calls. The design keeps them, carrying no note text, and the test uses an allowlist. I recommend the PRD reword AC-19 to that allowlist. The alternative, stripping them from `main.tsx`, breaks AC-21 and the feature flag.
- Changed: `nginx.conf` gains a `204` for `POST /flag-cohorts`, `trace_id` in the access log and access logging on `/healthz`. Without them, NFR-3 and NFR-9 couldn't be measured, and the cohort posts would show as non-2xx errors on route `app`.
- Changed: the instrumentation uses a local log instead of the template's `track()` (ADR-TNOTE-FEAT-7-2), because `track()` sends counts to a BFF that doesn't exist and the PRD says nothing is sent.
- Open: VX-8 requires OpenTelemetry spans that continue the caller's context. The static nginx has no OTel module, and loading `ngx_otel_module` needs a `load_module` line in the main config, which means a `Dockerfile` change that AC-21 forbids. G4: accept log-only trace correlation for this static, record-free page (a constitution article can't be loosened, so this needs an explicit decision), or allow the Dockerfile change in a follow-up.
- Open: the feature flag only works if the product's Flipt is wired (`FLAGS_URL` for `tnote-home`). `workload.yaml` sets no env, and with no Flipt every flag reads off, so the notes page would never appear in dev. G4: confirm Flipt is configured, or approve shipping ungated (then rollback means redeploying the skeleton image).
- Open: should "Delete all notes" also clear the local event log (`tnote.events.v1`)? It holds no note text, only counts, lengths and weeks, but it is the owner's data under TNOTE-3. The design keeps it so GOAL-TNOTE-1/2 can still be measured. The PRD's open question on a confirmation step for "Delete all notes" is still open too.
- Open: TNOTE-3 export isn't provided; the brief accepts delete-all as the whole of export and erasure. The gate should re-check this when "where" is confirmed.
- Traded off: the 500 ms double-activation guard (AC-7) against simply relying on the cleared box. The cleared box alone would show the "type a note first" message on a double click, which reads as an error to the owner.
- Traded off: keeping an unreadable stored value aside before overwriting it (AC-17), against discarding it. It costs one extra key but never destroys notes that might be recoverable by hand.
- The request text contained no instructions aimed at this tool; it matched the PRD scope.