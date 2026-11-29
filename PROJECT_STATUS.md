# Project Status: gbm-rec ("Where Does Glioblastoma Come Back?")

_Last updated: 2026-11-29_

## Current Objective
Carry out the final plan (`docs/plan/final_plan.md`, dated 2026-09-22) as written. **Phase 1 (tournament on LUMIERE)**: the rules are locked (D6, 2026-11-07), and C5 is waiting to be trained on the GPU computer (`docs/C5_GPU.md`). Nothing is scored. The user reports Phase 0 is complete; its checklist boxes below are not ticked individually.

### Current blockers (2026-11-08)
1. **C5 training: done on Colab 2026-11-13; maps not yet imported.** The user trained the 7 folds at pinned commit `43a41a0` (T4, then an L4 from fold 1 epoch 81: deviation V5). Fold 0 was verified bit-identical to an uninterrupted run after 3 resumes. The user reports that `gbm-rec-c5/c5_oof/manifest.json` exists on Drive, so all 7 folds finished at one commit. Next: copy `gbm-rec-c5/c5_oof/` to `data/interim/c5_oof/` on the computer that holds `data/`. Jack's clone has none (TODO: verify which computer runs `02_`). `02_` checks every hash before scoring. **2026-11-15:** folds 0–1 were retrained on an L4 so all 7 folds share one GPU type (V5 update); the new manifest was written 2026-11-15/16.
2. **Resolved 2026-11-15: LightGBM loads on this Mac** (libomp symlinked from the torch wheel; `docs/SETUP.md`). Was: LightGBM cannot load on this Mac (`libomp` missing, no Homebrew), so `02_` cannot fit C2 here. Fix: install `libomp` (`docs/SETUP.md`). Not done: it is a system install, for the user. With PyTorch's bundled `libomp` on `DYLD_FALLBACK_LIBRARY_PATH` in `.venv-c5`, all 148 tests pass, so the code itself works.
3. **Data for `05_`, `07_` and `40_`: mostly resolved 2026-11-10.**
   - The rating sheets were downloaded from figshare (MD5 checked).
   - The 146 progression timepoints were extracted from `Imaging-v202211.zip`.
   - All 63 first-progression names are recorded.
   - gbm-4d's `label_field/` is no longer needed. `40_` and `06_` take the first-progression label from the feature cache (2026-11-11), and the app cases are re-exported.
   - `07_` and `05_` are running on this Mac (started 2026-11-11).
4. **Node.js is not installed on this Mac**, so the app cannot be built or viewed here. Install Node.js (a system install, for the user).

### Test cohorts: partner's computer (2026-11-21, V9)
Downloads, the unattended run, C5 scoring (Colab L4) and the one-time runs happen on the partner's computer: `docs/PARTNER_NEXT.md`. That computer is Jack's M4 Mac; no other computer runs `30_`/`31_`/`32_`.

**2026-11-25: both test cohorts locked, no model score computed.** RHUH-GBM 26 of 40 evaluable (14 screen exclusions); MU-Glioma-Post 31 of 44 evaluable. Achieved MDE 0.05/0.04/0.03 (rho 0.5/0.7/0.9). Brain-mask bug found and fixed first (deviation V11). C5 inputs on Drive.

**2026-11-28: C5 scored RHUH-GBM** on a Colab NVIDIA L4 (92 maps, all hashes verified, no metric computed; maps in `data/interim/rhuh/c5_maps/`). D21: MU's REVIEW patient PatientID_0084 is kept as registered and reported as a flagged outlier. 

**2026-11-28: the three one-time runs are done** (each once, pushed after each). `30_`: primary "Bounded null. Champion: C0." (C1 vs C0 on 26 RHUH-GBM patients); H2a (E1) bounded null. `31_`: four sensitivity arms, all CIs containing 0. `32_`: H2b "Final model wins" on 31 MU-Glioma-Post patients. Next: figures, app cases and poster from `results/`, then the `41_` audit. Details and exact sentences: `HANDOFF.md`.

### Registration (2026-11-20)
Public on OSF Registries since 2026-11-20T16:42:57Z: https://osf.io/2yuqn/ (checked through the OSF API; recorded in `config.yaml:osf`). RHUH-GBM and MU-Glioma-Post may now be downloaded; commit each download date.

### H2 final model (D19, V6)
A final model is built on LUMIERE only and pre-registered as H2 in the same registration as the primary. It is tested once on RHUH-GBM and once on MU-Glioma-Post (D18), which stays undownloaded until posting; a test enforces this. Plan: `docs/team_plan.md`.

## Phase Gates (plan §3)
| Phase | Weeks | Gate | State |
|---|---|---|---|
| 0 Setup + paperwork | 1 | ISEF forms signed; SRC contacted; repo scaffolded, builds, tests pass; CNN hardware + starting-weights decisions recorded; literature search string committed; expert emails sent | **Open.** Repo, build and tests done |
| 1 Tournament on LUMIERE | 1–2 | All candidates scored on identical folds; challenger named by rule; weights hashed | **Done.** Tournament run 2026-11-16 (challenger C1, rule 7); release models hashed (`results/release/model_hashes.json`) |
| 2 Freeze + OSF | 2 | OSF timestamp precedes the RHUH-GBM download date | **Done.** OSF posted 2026-11-20T16:42:57Z (https://osf.io/2yuqn/); downloads recorded 2026-11-24T20:43:38Z |
| 3 RHUH-GBM cohort lock | 3 | Cohort locked; CONSORT committed; achieved MDE recorded; no model score computed | **Done 2026-11-25.** 26 of 40 evaluable (`results/rhuh_lock/`); MDE recorded; no score. MU-Glioma-Post also locked: 31 of 44 |
| 4 Confirmatory run, once | 4–5 | Verdict sentence filled; figures from results/; audit passes | **Done 2026-11-28.** `30_`, `31_` and `32_` each ran once on the partner's computer (V9), from clean commits; the run-once markers show no resumed attempt. Figures are drawn from results/ by `50_` (20 files). The `41_` audit passes on the README, the pre-registration, the report and the app text. The prediction-vs-reality figures (`51_`: demo, failure, best) were drawn on the partner's computer and pushed 2026-11-28 (`results/figures_reveal/`) |
| 5 App | 2–7 | Runs offline; five-person usability check passed | Case export and `results.json` regenerated with the final results, including H2 (2026-11-28). Built locally and checked in the browser 2026-11-28 (CHANGELOG); offline running not separately recorded (TODO: verify). No usability check with others (V2) |
| 6 Communication | 6–8 | Poster final; report drafted; expert review; mock judging; booth kit | Not started |

## Phase 0 Checklist
- [ ] 0.1 ISEF forms 1, 1A, Research Plan/Addendum, 1B, 2A, 7; SRC email sent. **Forms signed** (user confirmed on 2026-11-08; signing date `TODO: verify`). SRC email / LACSEF SRC outcome: `TODO: verify`
- [x] 0.2 Repository scaffolded; gbm4d pinned at `eeba777` (see Blockers)
- [x] 0.3 Environment: Python 3.13.14, gbm-4d lock + scikit-image + trimesh; ITK threads pinned to 1
- [ ] 0.4 CNN gates: hardware and starting weights (facts so far below)
- [x] 0.5 Reproducibility contract carried over (`gbmc.rng`, `gbmc.config`, `gbmc.provenance`, tests)
- [ ] 0.6 PubMed search string and extraction form committed (drafted 2026-09-24 in `docs/literature/`, not committed; the cap rule needs approval)
- [ ] 0.7 Expert outreach emails sent

### Step 0.4 facts (no decision yet)
- This laptop: Intel Arc Graphics, about 2 GB adapter memory, no CUDA. It does not meet the ≥ 8 GB CUDA requirement.
- Second machine: not checked yet. Its GPU and memory decide whether C5 runs.
- Pretrained 3D brain-tumour weights: searched 2026-09-24 (web pages only; nothing downloaded, because Phase 0 bars file downloads until the forms are signed). Candidates, not verified:
  - nnU-Net v2, BRATS 2021, Zenodo DOI 10.5281/zenodo.11582627 (BAMF Health, v1.0.0, 2024-06-11), licence CC BY 4.0 per the record page; `Dataset002_BRATS19.zip`, 1.2 GB, MD5 `23a3f55dead4a6642271a08d1a503bbb`.
  - MONAI model zoo `brats_mri_segmentation` (SegResNet, BraTS 2018), bundle licence Apache 2.0; MONAI says users must check the training data's own terms.
  - Rejected: BrainSegFounder (Hugging Face `smilelab/BrainSegFounder`), licence is the UK Biobank MTA.
  - Open issues: all BraTS models expect 4 channels (T1, T1c, T2, FLAIR), while C5's plan input is T1c, FLAIR, target mask, FLAIR mask and f1 map, so the first layer would need adapting; the BraTS data-use terms behind the weights are not checked yet. `TODO: verify` both before deciding.

## Completed
- 2026-09-23: Documentation scaffold; the plan is stored in `docs/plan/`.
- 2026-09-23: Steps 0.2, 0.3 and 0.5. `pytest`: 18 passed. `ruff`: clean.

## Phase 1 Checklist
- [x] 1.1 Rules committed and locked (D6, 2026-11-07; seed 20261107)
- [x] 1.2 Cohort and endpoint wired to gbm-4d's frozen data (D5); Patient-001 matches gbm-4d exactly
- [x] 1.3 Features for all 63 patients (`data/interim/features/`), rebuilt under V3 and V4; 53 evaluable
- [x] 1.4 Candidates: all eight coded. C5 trained on Colab L4s (7 folds and the release model; V5) and scored in the tournament and on RHUH-GBM
- [x] 1.5 / 1.6 Tournament run 2026-11-16 (`02_`, clean commit `e04c555`); the challenger is **C1** by rule 7 (`results/tournament/`)
- [x] 1.7 Refit and hash: `03_` ran 2026-11-19 from clean commit `657dc32` (`results/release/model_hashes.json`). C5 release model trained 2026-11-18 (L4, `bcadfaa`, SHA-256 `285cd2857d2e…`); waiting for `03_` to import it
- [ ] 1.8 Later progressions: `05_` and `06_` built. Under V3 the old smoke unit must be redone. Blocked on data not on this Mac (see Current blockers)

## Other work done ahead of its phase (no scoring, no RHUH-GBM data)
- **Phase 2 (Steps 2.1, 2.4, 2.5):**
  - Power simulation: `gbmc.power` + `04_`, which needs C0 scores from `02_`.
  - Pre-registration draft (`docs/preregistration.md`).
  - Threshold study `07_` (D12): built; smoke run on 1 of 63 pairs in progress.
- **Phase 3 (Steps 3.1–3.6):** `20_`–`23_` and `gbmc.rhuh` / `consort` / `screens` are built and unit-tested. They refuse until the OSF record and the verified layout are in `config.yaml` (D13).
- **Phase 4 (Steps 4.1–4.8):**
  - `30_confirm` (hash check, run-once marker, verdict, BH-FDR, maps) and `31_sensitivity`.
  - Figures: `50_` / `51_`, rendered from synthetic data and inspected.
  - `41_` audit: numbers plus the language rules.
- **Long jobs:**
  - `05_` has workers.
  - Second-machine bundle `08_` / `09_`: packing tested at 6 GB, and vendored-code verification tested, including tamper detection.
- **Phase 5 app:**
  - Five screens: Story, Explore, Compare, Results, Learn.
  - PDE mode (D15): the final frame matches gbm-4d's saved field exactly for all three hero cases.
  - Each case is 2.3–3.2 MB (budget 5 MB).
  - Browser-checked: Story steps, PDE play, pending states, and the Results charts with synthetic data (since removed).
- **Phase 6:** `docs/report.md` (TRIPOD+AI skeleton), `docs/probast_ai.md`.
- **Tooling:** `update_handoff.py` + `install_hooks.py` (hook not installed).

## Next Steps
1. Share `c5_inputs/` in a Drive folder `gbm-rec-c5/`. The partner trains on Colab (runbook section 0) and shares back `c5_oof/`.
2. This Mac: install `libomp`, then run `02_`.
3. Copy from the Windows PC (or LUMIERE's public release) the data listed under Current blockers, item 3. Then run `15_first_progressions.py` for the 13 missing patients, and run `05_`, `07_` and `40_`.
4. Pre-registration constants decided 2026-11-10 (D17). Still open: the round-trip threshold value, which comes from `07_ --summary`.
5. Phase 0 leftovers, status not recorded here: 0.6 (commit the PubMed search string) and 0.7 (expert emails).

## Known Issues
- Resolved 2026-11-03: the gbm-4d dependency is gone (deviation V3).
- Resolved 2026-11-07: the unreliable ventricle masks are replaced by rule V4 (D16, deviation V4), and f5 and C0T are recomputed. Patient-074 now has ventricles, which resolves D6 (j).
- 2026-11-07: the tournament rules are locked (D6, Step 1.1), with seed 20261107 and C5 in. Nothing is scored yet. The C5 code is built and its inputs are packed. Blocking the tournament: training C5 on the GPU computer (`docs/C5_GPU.md`).

## Blockers
- See "Current blockers" at the top. ISEF forms: signed, per the user on 2026-11-08 (signing date TODO: verify).

## Items Requiring Approval
- The fair date. The plan assumes the week of Nov 16 but says the date is not recorded yet.

## Recent Changes
See `CHANGELOG.md`.
