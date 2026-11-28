# Where Does Glioblastoma Come Back? Can MRI-based models beat distance?

> **Status (2026-11-28): the pre-registered tests are done** (registration https://osf.io/2yuqn/).
> - **Primary, RHUH-GBM (26 evaluable patients):** the challenger C1 vs distance is −0.0032 PR-AUC (95% BCa CI −0.0219 to +0.0126). Outcome: bounded null. The champion, by the verdict rule, is C0 (distance). At the 15 mm guideline margin's volume, C1 captures 75.7% of recurrence outside the target, against 75.0% for distance.
> - **H2, the final model E1 (distance + gradient boosting):** bounded null on RHUH-GBM. On MU-Glioma-Post (31 evaluable) it adds +0.0096 PR-AUC (95% CI +0.0042 to +0.0169) over distance.
> - Details: `results/confirm/`, `results/mu_confirm/`, `PROJECT_STATUS.md`.
>
> *Research visualization of a pre-registered method comparison on public data. Not a treatment prediction.*

## Description
The 2023 ESTRO-EANO radiotherapy guideline for glioblastoma recommends a uniform 15 mm margin around the tumour, trimmed only at anatomical barriers. It also says FLAIR abnormality "may represent non-enhancing tumour and should be considered for inclusion". This project asks whether any of eight models, ranging from a one-line rule to a 3D convolutional network, predicts where glioblastoma recurs better than distance from the tumour. The models are chosen in a pre-registered tournament on LUMIERE (63 patients). The winner is then tested once against distance on RHUH-GBM (40 patients no model has seen).

## Purpose / Motivation
If recurrence follows the baseline FLAIR abnormality, a margin shaped by that abnormality would cover more recurrence at the same treated volume. If it does not, the uniform margin rests on better evidence. The project builds on two finished, frozen studies, gbm-4d and gbm-wm (plan §2). In gbm-4d, distance from the target was the model to beat.

## Key Components (planned; none built yet)
- **Unit of prediction:** every 1 mm voxel of brain outside the treatment target gets a recurrence score.
- **Primary metric:** per-patient PR-AUC, averaged across patients. **Headline metric:** coverage at matched volume, meaning the share of recurrence caught when a model treats exactly the volume of that patient's own 15 mm guideline margin.
- **Eight candidates**, from simplest to most complex: C0 distance, C0T trimmed distance, C4 FLAIR edge, C1 logistic regression, C3 logistic regression plus anatomy, C2 LightGBM, C5 3D CNN (only if its hardware gate passes), C6 rank-average ensemble.
- **Champion rule:** the challenger becomes champion only if its ΔPR-AUC over C0 on RHUH-GBM has a 95% BCa CI lower bound above 0.
- **3D/4D explainer app:** a static website (Vite + TypeScript, three.js, NiiVue) with offline and phone builds.
- **Fair deliverables:** poster, a TRIPOD+AI report, 30 s / 3 min / 10 min pitches, and a booth kit.

## Project Structure
```text
gbm-rec/
├── README.md            this file
├── PROJECT_STATUS.md    current phase, gates, blockers
├── HANDOFF.md           session-to-session continuity
├── DECISIONS.md         decision register (D-numbers)
├── CHANGELOG.md
├── config.yaml          every study constant; undecided ones are null and raise when read
├── pyproject.toml       package gbmc
├── requirements.lock    exact package versions
├── src/gbmc/            library: features, candidates, C5, scoring, stats, RHUH-GBM, export
├── scripts/             numbered stages 00_ ... 51_ (see docs/protocol.md)
├── tests/               pytest suite
├── results/<stage>/     JSON results, each with run.manifest.json
├── app/                 the explainer app (Phase 5)
└── docs/
    ├── plan/final_plan.md   the plan
    ├── protocol.md          operational details, filled in per phase
    ├── deviations.md        V-numbered departures from the plan
    ├── preregistration.md   OSF record (Phase 2, draft)
    ├── C5_GPU.md            how C5 is trained on a GPU / Colab
    ├── future_cohorts.md    MU-Glioma-Post exploration (D18)
    └── team_plan.md         who does what next (user / partner)
```

## Installation / Setup
See [docs/SETUP.md](docs/SETUP.md).

## Dependencies
`requirements.lock` holds exact versions, including scikit-image 0.26.0 and trimesh 5.1.0 (plan Step 0.3) and their dependencies (ImageIO, lazy-loader, networkx, tifffile). PyTorch will be added only if the CNN gate passes (Step 0.4).

## How to Run / Example Usage / Inputs & Outputs
TODO: no analysis scripts yet.

## Testing
```bash
.venv/Scripts/python -m pytest
.venv/Scripts/python -m ruff check src tests
```
The tests check the following:
- seeds are stable across processes and pinned to fixed values
- null constants raise when read
- ITK is pinned to one thread
- manifests record git state
- `require_clean_tree` refuses a dirty tree
- the installed packages match the lockfile
- data and images are git-ignored
- the RHUH-GBM path stays unset before pre-registration

## Data
| Cohort | Role | Licence | Status |
|---|---|---|---|
| LUMIERE, 63 locked patients (via gbm-4d) | Development only (deviation V1) | CC0 | Not yet wired in |
| RHUH-GBM, 40 patients, open NIfTI + clinical CSV only | Confirmatory, analysed **once** | CC BY 4.0 | Not downloaded; download only after the OSF pre-registration |

## Limitations (known in advance, plan §10 and §12)
The registration gate cannot be fully discharged. The cohort is small, with an expected evaluable n of about 20–40. Labels and preprocessing shift between the two cohorts. A likely outcome is that distance holds; the plan treats that as a complete result.

## Reproducibility
The rules carry over from gbm-4d and gbm-wm (plan §13):
- BLAKE2b `stable_seed`
- a run manifest for every result
- `require_clean_tree()` before any reportable number is written
- null constants that raise when read
- D- and V-numbered registers
- a one-shot confirmatory run guarded by an irreversible marker
- a model hash check before scoring
- a number-audit script
- no data in git

## Current Status
Phase 0 (setup and paperwork). See `PROJECT_STATUS.md`.
