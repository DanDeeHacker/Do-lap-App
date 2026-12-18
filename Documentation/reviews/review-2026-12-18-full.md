# Došlap review — 2026-12-18 (full review)

**Fix before the next release (all carried; none is new):**
- **N1 (S2, from 2026-12-04): Dnes shows a false all-clear when the data fails to load.** The screen reads "Stabilní · SKÓRE 100 · nízké riziko" directly under the red "Data se nepodařilo načíst" banner. Re-confirmed in the browser today at 400 and 1360 px. It is still unfixed 14 days after it was found; this is the fourth report to list it.
- **R1 (S2, from 2026-11-20): the ICS calendar feed ignores everything the physio decides.** That covers "Dnes bez běhu", the numeric km limits, and the return-to-run and safety blocks. Re-confirmed live today.
- **R2/R3 (S2): clinical records.**
  - A same-clinic colleague with no care assignment can read and amend them.
  - Reception can write corrections and addenda, and gets the full SOAP back in the response.
  - Re-confirmed live today.
- **Also still open and reproduced today:** the XFF login-throttle bypass (S2) and the 500s on malformed Garmin/Apple imports (S2).

Commit / working tree: `5581de8` (Merge pull request #25 … claude/physio-round2, 2026-11-10). `main` = `origin/main`. The working tree was clean before and after the review. `ENGINE_VERSION` v0.12.23, `HISTORY_VERSION` h11.

**No diff since the last report.** HEAD is the same commit that every review since 2026-11-16 has looked at. No commit has landed on `main` for **38 days**.

Baseline:
- Backend tests: **963 passed / 2 skipped / 0 failed** in 246 s, on Python 3.13.18 in a fresh `.venv`. 2026-12-14 took 294 s; 2026-12-04 took 358 s under load.
- `tsc --noEmit`: OK.
- `vite build`: OK (only the known > 500 kB chunk warning).
- `compileall app *.py`: OK.
- Node: v22.23.5.

How this review was run:
- **One reviewer plus two parallel helpers:** phase E/F security re-probes and phase H browser checks.
- **Throwaway SQLite DBs only:** `/tmp/rv`, `/tmp/rvsec` and `/tmp/rvui`.
- **Engine checks:** in-process scripts (`/tmp/rv/null.py`, `shown.py`, `gct.py`, `parity.py`).
- **i18n:** extract plus `merge.py` ran on a `git archive` copy (`/tmp/rv/repo`), not in the repository.
- **External contact:** none, except web searches to verify two references (phase I). No deployed app, GitHub API, Railway, Garmin, Apple or LLM was called. `NVIDIA_API_KEY` and the ASR keys were unset.

## Summary

The code has not changed for 38 days, so this review re-verified every open S2 live and re-measured calibration.

**What is healthy:**
- **Engine:** live vs history replay is 36/36 (12 demos × v1/v2/v3). The 90-day v3 demo replay is identical to 2026-12-04. The null false-signal rates, the "mechanika přetrvává" flag rate and detection are all on target.
- **CSRF:** the sweep is clean (208 mutating routes; every exemption is documented or guarded).
- **Sessions:** cookie flags and argon2 hashing PASS.
- **Re-import idempotency (E1):** PASS for both Garmin and Apple, first measured today.
- **Browser:** 24 runner page loads with 0 px overflow, Trénink nav gating, and v3 screen-vs-API consistency all PASS.

**What is wrong:** every open S2 is still open. N1, R1, R2/R3, XFF and the malformed imports were each reproduced again today. 10-23 F5 and F7 were re-measured and are still open.

**New this run:** one minor integrity item (N6: `tested_on` is not validated on physio functional tests).

**Back in the carried table:** the "engine doporučuje" English leftover (10-23). It had dropped out of the carried tables and is still present.

Counts, new this run: **S1 0 · S2 0 · S3 1 · S4 3**. Carried open items are listed separately. Nothing closed, because there were no commits.

## Findings (most severe first)

### N6 Physio functional tests accept any `tested_on` string, and the "latest" LSI is picked by string order
Severity: S3 · Confidence: CONFIRMED (live API: `"tested_on":"not-a-date"` → 200, stored) · Area: F2 / C12 (input integrity)

Location:
- `backend/app/routers/business.py:516`: `TestIn.tested_on: str | None`, with no date validation.
- `business.py:545`: the value is stored as sent.
- `backend/app/moat.py:111`: `test_history` orders by the raw string.
- `moat.py:120-126`: `latest_lsi` keeps the last entry per test.

What happens: a malformed or mistyped date ("2062-03-01", "1.3.2026", "not-a-date") is stored. Because the order is by string, that entry sorts last and becomes the "latest" LSI shown with the client's tests. A later correct entry with a proper ISO date then never counts as the newest.

Failure scenario: a physio types the date by hand as "12.3.2026" while recording a hop-test LSI of 70 %. A week later they record 92 % with the date picker ("2026-03-19"). "12.3.2026" sorts after "2026-…", so the panel keeps reporting 70 % as the latest result.

Evidence: the helper's live probe returned 200, and the value was stored. The code path is quoted above. `latest_lsi` is currently read only by the GET at `business.py:528`, which is display, so the impact is limited.

Suggested fix:
- Type the field as `date | None`, or validate it with `date.fromisoformat`.
- Reject future dates with 422.
- In the same pass, close N5: the `booking_id` must belong to this runner and clinic.

Test to add: `test_add_test_rejects_bad_date_and_foreign_booking`: a bad date → 422, a future date → 422, a foreign `booking_id` → 422.

Health-risk direction: false reassurance or false alarm on a return-to-run decision (small).

## Carried — re-verified today

| ID | Item | Severity | Status today |
|---|---|---|---|
| N1 (12-04) | Dnes false all-clear on a failed `/api/runners/**` fetch | S2 | **STILL OPEN, CONFIRMED** in the browser (`/tmp/rvui/shots/h6_abort_{400,1360}.png`). Visible text: "Data se nepodařilo načíst … Stabilní … Zátěž i technika běhu sedí na vaší normě … 100 SKÓRE … Trénink sedí · nízké riziko … Nic nad prahem". Causes: `App.tsx:1210` (`overall: a ? a.overall : 0`); `:562` (`quadrant = "stable"` default); `:915/:922` (tier undefined → "nízké riziko" / "Trénink sedí"); `:1218` (`noData` false when `a` is null); `:1243-1246` (the card still renders when `error && !a`). |
| R1 (11-20) | The ICS feed bypasses the care view | S2 | **STILL OPEN, CONFIRMED live.** The physio's `POST …/limits {"kind":"no_running"}` → 200, and adela's `careDirective` becomes `clinical_limit / running_allowed false`. `/week-plan` shows "Volno", but the ICS is byte-identical and still has `🏃 Lehký běh 5–6,4 km` on 2026-12-18 and runs on the 19th and 20th. Cause: `calendar.py:181-182` calls `DR._week_plan(a, …)` on the raw assessment and never calls `care_view.present`. The numeric limits (`max_km_session` / `max_km_week`), return-to-run, injury and stale-data blocks are bypassed too (same root cause; see the 11-20 test sketch). |
| R2 (11-20) | Reception can write clinical corrections and addenda | S2 | **STILL OPEN, CONFIRMED.** Reception got 403 on every read route, but 200 on `POST /api/clinical-records/{id}/corrections` and `/addenda`. The response (`_version_out`) carries the full SOAP. `_own_record` (`records.py:386-390`) checks only `clinic_id`. |
| R3 (11-20) | A same-clinic colleague with no care assignment reads the card, documentation, export and handover | S2 | **STILL OPEN, CONFIRMED.** 200 on card, documentation, export and handover; the same physio gets 403 on the runner's assessment. `doc_access` (`records.py:35-50`) returns the card whenever a clinical record exists. The colleague also sees the withdrawn-consent banner, which is wrong for this case. Product question still unanswered (34 days). |
| R4 (11-20) | Message attachments on the container disk | S2 | Open (code unchanged: `work.py:1002`; `DOSSLAP_UPLOAD_DIR` is not in DEPLOY.md). |
| old F13 | Login throttle bypass via `X-Forwarded-For` | S2 | **STILL OPEN, CONFIRMED** on uvicorn with the `Dockerfile:35` flags. 14 wrong passwords with a rotating XFF gave 401 ×14, then the correct password gave 200. From one IP: 401 ×8, then 429. |
| old F11/F12 | Malformed Garmin/Apple import → 500 | S2 | **STILL OPEN, CONFIRMED.** Garmin: a non-zip `.zip`, a zip with `{"a":1}`, and the JSON payloads `[{"summarizedActivitiesExport":"x"}]` and `[1,2,3]` all gave 500. Apple: truncated XML, non-XML text, a non-zip `.zip`, and a zip with a malformed `export.xml` all gave 500. `integrations.py:203-266` catches only `ValueError`. New symptom: a zip with garbage JSON gives 400, but the reply shows the raw English parser message ("Expecting property name…"). |
| 10-23 F7 | Pace confound | S2 | **STILL OPEN, re-measured.** The v2 flag rate at +25 s/km easy pace is 10.6 % (N = 1000; 11.3 % with the slowdown over 28 days; 9.7 % at N = 300). The fail line is 10 %. |
| 10-23 F5 | Demo accounts lost their named v3 scenarios | S2 | **STILL OPEN.** On v3 today, tichydrift (run-0011) is **stable**, not silent. kritickepretizeni (run-0012) is overreaching / alert (overall 74, load 66, mech 22, symp 81), not a separate "critical" state. |
| N2 (12-04) | 24 Czech strings have no English | S3 | **STILL OPEN.** `merge.py` reports the same counts: frontend 5150/5351 (201 to go), backend 3778/3812 (34 to go). |
| N3 + R6 | Physio brief: "1 dní", dot decimals, "baseline" | S3 | **STILL OPEN, CONFIRMED** in the browser: "(poměr ×0.43)", next to "×0,43" elsewhere on the same screen; "7.49 % → 7.62 %", "z +1.95"; "HRV 64.3 ms (baseline 64.8) … 1 dní ručně opraveno pacientem"; "(5 běhů proti 12 v baseline)". Source: `ai_brief.py:241, 245, 249, 252, 254, 255, 273`. |
| N4 + carried | Tap targets < 20 px | S3 | **STILL OPEN, CONFIRMED** at 400 px. Physio plan editor: "Posunout nahoru/dolů" and "Odebrat úroveň" 12×12 (`physio/plan.tsx:178, 328`), "Odebrat <cvik>" 14×14 (`:184`), ack checkbox 13×13 (`:334`). Physio calendar: "Smazat termín" 14×14 ×8 (`physio/calendar.tsx:128`), "Odebrat" 14×14 (`schedule.tsx:279`). Runner side: Dnes "Zobrazit" / "Další" 17 px; Trénink "tabulka" 17 px, "připravenost teď", "Z čeho cíl a strop vychází" 18 px. |
| N5 (12-04) | `add_test` stores any `booking_id` | S3 | **STILL OPEN, CONFIRMED** live: a nonexistent `booking_id: 987654` → 200 and stored. |
| R5 (11-20) | Runner's full name in LLM prompts | S3 | Open (code unchanged, `ai_brief.py:367`). |
| R7 (11-20) | Uploads read whole before the size check; no size limit on imports | S3 | Open (code unchanged). |
| R8 (11-20) | Not-a-medical-device note only on Trénink | S3 | **STILL OPEN, CONFIRMED.** The text "Došlap není zdravotnický prostředek…" (`training.tsx:1516`) shows only on `/app/training`, which only v3 runners have. A v1 runner (adela) never sees it on any app page. |
| 10-23 (dropped from tables) | English leftover on Trénink: "…a zároveň **engine** doporučuje fyzioterapeuta" | S3 | **STILL OPEN, CONFIRMED** in the browser. Source: `guidance.py:1191`. It is shown on exactly the most important screen: the pain > 5 + referral override. |
| 11-16 F1 | `test_drift_validity.py` fails when run alone | S3 | **STILL OPEN, CONFIRMED.** 4 failed standalone; all pass in the full run. |
| carried | `/data` 403 console error for non-owners | S3 | **STILL OPEN, CONFIRMED** for both runners at both widths (`/api/engine/outcomes`). |
| carried | DEPLOY.md lists few of the env vars the code reads | S3 | Open (unchanged). |
| carried C14/I3 | Engine docs stop at v0.12.16; the code is at v0.12.23 | S3 | Open (unchanged). |
| 10-23 I2 | Wrong citation years in `app/knowledge/summaries.json` | S3 | **STILL OPEN, verified online today.** Heikura et al. is IJSNEM **2018**;28(4):403-411 (PMID 29252050); line 1965 says 2017. Kraus et al. is Br J Sports Med **2019**;53(4):237-242 (online 2018); line 2007 says 2018. Daanen et al. is Sports Med 2018 (PMID 29129022, checked 10-23); line 2322 and `goal_plan.py` say 2017. The cadence gauge comment `engine.py:910` still says 151–185 (Garmin: 153–183). |
| 11-06 S3-1/S3-2, 10-16 x:60 family, others | Older S3 items | S3 | Not individually re-run; their code is unchanged since they were last confirmed. |

Two observations from the helpers that are **not counted** as findings:
- `Dockerfile:32-33` says `--proxy-headers` makes cookies Secure. In fact Secure comes from `DOSSLAP_HTTPS=1` (`Dockerfile:17`), so only the comment is misleading.
- The F1 count is 208 mutating decorators, against 206 previously. No route file changed, so the difference is in how they were counted.

## Product questions (not defects)
- **R3:** should clinical-record access be per care relationship, or should the clinic act as data controller? Unanswered for 34 days; it decides the fix for both R2 and R3.
- **10-23 F5:** should the demo seed be strengthened so tichydrift and kritickepretizeni show their named states on v3 again, or should the playbook targets change?
- **R8:** should the not-a-medical-device note sit on Dnes (or in the app footer) for v1 runners too? Today a v1 runner never sees it.

## Improvement proposals (S4)

**Quick wins** (< 1 h each):
1. **N1, two lines in `App.tsx`:** `overall: a ? a.overall : null`, and hide the state card when `error && !a`. Validate with the Playwright journey `dnes_network_error_shows_no_verdict` sketched in the 2026-12-04 report. This is the cheapest fix for the most important open item.
2. **Reword `guidance.py:1191` to "…a zároveň Došlap doporučuje fyzioterapeuta…"** and add the English entry. Validate with a guidance test asserting that the override text contains no "engine".
3. **Validate dates in physio inputs (N6) and `booking_id` (N5)** with a shared `parse_iso_date` helper for the `business.py` bodies. Validate with the test named in N6.

**Larger work** (carried, priority unchanged):
- make every runner-facing guidance surface go through `care_view.present` (R1);
- one care-access helper for the records routes (R2/R3);
- persistent attachment storage (R4);
- trust XFF only from Railway's proxy hop;
- return 400 for malformed imports;
- recalibrate the pace slope (F7, which changes scores: needs an engine bump and a calibration run).

## Calibration table vs previous review (phase D)

Recipe (`/tmp/rv/null.py`), following Appendix B:
- the core function `_drift_z_core` and the flag helper `_mech_flags`, on the engine's own per-metric windows (GCT is cadence-normalised over 14 days, as in `gct_drift`);
- seed 42; 90 days at about 4 runs a week; easy pace uniform between 335 and 385 s/km;
- metrics independent of pace;
- engine day pinned to 2026-12-18;
- population priors off.

Demo replay used `/tmp/rv/parity.py`, on a fresh seeded DB.

| Check | Target / fail | This review (N = 300 · N = 1000) | 2026-12-04 full (N = 300) |
|---|---|---|---|
| Shown per metric (z ≥ 0.6), no change, v1 | ≈ 3.5 % | VR 2.0 / 4.0, vosc 4.0 / 4.1, cad 0.0 / 0.2, GCT 10.0 / 8.8 raw (**3.2 % after the v0.12.17 SWC gate**) | VR 2.0, vosc 4.0, cad 0.0, GCT 3.0 |
| …v2 | ≈ 5 % / > 8 % | VR 2.7 / 4.6, vosc 5.0 / 4.6, cad 1.0 / 1.0, GCT 3.3 / 3.6 — **PASS** | 2.7 / 5.0 / 1.0 / 4.7 |
| "Mechanika přetrvává" flag, no change (v2) | ≈ 5 % / > 8 % | 4.0 / 5.0 — **PASS** | 4.3 |
| Flag at 1 SD improvement (v2) | 0 % / > 1 % | 0.0 / 0.0 — **PASS** | 0.0 |
| Easy runs +25 s/km, v2 flag | ≤ 5 % / > 10 % | 9.7 / **10.6** (11.3 over 28 d) — **FAIL** (carried F7) | 11.7 |
| Detection +1 SD over 14 d (v2), flag | ≈ 67 % / < 55 % | 72.3 / 74.1 — **PASS** (per-metric z: VR 62, vosc 62, cad 31–35, GCT 35–38) | 77.7 |
| Segment session drift SD | 0.8–1.25 | NOT RUN (code unchanged; 0.91 on 12-04) | 0.91 |
| Segment significance FPR | ≈ 5 % / > 7.5 % | NOT RUN (code unchanged) | 5.15 % |
| Demo accounts today (v3) | Tichý silent; Kritické critical | tichydrift stable; kritickepretizeni overreaching / alert — **FAIL** (carried F5) | same |
| Stable demos, 90-day v3 replay, % of days with Zátěž ≥ 25 | ≤ ~30 % | max 28 % (run-0012) — **PASS** | max 28 % |
| Physio override in guidance | only pain > 5 + referral | guidance and `test_pin_safety` tests green; the browser shows the override for kritickepretizeni (pain 8/10 + referral) — **PASS** | PASS |

90-day v3 replay, all 12 demos (% of days with Zátěž ≥ 25 · mean · max · quadrant today). These are identical to 2026-12-04, row for row:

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

Shift explanation:
- **v1 and v2 null rates:** at N = 300 they match 2026-12-04 almost digit for digit. The N = 1000 figures are the more reliable estimate.
- **v1 GCT, raw 8.8 %:** this is the known effect of the 14-day GCT window (10-23 report: "drift core 8.5–10.3 %, the v0.12.17 gate masks it"). What the runner actually sees, after the SWC worthwhile gate, is 3.2 %, on target.
- **Playbook note:** since v0.12.17 the raw "z ≥ 0.6" row overstates what is shown. The row should be measured after the worthwhile gate (see Structural drift).

## Check results

| Check | Result | Note |
|---|---|---|
| A1 what changed | PASS | 0 commits since 2026-11-10 (38 days); HEAD `5581de8` = `origin/main`; working tree clean |
| A2 environment | PASS | fresh `.venv` (Python 3.13.18), `npm ci`, Node 22.23.5 |
| A3 backend tests | PASS | 963 / 2 / 0, 246 s |
| A4 frontend | PASS | tsc OK, build OK (chunk warning) |
| A5 compileall | PASS | |
| B1 discovery | PASS | every role found at its 11-20 location (`assess`, `recompute_assessment`, `assess_capacity`, `build_guidance`, `triage_decision`, `EngineHistoryCache`, `simulate`, `chat`, `createBrowserRouter`, …) |
| B2 inventory | PASS | no file changes |
| B3 disappeared roles | PASS | none |
| C1 mode plumbing | PASS | 4 `_emode() ==` sites, unchanged |
| C2 time | PASS | 8 wall-clock sites in `metrics/`, all documented helpers |
| C3 replay parity | PASS | 36/36 (12 × v1/v2/v3) on overall, tier, quadrant, mech, load, symp; stream case covered by the green `test_v2_history_replays_segment_streams` |
| C4 caches | PASS | unchanged (h11) |
| C5 direction/units | PASS core / FAIL carried | improvement flag 0 %; pace confound F7 |
| C6 rounded values | NOT RUN | scoring code unchanged since it last passed |
| C7 capacity invariants | PASS (tests) | code unchanged |
| C8 guidance invariants | PASS in-app / **FAIL (R1)** | ICS bypass re-confirmed live |
| C9 sandbox parity | PASS (tests) | `test_sensitivity` green |
| C10 statistics | NOT RUN | segment FPR passed on 12-04; code unchanged |
| C11 stream pipeline | PASS (tests) | |
| C12 robustness | PASS / S3 N6 | a new runner with no data renders clean empty states; N6 is unvalidated physio input |
| C13 performance | PASS | live v3 assess 0.028–0.035 s; 183-day v3 replay 1.42 s; 90-day replays ≤ 1.3 s |
| C14 docs = code | FAIL carried | |
| D calibration | PASS / FAIL carried | see the table (F7, F5) |
| E1 idempotency | **PASS (first live run)** | Garmin zip and Apple XML each imported twice: 3 activities both times (merge on `(provider, external_id)`) |
| E2–E4 | NOT RUN live | code unchanged; ingestion tests green |
| E5 Apple webhook | PASS (tests) | |
| E6 cross-training | PASS (tests) | |
| F1 CSRF | PASS | 208 mutating decorators; 18 without `verify_csrf`, all documented or guarded (feedback token, `same_origin`, Apple token, persona token, coach-link token, sandbox, HMAC webhook, logout accepted) |
| F2 access control | **FAIL** | R2, R3 re-confirmed; N5, N6 |
| F3 sessions | FAIL carried | HttpOnly, SameSite=Lax, Secure via `DOSSLAP_HTTPS`, argon2id OK; XFF bypass re-confirmed |
| F4 export/secrets | PASS | unchanged |
| F5 external LLM | PASS gate / S3 R5 | not re-probed (no LLM key, by rule) |
| F6 uploads | FAIL carried | malformed imports → 500 (10 cases); R7 |
| F7 access log | PASS | unchanged |
| G1 migrations | PASS (SQLite) | no schema change; Postgres NOT RUN |
| G2 seeding | PASS | fresh DBs seed 12 demos; the logins work |
| G3 deploy | PARTIAL | `/api/health` OK locally; Docker NOT RUN; DEPLOY.md env gap; R4 |
| H1 tabs/overflow | PASS* | 24 runner page loads plus the physio plan and calendar: 0 px overflow; only the carried `/data` 403 |
| H2 Trénink nav | PASS | v3 only, right after Dnes; follows the engine switch after a reload |
| H3 consistency | PASS in-app / FAIL R1 | v3 Kritické: API overall 74 / load 66 / mech 22 / symp 81 = Dnes (Skóre 26) = Zátěž 66 |
| H4 numbers | PASS runner / FAIL physio (R6) | |
| H5 Czech copy | PASS runner except "engine doporučuje" / FAIL physio (N3, R6); N2 for English | |
| H6 empty/error | PASS empty / **FAIL error (N1)** | |
| H7 tap/contrast | FAIL (N4, carried) | contrast not re-measured (PASS on 12-04) |
| I1 no diagnosis | PARTIAL (R8) | no diagnosis claims seen |
| I2 evidence | **PARTIAL (re-audited online)** | Heikura 2018 and Kraus 2019 confirmed online, so the code's years are wrong (carried); the other carried reference items were not re-fetched |
| I3 docs current | FAIL carried | |
| J improvements | done | see S4 |
| Watchlist | PASS / FAIL carried | replay and sandbox parity, one-sided flags, null rates, 90-day replay PASS; Czech formatting in generated text FAIL (R6, N3); pace confound FAIL (F7) |

## Coverage gaps
- **Postgres migrations and Docker build:** this environment has no Postgres instance and no Docker daemon.
- **Segment checks (C10, session SD, significance FPR):** not re-run this time. The code is unchanged since they passed on 2026-12-04.
- **C6 rounded values:** not re-run (code unchanged).
- **E2–E4 live ingestion** (Garmin rate limits, token encryption, the 07:00 auto-sync): no real accounts may be used. Covered by the test suite only.
- **I2:** only 2 carried citations were re-verified online. The rest of the carried reference list was not re-fetched.
- **Team Console UI and the English locale:** not driven. There is no owner account on the demo DB; N2 comes from `merge.py`.
- **Dark-theme contrast (H7):** not re-measured.
- **Physio business flows** (invoice amounts, VAT, packages): not checked for correctness.
- **External contact:** web search was used only for the two citation checks. Nothing else external was contacted.

## Structural drift
None. No files have moved since 2026-11-20. Its playbook proposals and the 12-04 H6 addition still stand and are not yet in the PDF (v1, 25 Sep 2026).

New proposals:
- **Phase D row 1:** measure "shown" after the v0.12.17 worthwhile (SWC) gate, as in `/tmp/rv/shown.py`. The raw z ≥ 0.6 rate overstates the v1 GCT false-signal rate (8.8 % raw vs 3.2 % shown).
- **Carried items:** every report should carry each open ID until it is closed or accepted. "engine doporučuje" (10-23) silently dropped out, as 10-23 F5 did before.
