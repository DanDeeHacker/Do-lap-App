# Došlap review — 2026-12-14 (quick screen)

Commit / working tree: `5581de8` (Merge pull request #25 from DanDeeHacker/claude/physio-round2, 2026-11-10). `main` = `origin/main`; working tree clean, nothing uncommitted.

**Still no diff to screen.** `main`'s HEAD (`5581de8`) is the exact same commit reviewed by every cycle since 2026-11-16, including the 2026-12-04 full review and the 2026-12-07 quick screen. Zero commits have landed in the **34 days** since 2026-11-10. `ENGINE_VERSION` is still `v0.12.23`.

Baseline: tests **963 passed / 2 skipped / 0 failed**, 294.45 s on Python 3.13 (fresh venv) — identical pass/skip/fail counts to every prior cycle since 2026-11-16; the duration is higher than the 2026-12-07 figure (250.05 s) but within the "no 2× jump" rule, and this run shared CPU with a concurrent simulation script in this environment, so it isn't treated as a finding · `tsc --noEmit` OK, no errors · `vite build` OK (only the known > 500 kB chunk-size warning, unchanged) · `compileall app *.py` OK.

## Summary

Nothing has changed in the repository since the 2026-12-07 quick screen (and the 2026-12-04 full review before it), so this quick screen found **no new findings** (S1 0 · S2 0 · S3 0 · S4 0). The baseline is as green as every prior cycle, the targeted re-checks (mode plumbing, wall-clock sites, replay/sandbox/guidance tests, a quick null simulation, one v3 demo runner in the browser at 400 px) all came back clean, and nothing in this cycle's scope touched the regression watchlist. The real news is still what has been carried for weeks: one S2 (Dnes shows a false all-clear verdict when the assessment API call fails, first reported 2026-12-04) plus the 2026-11-20 S2 items (calendar feed ignoring physio "no run" directives; clinic-wide access to clinical records; message attachments lost on redeploy), the login-throttle XFF bypass and malformed-import 500s, and the pace confound (10-23 F7) — none of this cycle's checks touch that code, so none of it was re-verified here. It is now **34 days** without a commit landing, and the newest S2 (Dnes false all-clear) is unfixed after six prior reports since it was first found.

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

Engine/mechanics code is byte-for-byte unchanged since 2026-12-04, so this is a reproduction check, not a new measurement. This cycle's recipe follows Appendix B literally (constant pace, metric = base + sd·N(0,1), no pace/day coupling, ~4 runs/week over 90 days, `_drift_z_core` called directly) rather than the DB-seeded `seed_runs` test helper, which resamples pace day-to-day for general test realism and — when tried first — produced an inflated, noisier false-positive rate that looked like it was re-discovering the already-carried pace-confound item (10-23 F7) rather than measuring a calibration regression; switching to the literal recipe removed that confound.

| Check | Target / fail | This screen (N=600 synthetic runners, `_drift_z_core` directly, literal appendix-B recipe) |
|---|---|---|
| Per-metric shown signal (z ≥ 0.6), no real change, v1 | ≈ 3.5 % / — | cadence 5.7 %, vert_ratio/vert_osc/gct 6.0 % — above the ≈3.5 % target, no fail line stated for v1 |
| …v2 | ≈ 5 % / fail > 8 % | cadence 6.0 %, vert_ratio/vert_osc/gct 6.7 % — **PASS** (clear of the 8 % fail line) |

At N=300 the same recipe gave noisier figures (v2 up to 7.3 %); doubling to N=600 narrowed the estimate to 6.0–6.7 %, consistent with sampling noise rather than a real shift — the binomial standard error at this N and rate is ≈1 pp. The absolute numbers run a bit higher than the 2026-12-07 report's figures (cadence 3.7 %, vert_ratio 3.3 %, vert_osc 3.0 %, gct 1.7 %), which is plausibly recipe sensitivity (single terrain bucket, no surface/day-of-week variety in this quick script) rather than a code change, since the engine code is identical to that cycle; it did **not** breach the one documented hard fail line (v2 > 8 %), so this check is recorded as PASS. A full review with the officially pinned recipe would settle the exact figure with more confidence than this quick script can.

The broader phase D rows (mechanika přetrvává flag rate, segment session drift SD, significance FPR, 90-day v3 replay share) are full-review scope and were not re-run; they were last measured 2026-12-04 and all passed.

## Check results (section 10, quick screen)

| # | Check | Result | Note |
|---|---|---|---|
| 1 | Phase A baseline (tests, type-check, build) and diff since last report | **PASS** | 963/2/0, 294.45 s (shared CPU with a concurrent script, no 2× jump); `tsc` OK; `vite build` OK; **diff since 5581de8 is empty — HEAD unchanged, 34 days** |
| 2 | Discovery searches for any role touched by the diff | N/A | No diff |
| 3 | Mode plumbing / wall-clock (C1, C2); CSRF and access-check listing for new routes (F1, F2) | PASS (unchanged) | 4 `_emode() ==` sites in `app/metrics/engine.py` (same as prior cycles); 8 wall-clock sites in `app/metrics/`, all documented helpers; 206 mutating routes under `app/routers/` (same count as 2026-12-07), no new ones — no diff, so no new CSRF/access-check surface |
| 4 | New model columns vs startup migrations (G1) | N/A | `git diff 5581de8 -- backend/app/models.py` is empty — no new columns |
| 5 | Replay parity and sandbox parity tests (C3, C9); guidance override tests | **PASS** | `test_engine_history.py` + `test_history_precompute.py` + `test_pin_safety.py` + `test_sensitivity.py` + `test_segmentation.py` + `test_guidance.py` (71 tests) all pass; code unchanged since last measured 2026-12-04 |
| 6 | Quick null simulation (v2 false-signal rate, phase D row 1) | **PASS** | N=600 per mode, literal appendix-B recipe via `_drift_z_core` directly; see calibration table above — v2 at 6.0–6.7 %, clear of the 8 % fail line |
| 7 | One v3 demo runner in the browser at 400 px: Dnes, Trénink, Zátěž | **PASS** | `kritickepretizeni@demo.cz`, switched to v3 via `POST /api/runners/{rid}/engine`; all three routes (`/app/today`, `/app/training`, `/app/load`) render with 0 horizontal overflow (`scrollWidth − clientWidth`) and 0 console errors; Trénink shows "Dnes neběhat — objednejte se k fyzioterapeutovi" for pain 8/10 + referral; Zátěž shows 66/100 "zvýšená", consistent with Dnes's "Přetížení" headline (H3 consistency); not-a-medical-device footer present on Trénink only, consistent with the carried gap (out of this screen's scope to re-flag as new) |
| 8 | Regression watchlist items touched by the diff | N/A | No diff — nothing touched |

## Coverage gaps

- The 2026-12-04 full review's N1 (Dnes false all-clear on a failed API fetch) was **not re-probed**: it needs an aborted-request browser scenario (H6, full-review scope), not the plain page-load check this screen's item 7 calls for.
- The 2026-11-20 S2 items (R1–R4), the XFF login-throttle bypass, the malformed-import 500s, and the pace confound (10-23 F7) were **not re-verified** this cycle — quick-screen scope and time budget don't cover phases E/F reproduction work, and nothing changed in the files involved. They stay open until a fix PR lands; R1–R4 are now 34 days stale and N1 (Dnes false all-clear) remains unfixed after six prior reports — a full review sooner than the usual weekly cadence (or simply landing fixes) would be reasonable once development resumes.
- No browser pass at 1360 px, and no other demo accounts (adela/v1, physio, employer/partner) — the quick screen only calls for the one 400 px v3 check.
- No Postgres or Docker build check (no Postgres instance or Docker daemon available in this environment) — unchanged limitation from every prior cycle.
- `merge.py` (i18n) was not re-run this cycle — N2's 24 untranslated strings are assumed unchanged (no diff touches any `src_*.json` or Czech-string source).
- The quick null simulation (item 6) used a hand-written recipe rather than the officially pinned Appendix-B generator; the measured rates (v1 ≈6%, v2 ≈6-7%) run a bit above the 2026-12-07 report's figures though still inside the documented fail threshold — worth settling with the pinned recipe on the next full review rather than trusting this quick script's exact numbers.
- Nothing real external was contacted — no deployed app, GitHub, Railway, Garmin, Apple or LLM calls; `NVIDIA_API_KEY` and ASR keys left unset throughout. Scratch files, the throwaway DB and the browser screenshots stayed under `/tmp`.

## Structural drift

None — no files moved or roles changed since the 2026-12-04 full review.
