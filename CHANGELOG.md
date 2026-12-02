# Changelog: gbm-rec

## [Unreleased: Phase 1 start, not committed]

### Added
- 2026-12-01: report, poster, plans, literature scan, pre-registration and protocol files are now kept out of git (`.gitignore`); the copies already on GitHub were removed from tracking. Their history entries live in the local, untracked `docs/plan/local_log.md`.
- 2026-11-29: reviewed the partner's `51_` reveal figures; the numbers match `per_patient.json`. The Drive backup of the one-time runs' maps and logs was checked: 26 RHUH-GBM and 31 MU-Glioma-Post patient folders. The `51_` runbook block now commits after each run. **Fixed:** `gbmc.audit._round` crashed (decimal InvalidOperation) on 17-digit or non-finite values; it now uses an 80-digit context and treats inf/nan as no match (test added). `41_` passes on all deliverables, `app/public/results.json` included.
- 2026-11-29: `51_` reveal figures drawn on Jack's Mac and pushed (demo RHUH-0036, failure RHUH-0040, best RHUH-0017; `results/figures_reveal/`), one clean commit per run because `51_` refuses a dirty tree. PROJECT_STATUS: Phase 4 done, Phase 5 row and checklist item 1.4 brought up to date.
- 2026-11-28 (later): app checked in the browser (Node.js v26.13.1, local build). The Results screen now shows H2 (E1) for both test cohorts. The Learn screen no longer says C5 depends on a hardware gate, and it credits MU-Glioma-Post (doi:10.7937/7k9k-3c83). `51_` cannot run on the Mac: the RHUH-GBM images and `results/confirm/maps/` are only on the partner's computer. Its steps are in `docs/PARTNER_NEXT.md`.
- 2026-11-28: finishing after the partner's runs (reviewed: V10, V11 and D21 follow the rules; every one-time run ran once, from a clean commit):
  - **Figures:** `results/figures/` drawn by `50_` from results/ only (20 files). The prediction-vs-reality figure (`51_`) needs the RHUH-GBM images, which are on the partner's computer.
  - **Bug fixed in `40_`:** the per-model app layers indexed a 3D mask with flat indices. That code first ran once the held-out maps existed; it now uses `top.flat`.
  - **App export:** model layers are capped at 12k faces (D10), so every hero case is under 5 MB. `app/public/results.json` now carries H2 for both cohorts.
  - **README:** status rewritten with the verdict as the rule assigns it.
  - **Known:** the `run.manifest.json` of `30_`, `31_` and `32_` says `dirty: true`. The only dirty item is each run's own new output folder (the manifest starts after `OPENED.json` is written). The code state at each run is the clean commit recorded in its `OPENED.json`: `ddf0469`, `be37fec` and `d71b901`.
- 2026-11-28: the three one-time runs, each once, on the partner's go, results committed by the runbook's commands and pushed after each:
  - `30_` (`be37fec`): primary "Bounded null. Champion: C0." (C1 vs C0 on 26 RHUH-GBM patients: Δ -0.0032, CI [-0.0219, +0.0126], MDE 0.04); H2a (E1) "Bounded null".
  - `31_` (`d71b901`): four sensitivity arms, all CIs containing 0; `no_secondary` and `C1_plus_ADC` not run.
  - `32_` (`f11cdbc`): H2b "Final model wins" on 31 MU-Glioma-Post patients (Δ +0.0096, CI [+0.0042, +0.0169]).
  - HANDOFF and PROJECT_STATUS updated.
- 2026-11-28: C5 scored RHUH-GBM (`14_`, unchanged) on a Colab NVIDIA L4 at clean `c52a6a7`, environment equal to `requirements-gpu.lock`: 92 maps (tuned 40, original 26, alt_cavity 26), model hash `285cd2857d2e…` and every input hash checked by the script. Run through the Google Colab CLI, with the inputs uploaded from Jack's Mac and the maps downloaded back to `data/interim/rhuh/c5_maps/`; all 92 map hashes verified there. No metric computed.
- 2026-11-28: D21. MU-Glioma-Post's REVIEW patient PatientID_0084 is kept, as the registered rule gives, and reported as a flagged outlier (partner's decision). RHUH-0028 needs no decision (already excluded by the round-trip screen). HANDOFF and PROJECT_STATUS updated.
- 2026-11-25: unattended rerun finished (05:29–14:41Z, no errors). RHUH-GBM: midline 118.58 mm, cavity rule "unlabelled", screens 14 EXCLUDE / 26 SCREENED, lock 26 of 40 evaluable. MU-Glioma-Post: screens 11 EXCLUDE / 1 REVIEW / 32 SCREENED, lock 31 of 44 evaluable. C5 inputs copied to Drive. HANDOFF and PROJECT_STATUS updated.
- 2026-11-25: deviation V11. The unattended run stopped at `22_` (crash): RHUH-GBM's background is a constant negative value, not 0, so every `!= 0` brain mask was the whole image. New `gbmc.rhuh.brain_mask` (voxels above the scan's minimum, with a refusal guard and 4 tests) is used in the midline rule, `20_`, `21_`, `22_` and `confirm.alt_cavity_target`. The three bug-era local commits are reverted and rerun; `data/interim/rhuh/` is set aside. All 720 RHUH-GBM files still match TCIA's checksums.
- 2026-11-24: test cohorts downloaded on Jack's Mac (V9): RHUH-GBM 720 files (all TCIA checksums OK) and MU-Glioma-Post 2,978 files; download record committed (`d33be41`). Then `RHUH-0035/2/segmentation.nii.gz` was renamed to the recorded pattern `RHUH-0035_2_segmentations.nii.gz`, content unchanged (deviation V10, agreed by both team members).
- 2026-11-21: V9 and D6 item 9 updated. All test-cohort work moves to the partner's computer, with C5 scoring on a Colab L4 and only that computer running the one-time scripts.
  - `docs/PARTNER_NEXT.md` is rewritten as the full guide: setup for Windows, Mac or Linux; downloads; the unattended run; C5 on an L4; the three confirmatory runs, pushed after each.
  - The frozen models are copied to Drive (`gbm-rec-c5/release_models/`), all four hash-verified.
- 2026-11-21: everything up to the C5 handoff now runs unattended after the downloads:
  - `scripts/run_test_cohorts.py`: downloads check and record, RHUH-GBM constants, `20_`–`24_`, then `26_`–`28_`. Each stage is committed locally and the run stops before the one-time runs.
  - D20 fixes the download-time constants as written rules before any image: both file layouts (from TCIA's package listings), RHUH-GBM timepoint names with an automatic check, the SRI24 midline rule, falx T1 = `T1`, and the cavity reading (`rhuh.decide_cavity_rule`). The RHUH-GBM clinical CSV was downloaded (public).
  - V8: the secondary-facility arm can't be run (no published IDs), so `sensitivity_arms` leaves it out and `31_` reports it as not run.
  - `rhuh.data_root()` and `mu.files` resolve repo-relative roots.
  - `docs/PARTNER_NEXT.md`: the partner's one remaining job (`14_` on an L4).
- 2026-11-21: the registration is public: https://osf.io/2yuqn/, registered 2026-11-20T16:42:57Z.
  - Checked through the OSF API: public, accepted, not embargoed, "OSF Preregistration" v4. The registered text contains commit `51d777b`, all four model hashes, the 3.54 mm threshold, E1, the MU 56-day rule and rho 0.7.
  - Recorded in `config.yaml:osf`.
  - `tests/test_config.py`: the RHUH-GBM pre-registration gate test was deleted, as its docstring instructed. The MU test now checks only that the metadata folder holds just the spreadsheets.
- 2026-11-21: H2 and the MU-Glioma-Post pipeline, built and tested on synthetic data, before any test image:
  - **H2 in the RHUH-GBM run.** `candidates.H2_NAME`/`H2_MEMBERS` (E1 = C0 + C2); E1 scored in `confirm.score_patient`; `confirm.h2_summary` (delta, BCa CI, outcome class, the registered H2 sentence); `verdict.h2_sentence`; `30_` reports H2a outside the H1 family.
  - **MU module.** `gbmc.mu`: eligibility from the clinical sheet, labels, target = enhancing + cavity, and a layout that stays null until download. `gbmc.xlsx` is a stdlib .xlsx reader (no new dependency).
  - **MU scripts.** `25_mu_eligibility`, `26_mu_transport` (the RHUH-GBM recipe), `27_mu_screens` (generated from `22_`, cohort plumbing only), `28_mu_lock`, and `32_mu_confirm` (H2b, run once). `score_patient(include_c5=False)` is used for MU.
  - Eligibility on the real sheet: 44 of 203, as registered. Details are disclosed as deviation V7.
  - Tests: `tests/test_mu.py` (eligibility rules, tie rule, xlsx reader, end-to-end synthetic H2) and new H2 tests in `tests/test_confirm.py`.
- 2026-11-19: D12 (RHUH-GBM transport recipe and threshold) and D13 (RHUH-GBM pipeline) approved by the user ("Approve both") and set to Active. D12's threshold rule and value are recorded as decided (D17; 3.54 mm). D9–D11, D14 and D15 are still proposed.
- 2026-11-19: the user approved the MU-Glioma-Post cohort rules (D18 item 4) and set the title ("Where Does Glioblastoma Come Back? Can MRI-based models beat distance?") and authors (Sophie Zhu, Jack Xu) in the pre-registration. D12 and D13 are still proposed.
- 2026-11-19: the H2 final model is **E1**, the rank average of C0 and C2 (user: "Yes, use E1"). Recorded in D19 item 5 and in `docs/preregistration.md` section 8, with the H2 result sentences.
- 2026-11-19: pre-registration numbers, each run from clean commit `657dc32` (uncommitted edits stashed during the runs):
  - `03_`: C1, C3 and C2 refit and C5 imported; hashes in `results/release/model_hashes.json`, all verified.
  - `04_`: MDE 0.04–0.05 at rho 0.7, n 20–35.
  - `07_ --summary`: round-trip threshold 3.54 mm (max of 63), written to `config.yaml:registration.roundtrip_threshold_mm`.
  - `06_`: later progressions, 40 and 33 timepoints scored, 10 skipped with reasons.
  - New `scripts/17_h2_explore.py`: six ensembles fixed before scoring. E1 (C0 + C2) is best on LUMIERE: +0.0019 [−0.0004, +0.0052]; it must be rerun from a clean commit.
  - Copy-paste pre-registration doc: https://claude.ai/artifact/Thr2abwHJHFVm8Sv1kXbJj
- 2026-11-19: D19 and deviation V6 (user decisions). A final model is developed on LUMIERE only and pre-registered as a second hypothesis (H2: final model vs C0) in the same registration as the primary. It is tested once on RHUH-GBM and once on MU-Glioma-Post. C1 stays the primary challenger.
  - D18 updated: MU is in this registration, not a later study.
  - `docs/preregistration.md`: section 8 (H2 and MU, TODO) and a platform note. OSF Projects are being phased out; OSF Registries continues; fallbacks are AsPredicted and Zenodo.
  - New `docs/team_plan.md`: the user/partner split in three handoffs.
  - Config comment, seal-test docstring and CLAUDE.md rule updated.
- 2026-11-19: D18 item 5 updated. The user decided no SRC approval is needed for MU-Glioma-Post; `docs/future_cohorts.md` roadmap step 2 is removed. The seal is unchanged.
- 2026-11-18: C5 release model (Step 1.7) trained by the user on a Colab NVIDIA L4 at `bcadfaa` (same `c5.py` as the tournament folds): 63 patients, settings from `config.yaml:c5`, clean, `model_sha256` `285cd2857d2e5b409f913b0737a629dbc1903641742370f51b54905c1746d687`. On Drive in `gbm-rec-c5/c5_release/`; not yet imported by `03_`.
- 2026-11-16: D18. MU-Glioma-Post is reserved as the sealed external test of a later follow-up study (user: "go with MU for later"; role: sealed test). Tweaking happens only on LUMIERE, and on RHUH-GBM after its verdict.
  - `config.yaml:data.mu_glioma_post`, with `images_local_root` null.
  - `tests/test_config.py::test_mu_glioma_post_stays_sealed` fails if the image path is set or any image or archive is in `data/raw/mu_glioma_post/`. Checked: it fails with a planted `.nii.gz` and passes without.
  - `docs/future_cohorts.md`: the exploration and the follow-up roadmap. Only MU's clinical and volume spreadsheets were downloaded (SHA-256 recorded); no image.
  - `docs/preregistration.md` section 7 discloses what was seen of MU and UCSF.
- 2026-11-16: **the LUMIERE tournament ran** (`02_`, Step 1.5–1.6; user: "run 02"), from clean commit `e04c555`, seed 20261107, 1,000 BCa resamples, 53 of 63 patients evaluable. Results are in `results/tournament/` and the held-out maps in `data/interim/oof/` (not in git).
  - **Challenger: C1**, named by D6 rule 7. C6 had the highest mean PR-AUC (0.0683), and C1 (0.0634) is the simplest candidate within 0.005 of it (gap 0.00489).
  - LUMIERE is development data (V1), so none of these numbers is a validation result.
- 2026-11-15: imported the C5 held-out maps from the partner's Colab run into `data/interim/c5_oof/`. The T4 set-aside folds and the training checkpoints were left out.
  - Checked without scoring: `02_`'s own gate (`tournament.c5_held_out`) passed for all 63 patients, covering the folds, the clean tree, the smoke flag and each map's hash.
  - Every map has the feature cache's voxel count and only finite values; all 7 model hashes match; all folds ran at `43a41a0` on an NVIDIA L4, 9 maps each; the settings equal `config.yaml:c5`.
  - `requirements-gpu.lock` committed. `02_` has not run.
- 2026-11-15: LightGBM loads on this Mac. `libomp.dylib` is symlinked from the torch wheel into the uv Python's `lib/` (no Homebrew; installing it needs the admin password). Details in `docs/SETUP.md`. The 2 long-standing libomp test failures are gone.
- 2026-11-11: `gbmc.tournament.scored_recurrence` rebuilds the first-progression label from the feature cache. It is exact inside the evaluation region and False elsewhere.
  - `40_` and `06_` use it instead of gbm-4d's lost `label_field/`. `06_` only reads the label inside the evaluation region, so its results are unchanged.
  - The app's first-progression layer now shows recurrence outside the target only, exactly as scored, and `case.json` says so (`recurrence_region`).
  - The three hero cases were re-exported (2.4–3.1 MB each, 9 PDE frames). Not browser-checked: Node.js is not installed on this Mac.
- 2026-11-11: `07_` (3 workers) and `05_` (2 workers) started on this Mac, detached; logs in `logs/`.
- 2026-11-12: C5 checkpoints within a fold (user request after a Colab disconnect restarted fold 0). `c5.train` saves the full training state every 5 epochs and resumes from it; `13_c5_train.py` keeps one checkpoint per fold (and one for the release model) and deletes it when the fold is done. No setting, seed or step changes:
  - `tests/test_c5.py`: an interrupted-and-resumed run ends with the same weights as an uninterrupted one, bit for bit; a checkpoint from another run is refused.
  - One-off check (CPU, PyTorch 2.8, not the pinned environment): the new code with checkpoints and the code at `940e8ea` train bit-identical models at two network sizes.
  - Folds trained at `940e8ea` do not carry over: the fold records are per commit, so all 7 folds are trained at the new commit.
  - Fixed 2026-11-12: resuming on a GPU failed (`RNG state must be a torch.ByteTensor`), because the checkpoint was loaded onto the GPU, random-number states included. It now loads onto the CPU. The resume test also runs on CUDA when a GPU is present; the CPU-only tests had missed this. Fold 0 at `939be80` reached epoch 16 before Colab's free GPU limit; its checkpoint is not reused (user decision: restart fold 0 at the fixed commit).
  - Verified 2026-11-12/13 on a Colab T4 at `43a41a0`: fold 0 was resumed from checkpoints 3 times (epochs 5, 55, 105), and its model is bit-for-bit identical to the uninterrupted fold 0 at `940e8ea` (SHA-256 `f2b7e8408be6d2cb2e105b01598db3ee1db58cfb4847c4f69c9140ca3c0fe77f`). All 186 epoch losses compared match.
  - Known limit: a fold record's `seconds` counts only the session that finished the fold, not time before a resume.
- 2026-11-13: C5 training finished on Colab at `43a41a0`. The user reports all 7 folds done (`c5_oof/manifest.json` written on Drive). Not yet imported or hash-checked on a Mac; no candidate scored.
- 2026-11-15: user decision to retrain C5 folds 0 and 1 on an NVIDIA L4 at the same commit `43a41a0`, so all 7 folds come from one GPU type (deviation V5 update). Decided before any C5 score was computed. The T4-era fold 0/1 records, models and maps, and the first manifest, are set aside in `gbm-rec-c5/c5_oof_T4_folds01/` on Drive.
- 2026-11-15/16: folds 0–1 retrained on the L4 at `43a41a0`; folds 2–6 skipped; new `c5_oof/manifest.json` written (user's log). Not yet imported or hash-checked; no candidate scored.
- 2026-11-10: rebuilt the missing LUMIERE inputs from the public release (user decision: "Rebuild from public"):
  - Downloaded `LUMIERE-ExpertRating-v202211.csv` and `LUMIERE-datacompleteness.csv` from figshare collection 5904905, MD5 matching, into `$GBMC_LUMIERE_ROOT/metadata/` (not in git).
  - Extracted the 146 first- and later-progression timepoints (8.1 GB) from the local `Imaging-v202211.zip`. Its size matches figshare's to the byte.
  - Added `gbmc.progressions.first_progression_from_ratings` and `15_ --from-ratings`. The rule reproduces all 50 copied names exactly and refuses on any disagreement.
  - The 13 missing names are now recorded: 63 of 63, listed in `derived_from_ratings`.
  - The schedule recounts as 83 later timepoints in 46 patients, matching D9.
- 2026-11-10: D17, the pre-registration constants (user decisions):
  - mapping agreement 0.8;
  - cavity dark z -1.0 (from LUMIERE ventricle and tissue intensities);
  - round-trip rule `max`;
  - surface review 3.0 mm and worse-margin 1.0 mm;
  - `mde_rho` 0.7.

  They are written into `config.yaml` and `docs/preregistration.md`. `07_ --summary` now applies the rule and reports `threshold_mm`.
- 2026-11-10: `docs/C5_COLAB_FOR_PARTNER.md`: instructions for the partner's AI to build their own Colab setup for C5. It says to train on the shared `c5_inputs/`, never a re-pack from their own LUMIERE copy, because the labels and masks inside come from gbm-4d's lost transport and a re-pack would not line up voxel for voxel. The inputs are shared as Google Drive folder `gbm-rec-c5/` (63 files, hashes verified after copying).
- 2026-11-10: `docs/preregistration.md` filled from the plan (Steps 2.2–2.5, 3.3–3.6, 4.4) and the locked D6: candidates and features, the cavity and mapping rules, the registration and exclusions, the primary and verdict with outcome classes, all secondary, sensitivity and exploratory lists, and the deviations. The open constants are listed. `41_` passes on it.
- 2026-11-10: C5 is trained on Google Colab by the user's partner, with their own notebook. `13_` now records the device and GPU per fold (`device_info`) and lists them in the manifest (`fold_devices`), because Colab GPUs can differ between sessions. Runbook section 0 lists what any Colab notebook must respect; D6 (g) and item 9 record the switch.
- 2026-11-08: the C5 imports that were TODO in D6 item 9:
  - `gbmc.c5_import`:
    - `import_release` (used by `03_`) checks the clean tree, the smoke flag, the settings, the cohort, the hash, and that `gbmc/c5.py` is the same as for the tournament maps. It registers `models/C5.pt`.
    - `rhuh_scores` (used by `30_` and `31_`) checks the registered model hash, the packed inputs, each map's hash and its voxel count.
  - New scripts: `24_rhuh_c5_pack.py` (Mac; label-free RHUH-GBM inputs per variant: tuned, original, alt_cavity) and `14_c5_score_rhuh.py` (GPU computer).
  - `13_ --release` records its patient list.
  - Tests: `tests/test_c5_release_rhuh.py`; runbook sections 5–6 in `docs/C5_GPU.md`.
- 2026-11-08: `scripts/15_first_progressions.py` and the committed `results/cohort_lock/first_progressions.json`:
  - The table holds the first-progression timepoint names, copied from the gbm-4d bundle's transport records (50 of 63; the 13 gbm-4d test patients are missing).
  - `gbmc.lumiere.first_progression` replaces `transport_qc`, whose `label_field/<p>/qc.json` is not on this computer.
  - `07_` now preprocesses the first-progression scan itself when it is missing, with the same function and seed as `00_`/`05_`.
  - Tests: `tests/test_first_progressions.py`.
- 2026-11-08: PDE frames re-made from the V3 baselines for the three hero cases (`42_`, `data/interim/pde_frames/`, not in git). 93 s in all; 9 frames from day 0 to 206 each; the peak density falls from 0.80 to 0.12–0.24. gbm-4d's saved densities are not on this computer, so the exact-match check of D15 was not repeated. The app cases (`40_`) cannot be re-exported yet: they need the first-progression labels and names for these three gbm-4d test patients.
- 2026-11-07: C5 code: `src/gbmc/c5.py` (3D U-Net, patch sampling, augmentation, training, sliding-window prediction; PyTorch imported lazily), `scripts/12_c5_pack.py`, `scripts/13_c5_train.py`, `tests/test_c5.py`, `docs/C5_GPU.md`, `requirements-gpu.txt`. The C5 import also refuses smoke runs. Inputs packed for all 63; a CPU smoke run passed on 4 patients.
- 2026-11-07: tournament rules locked (D6): `seeds.master` = 20261107; C5 gate passed, settings in `config.yaml:c5`; C5 joins the C6 members. `gbmc.tournament.c5_held_out` imports C5 maps with hash and fold checks (`tests/test_c5_import.py`). `02_` refuses without them, and `03_` and the confirmatory scoring refuse until C5's imports are built.
- 2026-11-07: ventricle rule V4 in `gbmc.anatomy.segment_ventricles` (the old rule is kept as `segment_ventricles_otsu`); `tests/test_ventricles.py`; `--old/--new/--out` options on `10_` and `--out` on `11_`; `results/feature_recompute_v4/` and `results/f5_cap_survey_v4/`. f5 and C0T are recomputed for all 63 (D16, deviation V4).
- 2026-11-06: `scripts/11_f5_cap_survey.py` and `results/f5_cap_survey/`: anatomy-only survey of voxels at the f5 cap. No sealed-off tissue; found unreliable ventricle masks (`DECISIONS.md` D6 (k), open). Nothing changed in the features.

### Fixed
- 2026-11-10: `gbmc.provenance.run_manifest` read the git state when a run ended, so a clean run's own new outputs made its manifest say `dirty: true`. That is why manifests had to be regenerated after committing. It now captures the state when the run starts. Test: `test_manifest_git_state_is_taken_before_the_run_writes`. The committed manifests were all regenerated clean, so none is affected.
- 2026-11-08, RHUH-GBM intensity scale (found in code review; no RHUH-GBM file exists, nothing scored):
  - **Falx test.** `30_` passed raw post-op T1 as `t1_z` to the falx white-matter test, whose threshold (`WHITE_MATTER_Z` = 0) is on the z scale. If RHUH-GBM's files are not z-scored, that would have left it with no falx barrier. The plan says they are z-scored by the dataset's own pipeline, over a region not yet verified (no file downloaded; corrected 2026-11-10), so the effect may be small. Either way, z-scoring again inside the brain mask matches LUMIERE. T1 is now z-scored inside the brain, as on LUMIERE's preprocessed images.
  - **Cavity threshold.** The cavity inspection (`20_`) and the alternative-cavity target compared raw T1ce with `rhuh.cavity_dark_t1ce_z`. Both now z-score T1ce over non-zero voxels. The threshold is still null.
  - The ventricle rule needs no change: its threshold is built from a percentile and the median, so the intensity scale does not matter.
- 2026-11-08: the RHUH-GBM patient loader and the sensitivity-arm definitions moved from `30_`/`31_` into `gbmc.confirm` (`load_patient`, `alt_cavity_target`, `sensitivity_arms`, `c5_variants`), so the C5 packer builds exactly the patients the scoring builds. `confirm.score_patient` now takes C5's scores explicitly and checks their length. `gbmc.imaging.zscore_array` is new.

### Changed
- 2026-11-08: `DECISIONS.md` D9 and D15 reworded for the V3 rewrite (no gbm-4d loader); D6 item 9 records the built imports.
- 2026-11-06: rebuilt the 63 LUMIERE baselines from raw data with the corrected alignment and recomputed f1-f5 and C0T, keeping the original evaluation masks and labels (`00_`, `01_ --keep-from`, `10_`; results in `results/feature_recompute/`; deviation V3).
- 2026-11-03: gbm-rec is standalone (deviation V3). New modules `gbmc.imaging`, `transport`, `anatomy`, `pde` replace the gbm4d package and scripts; `results/cohort_lock/cohort_lock.json` is committed; data paths now come only from `$GBMC_LUMIERE_ROOT` and `$GBMC_DERIVED_ROOT`; rigid resampling direction corrected; `--recipe gbm4d` renamed `original`.

### Added
- 2026-10-29: `docs/plan/project_plan_lacsef.md`, a team build guide for LACSEF derived from the final plan (no timeline, no individual role split). Shared copies: Claude doc https://claude.ai/artifact/7jD9jT6FFKRUhkA4Ljft7g and Google Doc https://docs.google.com/document/d/1Dqy4ejZ648nCc8FEF9tCRtQ8wHXmTVFzzuxGZhdR2q0/edit. `final_plan.docx` stays authoritative.
- `src/gbmc/lumiere.py` (D5), `features.py` (f1-f5, C0T distance), `metrics.py` (PR-AUC, lift, tie-aware matched-volume coverage), `stats.py` (BCa, from gbm-wm), `candidates.py` (C0-C6 except C5, folds, selection rule).
- `scripts/01_lumiere_features.py`, `scripts/02_tournament.py` (not run on the cohort).
- `tests/test_features.py`, `tests/test_tournament_parts.py`.
- `DECISIONS.md` D5-D8; D6 = tournament rules, DRAFT with open points (a)-(g).

- `src/gbmc/`: `tournament.py` (shared feature-cache access), `freeze.py` (model hashing, hash check, run-once marker), `power.py` (MDE under the BCa rule), `progressions.py` (later-progression selection, frozen gbm-4d script loader), `audit.py` (number audit), `export.py` (meshes, slices).
- `scripts/03_refit_release.py`, `04_power.py`, `05_later_progressions.py`, `06_later_progression_scores.py`, `40_export_case.py`, `41_audit_numbers.py`.
- `app/`: Vite + TypeScript + three.js + NiiVue Explore screen (D11).
- Tests: `test_lumiere`, `test_freeze`, `test_power`, `test_progressions`, `test_audit`, `test_export` (55 in total).
- `DECISIONS.md` D9-D11 (proposed); D6 open points (h), (i).
- `docs/preregistration.md`: Step 2.5 checklist mapped to sources; Step 2.4 sentences; title bands.

### Changed
- `config.yaml`: LUMIERE and gbm-4d roots; draft `tournament:`, `power:`, `later_progression:` and `app:` sections.
- `scripts/02_tournament.py`: saves held-out score maps to `data/interim/oof/`.
- `.gitignore`: `app/public/cases/`, `app/node_modules/`, `app/dist/`.

### Added (round 3: everything buildable before the rules are committed)
- Long jobs:
  - `05_` gains `--workers`.
  - Second-machine bundle: `08_pack_bundle.py` / `09_import_bundle.py`. The gbm-4d code is vendored with SHA-256 checks (`gbmc.progressions.verify_frozen_gbm4d`).
- Step 3.3 threshold study: `gbmc.registration` (gbm-wm tuned SyN) and `07_roundtrip_threshold.py`.
- RHUH-GBM Phase 3:
  - Modules: `gbmc.rhuh`, `gbmc.consort`, `gbmc.screens`.
  - Scripts: `20_rhuh_inventory`, `21_rhuh_transport`, `22_rhuh_screens`, `23_rhuh_lock`.
- Phase 4:
  - Modules: `gbmc.verdict`, `gbmc.confirm`, `gbmc.rhuh_features`.
  - Scripts: `30_confirm` (once), `31_sensitivity` (once).
- Figures: `gbmc.figures`, `50_figures.py`, `51_reveal_figure.py`. Coverage curves are recorded per patient in `02_` and `30_`.
- Language rules: `gbmc.language`, wired into `41_audit_numbers.py`.
- App:
  - Story, Compare, Results and Learn screens, and PDE mode in Explore.
  - `app/src/content/*.html`, audited by `41_`.
  - `42_pde_frames.py` builds the PDE frames.
  - `40_` also writes `app/public/results.json` and the PDE meshes.
- `update_handoff.py` + `install_hooks.py` (not installed).
- `docs/report.md` (TRIPOD+AI skeleton), `docs/probast_ai.md`.
- `DECISIONS.md` D12–D15.

### Fixed
- `gbmc.lumiere.cohort()` read the cohort lock's `cohort` field as a count; it is the patient list.
- `docs/protocol.md`: Phase 1 script table.

## [2026-09-24]

### Added
- `docs/literature/search_protocol.md` and `extraction_form.csv`: Step 0.6 drafts (not yet committed; nothing searched or read).

### Changed
- `PROJECT_STATUS.md`: Step 0.4 candidate pretrained weights (web search only, nothing downloaded).

## [2026-09-23]

### Added
- Project documentation: `README.md`, `PROJECT_STATUS.md`, `HANDOFF.md`, `DECISIONS.md` (D0–D4), `CHANGELOG.md`.
- `docs/plan/final_plan.md`: the project plan (D1).
- `docs/protocol.md`, `docs/deviations.md` (V1), `docs/preregistration.md`.
- Package `gbmc` (`src/gbmc/`: `rng`, `config`, `provenance`) carrying over gbm-4d's reproducibility contract (D3).
- `pyproject.toml`, `requirements.lock` (Python 3.13.14; gbm-4d lock + scikit-image + trimesh, D4), `config.yaml`.
- Test suite (18 tests) and `.gitignore` rules keeping data and images out of git.
