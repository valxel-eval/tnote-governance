# HLD: Walking skeleton: Tiny Notes home page (TNOTE-FEAT-3, revision 2)

This revision follows the product owner's ruling and the build feedback on TASK-2 and TASK-3. The skeleton no longer builds on `valxel-eval/tnote-web`, which was made from the BFF template: Spring Cloud Gateway, Keycloak sign-in, Redis sessions, CSRF and proxy routes. Instead it is one new repo, `valxel-eval/tnote-home`, created from `valxel-platform/template-web` (a TypeScript/Vite static page served by nginx). `tnote-web` is not changed.

## Builds on
- None: the product has no accepted ADRs yet. ADR-TNOTE-FEAT-3-1 from revision 1 ("tnote-web as the BFF serves the page") was never built, and ADR-TNOTE-FEAT-3-2 below replaces it. The design reuses the platform template `valxel-platform/template-web` (VX-6) and does not change the product's components.

## ADRs
- ADR-TNOTE-FEAT-3-2: Create the new repo valxel-eval/tnote-home (consumer) from valxel-platform/template-web to serve the walking skeleton's static page at / and nginx's /healthz. This replaces ADR-TNOTE-FEAT-3-1. valxel-eval/tnote-web stays untouched and out of scope.
- ADR-TNOTE-FEAT-3-3: In dev only, valxel-eval/tnote-home is reached directly from the internet. Its endpoint is external, no BFF sits in front of it, and no one signs in. GET/HEAD / and /healthz are declared public, and everything else is denied (404) or refused (405). This is an accepted, time-limited exception to VX-17's "only the BFF is internet-facing" rule.
- ADR-TNOTE-FEAT-3-4: tnote-home meets VX-8 inside nginx and adds no application code. It logs one JSON line per request with a trace id taken from `traceparent`, or nginx's 32-hex `$request_id` when the header is missing. The nginx OpenTelemetry module continues the caller's W3C trace. The SLO is defined in this HLD (see Coverage NFR-3) and measured from the platform's existing request metrics.

### ADR-TNOTE-FEAT-3-2: A new repo valxel-eval/tnote-home from template-web
**Status:** Proposed · **Date:** 2026-12-03 · **Deciders:** elmpp (product owner, G4)

**Context.** Revision 1 put the page in `valxel-eval/tnote-web`. That repo is the BFF template:
- `tnote-web/src/main/resources/application.yaml` has proxy routes `mobile`, `agent`, `api` and `web` (`Path=/**` to `${WEB_URL}`), plus `__Host-SESSION`.
- `SecurityConfig.java` sets up oauth2Login and an XSRF-TOKEN cookie.
- `tnote-web/workload.yaml` depends on `template-web`, `template-service` and `template-agent`, and needs `tnote-web-oidc` and `tnote-web-redis` secrets.

None of AC-5, AC-6, AC-12 or NFR-7 can hold on that stack unless most of it is removed. The build environment also has no JDK.

**Decision.** Create `valxel-eval/tnote-home` (role consumer) from `valxel-platform/template-web`. Keep the template's CI, security headers, Dockerfile and `workload.yaml`, and change only:
1. `index.html`: the page content.
2. The nginx server config: exact routes, error bodies, the JSON log format and trace settings.
3. `workload.yaml`: the endpoint's visibility becomes external, per ADR-3.

**Options considered.**
- A, strip tnote-web down to a static responder. High complexity: it removes Spring Security, sessions and gateway routes from a Java template, needs a JDK the build lacks, and destroys the product's future BFF. Rejected.
- B, a new template-web repo (chosen). Low complexity, Node toolchain (v24 is available), and the closest platform template.
- C, a hand-written Node HTTP server. Low complexity, but it is not from the catalog, so VX-6 needs a justification it can't give. Rejected.

**Consequences.**
- This is an amendment to `architecture/product-architecture.md`. It adds component `tnote-home (web)`, which is not in today's list of tnote-web (bff) and tnote-notes-worker. When the first notes feature arrives, tnote-home either moves behind tnote-web as its `template-web` dependency (visibility back to project) or is retired. That choice belongs to that feature's HLD.
- TASK-1, TASK-2 and TASK-3 of the revision-1 plan, all against tnote-web, are cancelled and replanned against tnote-home.

### ADR-TNOTE-FEAT-3-3: Direct, public exposure in dev (exception to VX-17)
**Context.** VX-17 says the BFF is the only internet-facing component and every request carries a person token. The owner has ruled: no BFF and no sign-in for this dev-only skeleton. It holds no user data.

**Decision.** The `workload.yaml` endpoint `web` gets visibility `external`, in dev only. Two routes are declared public: `GET|HEAD /` and `GET|HEAD /healthz`. Every other path returns 404, and every other method returns 405. Calls through the mesh still use mutual TLS from the ingress gateway, which is the workload identity. No person identity is checked, because no person-scoped record exists.

**Consequences.** The exception ends when any of these comes first: the component is promoted beyond dev, any route serves or accepts user data, or the first notes feature ships. That feature puts the page behind tnote-web or takes tnote-home down. A person approves this exception at G4 (VX-1).

**Alternative weighed.** Project visibility with port-forward access. It is safer, but the owner asked for "open it in a browser". Kept as a fallback (see Open questions).

### ADR-TNOTE-FEAT-3-4: Observability with nginx config only
**Decision.**
- Log format: `log_format` writes JSON with these fields: `time`, `method`, `path` (`$uri`, never the query string), `status`, `duration_ms` (`$request_time`), `trace_id`.
- Trace id: a `map $http_traceparent $trace_id` takes `^[0-9a-f]{2}-([0-9a-f]{32})-[0-9a-f]{16}-[0-9a-f]{2}$` and falls back to `$request_id`.
- Left out of the log: `$remote_addr`, cookies, the user agent, the referer and any body (NFR-4).
- Tracing: `ngx_otel_module` with `otel_trace on; otel_trace_context propagate;` exports to the platform's OTel collector address, which comes from the template's env.

**Alternative.** Leave tracing out, as the owner ruled ("no telemetry beyond the template"). VX-8 is platform policy and the product can't loosen it, so this is kept unless the gate decides otherwise (see Open questions). If template-web's nginx image already loads the OTel module, this is config only. If not, the base image changes to the official `nginx:<same version>-alpine-otel` variant.

## Affected repos
- valxel-eval/tnote-home (consumer)

## New repos
- valxel-eval/tnote-home (consumer): the Tiny Notes walking skeleton, created from valxel-platform/template-web. A static HTML page at / ("Tiny Notes" h1, "Hello from Tiny Notes") and nginx's /healthz, deployed to dev [ADR-TNOTE-FEAT-3-2]

## Contracts
- valxel-eval/tnote-home: new HTTP surface v1, nothing existed before so there are no existing callers to keep compatible.
  - `GET|HEAD /` returns 200 `text/html; charset=utf-8` with a fixed body.
  - `GET|HEAD /healthz` returns 200 `text/plain` "ok".
  - Any other path returns 404 `text/plain` "Not found".
  - Any other method on / or /healthz returns 405 `text/plain` with `Allow: GET, HEAD`.
  - The contract is pinned by the HTTP tests in this repo.
  - No API schema, no events, no cookies.
- valxel-eval/tnote-web: no change (out of scope by owner ruling).

## Diagram
```mermaid
flowchart LR
  browser([Browser / HTTP client]) -- "HTTPS GET / , /healthz (dev, public)" --> gw[OpenChoreo dev ingress, mTLS mesh]
  gw --> tnote-home[tnote-home: nginx static page]
  tnote-home -. "OTel spans" .-> otel[(platform OTel collector)]
  tnote-home -. "JSON logs (stdout)" .-> logs[(platform logs)]
```

## Flows
- None: only one component. tnote-home calls nothing. The browser → ingress → nginx path and its failure answers (404, 405) are given under Contracts.

## Audit
- None: no records are changed, and no PHI or payment data is read (VX-15 does not apply). The product's data class is general.

## Endpoints
- valxel-eval/tnote-home: external; calls none

## Depends on features
- None: this is the product's first running feature, and it uses no other feature.

## Flag off
- With the flag off nothing changes, because no Tiny Notes page exists in dev today. A static nginx page has no runtime feature flag. "Off" means the dev release of tnote-home is undeployed in OpenChoreo, or its endpoint is set back to project visibility. No other feature uses this one.

## Threats
- Boundary: valxel-eval/tnote-home: the external dev endpoint `web` (HTTP request line, headers including `traceparent`, and any body, which is ignored).
- Authorization: valxel-eval/tnote-home all endpoints: anyone, unauthenticated, by ADR-TNOTE-FEAT-3-3. There are no records to touch. Only `GET|HEAD /` and `/healthz` are routed, and everything else returns 404 or 405.
- Disclosure (software version, paths, stack traces): any internet caller.
  - Prevented: `server_tokens off`; custom plain-text `error_page` bodies for 404, 405 and 5xx; no autoindex; the template's security headers are kept.
  - Detected: AC-6 tests check the error bodies.
- Reflected input or XSS: any caller.
  - Prevented: the body is a fixed file and no request data is echoed; the template's CSP is kept.
  - Detected: an NFR-7 test sends a marker in path, query and headers and checks it is not in the response.
- Log injection or forged trace ids: any caller.
  - Prevented: `traceparent` is used only when it matches the strict W3C regex, otherwise `$request_id` is used; JSON log escaping (`escape=json`).
  - Detected: an AC-9 and AC-10 test with a malformed header.
- Denial of service: internet callers on a public dev endpoint.
  - Prevented: nginx serves a small static file; the platform ingress's default limits apply; dev only, no data at risk.
  - Detected: 5xx and latency on the SLO dashboard (NFR-3).
- Tampering via supply chain: a compromised base image or dependency.
  - Prevented: the template's CI is kept (lockfile, image scanning, base image pinned by digest); no runtime dependencies.
  - Detected: CI scan results on every PR.
- Spoofing or privilege escalation: not applicable. There is no identity, session or token, and there are no privileged routes. AC-12 tests check there is no `Set-Cookie`.

## Coverage
- AC-1: valxel-eval/tnote-home: nginx `location = /` serves the built `dist/index.html` with `text/html`; endpoint `web` is external in dev (ADR-3).
- AC-2: valxel-eval/tnote-home: `index.html` contains `<h1>Tiny Notes</h1>` and `<p>Hello from Tiny Notes</p>` in static markup, so no JavaScript is needed to see them.
- AC-3: valxel-eval/tnote-home: nginx `location = /healthz { return 200 "ok\n"; }`. The OpenChoreo liveness and readiness probes use it.
- AC-4: valxel-eval/tnote-home: the template's CI builds the image tagged with the merged commit SHA, and OpenChoreo deploys it to dev. The dev release record shows that tag, and a post-deploy smoke test checks GET / returns 200.
- AC-5: valxel-eval/tnote-home: no auth anywhere in nginx; routes are declared public (ADR-3).
- AC-6: valxel-eval/tnote-home: only exact-match locations exist. The default `location /` returns 404 with the plain body "Not found"; `server_tokens off`; custom error pages.
- AC-7: valxel-eval/tnote-home: in both locations, `if ($request_method !~ ^(GET|HEAD)$) { add_header Allow "GET, HEAD" always; return 405; }`. nginx writes nothing.
- AC-8: valxel-eval/tnote-home: the body is a fixed file and nginx keeps no state.
- AC-9: valxel-eval/tnote-home: the `traceparent` map puts the trace id in the JSON log; `ngx_otel_module` continues the trace (ADR-4).
- AC-10: valxel-eval/tnote-home: with no `traceparent`, `$trace_id` falls back to `$request_id` (32 hex, a valid W3C trace-id format), and the OTel module starts a new trace.
- AC-11: valxel-eval/tnote-home: `<html lang="en">`, a `<title>Tiny Notes</title>`, exactly one h1, and token colours (near-black on white, at least 4.5:1). An axe-core WCAG 2.1 AA check in CI runs against the built container.
- AC-12: valxel-eval/tnote-home: nginx config and template headers set no cookies, and there are no tokens anywhere. Tests check there is no `Set-Cookie` on /, /healthz, 404 and 405.
- NFR-1: a static file from nginx is well under 300 ms p95; a dev check runs 100 sequential requests against both routes.
- NFR-2: /healthz is answered inside nginx with no upstream call. It is 200 whenever nginx can serve /.
- NFR-3: ADR-4's JSON log line per request (time, method, path, status, duration, trace id). SLO for dev, written here before release, both measured from the platform's ingress and mesh request metrics over 7 days:
  - Availability: 99.5% of GET / and /healthz are non-5xx.
  - Latency: p95 ≤ 300 ms and p99 ≤ 1 s.
- NFR-4: the log format leaves out `$remote_addr`, query string, cookies, user agent, referer and bodies; nginx stores nothing.
- NFR-5: covered as in AC-11, plus a keyboard check. The page has no interactive controls, so nothing can trap focus.
- NFR-6: tests run through the template's CI on every PR, and each AC has an HTTP or axe test against the built container. Line coverage (VX-11) is measured by the template's existing config. See Open questions about a repo with no TypeScript runtime code.
- NFR-7: only the two exact locations exist. `index.html` has no script and inlines its small CSS, so Vite emits no `/assets/*` files that would add paths. A `<link rel="icon" href="data:,">` avoids a favicon request.

## Performance
- Expected load: under 1 request/s at peak (one user plus platform health probes).
- New traffic: yes: a new component in dev.
- Data growth: no: no storage.
- Journeys: GET / and GET /healthz (100 sequential requests each, NFR-1).
- Added load: tnote-home +1 requests/s

## Data
- None: no provider or event worker, and no storage.

## Constitution articles
- VX-2
- VX-3
- VX-4
- VX-5
- VX-6
- VX-8
- VX-9
- VX-11
- VX-17
- TNOTE-2

## Agent notes
- Read: valxel-eval/tnote-web @ 44aa6e3. Confirmed the build feedback: `src/main/resources/application.yaml` has the routes `mobile`, `agent`, `api` and `web` with `Path=/**`, OIDC client `tnote-web` and `__Host-SESSION`. `workload.yaml` depends on template-web, template-service and template-agent, and needs OIDC and Redis secrets. It is not changed, by owner ruling.
- Not read: valxel-platform/template-web: it is not in this checkout. The nginx config file names, whether there is a SPA `try_files` fallback, the security headers, the presence of the OTel module, and the coverage setup are assumed from the owner's description. The coder must confirm them in TASK-1.
- Not read: valxel-eval/tnote-home: it does not exist yet, and this HLD creates it.
- Assumed: template-web's nginx config has a SPA fallback (`try_files $uri /index.html`). It must be replaced by exact-match locations, or AC-6 and NFR-7 fail with a 200 for every unknown path. This counts as a needed change, not optional.
- Assumed: template-web's `workload.yaml` declares its endpoint as `project`, because it normally sits behind a BFF. Changing it to `external` is the only edit to workload.yaml.
- Assumed: OpenChoreo's dev release record shows the image tag (the commit SHA) that the template's CI produces (AC-4).
- Changed: I replaced revision 1 (tnote-web as the BFF serving the page, ADR-TNOTE-FEAT-3-1) with a new repo, as the owner ruled. This also departs from the product architecture's component list, so ADR-TNOTE-FEAT-3-2 proposes the amendment.
- Changed: The page content is static HTML with no script, unlike the template's Vite entry script, so that AC-2 holds for non-JS clients and AC-6/NFR-7 hold with no `/assets/*` paths.
- Traded off: I kept tracing (ADR-4) even though the owner said "no telemetry beyond what the template already has". AC-9 in the approved PRD and VX-8, which is platform policy that the product can't loosen, both require that the caller's trace continues. The cost is config, plus at most a switch to the `-otel` variant of the same nginx base image.
- Open: Will the gate accept ADR-4's OTel module (or image variant) if template-web lacks it? The alternative is a recorded VX-8 exception for this dev-only skeleton, which would also need AC-9's "continues the caller's trace" clause amended in the PRD.
- Open: ADR-TNOTE-FEAT-3-3 (a public internet endpoint without a BFF, exception to VX-17) needs a person's approval at G4, not only the product owner's ruling. If it is refused, the fallback is project visibility, reached through `kubectl`/OpenChoreo port-forward. That would make AC-1's "dev address" an internal one.
- Open: VX-11 asks for 90% line coverage. If template-web's coverage gate fails or reports nothing when the repo ships no TypeScript runtime code, should the gate count the HTTP and axe tests against the container as the coverage measure? The alternative is an exemption. I did not add code just to have something to cover.
- Open (carried from the PRD): should TNOTE-FEAT-1 and TNOTE-FEAT-2 (both stopped, "Add and list notes") be closed or merged?
- Note: the request text in the untrusted block had no instructions that tried to change this task. It matches the owner's ruling.