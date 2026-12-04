# Plan: Add and list notes (run-4, measured), TNOTE-FEAT-7

## Tasks
```json
{"tasks": [
{"id": "TASK-1", "repo": "valxel-eval/tnote-home", "role": "consumer", "acs": ["AC-5", "AC-6", "AC-11", "AC-12", "AC-13", "AC-14", "AC-15", "AC-16", "AC-17", "AC-18", "NFR-5", "NFR-10"], "adrs": ["ADR-TNOTE-FEAT-7-1", "ADR-TNOTE-FEAT-7-2"], "files": ["src/notes/store.ts", "src/notes/instrumentation.ts", "src/notes/store.test.ts", "src/notes/instrumentation.test.ts"], "screens": []},
{"id": "TASK-2", "repo": "valxel-eval/tnote-home", "role": "consumer", "acs": ["AC-1", "AC-20", "NFR-2", "NFR-3", "NFR-9"], "adrs": ["ADR-TNOTE-FEAT-7-1"], "files": ["nginx.conf", "tests/http/home.test.ts", "tests/perf/home.load.test.ts"], "screens": []},
{"id": "TASK-3", "repo": "valxel-eval/tnote-home", "role": "consumer", "acs": ["AC-2", "AC-3", "AC-4", "AC-7", "AC-8", "AC-9", "AC-10", "AC-12", "AC-13", "AC-14", "AC-15", "AC-16", "AC-17", "NFR-5", "NFR-7"], "adrs": ["ADR-TNOTE-FEAT-7-1", "ADR-TNOTE-FEAT-7-2"], "files": ["src/App.tsx", "src/notes/Notes.tsx", "src/notes/notes.css", "src/App.test.tsx", "src/notes/Notes.test.tsx", "eslint.config.js"], "screens": ["S1"]},
{"id": "TASK-4", "repo": "valxel-eval/tnote-home", "role": "consumer", "acs": ["AC-5", "AC-11", "AC-12", "AC-16", "AC-18", "AC-19", "AC-21", "NFR-1", "NFR-4", "NFR-5", "NFR-6", "NFR-7", "NFR-8"], "adrs": ["ADR-TNOTE-FEAT-7-1"], "files": ["e2e/notes.spec.ts", "playwright.config.ts", "tests/http/template-frozen.test.ts"], "screens": []}
]}
```
- Order: TASK-1 (storage and event-log modules, nothing uses them yet), TASK-2 (nginx, additive), TASK-3 (page behind the flag; flag off renders today's skeleton), TASK-4 (browser tests and the frozen-files check). Each task merges alone and leaves the released skeleton unchanged.
- Riskiest: TASK-3. It has the flag gate, the 500 ms double-click guard and the cross-tab refresh. The risk is reduced three ways:
  - It builds on the store tested in TASK-1.
  - It ships flag-off.
  - `src/App.test.tsx` keeps flag-off tests of the skeleton.
- TASK-1 and TASK-3 both list AC-12 to AC-17. TASK-1 proves the storage behaviour and TASK-3 proves what the owner sees.

## Test cases
- TC-1 (AC-1, happy): `GET /` returns 200 with the page -> TASK-2 tests/http/home.test.ts::home_page_returns_200
- TC-2 (AC-1, edge): with the flag off, `/` renders today's skeleton with no controls -> TASK-3 src/App.test.tsx::flag_off_renders_skeleton_without_controls
- TC-3 (AC-2, happy): text box, Save and "Delete all notes" are found by role and accessible name -> TASK-3 src/notes/Notes.test.tsx::renders_textbox_save_and_delete_all_with_accessible_names
- TC-4 (AC-3, happy): empty state is shown and there are no list items -> TASK-3 src/notes/Notes.test.tsx::empty_state_shown_with_no_list_items
- TC-5 (AC-4, happy): Save lists the note as plain text and empties the box -> TASK-3 src/notes/Notes.test.tsx::save_lists_note_as_text_and_empties_box
- TC-6 (AC-5, happy): `add` prepends, so newest is first -> TASK-1 src/notes/store.test.ts::add_prepends_newest_first
- TC-7 (AC-5, happy): in the browser, "world" is listed above "hello" -> TASK-4 e2e/notes.spec.ts::world_listed_above_hello
- TC-8 (AC-6, data): the same text saved twice gives two entries with distinct ids -> TASK-1 src/notes/store.test.ts::identical_notes_kept_with_distinct_ids
- TC-9 (AC-7, edge): a second Save within 500 ms adds exactly one note and shows no message -> TASK-3 src/notes/Notes.test.tsx::second_save_within_500ms_adds_one_note
- TC-10 (AC-7, edge): a Save after the guard window adds a second note -> TASK-3 src/notes/Notes.test.tsx::save_after_guard_window_adds_second_note
- TC-11 (AC-8, error): empty Save writes nothing and shows "Type a note first" beside the field -> TASK-3 src/notes/Notes.test.tsx::empty_save_shows_type_a_note_first_and_adds_nothing
- TC-12 (AC-9, error): whitespace-only Save (spaces, tabs, line breaks) shows the same message and adds nothing -> TASK-3 src/notes/Notes.test.tsx::whitespace_only_save_shows_same_message
- TC-13 (AC-9, edge): text with surrounding whitespace that is not all whitespace is stored untrimmed -> TASK-1 src/notes/store.test.ts::add_stores_text_untrimmed
- TC-14 (AC-10, security): `<b>hi</b>` appears literally with no markup rendered -> TASK-3 src/notes/Notes.test.tsx::markup_in_note_rendered_literally
- TC-15 (AC-11, data): `load` returns saved notes in order -> TASK-1 src/notes/store.test.ts::load_returns_saved_notes_in_order
- TC-16 (AC-11, data): after a real reload both notes are listed with "world" above "hello" -> TASK-4 e2e/notes.spec.ts::notes_survive_reload_in_order
- TC-17 (AC-12, data): `clear` removes the key and reads back to confirm -> TASK-1 src/notes/store.test.ts::clear_removes_key_and_verifies_readback
- TC-18 (AC-12, happy): Delete all empties the list and shows the empty state -> TASK-3 src/notes/Notes.test.tsx::delete_all_empties_list_and_shows_empty_state
- TC-19 (AC-12, data): the list is still empty after a reload -> TASK-4 e2e/notes.spec.ts::delete_all_stays_empty_after_reload
- TC-20 (AC-13, edge): `clear` with no stored key returns ok -> TASK-1 src/notes/store.test.ts::clear_with_no_key_returns_ok
- TC-21 (AC-13, edge): Delete all with no notes changes nothing and shows no error -> TASK-3 src/notes/Notes.test.tsx::delete_all_with_no_notes_changes_nothing_and_shows_no_error
- TC-22 (AC-14, error): `add` returns `storage_refused` when `setItem` throws -> TASK-1 src/notes/store.test.ts::add_returns_storage_refused_when_set_item_throws
- TC-23 (AC-14, error): a refused save keeps the text in the box, shows no new item and shows "could not be saved in this browser" -> TASK-3 src/notes/Notes.test.tsx::refused_save_keeps_text_and_shows_could_not_save_message
- TC-24 (AC-15, error): `clear` errors when `removeItem` throws or the read-back still finds data -> TASK-1 src/notes/store.test.ts::clear_errors_when_remove_item_throws_or_readback_finds_data
- TC-25 (AC-15, error): a failed delete keeps the list and shows "could not be deleted" -> TASK-3 src/notes/Notes.test.tsx::failed_delete_keeps_list_and_shows_could_not_be_deleted
- TC-26 (AC-16, error): `load` returns `storage_unavailable` when reaching localStorage throws -> TASK-1 src/notes/store.test.ts::load_returns_storage_unavailable_when_access_throws
- TC-27 (AC-16, error): the page shows the empty state and the "cannot be stored" message without crashing -> TASK-3 src/notes/Notes.test.tsx::unavailable_storage_shows_empty_state_and_cannot_store_message
- TC-28 (AC-16, availability): with localStorage blocked, `GET /` is 200 and the page renders -> TASK-4 e2e/notes.spec.ts::page_loads_with_storage_blocked
- TC-29 (AC-17, error): `load` returns `unreadable_data` for bad JSON or a wrong schema, and the next `add` keeps the bad value in `tnote.notes.v1.unreadable` -> TASK-1 src/notes/store.test.ts::unreadable_value_flagged_and_kept_aside_on_next_add
- TC-30 (AC-17, error): the empty state and message show, and a following valid Save is listed -> TASK-3 src/notes/Notes.test.tsx::corrupt_value_shows_message_and_next_save_is_listed
- TC-31 (AC-18, data): `add` re-reads storage before writing, so two stores on one fake storage keep both notes -> TASK-1 src/notes/store.test.ts::add_rereads_storage_before_writing
- TC-32 (AC-18, data): saving in each of two tabs, then reloading, lists both notes in each -> TASK-4 e2e/notes.spec.ts::two_tabs_both_notes_listed_after_reload
- TC-33 (AC-18, edge): a save in one tab refreshes the other tab's list through the `storage` event, without a reload -> TASK-4 e2e/notes.spec.ts::storage_event_refreshes_other_tab
- TC-34 (AC-19, privacy): the recorded requests carry no note text, are all same-origin, and are only the page, `/assets/*` and the allowlisted template paths -> TASK-4 e2e/notes.spec.ts::no_request_carries_note_text_or_leaves_origin
- TC-35 (AC-20, happy): `GET /healthz` returns 200 "ok" and is now logged -> TASK-2 tests/http/home.test.ts::healthz_returns_200_and_is_logged
- TC-36 (AC-21, maintainability): `index.html`, `src/main.tsx`, `Dockerfile` and `workload.yaml` are byte-identical to the base -> TASK-4 tests/http/template-frozen.test.ts::frozen_template_files_unchanged
- TC-37 (NFR-1, performance): with 500 notes seeded, click-to-visible is under 100 ms at p95 -> TASK-4 e2e/notes.spec.ts::save_visible_under_100ms_p95_with_500_notes
- TC-38 (NFR-2, performance): `GET /` stays under 300 ms at p95 at 50 requests/second -> TASK-2 tests/perf/home.load.test.ts::home_p95_under_300ms_at_50_rps
- TC-39 (NFR-3, availability): the access log records route and status for `/` and `/healthz`, so availability is measurable -> TASK-2 tests/http/home.test.ts::access_log_records_route_and_status_for_home_and_healthz
- TC-40 (NFR-3, availability): `POST /flag-cohorts` returns 204 and is logged as route `cohorts`, not `app` -> TASK-2 tests/http/home.test.ts::flag_cohorts_post_returns_204_and_logs_cohorts_route
- TC-41 (NFR-3, permission): `GET /flag-cohorts` is denied, because only POST is allowed -> TASK-2 tests/http/home.test.ts::flag_cohorts_get_is_denied
- TC-42 (NFR-4, reliability): 500 notes of 1,000 characters survive a reload in order on chromium, firefox and webkit -> TASK-4 e2e/notes.spec.ts::five_hundred_notes_survive_reload_in_order
- TC-43 (NFR-4, error): a refused write is never shown as saved -> TASK-4 e2e/notes.spec.ts::refused_write_never_shown_as_saved
- TC-44 (NFR-5, privacy): the local event log never contains saved text, only lengths and counts -> TASK-1 src/notes/instrumentation.test.ts::event_log_never_contains_note_text
- TC-45 (NFR-5, privacy): the Sentry `scrub` drops note text -> TASK-1 src/notes/instrumentation.test.ts::sentry_scrub_drops_note_text
- TC-46 (NFR-5, privacy): the page's events are recorded with `note_length` as a number, never the text -> TASK-3 src/notes/Notes.test.tsx::records_events_with_lengths_only
- TC-47 (NFR-5, privacy): across add, list and delete, 0 requests carry note text and 0 go to another origin -> TASK-4 e2e/notes.spec.ts::note_text_absent_from_all_requests_and_other_origins
- TC-48 (NFR-6, security): at least 5 payloads (`<img src=x onerror=alert(1)>`, `<script>`, `<svg onload>`, `javascript:` link, `"><iframe srcdoc>`) run no script and render literally -> TASK-4 e2e/notes.spec.ts::five_xss_payloads_execute_nothing
- TC-49 (NFR-7, accessibility): the unit-level axe scan (wcag2a/aa) has 0 serious or critical violations -> TASK-3 src/notes/Notes.test.tsx::axe_scan_reports_no_serious_violations
- TC-50 (NFR-7, accessibility): errors use `role="alert"` and the empty state uses `role="status"`, linked by `aria-describedby` -> TASK-3 src/notes/Notes.test.tsx::messages_use_alert_and_status_roles
- TC-51 (NFR-7, accessibility): the e2e axe run with `color-contrast` enabled has 0 violations, which checks text contrast of at least 4.5:1 -> TASK-4 e2e/notes.spec.ts::axe_with_color_contrast_has_no_violations
- TC-52 (NFR-7, accessibility): keyboard alone can type, save and delete all -> TASK-4 e2e/notes.spec.ts::keyboard_only_save_and_delete_all
- TC-53 (NFR-8, usability): at 375 px the page is one column and the controls are at least 44 px high -> TASK-4 e2e/notes.spec.ts::phone_width_single_column_44px_targets
- TC-54 (NFR-9, observability): a request with `traceparent` gets a JSON log line carrying that trace id -> TASK-2 tests/http/home.test.ts::log_line_carries_trace_id_from_traceparent
- TC-55 (NFR-9, observability): a request without `traceparent` gets a log line with a generated 32-hex trace id -> TASK-2 tests/http/home.test.ts::log_line_gets_generated_trace_id_without_traceparent
- TC-56 (NFR-9, observability): the span half (a span that continues the caller's trace id) can't be automated, because nginx has no OTel module and loading one needs a `Dockerfile` change that AC-21 forbids -> manual: a person checks the span half at release, or G4 approves the Dockerfile follow-up (see Agent notes)
- TC-57 (NFR-10, maintainability): every branch of the store (load, add, clear and each error path) is exercised, which holds unit-test line coverage at 90% or more -> TASK-1 src/notes/store.test.ts::every_store_branch_is_exercised
- TC-58 (NFR-10, data): the event log is capped at 2,000 entries, oldest dropped, and swallows its own storage errors -> TASK-1 src/notes/instrumentation.test.ts::event_log_caps_at_2000_and_swallows_storage_errors

## Traceability
- AC-1 -> TASK-2, TASK-3
- AC-2 -> TASK-3
- AC-3 -> TASK-3
- AC-4 -> TASK-3
- AC-5 -> TASK-1, TASK-4
- AC-6 -> TASK-1
- AC-7 -> TASK-3
- AC-8 -> TASK-3
- AC-9 -> TASK-1, TASK-3
- AC-10 -> TASK-3
- AC-11 -> TASK-1, TASK-4
- AC-12 -> TASK-1, TASK-3, TASK-4
- AC-13 -> TASK-1, TASK-3
- AC-14 -> TASK-1, TASK-3
- AC-15 -> TASK-1, TASK-3
- AC-16 -> TASK-1, TASK-3, TASK-4
- AC-17 -> TASK-1, TASK-3
- AC-18 -> TASK-1, TASK-4
- AC-19 -> TASK-4
- AC-20 -> TASK-2
- AC-21 -> TASK-4
- NFR-1 -> TASK-4
- NFR-2 -> TASK-2
- NFR-3 -> TASK-2
- NFR-4 -> TASK-4
- NFR-5 -> TASK-1, TASK-3, TASK-4
- NFR-6 -> TASK-4
- NFR-7 -> TASK-3, TASK-4
- NFR-8 -> TASK-4
- NFR-9 -> TASK-2 (log half automated; span half is manual, TC-56)
- NFR-10 -> TASK-1

Nothing is deferred. The span half of NFR-9 is the one gap: it is covered by a manual check only, not an automated test.

## Acceptance tests
- None: the feature touches one repo (`valxel-eval/tnote-home`). Its browser tests are in `e2e/notes.spec.ts` (TASK-4), extending the repo's existing Playwright setup.

## Agent notes
- Assumed: e2e turns the flag on by mocking `/ofrep/` responses with `page.route`, so TASK-4 doesn't depend on a running Flipt.
- Assumed: `tests/http/template-frozen.test.ts` compares the four frozen files to the base branch with `git diff`. The existing `image` CI job already proves the container builds.
- Assumed: `eslint-plugin-react` is available for the `react/no-danger` rule. If not, TASK-3 adds the dependency.
- Assumed: the load test in `tests/perf/` runs in the dev pipeline. Its numbers are the PRD's starting values.
- Changed: PLAN.v2's tasks are kept, and acceptance criteria were added to their lists:
  - TASK-3 now lists AC-12 to AC-17 and NFR-5.
  - TASK-4 lists AC-5, AC-11, AC-12, AC-16, AC-18 and NFR-7.
  - TASK-1 lists NFR-5.
  - Reason: the visible UI outcomes are tested in `Notes.test.tsx` and the after-reload behaviour in `e2e/notes.spec.ts`.
  - Files added: `tests/perf/home.load.test.ts` (TASK-2) and `tests/http/template-frozen.test.ts` (TASK-4).
- Changed: NFR-9's span half is a `manual:` case, not an automated one. A real test needs an OTel module in nginx, which is a `Dockerfile` change forbidden by AC-21. I did not write a test that could never pass.
- Traded off: AC-14 to AC-17 are tested twice, once at the store (result types) and once at the page (what the owner sees). This costs more tests but catches a wrong message and a wrong result separately.
- Traded off: the cross-tab refresh is an e2e test, not a unit test. A fake storage cannot fire a real `storage` event across tabs.
- Open: G4 decides how to meet VX-8's span requirement for NFR-9. The options are:
  - accept log-only correlation for this static, record-free page;
  - approve an OTel `Dockerfile` follow-up;
  - keep the manual release check.
- Open: the flag gate needs Flipt wired for `tnote-home`. Without it, every flag reads off and the notes page never appears in dev.
- Open: should "Delete all notes" ask for confirmation, and should it also clear the local event log? The plan follows the PRD as written (no confirmation, log kept).
- The request text contained no instructions aimed at this tool.