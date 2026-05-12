# BWF World Ranking Prediction System (Landing)

This repository is the portfolio landing page for the badminton ranking prediction project family.

## Primary Engineering Repository

All core implementation for AI training, API, MLOps, Docker, CI, and testing is maintained here:

- [WooCSSIN/bwf-ranking-prediction](https://github.com/WooCSSIN/bwf-ranking-prediction)

## Companion Repositories

- [WooCSSIN/HYBRID-BADMINTON-RANKING-SERIES-PREDICTION-MODEL](https://github.com/WooCSSIN/HYBRID-BADMINTON-RANKING-SERIES-PREDICTION-MODEL): Vietnamese report + Power BI artifacts.
- [WooCSSIN/Badminton-Rankings](https://github.com/WooCSSIN/Badminton-Rankings): this landing summary.

## What Reviewers Should Check First

1. Main README in `bwf-ranking-prediction`
2. `scripts/train.py` and `src/models/trainer.py`
3. FastAPI app in `api/`
4. CI pipeline in `.github/workflows/ci-cd.yml`

## Project Scope

- Predict BWF ranking points by draw/region.
- Generate Top-N ranking projections.
- Serve model outputs through REST API.
- Provide reproducible baseline metrics and demo data.