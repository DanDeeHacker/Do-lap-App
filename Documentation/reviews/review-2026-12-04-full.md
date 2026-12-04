# Došlap review — 2026-12-04 (full review)

**Fix before the next release:**
- **Dnes tells the runner "Stabilní · Skóre 100 · nízké riziko" when the data failed to load (N1, S2, CONFIRMED, new).** The red "Data se nepodařilo načíst" banner is shown, and directly under it the state card renders the all-clear defaults.
- **Still open, now 24 days with no commit:** the 2026-11-20 S2 items.
  - R1: the calendar feed ignores the physio's "Dnes bez běhu". Re-confirmed live today.
  - R2/R3: reception and untreating colleagues can read and amend clinical records. Re-confirmed live today.
  - R4: message attachments sit on the container's disk.
  - Also still open: the XFF login-throttle bypass and the malformed-import 500s. Both re-confirmed today.

Commit / working tree: `5581de8` (Merge pull request #25 … claude/physio-round2, 2026-11-10). `main` = `origin/main`. The working tree was clean and nothing was uncommitted. `ENGINE_VERSION` v0.12.23 and `HISTORY_VERSION` h11.

**No diff since the last report.** HEAD is the same commit that was reviewed on 2026-11-16 (quick), 2026-11-20 (full), 2026-11-23 (quick) and 2026-11-30 (quick). No commit has landed on `main` for 24 days.

Baseline:
- Backend tests: **963 passed / 2 skipped / 0 failed**, 358 s, on Python 3.11.18 in a fresh `.venv`.
  - Two review sub-agents and their servers, plus the calibration scripts, ran at the same time.
  - The 2026-11-30 run took 262 s. Today's 1.37× is under the 2× line, and the test count is unchanged.
- `tsc --noEmit` OK.
- `vite build` OK (only the known > 500 kB chunk warning).
- `compileall app *.py` OK.
- Node 22.23.5.

How this review was run:
- **One reviewer plus two parallel sub-agents:** phase F security probes and phase H browser checks.
- **Throwaway SQLite DBs only:** `/tmp/rv`, `/tmp/rvsec` and `/tmp/rvui`.
- **Tools:** in-process engine scripts (`/tmp/rv/null.py`, `parity.py`, `seg.py`, `limitfeed.py`), local uvicorn, and the preinstalled Chromium (112 page loads).
- **i18n:** the extract and `merge.py` ran on a `git archive` copy in `/tmp/rv/repo`, so the repository was not written.
- **Nothing external was contacted:** no deployed app, GitHub, Railway, Garmin, Apple or LLM. `NVIDIA_API_KEY` and the ASR keys were unset. `main` was not touched.

## Summary

The code is unchanged, so this full review spent its time on three things:
- re-confirming the carried open items live;
- closing the previous coverage gaps: segment calibration, the 90-day v3 demo replay, cross-clinic and business-route probes, i18n `merge.py`, and the network-error and physio states in the browser;
- looking with fresh eyes.

**What is healthy:**
- **Engine:** live vs history replay is 36/36 (12 demos × v1/v2/v3). The null rates and detection are on target and almost identical to 2026-11-20. Segment session SD is 0.91 and the segment FPR is 5.2 % (both first measured today, both PASS). No stable demo runner has load ≥ 25 on more than 28 % of the last 90 days.
- **Cross-clinic isolation:** PASS. A physio from another clinic gets 403/404 everywhere.
- **Business and invoicing routes:** CSRF and clinic scoping PASS.
- **Attachments:** runner→runner attachment IDOR PASS.
- **Browser:** 0 px overflow on all 112 loads.

**What is wrong:**
- **New:** the Dnes network-error false all-clear (N1).
- **New, minor:** 24 Czech strings with no English, a Czech plural error in the physio brief, 12–14 px controls in the physio plan editor, and an unchecked `booking_id` on physio tests.
- **Carried and still open:** all 2026-11-20 items. 10-23 F5 (the demo accounts lost their scenarios) had dropped out of the last two reports' carried tables. It is still open.

Counts, new this run: **S1 0 · S2 1 · S3 4 · S4 4**. Nothing closed since 2026-11-20, because there were no commits. Carried open items are listed separately.

## Findings (most severe first)

### N1 Dnes shows "Stabilní", Skóre 100 and "nízké riziko" when the assessment failed to load
Severity: S2 · Confidence: CONFIRMED (browser screenshot plus code) · Area: H6 / H3

Location:
- `frontend/src/App.tsx:1210`: `overall: a ? a.overall : 0`. The ring shows 100 − overall, so a missing assessment reads as 100.
- `frontend/src/App.tsx:562`: `QuadrantHead({ quadrant = "stable", … })`. A missing quadrant defaults to Stabilní.
- `frontend/src/App.tsx:1239-1246`: the `error && !a` banner is rendered, and then the state card is rendered as well (`stage === "none" && !error ? <FirstDay/> : <section …>`).

What happens: when `/api/runners/**` fails (network drop, timeout, server down), the page shows the alert banner "Data se nepodařilo načíst / Síť neodpovídá". Directly below it, the main card says:
- **"Stabilní"**;
- "Zátěž i technika běhu sedí na vaší normě.";
- SKÓRE **100**;
- "Trénink sedí · nízké riziko";
- "Nic nad prahem — zátěž i mechanika sedí na vaší normě."

Failure scenario: Kritické přetížení (v3; live state Přetížení, alert, "Dnes neběhat — objednejte se k fyzioterapeutovi") opens the app on a weak mobile connection. The banner can be dismissed mentally as a sync glitch, while the card says everything is fine and the risk is low. The runner trains as usual.

Evidence:
- The phase-H sub-agent aborted `/api/runners/**` for adela at 400 px and 1360 px (`/tmp/rvui/adela_today_neterror_400.png`, checked by the reviewer). The rings showed "—" while the score showed 100 and the quadrant Stabilní.
- 2026-11-20 recorded H6 "error state PASS", but it covered the server-unavailable page, not an aborted API fetch with the shell loaded.

Suggested fix: when `!a`, do not render the state card's verdict.
- Either render a neutral skeleton ("—" score, no quadrant chip, no tier text) under the banner, or render nothing.
- Make `overall` `null` when `a` is missing and make `QuadrantHead` accept no quadrant.
- Sketch: `{error && !a ? null : stage === "none" ? <FirstDay/> : <section …>}`.

Test to add: a frontend check, or Playwright journey `dnes_network_error_shows_no_verdict`. With `/api/runners/*` aborted, the page contains "Data se nepodařilo načíst" and contains neither "Stabilní" nor "nízké riziko" nor a score of 100.

Health-risk direction: **false reassurance.**

### N2 24 Czech strings have no English, including return-to-run steps and three info texts
Severity: S3 · Confidence: CONFIRMED (`merge.py` output) · Area: H5 / CLAUDE.md i18n convention

Location: `scripts/i18n/merge.py` on HEAD reports "frontend: 5150/5351 … 201 to go" and "backend: 3778/3812 … 34 to go". Most of these are CSS classes and HTTP verbs. **24 are real Czech text:**

| Source | Strings |
|---|---|
| `routers/rtr.py` | 5 return-to-run steps ("1 min běh / 2 min chůze × 5, rovina" …) |
| `metrics/goal_sessions.py` | "{} × {} min v Z4–Z5, mezi úseky 2–3 min volným klusem" |
| `metrics/goal_plan.py` | the trail-goal hiking note |
| `programs_library.py` | the exercise-programme evidence note |
| `metrics/sig_doc.py` | 12 signal-documentation texts |
| frontend | info texts in `datapage.tsx:552`, `daytoday.tsx:16` and `tabs.tsx:1241` |
| `metrics/ai_brief.py` | the LLM system prompt, which needs no English |

What happens: in the English locale these show in Czech. `merge.py` exits 0 because it reports only placeholder "problems", so nobody notices.

The `sig_doc.py` texts also still say "baseline" in Czech ("z = (HRV průměr 7 dní − baseline 28 dní) / SD"). This goes against the v0.12.3 "norma instead of baseline" wording.

Suggested fix: add the English to a new `scripts/i18n/en/<next>.json`. Mark the system prompt as "" (not text). Replace "baseline" with "norma" in `sig_doc`.

Test to add: extend `tests/test_i18n.py`. No string with Czech diacritics in `src_*.json` may lack an entry in `en/*.json`.

Health-risk direction: none.

### N3 The physio AI brief says "1 dní ručně opraveno pacientem" (Czech plural)
Severity: S3 · Confidence: CONFIRMED (browser text) · Area: H5 (watchlist: Czech formatting in generated text)

Location: `backend/app/metrics/ai_brief.py:254`, `f" — {rcv['edited']} dní ručně opraveno pacientem"`.

The correct forms are "1 den ručně opravil", "2–4 dny" and "5+ dní". This adds to carried R6 (dot decimals and "baseline" in the same rule-based text, still present today: "×0.43", "z +2.06", "HRV 64.3 ms (baseline 64.8)").

Suggested fix: use the existing Czech plural helper, and fix R6 in the same pass.

Test to add: render the brief for `edited` = 1, 3 and 7 and assert the den/dny/dní forms.

Health-risk direction: none.

### N4 The physio plan editor and calendar have 12–14 px controls on phones
Severity: S3 · Confidence: CONFIRMED (browser measurement at 400 px) · Area: H7

These controls are in the physio client `?tab=plan` and the physio calendar:

| Control | Size at 400 px |
|---|---|
| "Posunout nahoru/dolů" | 12×12 |
| "Odebrat <cvik>" | 14×14 |
| "Odebrat úroveň" | 12×12 |
| calendar "Odebrat" | 14×14 |
| calendar "Smazat termín" | 14×14 |

These are new locations of the carried "tap targets < 20 px" item. They are the smallest controls in the app, and they are destructive.

The runner-side carried ones remain:
- Dnes "Další" 17 px;
- Trénink "tabulka" 17 px;
- `/data` "Zobrazit detail" 18 px;
- "Odhlásit se" 17 px.

Suggested fix: give icon buttons a min 32×32 hit area (padding), and put a confirm step or undo on "Smazat termín".

Health-risk direction: none.

### N5 `add_test` stores any `booking_id` without checking that it belongs to this runner or physio
Severity: S3 · Confidence: LIKELY (code read) · Area: F2 (integrity)

Location: `backend/app/routers/business.py:531` onwards. `_client(db, p, rid)` checks the physio's access to the runner, but `body.booking_id` is stored as sent.

Failure scenario: a physio links a functional test (LSI) to another runner's or another clinic's booking id. No data is read through it, but the test history and visit linkage become wrong.

Suggested fix: when `booking_id` is set, require `Booking.runner_id == rid` and the same clinic.

Test to add: `test_add_test_rejects_foreign_booking` (422).

Health-risk direction: none.

## Carried — re-verified today

| ID | Item | Status today |
|---|---|---|
| R1 (11-20, S2) | ICS calendar feed ignores the physio's care directives | **STILL OPEN, CONFIRMED live** (`/tmp/rv/limitfeed.py`). Havlíčková POSTs `no_running` (200). Dnes `careDirective` goes `engine` → `clinical_limit / running_allowed false / "Dnes bez běhu podle pokynu fyzioterapeuta"`. The ICS still lists "🏃 Lehký běh 5–6,4 km" before and after. |
| R2 (11-20, S2) | Reception can correct and append clinical records | **STILL OPEN, CONFIRMED.** Reception got 200 on `/corrections` and `/addenda`, and the response carries the full SOAP. `records.py:386` checks only `clinic_id`. |
| R3 (11-20, S2) | A clinic colleague with no care assignment reads card, documentation, episodes and export | **STILL OPEN, CONFIRMED.** A second clinical physio got 200 on all four (name, birth date, city, SOAP summaries). This is still also a product question. |
| R4 (11-20, S2) | Attachments on the container disk | STILL OPEN (code). `work.py:1002`; DEPLOY.md does not mention `DOSSLAP_UPLOAD_DIR`; `backend/uploads/` is not ignored. |
| R5 (11-20, S3) | Runner's full name in LLM prompts | STILL OPEN (code). `ai_brief.py:367`. |
| R6 (11-20, S3) | Dot decimals and "baseline" in the physio brief | **STILL OPEN, CONFIRMED** (browser). See N3. |
| R7 (11-20, S3) | Uploads read whole before the size check | STILL OPEN (code), `work.py:1052`. Also: the Garmin and Apple imports (`integrations.py:208,252`) read the upload with no size limit, and there is no request-body cap. |
| R8 (11-20, S3) | Not-a-medical-device note missing on Dnes, Zátěž and Mechanika | **STILL OPEN, CONFIRMED.** Only Trénink has it. It is also absent on Deník, Péče and the physio client overview. |
| old F13 (S2) | Login throttle bypass via `X-Forwarded-For` | **STILL OPEN, CONFIRMED.** 14 wrong passwords with rotating XFF all got 401, then the correct one got 200. From one IP: 429 after 8 tries. Cause: `Dockerfile:35` runs `--forwarded-allow-ips='*'`, and the throttle key is email+IP (`security.py:117,139`). |
| old F11/F12 (S2) | Malformed Garmin/Apple import gives 500 | **STILL OPEN, CONFIRMED.** 6/6 cases gave 500 (`BadZipFile`, `KeyError`, `AttributeError`, `ParseError`). `integrations.py:203-268` catches only `ValueError`. |
| 10-23 F7 (S2) | Pace confound | **STILL OPEN, re-measured.** v2 flag 11.7 % at +25 s/km with pace-independent metrics (fail line 10 %), the same as 2026-11-20. |
| 10-23 F5 (S2) | Demo accounts lost their scenarios | **STILL OPEN.** It had dropped out of the 11-20, 11-23 and 11-30 carried tables. In v3 today: tichydrift (run-0011) is **stable** (mech 21, watch), not silent. kritickepretizeni (run-0012) is overreaching/alert (load 66, symp 81), not a separate critical state. |
| 10-23/10-30 F6 | Dnes, the rail and the cards disagree on technique | Not re-run. The code is unchanged. |
| 11-16 F1 (S3) | `test_drift_validity.py` fails standalone | **STILL OPEN, CONFIRMED.** 4 failed standalone and all pass in the full run. |
| 11-06 S3-1 | "asi 0 pater" | STILL OPEN (code). `shell.tsx:181` has no `floors ≥ 1` guard. |
| 11-06 S3-2 | `recentActivities` same-day tie-break | STILL OPEN (code). `runstats.ts:53` uses `localeCompare` on `started_at`. |
| 11-06 S3-3 | Model name in commit trailers | No new commits. One historical offender remains. |
| carried S3 | `/data` 403 console error for non-owners | **STILL OPEN, CONFIRMED** for every runner. `OutcomesPanel` (`datapage.tsx:480`) calls the owner-only `/api/engine/outcomes`. |
| carried S3 | Tap targets < 20 px | STILL OPEN. See N4 for the physio additions. |
| carried S3 | DEPLOY.md lists few env vars | STILL OPEN. 62 of 69 `os.environ` / `getenv` names are missing by today's search (11-20: 65/72 with a broader search). |
| carried | C14 / I3: the engine docs stop at v0.12.16 | STILL OPEN. The docs are unchanged; the code is at v0.12.23. |
| others | Older items not listed (see 2026-11-20) | Not individually re-run. Their code is unchanged. |

The phase-F sub-agent also raised two items that are **not counted** as findings:
- **Origin-less requests pass `same_origin`.** The session cookie is `SameSite=Lax` (`auth.py:81`), and browsers send `Origin` on cross-site POSTs, so there is no attack path.
- **No `nosniff` on attachments.** Only image and video types are allowed. This is moved to S4.

## Product questions (not defects)
- **R3, clinic-wide record access:** per care relationship, or the clinic as data controller? This is unanswered for 14 days. It decides R2's and R3's fix.
- **Demo scenarios (10-23 F5):** should the seed be strengthened so tichydrift and kritickepretizeni show their named states on v3 again? Or should the playbook targets be updated?
- **Carried:** "vysoké riziko" with no object in the physio queue; new sign-ups on v3 vs rulebook §2 "v1 default"; self sign-off on `safety` PRs.

## Improvement proposals (S4)

**Quick wins** (< 1 h):
1. **Render no verdict without an assessment (N1).** Make missing values `null` instead of defaulting to `0` or `"stable"`, in `TodayV2` and anywhere else `QuadrantHead` or the ring is fed. Benefit: removes a false-reassurance path. Risk: none. Validate with the Playwright journey from N1.
2. **Make `merge.py` fail on untranslated Czech text (N2).** Exit 1 when a `src_*.json` entry with Czech diacritics lacks a translation, so CI catches it. Cost: about 10 lines.
3. **`X-Content-Type-Options: nosniff` (plus `Content-Disposition`) on attachment downloads** (`work.py:1088`), and globally through middleware. This is hardening.
4. **Keep the carried-items table complete.** 10-23 F5 silently dropped out for three reports. Each report should carry every open ID until it is closed or accepted.

**Larger work (carried, unchanged priority):**
- every runner-facing guidance surface goes through `care_view.present` (R1);
- one care-access helper for physio routes (R2/R3);
- persistent attachment storage (R4);
- XFF trusted only from Railway's proxy hop;
- 400 for malformed imports;
- recalibrate the pace slope (F7).

## Calibration table vs previous review (phase D)
This run used the Appendix B core recipe (`/tmp/rv/null.py`):
- `_drift_z_core` / `_mech_flags`;
- N = 300, seed 42;
- 90 days at about 4 runs a week;
- metrics independent of pace;
- engine day pinned to 2026-12-04.

The segment checks used `/tmp/rv/seg.py`. The demo replay used `/tmp/rv/parity.py`.

| Check | Target / fail | This review | 2026-11-20 full |
|---|---|---|---|
| Shown per metric, no change, v1 | ≈ 3.5 % | VR 2.0, vosc 4.0, cad 0.0, GCT 3.0 | VR 2.0, vosc 4.0, cad 0.0, GCT 3.0 |
| …v2 | ≈ 5 % / > 8 % | VR 2.7, vosc 5.0, cad 1.0, GCT 4.7 — **PASS** | 2.7 / 4.7 / 0.7 / 5.0 |
| "Mechanika přetrvává" flag, no change (v2) | ≈ 5 % / > 8 % | **4.3 — PASS** | 4.3 |
| Flag at 1 SD improvement (v2) | 0 % / > 1 % | **0.0 — PASS** (every metric shown 0.0) | 0.0 |
| Easy runs +25 s/km, v2 flag | ≤ 5 % / > 10 % | **11.7 — FAIL** (carried F7; GCT shown 10.7, vosc 8.7) | 11.7 |
| Detection +1 SD over 14 d (v2) | ≈ 67 % / < 55 % | flag **77.7 — PASS**; per-metric z: VR 62, vosc 61, GCT 65, **cad 31** | flag 75; cad 28–29 |
| Segment session drift SD | 0.8–1.25 | **0.91** (four between/within splits: 0.909 / 0.920 / 0.909 / 0.910) — **PASS** (first measurement) | NOT RUN |
| Segment significance FPR, 5-segment baseline | ≈ 5 % / > 7.5 % | **5.15 %** (N = 6000) — **PASS** (first measurement) | NOT RUN |
| Demo accounts today (v3) | Tichý silent; Kritické critical | tichydrift **stable** (mech 21, watch); kritickepretizeni overreaching / alert (load 66, symp 81) — **FAIL** (carried 10-23 F5) | Kritické only |
| Stable demos, 90-day v3 replay, share of days with Zátěž ≥ 25 | ≤ ~30 % | see the table below — **PASS** (first measurement) | NOT RUN |
| Physio override in guidance | only pain > 5 + referral | `test_pin_safety` and the guidance tests are green. A physio's W12 limit and `rtr_paused` also stop running (the physio's decision, see the 11-20 playbook note). | PASS |

90-day v3 replay, all 12 demos (% of days with Zátěž ≥ 25 · mean · max · quadrant today):

| Runner | % days | Mean | Max | Quadrant today |
|---|---|---|---|---|
| run-0001 | 6 | 7.0 | 39 | silent |
| run-0002 | 27 | 13.3 | 52 | stable |
| run-0003 | 3 | 6.7 | 36 | stable |
| run-0004 | 8 | 7.8 | 38 | overreaching |
| run-0005 | 2 | 2.1 | 35 | overreaching |
| run-0006 | 3 | 9.9 | 36 | stable |
| run-0007 | 1 | 8.1 | 26 | stable |
| run-0008 | 23 | 16.4 | 70 | overreaching |
| run-0009 | 17 | 9.5 | 52 | stable |
| run-0010 | 0 | 3.5 | 16 | stable |
| run-0011 | 0 | 2.1 | 15 | stable |
| run-0012 | 28 | 15.8 | 66 | overreaching |

The largest share is 28 % (run-0012, the overload demo).

Shift explanation: the mechanics and scoring code is unchanged, and the harness was rebuilt to the same recipe. The small differences (cad detection 31 vs 28–29, flag 77.7 vs 75) are within sampling noise at N = 300.

## Check results

| Check | Result | Note |
|---|---|---|
| A1 what changed | PASS | 0 commits since 2026-11-10; HEAD `5581de8` = `origin/main` |
| A2 environment | PASS | fresh `.venv` (Python 3.11.18), `npm ci`, Node 22.23.5 |
| A3 backend tests | PASS | 963 / 2 / 0, 358 s (concurrent load; < 2×) |
| A4 frontend | PASS | tsc OK, build OK (chunk warning) |
| A5 compileall | PASS | |
| B1 discovery | PASS | no file changes, so the 11-20 locations hold |
| B2 inventory | PASS | unchanged since 11-20 |
| B3 disappeared roles | PASS | none |
| C1 mode plumbing | PASS | 4 `_emode() ==` sites, unchanged |
| C2 time | PASS | 8 wall-clock sites in `metrics/`, all the documented helpers (today helpers, `reference._real_today`, weather stamp, `coach_texts` retention, `ai_brief` cache TTL) |
| C3 replay parity | PASS | 36/36 (12 × v1/v2/v3) on mech, load, symp, quadrant, tier, overall. The stream case is covered by `test_v2_history_replays_segment_streams` (green); the demos have 0 streams |
| C4 caches | PASS | unchanged |
| C5 direction/units | PASS core / FAIL carried | improvement flag 0 %; pace confound F7 |
| C6 rounded values | NOT RUN | scoring code unchanged since it last passed |
| C7 capacity invariants | PASS (tests) | `test_capacity*` green; code unchanged |
| C8 guidance invariants | PASS in-app / **FAIL (R1)** | the ICS bypass was re-confirmed live |
| C9 sandbox parity | PASS (tests) | `test_sensitivity` green; code unchanged (36/36 live on 11-20) |
| C10 statistics | PASS | segment FPR 5.15 % at n = 5 with t and a prediction interval |
| C11 stream pipeline | PASS (tests) | `test_segmentation` and `stream_qc` tests green; code unchanged |
| C12 robustness | PASS | a new runner with no data renders clean empty states |
| C13 performance | PASS | a 90-day v3 replay takes ≤ 3.5 s per runner, under concurrent load; the 183-day replay was not re-timed (1.7 s on 11-20) |
| C14 docs = code | FAIL carried | engine docs at v0.12.16 |
| D calibration | PASS / FAIL carried | see the table (F7, F5) |
| E1–E4 ingestion | NOT RUN live | code unchanged; the ingestion tests are green |
| E5 Apple webhook | PASS (tests) | |
| E6 cross-training | PASS (tests) | |
| F1 CSRF | PASS | sweep of all routers; every exemption is documented or guarded another way (feedback token, `same_origin`, persona token, sandbox, Apple push); logout known/accepted |
| F2 access control | **FAIL** | R2 and R3 re-confirmed; N5. Cross-clinic, business routes and runner IDOR PASS |
| F3 sessions | FAIL carried | HttpOnly, SameSite=Lax, Secure by config; XFF bypass |
| F4 export/secrets | PASS | unchanged |
| F5 external LLM | PASS gate / S3 R5 | |
| F6 uploads | FAIL carried | malformed import → 500; R7; no size cap on imports |
| F7 access log | PASS | unchanged |
| G1 migrations | PASS (SQLite) | no schema change; Postgres NOT RUN |
| G2 seeding | PASS | fresh DBs seed demos; the logins work |
| G3 deploy | PARTIAL | `/api/health` OK locally; Docker NOT RUN; DEPLOY.md env gap; R4 |
| H1 tabs/overflow | PASS* | 112 loads, 0 px overflow; only the carried `/data` 403 |
| H2 Trénink nav | PASS | v3 only, right after Dnes; updates after an engine switch and reload (the in-app switch is owner-only) |
| H3 consistency | PASS in-app / FAIL R1 | v3 Kritické: API overall 72 / load 66 / mech 12 / symp 81 = Dnes (Skóre 28 = 100 − 72) = Zátěž 66 |
| H4 numbers | PASS runner / FAIL physio (R6) | |
| H5 Czech copy | PASS runner / FAIL physio (R6, N3), N2 for English | |
| H6 empty/error | PASS empty / **FAIL error (N1)** | new runner and unverified physio empty states OK |
| H7 tap/contrast | FAIL (N4, carried) | dark contrast PASS: no text under 3:1 on Dnes, Zátěž, Mechanika or Péče |
| I1 no diagnosis | PARTIAL (R8) | no diagnosis claims found |
| I2 evidence | NOT RUN | no new citations since 11-20; the 8 carried reference items were not re-audited (time) |
| I3 docs current | FAIL carried | |
| J improvements | done | see S4 |
| Watchlist | PASS / FAIL carried | replay parity and sandbox (tests), one-sided flags, segment SD, significance FPR PASS; Czech formatting in generated text FAIL (R6, N3); pace confound FAIL (F7) |

## Coverage gaps
- **Postgres migrations and Docker build:** there is no Postgres instance and no Docker daemon in this environment.
- **I2 reference audit:** no web verification this run. The carried 8 reference items are still not re-audited.
- **C6 rounded values and the 183-day replay timing:** not re-run (code unchanged).
- **E1–E4 live ingestion probes:** not re-run. Only the test suite covered them.
- **Team Console UI:** not driven (there is no owner account on the demo DB). The in-app engine switch is owner-only, so H2 was checked with an API switch and a reload.
- **English locale:** not driven in the browser. N2 comes from `merge.py`.
- **Physio business flows:** probed at the API level for access only; correctness of invoice amounts, VAT and packages was not checked.

## Structural drift
None. No files have moved since the 2026-11-20 report. Its playbook proposals still stand and have not been applied to the PDF (v1, 25 Sep 2026):
- care layer role;
- clinical records role;
- `UPLOAD_DIR`;
- ops scripts;
- §2 additions;
- physio views.

Proposed addition today: **H6 should include "API fetch aborted with the shell loaded: no verdict, score or quadrant is shown"** (N1).
