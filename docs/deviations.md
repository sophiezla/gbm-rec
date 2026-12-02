# Deviations (V-numbers)

Every departure from the plan (`docs/plan/final_plan.md`) or from gbm-4d's protocol is recorded here with its direction of effect, before the number it affects is seen where possible.

## V1: LUMIERE is development data only

Date: 2026-09-23
Source: plan Step 1.2

Departure:
gbm-4d kept a sealed LUMIERE test set (n = 11). That set has already been opened, so in this project all 63 locked LUMIERE patients are development data.

Direction of effect:
None on the confirmatory result, which comes only from RHUH-GBM. LUMIERE numbers are reported as *development* results, never as *validation*.

## V3: Standalone code replaces gbm-4d; rigid resampling direction corrected

Date: 2026-11-03
Source: plan Steps 0.2, 1.2, 1.3, 1.8, 2.2 and 3.3; user decision

Departure:
1. The plan pins and imports gbm-4d at commit `eeba777`. That commit was never pushed and the computer holding it is no longer available, so the code is rewritten in `gbmc` (`rng`, `imaging`, `transport`, `anatomy`, `pde`, and functions in `metrics`, `candidates`, `tournament`, `power`, `lumiere`, `provenance`). The hyperparameters, constants and seed formula are unchanged. The `gbm-4d` scripts `03_`, `04_` and `23_` that `05_` and `42_` called are replaced by `gbmc` code.
2. Later-progression transport (`05_`) now runs on new code with new seeds. The one earlier unit (Patient-002 week-047) needs redoing.
3. The rigid resampling direction is corrected in new code. The registration transform maps fixed points to moving points, but gbm-4d's preprocessing and this project's `registration.transport_pair` and `22_` passed its inverse to `Resample`. On a synthetic known shift the inverse raised the error (RMSE 0.35, against 0.25 unaligned and 0.001 corrected).

Direction of effect:
- Items 1 and 2: on synthetic inputs the new code matched the old exactly (seeds, falx, ventricles, geodesic distance, N4, rigid, round trip, Jacobian, PR-AUC, logistic fit) and the PDE matched to within 3.5e-18 over the full 206-day run. LightGBM could not be run on the test Mac. Not re-checked on real scans.
- Item 3, RHUH-GBM: expected to improve label transport, which has not been run.
- Item 3, LUMIERE features: resolved on 2026-11-06. All 63 baselines were rebuilt from raw LUMIERE (`Imaging-v202211.zip`, MD5 verified) with the corrected direction and the features recomputed (`results/feature_recompute/`). The evaluation masks and labels are kept from the earlier caches and are identical for all 63, so 53 patients stay evaluable. f1 to f4 are unchanged. f5 and C0T changed in all 63: mean absolute change per patient averages 2.72 mm (f5) and 2.99 mm (C0T), up to 7.56 mm in one patient. The falx voxel count changed by a median of 10.5% (absolute), up to +115%. Matched 15 mm voxels changed by a median of 0.04%, up to 2.9%. Re-registering rebuilt T1 to T1c on the 8 most-shifted patients left at most 0.26 mm of offset. The direction of the change on any score is unknown, because nothing has been scored. Earlier caches stay in `data/interim/features_v1/` (not in git).
- Item 3, not attributable to T1: ventricle volume changed in 8 patients (up to 20,939 mm3). Ventricles use T1c and the brain mask, not T1, so this looks like a difference between computers, unproven. Those 8 patients' f5 and C0T change mixes both causes.
- Item 3, first-progression labels: whether gbm-4d's `04_` label transport had the same fault cannot be checked, because that script is lost; its recorded brain-surface screen (median 1.21 mm) suggests the labels are usable.
- Computer differences: 15 of 63 rebuilt brain masks differ from the originals, mostly near scan edges, by up to 1.68% of voxels. Keeping the original masks removes this from the tournament inputs, and reportable numbers should come from one computer.
- No score has been seen, so none of this was chosen in light of a result.

## V4: New ventricle segmentation rule for f5 and C0T

Date: 2026-11-07
Source: plan Steps 1.3 (f5 "gbm-4d Block B"), 1.4 (C0T) and 4.1 ("derive the falx and ventricle barriers the same way gbm-4d did"); user decision on 2026-11-07 ("Fix for all patients"); `DECISIONS.md` D16

Departure:
gbm-4d's ventricle segmentation (Otsu on T1c in the brain eroded by 8 mm) is replaced for every patient, on LUMIERE and RHUH-GBM alike, by rule V4 in `gbmc.anatomy.segment_ventricles`: a midpoint threshold between each scan's CSF and tissue levels, a 15 mm depth limit, a 1 mm core test and 10 mm of growth from the core (D16). The old rule stays as `segment_ventricles_otsu` for comparison only. The falx is unchanged.

Why:
The f5 cap survey (`results/f5_cap_survey/`, anatomy only) found the old masks unreliable: Patient-002's covered 52.8% of the brain (771 ml) and passed QC, and in 27 of 62 masks fewer than half the voxels passed a rough T2/FLAIR CSF screen. Overlays showed masks spreading into deep tissue.

How the rule was chosen:
Nine variants were tried on the 63 LUMIERE baselines and judged on volumes, the T2/FLAIR screen and overlays, by eye, by Claude. No recurrence label, outcome or score was read at any point. The rule favours specificity: missing some ventricle shortens a path slightly, while marking tissue as barrier distorts distances and trims the margin. It is frozen before any candidate is scored and is applied unchanged to RHUH-GBM.

Direction of effect:
- Masks: all 63 pass QC (the old rule failed Patient-074), with volumes of 6.2 to 61.7 ml (median 23.9); the old rule gave 0 to 771 ml (median 49). On the rough screen, which uses T2 and FLAIR that the rule does not, a median of 82% of mask voxels look like CSF (old 63%), and 2 masks are under half (old 27).
- Known weaknesses: thin ventricles are under-segmented (Patient-028, 6 ml), and some deep sulci remain (Patient-018). The overlay review was at thumbnail size, by one reviewer.
- On f5, C0T and the matched volume: see the recompute results below. Direction on any score: unknown, nothing scored.
- RHUH-GBM: same rule, T1c only, so it needs no sequence the plan does not already use. Untested there (no download).

Recompute (2026-11-07; `results/feature_recompute_v4/`, `results/f5_cap_survey_v4/`):
- `01_` was rerun for all 63 patients, keeping the original evaluation masks and labels (`--keep-from features_v1`). Masks, labels and f1–f4 are identical to the V3 caches. The V3 caches are kept in `data/interim/features_v3/` (not in git).
- f5: the mean absolute change per patient has a median of 3.23 mm (mean 7.55). It is largest in Patient-002 (139.2 mm), where half the brain had been barrier, then about 16 mm in Patients 008, 022 and 011. A median of 39% of voxels changed by more than 0.01 mm.
- C0T: the mean absolute change per patient has a median of 0.84 mm (mean 2.54). It is largest in Patient-002 (101.4 mm); every other patient is at or under 2.8 mm.
- Matched volume:
  - 15 mm margin: median change 0.0%, range −1.2% (Patient-072) to +3.8% (Patient-002).
  - 20 mm margin: median change 0.0%, range −1.3% to +16.2% (Patient-002).
- Capped share of evaluation voxels: median 3.5%, at most 6.0% (V3: 5.4%, up to 55%). The tissue that is truly unreached is at most 0.17 ml.
- No score has been seen, so none of this was chosen in light of a result.

## V5: C5 trained on an NVIDIA L4 with TF32 convolutions (folds 0–1 retrained there, 2026-11-15)

Date: 2026-11-13
Source: `DECISIONS.md` D6 (g) ("A different GPU can change the last digits of the weights"); user decision on 2026-11-13 ("let's switch to a100, continue without restart"). No A100 connected, and the user chose an L4.

Departure:
- Fold 0 (all 200 epochs) and fold 1 epochs 1–80 trained on a Tesla T4, which has no TF32: full 32-bit precision.
- From fold 1 epoch 81 (resumed from the epoch-80 checkpoint, 2026-11-13 04:23 UTC, commit `43a41a0`), training runs on an NVIDIA L4 (23.7 GB). There PyTorch's default runs cuDNN convolutions in TF32, checked in the pinned environment on that runtime: `cudnn tf32: True | matmul tf32: False`. The code, settings, seeds and folds are unchanged.
- Fold 1's record will name only the L4 (`device_info` is the GPU that finishes a fold); this entry is the record that its first 80 epochs ran on the T4.
- Folds 2–6 are expected on the L4. If a later session gets another GPU, the fold records and the logs show it.

Why:
Compute time. About 18 h of T4 training remained (55 s per epoch, measured); on the L4 it measured 19.4 s per epoch (30 epochs in 583 s, 2026-11-13 04:28–04:38 UTC), about 2.8× the T4, so about 6 h remained. Continuing from the checkpoint avoids retraining fold 0 and fold 1's first 80 epochs. No held-out C5 score has been computed or seen, so the change is not chosen in light of a result.

Direction of effect:
- TF32 rounds convolution inputs to a 10-bit mantissa (full precision: 23 bits), with 32-bit accumulation. Training stays deterministic on a given GPU type, but folds trained on the L4 differ from what a T4 would give by more than last-digit rounding, and cannot be reproduced bit for bit on a T4.
- Fold 0's T4 model is verified bit-identical to an uninterrupted T4 run (CHANGELOG, 2026-11-12/13); no such check exists for the L4 folds.
- Effect on any C5 score: unknown, and none has been seen. To reproduce exactly, rerun on an L4 at `43a41a0` with the same resume point, or rerun all folds on one GPU type.

Update 2026-11-15 (user decision: "i want to retrain folds 0-1"):
- All 7 folds finished on 2026-11-13 (fold 0 on the T4, fold 1 split T4/L4, folds 2–6 on the L4) and `c5_oof/manifest.json` was written. No C5 score had been computed or seen; `02_` had not run.
- Folds 0 and 1 are retrained from scratch on an NVIDIA L4 at the same commit `43a41a0`, with the same settings, seeds and folds, so all 7 folds come from one GPU type and none is split across GPUs.
- The T4-era fold 0 and fold 1 (records, models, the 18 maps) and the first manifest are set aside on Drive in `gbm-rec-c5/c5_oof_T4_folds01/`, not deleted. They are not results and are not scored.
- Why: consistency of the 7 held-out maps, decided before any score. Direction of effect: unknown; the choice cannot favour any candidate, because no score exists.
- Done 2026-11-15/16 (user's log `logs/train_20261115_223435.txt`): fold 1 retrained, 9 maps written (4,005 s); folds 2–6 skipped as done at this commit; a new manifest was written, which the script only does when all 7 fold records share one commit.
- Verified 2026-11-16 (fold records on Drive, read by the user): all 7 folds at `43a41a0`, all `NVIDIA L4`, 9 maps each, 3,949–4,010 s per fold. The T4/L4 split described above no longer applies to any fold that will be scored; it applies only to the set-aside files.

## V6: A second pre-registered hypothesis (H2) added after the LUMIERE tournament

Date: 2026-11-19
Source: plan Step 1.1 ("rules on record before the first candidate is scored") and Step 2.3 (the analysis list); user decisions on 2026-11-19 (`DECISIONS.md` D19)

Departure:
- After the tournament scores were seen (2026-11-16, challenger C1), a "final model" is developed on LUMIERE.
- It is added to the registration as a second hypothesis (H2: final model vs C0), tested once on RHUH-GBM and once on MU-Glioma-Post (D18).
- The plan has no such analysis. The primary, C1 vs C0, the verdict rule and every other locked rule are unchanged.

Why:
The user wants a final model before the fair, tested on data it never touched.

Direction of effect:
- On the primary: none. C1 was named by the locked rule before H2 existed, and H2 sits outside the primary's verdict and BH-FDR family.
- On H2's LUMIERE numbers: optimistic, because the model was shaped after the tournament results were seen. They are development numbers, never test results.
- On H2's RHUH-GBM and MU-Glioma-Post results: unbiased by development, as long as the model is frozen and hashed before the registration and neither cohort is opened before then.
- Multiplicity: H2 adds a comparison, and it is reported as its own pre-registered hypothesis, not as the verdict.

## V7: MU-Glioma-Post eligibility details fixed after the registration was submitted, before any image

Date: 2026-11-21
Source: registration section 8 (MU-Glioma-Post cohort rules); `DECISIONS.md` D18 item 4; user decision 2026-11-21 ("Closest to date")

Departure:
The registered rules leave three details open. They were fixed in code (`gbmc.mu`) on 2026-11-21, after the registration was submitted (2026-11-20, awaiting approval) and before any MU image or label was downloaded:
1. **Recurrence scan.** When several MRIs fall in the window (14 days before to 60 days after progression), the one closest to the progression date is used, the earlier one on a tie. 14 of the 44 eligible patients have several. The "earliest in window" reading would choose differently for 1 patient.
2. **"Glioblastoma"** includes the one "Glioma w/ GBM features" diagnosis. **"IDH-wildtype"** means IDH1 = 0 and IDH2 not mutated, so an unknown IDH2 is allowed. Both were already used in the count of about 44 that the registration quotes.
3. **Scan order** is taken from the scan days, not from the timepoint numbers, which are not always chronological (PatientID_0081).

Why:
The registered text does not say which scan to use when several qualify. 38 of the 44 eligible patients have an MRI on the progression date itself, almost certainly the scan that documented the progression.

Direction of effect:
Unknown, and no MU image, label or score has been seen. The rules use only the clinical spreadsheet, which was read before registering (disclosed), and none of them depends on where recurrence appears. The eligible count is 44, as registered.

## V8: The secondary-facility sensitivity arm cannot be run

Date: 2026-11-21
Source: registration (sensitivity analyses: "without the 11 patients scanned partly at a secondary facility"); RHUH-GBM dataset paper (Cepeda et al. 2023, section 2.3); the TCIA clinical table

Departure:
The paper reports that 11 patients were first scanned at a secondary facility, but it gives no patient IDs. The released clinical table has no such column. So this arm cannot be formed. It is reported as "not run", with this reason (`gbmc.confirm.sensitivity_arms`, `31_`), and never run on the full cohort under its name.

Direction of effect:
None on the primary or H2. One pre-registered sensitivity check is lost. If TCIA or the authors later publish the IDs, the arm can be added, labelled as run after the primary.

## V9: The test cohorts are processed on the partner's computer

Date: 2026-11-21
Source: `DECISIONS.md` D6 item 9 ("this Mac … computes every reportable number"); user decision on 2026-11-21 (the partner "has better computer")

Departure:
The downloads, label transport, screens, cohort locks and the run-once confirmatory runs (`30_`, `31_`, `32_`) run on the partner's computer, not the user's Mac. C5's RHUH-GBM scoring stays on a Colab NVIDIA L4 (V5).

Why:
The partner's computer is faster. Running all test-cohort steps on one machine keeps every RHUH-GBM and MU-Glioma-Post number consistent, and avoids mixing two computers inside one analysis. Deviation V3 found that the same code can give slightly different brain masks on different computers.

Direction of effect:
- None on any result. No test image, label or score had been seen; every rule, threshold and model is fixed in the registration (https://osf.io/2yuqn/) and in code.
- Every model is checked against its registered SHA-256 before use.
- A rerun on another computer could differ in the last decimals of registration-based steps. Each run's manifest records the machine and the environment.
- The run-once markers live in one folder, so only the partner's computer may run `30_`, `31_` and `32_`, and it pushes each marker and result straight after.
- The registration does not name a computer.

## V10: One RHUH-GBM segmentation file renamed to the recorded pattern

Date: 2026-11-24
Source: `DECISIONS.md` D20 item 1 (the file layout, read from TCIA's package listing); plan Step 3.2 (inventory) and Step 3.5 (exclusions); decision by both team members on 2026-11-24, before the inventory ran

Departure:
- TCIA's package ships 719 files that follow D20's pattern and one that does not: `RHUH-GBM_nii_v1/RHUH-0035/2/segmentation.nii.gz` instead of `RHUH-0035_2_segmentations.nii.gz`. Its MD5 (`8b67d0a81c0753f00ccec8cffcc398c8`) matches TCIA's checksum file, so the content is the published segmentation.
- With the shipped name, `gbmc.rhuh.files` does not find it, and the inventory would exclude RHUH-0035 as "recurrence: missing seg".
- The download record (`results/downloads/downloads.json`, 2026-11-24T20:43:38Z) was made first, on the files exactly as shipped: 720 files, 720 checksums OK. Then the one file was renamed to the pattern. Its content is unchanged (MD5 checked after the rename). No code or config changed.

Why:
A file-name inconsistency in the release is not a missing segmentation. Excluding a patient for it would drop data for a reason the plan's exclusion rules do not intend.

Direction of effect:
- None on any rule, threshold or model. Decided before any RHUH-GBM image, label or score was looked at, so it cannot favour a candidate.
- RHUH-0035 is now assessed by the inventory, transport and screens like every other patient, and may still be excluded by them.
- Reproducing from a fresh TCIA download needs the same rename after the download record.

## V11: RHUH-GBM brain mask = voxels brighter than the scan's background

Date: 2026-11-25
Source: plan Steps 3.3–3.5 and 4.x (every RHUH-GBM step that needs the brain); `DECISIONS.md` D20 (midline rule, cavity reading); decision by both team members on 2026-11-25, before any RHUH-GBM model score

Departure:
- The code took the RHUH-GBM brain as `T1ce != 0`, assuming a zero background. RHUH-GBM's images were rescaled after skull-stripping: no voxel is 0, and the background is one constant, scan-specific value (T1ce: −13.2 to −2.7). So every "brain mask" covered the whole image. Found when `22_ --surface` crashed on 2026-11-25 (a mask with no surface).
- Already affected: the midline constant (39 of 40 centroids were the image centre, 119.5 mm), the cavity inspection's z scale, and all 80 transports (whole-image metric masks). Would have been affected: `23_`, the `24_` C5 inputs, and `30_`/`31_` (the scoring region would have included the background).
- Fix: `gbmc.rhuh.brain_mask` = voxels strictly brighter than the image minimum, used everywhere RHUH-GBM's brain was `!= 0` (`run_test_cohorts.py` midline, `20_`, `21_`, `22_`, `confirm.alt_cavity_target`). It refuses when any corner is not the minimum, or when nothing is brighter. No hole filling, no margin.
- The three local commits made with the bug (midline constant, `20_` inventory, cavity rule) are reverted and rerun; the bug-era `data/interim/rhuh/` is set aside, not used. MU-Glioma-Post's code is unchanged (its background is 0).

Evidence (a read-only check of all 600 RHUH-GBM images, no labels compared with any model):
- In every image the background is one constant equal to the image minimum, at all 8 corners, 78–90% of voxels. The voxels above it form one component (≥ 99.96%). T1ce has ≤ 12 enclosed background-valued voxels (1 of 120 scans).
- The gap above the background can be ~3e-7 SD, so no margin is safe. In float32 data a brain voxel equal to the background by chance is implausible, so this rule recovers the release's own skull-strip mask.
- Labelled voxels on the background (outside the T1ce brain): enhancing 16 of 1.6 million over 5 of 120 timepoints (recurrence: RHUH-0012, 0013 and 0029 one each, 0033 twelve); peritumoral 0.07%. They are outside the brain under this rule and so outside every brain-clipped region, as the plan's "clipped to the brain" intends.

Why:
It is the rule the code meant (brain = not background), with the background read from each scan instead of assumed to be 0.

Direction of effect:
- No rule, threshold, candidate or model changes. It restores the intended brain mask before any RHUH-GBM score, so it cannot favour a candidate.
- The midline constant and possibly the cavity rule change when rerun by D20's written rules.
- Seen during the fix, not acted on: RHUH-0028's pre-op T1ce is not on the SRI24 grid (230 × 230 × 138, oblique); its midline centroid is an outlier (3.0 mm), and the median rule absorbs it.

## V2: No usability check with other people (plan Step 5.8 dropped)

Date: 2026-09-29
Source: plan Step 5.8; user decision

Departure:
The plan's five-person usability check is removed. ISEF exempts testing of a student-designed computer application from IRB review only when the student is the only tester; with other testers it needs IRB pre-approval (Form 4). The app is tested only by the student, against the Phase 5 engineering criteria (size budget, offline build, phone test, keyboard navigation, number audit).

Direction of effect:
None on any study result. The app's usability is unmeasured, so no claim about how well others can use it is made. The Phase 5 gate becomes "runs offline on the fair laptop; engineering criteria pass".

## V12: The literature scan runs after the confirmatory results

Date: 2026-12-01
Source: plan Step 0.6 (literature scan, planned for week 1); `docs/literature/search_protocol.md`

Departure:
- The scan was planned for week 1 and runs on 2026-12-01, after every confirmatory result was known.
- Mitigation: the search string, database, Best Match order, eligibility rules, cap and extraction form are committed before the search runs and before any record is read. That commit is kept on a local branch, not on GitHub, because the scan files stay private (user, 2026-12-01). The returned PMID list is saved, and every screened record is logged with its reason.

Direction of effect: the scan cannot change any result, because it feeds only the report's context. Knowing the result could still bias how borderline records are judged. The fixed order and the logged reasons let a reader check every call.
