

## Operator verification (2026-12-04 17:25Z)
- dev https://web-tnote-home-dev-default-f7facc28.vx.mattpenrice.com and staging https://web-tnote-home-staging-default-829ea70f.vx.mattpenrice.com both serve release tnote-home-20261204-1: GET / 200, GET /healthz 200, and the served bundle contains the notes UI ('Delete all notes', key tnote.notes.v1). Production still serves tnote-home-20261203-2 (skeleton), which is the rollback target.
- PR #20 CI green; the diff touches no src/auth or migrations; package.json is unchanged.
- Product-owner decisions: the TNOTE-3 export is waived for this feature (notes never leave the owner's browser; erasure = Delete all notes). TC-34 (AC-19) is covered by e2e note_text_absent_from_all_requests_and_other_origins. TC-38 (NFR-2) moves to the post-deploy performance suite (perf-smoke green in CI). The architecture departure was approved at G4 (ADR-TNOTE-FEAT-7-1/-2, tnote-governance#11).
