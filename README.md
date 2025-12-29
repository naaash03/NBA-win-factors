# NBA Win Factors (CUS 610 Final Project)

This project analyzes **what separates NBA wins vs losses** using a complete data-mining workflow:
- Preprocessing + feature engineering (home vs away stat differences)
- Classification (Decision Tree, Naive Bayes, Random Forest + cross-validation)
- Association rules (Apriori) to surface stat patterns linked to wins

The goal is mainly **explanation/insight** using game-level stats (not true pre-game prediction).

## Dataset
NBA Games dataset (Kaggle): https://www.kaggle.com/datasets/nathanlauga/nba-games

## Results (where to look)
- Cross-validation summary: `outputs/03_model_cv_summary.csv`
- Confusion matrices / metrics: `outputs/04_confusion_matrices.txt`
- Apriori rules for home wins: `outputs/05_apriori_rules_homewin.csv`
- Visuals:
  - `outputs/01_pts_diff_hist.png`
  - `outputs/02_winrate_by_ptsbin.png`

> Note: Accuracy can be very high because the dataset includes **post-game stats** (so the models are separating wins/losses using what happened in the game).

## Repo contents
- `nash_nba_cus610_project.ipynb` — main notebook (end-to-end workflow)
- `paper/` — final paper PDF
- `outputs/` — saved plots + results
- `data/` — dataset used by the notebook (`games.csv`)

## How to run
Install requirements:

```bash
pip install -r requirements.txt

Then open and run the notebook:

nash_nba_cus610_project.ipynb

Paper

paper/CUS610_Project_Paper.pdf

Future improvements

Build a true pre-game prediction version (rolling averages, rest days, travel, injuries)

Add ROC/AUC + calibration and test using a season-based split (train past seasons → test future seasons)

Experiment with different binning strategies + thresholds for rule mining