# Došlap review — 2026-12-07 (quick screen)

Commit / working tree: `5581de8` (Merge pull request #25 from DanDeeHacker/claude/physio-round2, 2026-11-10). `main` = `origin/main`; working tree clean, nothing uncommitted.

**Still no diff to screen.** `main`'s HEAD (`5581de8`) is the exact same commit reviewed by every cycle since 2026-11-16, including the 2026-12-04 full review three days ago — zero commits have landed in the 27 days since 2026-11-10. `ENGINE_VERSION` is still `v0.12.23`.

Baseline: tests **963 passed / 2 skipped / 0 failed**, 250.05 s on Python 3.13 (fresh venv) — identical pass/skip/fail counts to every prior cycle since 2026-11-16; duration is within the normal range (no 2× jump) · `tsc --noEmit` OK, no errors · `vite build` OK (only the known > 500 kB chunk-size warning, unchanged) · `compileall app *.py` OK.

## Summary

Nothing has changed in the repository since the 2026-12-04 full review, so this quick screen found **no new findings** (S1 0 · S2 0 · S3 0 · S4 0). The baseline is as green as every prior cycle, the targeted re-checks (mode plumbing, wall-clock sites, replay/sandbox/guidance tests, a quick null simulation, one v3 demo runner in the browser at 400 px) all came back clean, and nothing in this cycle's scope touched the regression watchlist. The real news is still what the 2026-12-04 full review left open: one new S2 (Dnes shows a false all-clear verdict when the assessment API call fails) plus the long-carried 2026-11-20 S2 items (calendar feed ignoring physio "no run" directives; clinic-wide access to clinical records; message attachments lost on redeploy) and the login-throttle XFF bypass and malformed-import 500s — none of this cycle's checks touch that code, so none of it was re-verified here, but it is now **27 days** without a commit landing, and the newest S2 (Dnes false all-clear) is unfixed after its first report.

## Findings (most severe first)

None this cycle — no diff, no new behaviour in anything this screen's checklist probes.

## Carried — not fixed, not re-verified this cycle (see the cited reports for full evidence)

| ID | Item | Severity | Status |
|---|---|---|---|
| N1 (2026-12-04 full) | Dnes shows "Stabilní · Skóre 100 · nízké riziko" when `/api/runners/**` fails to load, under the "Data se nepodařilo načíst" banner | S2 | Open — `App.tsx` untouched since 2026-12-04; not re-probed this cycle (H6 error-state check is full-review scope, not in section 10) |
| R1 (2026-11-20 full) | Calendar feed ignores the physio's "Dnes bez běhu" and other care directives | S2 | Open — code untouched since 2026-11-20 |
| R2/R3 (2026-11-20 full) | Clinical records readable/correctable by any colleague at the same clinic, not just the treating clinician | S2 | Open — code untouched since 2026-11-20 |
| R4 (2026-11-20 full) | Message attachments stored on local container disk, lost on redeploy without a volume | S2 | Open — code untouched since 2026-11-20 |
| old F13 (pre-2026-11-20) | Login throttle bypass via `X-Forwarded-For` | S2 | Open — code untouched |
| old F11/F12 (pre-2026-11-20) | Malformed Garmin/Apple import gives 500 | S2 | Open — code untouched |
| 10-23 F7 | Pace confound: v2 flag 11.7 % at +25 s/km easy pace (fail line 10 %) | S2 | Open — code untouched |
| 10-23 F5 | Demo accounts (tichydrift, kritickepretizeni) lost their named v3 scenarios | S2 | Open — code untouched |
| N2 (2026-12-04 full) | 24 Czech strings with no English in `scripts/i18n/en/*.json` | S3 | Open — not re-run this cycle (`merge.py` not re-invoked) |
| N3 (2026-12-04 full) | Physio AI brief Czech plural error ("1 dní") | S3 | Open — `ai_brief.py` untouched |
| N4 (2026-12-04 full) | 12–14 px tap targets in the physio plan editor and calendar | S3 | Open — untouched |
| N5 (2026-12-04 full) | `add_test` stores a `booking_id` with no ownership check | S3 | Open — `business.py` untouched |
| 11-16 F1 | `tests/test_drift_validity.py` fails when run standalone (schema created by an earlier test in the full run) | S3 | Not re-run this cycle; last confirmed still open 2026-12-04 |
| carried | `/data` 403 console error for non-owners (`OutcomesPanel` calls the owner-only `/api/engine/outcomes`) | S3 | Open — untouched |
| carried | DEPLOY.md lists few of the env vars the code reads | S3 | Open — untouched |
| carried | Engine docs (Documentation/) stop at v0.12.16; code is at v0.12.23 | S3 | Open — untouched |

## Calibration table vs previous review (phase D, row 1 only — quick-screen scope)

Engine/mechanics code is byte-for-byte unchanged since 2026-12-04, so this is a reproduction check, not a new measurement.

| Check | Target / fail | This screen (N=300 synthetic runners, `_drift_z_core` directly) |
|---|---|---|
| Per-metric shown signal (z ≥ 0.6), no real change, v1 | ≈ 3.5 % / — | cadence 2.7 %, vert_ratio 4.0 %, vert_osc 4.0 %, gct 1.0 % — **PASS** |
| …v2 | ≈ 5 % / fail > 8 % | cadence 3.7 %, vert_ratio 3.3 %, vert_osc 3.0 %, gct 1.7 % — **PASS** |

The exact per-metric figures differ slightly from the 2026-12-04 full review's recipe (which used a different null-history generator and included a between/within-session noise split for segment checks, out of this screen's scope); all values are well clear of the v2 > 8 % fail line, consistent with "no real change" behaviour.

The broader phase D rows (mechanika přetrvává flag rate, segment session drift SD, significance FPR, 90-day v3 replay share) are full-review scope and were not re-run; they were last measured 2026-12-04 and all passed.

## Check results (section 10, quick screen)

| # | Check | Result | Note |
|---|---|---|---|
| 1 | Phase A baseline (tests, type-check, build) and diff since last report | **PASS** | 963/2/0, 250.05 s; `tsc` OK; `vite build` OK; **diff since 2026-12-04 is empty — HEAD unchanged** |
| 2 | Discovery searches for any role touched by the diff | N/A | No diff |
| 3 | Mode plumbing / wall-clock (C1, C2); CSRF and access-check listing for new routes (F1, F2) | PASS (unchanged) | 4 `_emode() ==` sites in `app/metrics/engine.py` (same as 2026-12-04); 8 wall-clock sites in `app/metrics/`, all documented helpers; 206 mutating routes under `app/routers/`, no new ones (no diff) so no new CSRF/access-check surface |
| 4 | New model columns vs startup migrations (G1) | N/A | `git diff 5581de8 -- app/models.py` is empty — no new columns |
| 5 | Replay parity and sandbox parity tests (C3, C9); guidance override tests | **PASS** | `test_engine_history.py` + `test_history_precompute.py` + `test_pin_safety.py` + `test_sensitivity.py` + `test_segmentation.py` (41 tests) all pass; code unchanged since last measured 2026-12-04 (36/36 live replay parity, 36/36 sandbox parity) |
| 6 | Quick null simulation (v2 false-signal rate, phase D row 1) | **PASS** | N=300 per mode via `_drift_z_core` directly; see calibration table above, all well under the 8 % fail line |
| 7 | One v3 demo runner in the browser at 400 px: Dnes, Trénink, Zátěž | **PASS** | `kritickepretizeni@demo.cz`, switched to v3 via `POST /api/runners/{rid}/engine`: all three routes (`/app/today`, `/app/training`, `/app/load`) render with 0 horizontal overflow (`scrollWidth − clientWidth`) and 0 console errors; Trénink shows "Dnes neběhat — objednejte se k fyzioterapeutovi" for pain 8/10 + referral; Zátěž shows 66/100 "zvýšená", consistent with Trénink's "Akutní přetížení po běhu" headline (H3); not-a-medical-device footer present on Trénink only, consistent with the carried R8 gap (out of this screen's scope to re-flag as new) |
| 8 | Regression watchlist items touched by the diff | N/A | No diff — nothing touched |

## Coverage gaps

- The 2026-12-04 full review's N1 (Dnes false all-clear on a failed API fetch) was **not re-probed**: it needs an aborted-request browser scenario (H6, full-review scope), not the plain page-load check this screen's item 7 calls for.
- The 2026-11-20 S2 items (R1–R4), the XFF login-throttle bypass, the malformed-import 500s, and the pace confound (10-23 F7) were **not re-verified** this cycle — quick-screen scope and time budget don't cover phases E/F reproduction work, and nothing changed in the files involved. They stay open until a fix PR lands; given R1–R4 are now 27 days stale and N1 is a fresh false-reassurance finding, a full review sooner than the usual weekly cadence (or simply landing fixes) would be reasonable once development resumes.
- No browser pass at 1360 px, and no other demo accounts (adela/v1, physio, employer/partner) — the quick screen only calls for the one 400 px v3 check.
- No Postgres or Docker build check (no Postgres instance or Docker daemon available in this environment) — unchanged limitation from every prior cycle.
- `merge.py` (i18n) was not re-run this cycle — N2's 24 untranslated strings are assumed unchanged (no diff touches any `src_*.json` or Czech-string source).
- Nothing real external was contacted — no deployed app, GitHub, Railway, Garmin, Apple or LLM calls; `NVIDIA_API_KEY` and ASR keys left unset throughout. Scratch files, the throwaway DB and the browser screenshots stayed under `/tmp`.

## Structural drift

None — no files moved or roles changed since the 2026-12-04 full review.
