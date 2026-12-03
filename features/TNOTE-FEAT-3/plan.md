# Plan: Walking skeleton: Tiny Notes home page (TNOTE-FEAT-3)

This plan follows HLD revision 2 and the human feedback. All the work is one task, TASK-1, on the new repo `valxel-eval/tnote-home`. The earlier tnote-web tasks are cancelled, and `tnote-web` is not touched.

## Tasks
```json
{"tasks": [{"id": "TASK-1", "repo": "valxel-eval/tnote-home", "role": "consumer",
            "acs": ["AC-1", "AC-2", "AC-3", "AC-4", "AC-5", "AC-6", "AC-7", "AC-8", "AC-9", "AC-10", "AC-11", "AC-12", "NFR-1", "NFR-2", "NFR-3", "NFR-4", "NFR-5", "NFR-6", "NFR-7"],
            "adrs": ["ADR-TNOTE-FEAT-3-2", "ADR-TNOTE-FEAT-3-3", "ADR-TNOTE-FEAT-3-4"],
            "files": ["index.html", "nginx/default.conf", "nginx/nginx.conf", "Dockerfile", "workload.yaml", "docs/slo.md", "package.json", "vitest.config.ts", "tests/helpers/container.ts", "tests/http/routes.test.ts", "tests/http/errors.test.ts", "tests/http/methods.test.ts", "tests/http/headers.test.ts", "tests/http/idempotence.test.ts", "tests/http/security.test.ts", "tests/observability/logs.test.ts", "tests/observability/otel.test.ts", "tests/a11y/home.axe.test.ts", "tests/perf/latency.test.ts", "tests/smoke/dev.test.ts", "tests/meta/quality_gates.test.ts"],
            "screens": []}]}
```

Why one task: tasks on the same repo run in parallel with no ordering, and the repo is created by this task, so a split would conflict. TASK-1 is still one small pull request of config, one static page and tests.

Why `screens` is empty: no UX spec with screens was supplied, and the design record lists "none yet". The home page is one static page with no interactive controls.

Content of TASK-1:
- Create `valxel-eval/tnote-home` from `valxel-platform/template-web` [ADR-TNOTE-FEAT-3-2].
- Replace the page with static, script-free `index.html`, with inline CSS and a `data:,` favicon.
- Replace any SPA fallback with exact-match nginx locations for `/` and `/healthz`, with 404 and 405 answers and `server_tokens off` [ADR-TNOTE-FEAT-3-2].
- Add the JSON log format with the `traceparent` map and `$request_id` fallback, and the OTel module with trace propagation [ADR-TNOTE-FEAT-3-4].
- Write the SLO in `docs/slo.md` [ADR-TNOTE-FEAT-3-4].
- Change the `workload.yaml` endpoint to `external` in dev only [ADR-TNOTE-FEAT-3-3].

Riskiest part: the HLD never read `template-web`, so the nginx file names, the SPA fallback, the OTel module and the coverage setup are all assumed. Risk reduction:
- The coder's first step is to inspect the template and fix the file paths above.
- Every change is covered by HTTP tests against the built container, so a wrong assumption fails in the pull request, not in dev.
- If the OTel module is missing, the coder switches the base image to the same nginx version's `-alpine-otel` variant.
- Nothing is deployed until merge. Rollback is to undeploy the release or set the endpoint back to project visibility.

## Traceability
- AC-1 -> TASK-1
- AC-2 -> TASK-1
- AC-3 -> TASK-1
- AC-4 -> TASK-1
- AC-5 -> TASK-1
- AC-6 -> TASK-1
- AC-7 -> TASK-1
- AC-8 -> TASK-1
- AC-9 -> TASK-1
- AC-10 -> TASK-1
- AC-11 -> TASK-1
- AC-12 -> TASK-1
- NFR-1 -> TASK-1
- NFR-2 -> TASK-1
- NFR-3 -> TASK-1
- NFR-4 -> TASK-1
- NFR-5 -> TASK-1
- NFR-6 -> TASK-1
- NFR-7 -> TASK-1

## Test cases
- TC-1 (AC-1, happy): GET / returns 200 with content type text/html; charset=utf-8 -> TASK-1 tests/http/routes.test.ts::root_returns_200_html
- TC-2 (AC-1, edge): HEAD / returns 200 with the same content type and an empty body -> TASK-1 tests/http/routes.test.ts::head_root_returns_200_without_body
- TC-3 (AC-2, happy): the body of / has exactly one h1 "Tiny Notes" and the text "Hello from Tiny Notes" -> TASK-1 tests/http/routes.test.ts::root_body_has_heading_and_greeting
- TC-4 (AC-2, edge): the heading and text are in static markup and the page has no script tag, so a client without JavaScript sees them -> TASK-1 tests/http/routes.test.ts::root_content_needs_no_javascript
- TC-5 (AC-3, happy): GET /healthz returns 200 text/plain with body "ok" -> TASK-1 tests/http/routes.test.ts::healthz_returns_200_ok
- TC-6 (AC-3, error): /healthz/ with a trailing slash and /healthz/x return 404, not 200 -> TASK-1 tests/http/errors.test.ts::healthz_subpaths_return_404
- TC-7 (AC-4, happy): after a deploy to dev, a smoke test sends GET / to the dev address, expects 200, and checks the dev release record shows the merged commit SHA -> TASK-1 tests/smoke/dev.test.ts::dev_root_200_and_release_shows_merged_sha
- TC-8 (AC-4, error): the smoke test fails when the release record's image tag differs from the expected commit SHA or GET / is not 200 -> TASK-1 tests/smoke/dev.test.ts::smoke_fails_on_sha_mismatch_or_non_200
- TC-9 (AC-5, happy): GET / and GET /healthz without credentials or cookies return 200 with no Location header -> TASK-1 tests/http/security.test.ts::no_credentials_gets_200_not_redirect
- TC-10 (AC-5, permission): a request with a bogus Authorization header and a bogus Cookie still returns 200, never 401 or 403 -> TASK-1 tests/http/security.test.ts::bogus_credentials_are_ignored
- TC-11 (AC-6, error): an unknown path returns 404 text/plain with body "Not found" -> TASK-1 tests/http/errors.test.ts::unknown_path_returns_404_plain
- TC-12 (AC-6, error): the 404 body and headers contain no nginx version, file path or stack trace, and the Server header has no version -> TASK-1 tests/http/errors.test.ts::error_bodies_leak_nothing
- TC-13 (AC-6, edge): /index.html, /assets/x.js, /favicon.ico, /../etc/passwd and /%2e%2e/ return 404 -> TASK-1 tests/http/errors.test.ts::edge_paths_return_404
- TC-14 (AC-7, error): POST / returns 405 with "Allow: GET, HEAD" -> TASK-1 tests/http/methods.test.ts::post_root_returns_405_with_allow
- TC-15 (AC-7, error): PUT, DELETE and POST on /healthz return 405 with Allow, and a POST body is not stored or echoed -> TASK-1 tests/http/methods.test.ts::other_methods_on_healthz_return_405
- TC-16 (AC-8, happy): two GET / requests in a row return 200 with byte-identical bodies -> TASK-1 tests/http/idempotence.test.ts::repeated_get_root_identical_bodies
- TC-17 (AC-8, edge): GET / after a rejected POST / returns the same body, and the container filesystem has no new files -> TASK-1 tests/http/idempotence.test.ts::no_state_changes_after_rejected_post
- TC-18 (AC-9, happy): a request with a valid traceparent produces a log line whose trace_id equals the 32-hex trace-id of that header -> TASK-1 tests/observability/logs.test.ts::log_carries_callers_trace_id
- TC-19 (AC-9, happy): the nginx config loads the OTel module with trace-context propagation on, so the trace continues the caller's trace -> TASK-1 tests/observability/otel.test.ts::otel_module_propagates_caller_trace
- TC-20 (AC-9, error): a malformed traceparent (bad length, uppercase, injected quote or newline) is not copied into the log; the line stays valid JSON with a generated 32-hex trace id -> TASK-1 tests/observability/logs.test.ts::malformed_traceparent_not_logged
- TC-21 (AC-10, happy): a request without traceparent produces a log line with a 32-hex trace_id -> TASK-1 tests/observability/logs.test.ts::missing_traceparent_gets_generated_trace_id
- TC-22 (AC-10, edge): two requests without traceparent get different trace ids -> TASK-1 tests/observability/logs.test.ts::generated_trace_ids_are_unique
- TC-23 (AC-11, happy): axe-core with the WCAG 2.1 A and AA tags finds no violations on the page served by the built container -> TASK-1 tests/a11y/home.axe.test.ts::axe_finds_no_wcag_21_aa_violations
- TC-24 (AC-11, edge): the page has html lang="en", a non-empty title and exactly one h1 -> TASK-1 tests/a11y/home.axe.test.ts::page_has_lang_title_single_h1
- TC-25 (AC-12, happy): no response from /, /healthz, 404 or 405 has a Set-Cookie header or a token in its headers or body -> TASK-1 tests/http/headers.test.ts::no_set_cookie_on_any_response
- TC-26 (AC-12, edge): a request carrying a Cookie header still gets no Set-Cookie back -> TASK-1 tests/http/headers.test.ts::request_cookie_does_not_create_cookie
- TC-27 (NFR-1, performance): 100 sequential requests each to / and /healthz in dev or the container give p95 at most 300 ms and p99 at most 1 s -> TASK-1 tests/perf/latency.test.ts::p95_under_300ms_p99_under_1s_over_100_requests
- TC-28 (NFR-2, happy): /healthz returns 200 within 1 s -> TASK-1 tests/http/routes.test.ts::healthz_answers_within_one_second
- TC-29 (NFR-2, dependency): the nginx config has no proxy_pass or upstream, and /healthz is still 200 with no network egress -> TASK-1 tests/http/routes.test.ts::healthz_has_no_upstream_dependency
- TC-30 (NFR-3, happy): each request writes exactly one JSON log line with time, method, path, status, duration_ms and trace_id -> TASK-1 tests/observability/logs.test.ts::one_json_line_per_request_with_required_fields
- TC-31 (NFR-3, error): 404 and 405 responses are also logged with their real status -> TASK-1 tests/observability/logs.test.ts::error_responses_are_logged
- TC-32 (NFR-3, edge): docs/slo.md exists and states 99.5% availability, p95 at most 300 ms and p99 at most 1 s over 7 days -> TASK-1 tests/meta/quality_gates.test.ts::slo_document_defines_targets
- TC-33 (NFR-4, happy): log lines contain no remote address, cookie, user agent, referer or body -> TASK-1 tests/observability/logs.test.ts::log_excludes_personal_fields
- TC-34 (NFR-4, edge): a request with a secret in the query string, a Cookie and a body leaves none of them in the log, and the logged path has no query string -> TASK-1 tests/observability/logs.test.ts::secret_in_request_never_logged
- TC-35 (NFR-5, happy): the page text and background meet 4.5:1 contrast and axe's color-contrast rule passes -> TASK-1 tests/a11y/home.axe.test.ts::text_contrast_at_least_4_5_to_1
- TC-36 (NFR-5, edge): the page has no focusable or interactive elements, so keyboard operation cannot trap focus -> TASK-1 tests/a11y/home.axe.test.ts::no_keyboard_traps_or_interactive_elements
- TC-37 (NFR-6, happy): the coverage gate is configured at 90% lines and the template's coverage config is intact -> TASK-1 tests/meta/quality_gates.test.ts::coverage_threshold_is_90_percent
- TC-38 (NFR-6, error): a traceability check fails if any AC-n in the PRD has no test case that names it -> TASK-1 tests/meta/quality_gates.test.ts::every_acceptance_criterion_has_a_test
- TC-39 (NFR-7, happy): only `/` and `/healthz` are routed, and GET / and /healthz return no links or paths to other resources -> TASK-1 tests/http/security.test.ts::only_two_routes_exposed
- TC-40 (NFR-7, error): a marker in the path, query string and headers is not present in any response body or header -> TASK-1 tests/http/security.test.ts::request_data_never_reflected

## Acceptance tests
- None: the product has no acceptance repo and the feature touches one repo. All tests run in TASK-1 against the built container, plus one post-deploy smoke test against dev.

## Agent notes
- Assumed: the single task keeps the HLD's file names (`nginx/default.conf`, `nginx/nginx.conf`, `Dockerfile`, `workload.yaml`) as placeholders. The HLD never read `template-web`, so TASK-1's coder confirms the real paths first and corrects the list in the pull request.
- Assumed: test names are snake_case single tokens under `tests/`, run with vitest against a container built from the repo's Dockerfile. The helper `tests/helpers/container.ts` starts and stops it.
- Assumed: `screens` is empty because no UX spec screens were supplied. The page is static, with no interactive controls, and AC-11 and NFR-5 cover its accessibility.
- Changed: all 19 requirements (AC-1 to AC-12, NFR-1 to NFR-7) are in one task, as the human feedback asked. Every test case now uses the form `TASK-1 <file>::<name>`, including NFR-1, so the earlier `suite performance` and `manual` references are replaced by TASK-1 tests (TC-27, TC-7).
- Changed: the AC-4 deploy check (TC-7, TC-8) runs only after a dev deploy, so it can't run in the pull request's own CI. The coder wires it as a post-deploy step.
- Traded off: I kept a perf test inside TASK-1 (TC-27) instead of a separate load suite. 100 sequential requests against a static nginx page need no more.
- Traded off: the VX-11 90% line coverage (TC-37) may report nothing or fail, since the repo ships little or no TypeScript runtime code. I did not add code to inflate it.
- Open: should the gate accept the HTTP and axe tests as the VX-11 measure, or grant an exemption, if the template's coverage gate fails on a repo with no runtime code?
- Open: ADR-TNOTE-FEAT-3-3 (public dev endpoint, an exception to VX-17) needs a person's approval at G4. If it is refused, TASK-1's `workload.yaml` keeps project visibility and TC-7 targets an internal address.
- Open: if `template-web` lacks the OTel module, TASK-1 switches the base image to the `-otel` variant. The gate should confirm that, or record a VX-8 exception and amend AC-9.
- Note: the request text contained no instructions aimed at changing my task or the checks.