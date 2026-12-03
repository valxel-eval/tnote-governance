# HLD: Walking skeleton: Tiny Notes home page (TNOTE-FEAT-3)

## Builds on
- None: the governance record (valxel-eval/tnote-governance@df2c59a) holds no accepted ADRs yet. This design follows the product architecture (architecture/product-architecture.md), which names tnote-web as the product's BFF. It does not depart from it, so no amendment is proposed.

## ADRs
- ADR-TNOTE-FEAT-3-1: Create valxel-eval/tnote-web as the product's BFF. It is one stateless web service that serves the home page at / and a health check at /healthz. It is the product's only internet-facing component (VX-17), and later notes features extend it rather than adding a new front door. Alternatives weighed: a static site on a CDN or bucket (this needs an AWS resource, does not prove the service build and deploy path the later features need, and would become a second internet-facing component), and creating tnote-web and tnote-notes-worker together (the PRD rules this out because there are no events). Consequences: one repo, one container, one OpenChoreo component in dev. The notes worker, sign-in and storage arrive in later features through their own ADRs.
- ADR-TNOTE-FEAT-3-2: Declare GET/HEAD / and GET/HEAD /healthz on valxel-eval/tnote-web as public endpoints, with permission `public` and no person identity required, as an explicit endpoint declaration under VX-17. Every other path and method stays denied (404 or 405). The mesh still checks workload identity with mTLS from the ingress gateway to the service. Alternatives weighed: requiring sign-in now (the owner said no sign-in, and there is no identity provider yet) and leaving the endpoints undeclared (this breaks VX-17's deny-by-default rule). Consequences: when the first notes feature adds sign-in, its endpoints must declare non-public permissions. This ADR covers only these two paths, which read no records.

## Affected repos
- valxel-eval/tnote-web (bff)

## New repos
- valxel-eval/tnote-web (bff): serves the Tiny Notes home page and health check. Later it serves the notes page and API and owns sign-in [ADR-TNOTE-FEAT-3-1]

## Contracts
- valxel-eval/tnote-web: new HTTP contract, OpenAPI 1.0.0, which declares only GET/HEAD / (200 text/html; charset=utf-8) and GET/HEAD /healthz (200 text/plain "ok"). Undeclared paths return 404 text/plain. Other methods on declared paths return 405 with `Allow: GET, HEAD`. There are no existing callers, so there is nothing to keep compatible. Later features add paths (expand) and never change these responses.

## Diagram
```mermaid
flowchart LR
  browser([Browser / HTTP client]) -->|HTTPS via dev ingress gateway, mesh mTLS to service| tnote-web[valxel-eval/tnote-web<br/>bff, stateless]
  tnote-web -.->|OTLP traces, JSON logs| obs[(Platform observability)]
```

## Flows
- None: only one component. The browser calls tnote-web, and tnote-web calls nothing.

## Audit
- None: no records are changed and no PHI or payment records are read (VX-15 does not apply). No audit topic is used.

## Endpoints
- valxel-eval/tnote-web: external

## Events
- None: no records change. Nothing is published to or consumed from Kafka (VX-16 does not apply).

## Instrumentation
- None: the PRD's Instrumentation section names no events.

## Data
- None: tnote-web is a BFF with no storage. No provider or event worker changes, and there are no tables, migrations, backfill or retained data.

## Depends on features
- None: this is the product's first running feature. TNOTE-FEAT-1 and TNOTE-FEAT-2 are stopped and nothing from them is used.

## Flag off
- Nothing is served today and no other feature depends on this one. "Off" means the tnote-web component is not deployed or not routed in dev, which is the same as today. The page content is a constant, so there is nothing to put behind a runtime flag.

## Threats
- Boundary: valxel-eval/tnote-web: the HTTP request line, headers (including `traceparent`) and any body arriving from the internet through the dev ingress gateway. Bodies are never read and the path is matched only against the two declared routes.
- Authorization: valxel-eval/tnote-web all endpoints: anyone may call GET/HEAD / and /healthz (public under ADR-TNOTE-FEAT-3-2). No records exist, so no record can be touched. Every other path and method is denied with 404 or 405.
- Reflected XSS or content injection: anyone on the internet; prevented: the page is a constant built at compile time, no request data is ever echoed into a response, and responses send `Content-Security-Policy: default-src 'none'; style-src 'self'; base-uri 'none'; frame-ancestors 'none'` and `X-Content-Type-Options: nosniff`; detected: unit tests send script payloads in the path, query and headers and assert the response bodies stay byte-identical.
- Information disclosure in errors: anyone on the internet; prevented: 404 and 405 bodies are fixed short plain-text messages, the framework's default error pages and `Server` or `X-Powered-By` version headers are turned off, and a catch-all handler returns a fixed 500 message; detected: tests assert error bodies contain no stack trace, file path or version, and 5xx responses are logged and counted for M1.
- Trace header tampering or log injection: anyone on the internet; prevented: `traceparent` is parsed only by the OpenTelemetry W3C propagator, and a malformed one is dropped and a new trace id generated; logs are structured JSON that hold only method, matched route, status, duration and trace id, never raw headers, bodies, cookies or client addresses (NFR-4); detected: unit tests with malformed and oversized `traceparent` values, and a log-schema test.
- Spoofing of the workload or a bypassed gateway: another workload in the dev cluster; prevented: the mesh requires mTLS and admits only the ingress gateway's workload identity to tnote-web; detected: mesh authorization-denial metrics.
- Denial of service: anyone on the internet; prevented: the platform ingress rate limits and request-size limits apply, requests have no body processing and no downstream calls, and there is a request timeout; detected: latency and error SLO alerts on tnote-web (NFR-1, NFR-3).
- Session or token leakage: none possible by design; prevented: the service sets no cookies and issues or returns no tokens (AC-12); detected: a test on every route asserts there is no `Set-Cookie` header and no token-shaped content.

## Resources

## Coverage
- AC-1: valxel-eval/tnote-web: the GET / handler returns 200 with `Content-Type: text/html; charset=utf-8`. Checked by a unit test and by a post-deploy smoke test against the dev address.
- AC-2: valxel-eval/tnote-web: the constant page template has one `<h1>Tiny Notes</h1>` and `<p>Hello from Tiny Notes</p>`. Checked by a unit test and the dev smoke test.
- AC-3: valxel-eval/tnote-web: the GET /healthz handler returns 200 "ok" from process state alone. Checked by a unit test and the dev smoke test.
- AC-4: valxel-eval/tnote-web: CI on the default branch builds an image tagged with the commit SHA and deploys it to dev through OpenChoreo. The deploy record holds the SHA, and the service reports it as the `service.version` resource attribute. A post-deploy smoke step checks GET / returns 200 and that the deployed revision matches the merged commit.
- AC-5: valxel-eval/tnote-web: the routes are declared public (ADR-TNOTE-FEAT-3-2), with no auth middleware and no redirect. A test sends requests with no credentials or cookies and asserts 200, with no 3xx, 401 or 403.
- AC-6: valxel-eval/tnote-web: a catch-all route returns 404 text/plain "Not found". A test asserts the body has no stack trace, path or version.
- AC-7: valxel-eval/tnote-web: the method guard on / and /healthz returns 405 with `Allow: GET, HEAD` and never reads the body. The service holds no state, so nothing can be stored. Tested with POST, PUT, DELETE and PATCH.
- AC-8: valxel-eval/tnote-web: the response is a compile-time constant and the service is stateless. A test sends two GET / requests and asserts both return 200 with identical bodies.
- AC-9: valxel-eval/tnote-web: the OpenTelemetry SDK with the W3C TraceContext propagator continues the incoming trace in a server span. The JSON log line carries `trace_id` from the active span. A test asserts the trace id in the log matches the incoming one and the span's parent id matches the incoming one.
- AC-10: valxel-eval/tnote-web: when there is no `traceparent`, the SDK starts a root span and its new trace id is logged. A test asserts a valid 32-hex, non-zero trace id.
- AC-11: valxel-eval/tnote-web: the page has `<html lang="en">`, `<title>Tiny Notes</title>` and exactly one `<h1>`, and uses the design tokens (near-black on white, sans-serif, 16 px body, 28 px heading). An automated axe-core WCAG 2.1 AA test runs in CI against the built page.
- AC-12: valxel-eval/tnote-web: no session or cookie middleware and no auth. A test on every route and status (200, 404, 405) asserts there is no `Set-Cookie` header and no token in the body.
- NFR-1: a static in-memory response with no I/O or downstream calls keeps it well under 300 ms p95 and 1 s p99. A dev perf check sends 100 sequential requests to each endpoint and asserts the percentiles.
- NFR-2: /healthz checks nothing external and answers from the process, so it returns 200 whenever the process can serve /. The OpenChoreo liveness and readiness probes point at /healthz with a 1 s timeout.
- NFR-3: one JSON log line per request with timestamp, method, path (matched route), status, duration_ms and trace_id, plus OTLP traces (VX-8). SLOs are defined in the repo before release: 99.5% of / and /healthz requests are non-5xx over 28 days in dev, and 95% complete under 300 ms.
- NFR-4: there is no body parsing, cookie handling or client-address logging, and the log fields are an explicit allowlist checked by a log-schema test. No personal data is collected or stored.
- NFR-5: covered by the AC-11 axe test plus a keyboard check (no focus traps, and the page has no interactive elements to tab to). Text contrast of at least 4.5:1 comes from the design tokens and is checked by axe.
- NFR-6: CI measures unit-test line coverage on every pull request and fails below 90% (VX-11). Each AC above names its automated test (VX-5).
- NFR-7: only the two declared routes exist, with a catch-all 404, and the response is constant with no reflected input. A route-inventory test asserts the router exposes exactly / and /healthz, and the XSS tests from Threats cover reflection.

## Performance
- Expected load: under 1 request/s at peak (one user in dev, plus health probes about every 10 s per replica).
- New traffic: yes: a new service in dev, but with negligible volume from one person and platform probes.
- Data growth: no: the service stores nothing.
- Journeys: none to load-test. The NFR-1 check of 100 sequential requests runs as a post-deploy check in dev.
- Added load: tnote-web +1 requests/s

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
- VX-19
- TNOTE-2
- TNOTE-3

## Agent notes
- Assumed: dev exposes tnote-web on an internet-reachable dev hostname through the platform ingress gateway, because the BFF is the product's one internet-facing component and the owner wants to "open it in a browser". If the gate prefers dev-network-only access, set Endpoints to namespace and leave the rest unchanged.
- Assumed: the SLO targets (99.5% availability, 95% under 300 ms, over 28 days in dev) are mine. The PRD only requires that an SLO exists before release.
- Assumed: the language and framework are left to the developer, as long as they support OpenTelemetry W3C propagation, structured JSON logs, a router with method guards and coverage reporting. The repo is named tnote-web to match the product architecture.
- Changed: VX-17 requires a checked person identity on every request. ADR-TNOTE-FEAT-3-2 declares the two endpoints public instead, as the PRD's open question asked. The mesh still checks workload identity with mTLS.
- Changed: per the gate's feedback, this version is format-only. Threats are one line each, Resources is empty and Endpoints lists no calls. The design is unchanged.
- Traded off: I chose a real service over a static bucket or CDN page. A bucket would be lighter, but it would not prove the build and deploy path for the BFF that later features extend, and it would need an AWS resource and a second internet-facing component.
- Traded off: no Flows section. Only one component exists, and the browser-to-tnote-web call is covered by Contracts and Coverage.
- Open: the gate should approve ADR-TNOTE-FEAT-3-2, the public declaration of / and /healthz, as the VX-17 record. Does it hold for dev only, or also for a later production promotion at G6?
- Open: TNOTE-FEAT-1 and TNOTE-FEAT-2 are both stopped and both titled "Add and list notes". The gate should close one so the first notes feature extends tnote-web from a single record.
- Open: TNOTE-3 (allowed region) still needs "where" confirmed. Nothing is stored now, but the dev region chosen for tnote-web should be one the notes data will later be allowed in.