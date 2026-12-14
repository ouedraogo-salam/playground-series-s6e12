# Experiment Log

One row per experiment. Keep it short; put detailed analysis in `docs/insights.md`.

**CV setup:** <e.g. 5-fold StratifiedKFold, seed 42, grouped by user_id>
**Primary metric:** <metric> (higher / lower is better)

## Log

| ID | Date | Notebook (Kaggle version) | Model | Change vs. previous | CV | LB public | Verdict | Notes |
|----|------|---------------------------|-------|---------------------|----|-----------|---------|-------|
| exp001 | YYYY-MM-DD | `02_baseline` (v1) | LightGBM | Baseline, raw features | 0.000 | 0.000 | Baseline | Default params, seed 42 |
| exp002 | YYYY-MM-DD | `03_features` (v2) | LightGBM | + target encoding on <col> | 0.000 | 0.000 | Keep / Drop | |

**Verdict values:** `Baseline`, `Keep`, `Drop`, `Revisit`

## Ideas Backlog

- [ ] <idea to try>
- [ ] <idea to try>
- [x] <idea already tested, see expXXX>

## CV / LB Consistency

| Date | Observation |
|------|-------------|
| YYYY-MM-DD | <e.g. CV and LB moved together on exp001-exp005; exp006 improved CV but hurt LB> |
