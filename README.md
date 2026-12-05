# NSL-KDD Intrusion Detection: The 99% Accuracy Illusion, Tested Honestly

Network intrusion detection on NSL-KDD, evaluated the honest way: train on KDDTrain+, test on KDDTest+ — the test file holds 17 attack types the training file never contains.

## Results

| Model | Test accuracy | Precision (attack) | Recall (attack) | F1 | ROC-AUC | CV accuracy (2-fold, train only) |
|---|---|---|---|---|---|---|
| HistGradientBoosting | 0.8003 | 0.9688 | 0.6708 | 0.7928 | 0.9630 | 0.9990 |
| XGBoost | 0.7932 | 0.9684 | 0.6582 | 0.7837 | 0.9637 | 0.9986 |
| Random Forest | 0.7784 | 0.9698 | 0.6304 | 0.7641 | 0.9558 | 0.9985 |
| Logistic Regression | 0.7539 | 0.9175 | 0.6238 | 0.7426 | 0.7914 | 0.9725 |

- Cross-validation on the training file scores **0.9985–0.9990**; the same models score **0.7539–0.8003** on the official test file. The gap is the finding.

Numbers above are the published Kaggle Version 2 run (5 December 2026); the local verification run scored HistGradientBoosting 0.7973 and Logistic Regression 0.7543 on the same code and data. Where the two runs differ, this README uses the published run's numbers.
- Per-group attack recall (best model): DoS 0.9990, probe 0.9991, novel attacks 0.3765, remote-to-local 0.0859, user-to-root 0.1622.
- The test file contains **17 attack types absent from training**; the test attack share is 0.5692 against 0.4654 in training.
- Final live demo in the notebook: **3/3 CORRECT** on the first three KDDTest+ connections.

## Data

NSL-KDD, the de-duplicated version of the KDD Cup 1999 intrusion data (simulated 1998–1999 traffic): `KDDTrain+.txt` (125,973 connections) and `KDDTest+.txt` (22,544 connections), 41 features plus label and difficulty score. The two files are not shipped in the repository — place them beside the notebook before running. The `difficulty` column is dropped before modelling (a per-record score, not a feature). Missing values 0 and exact duplicates 0 in both files.

![Attack groups in train and test](figures/attack-groups.png)

![Confusion matrix on KDDTest+, XGBoost](figures/confusion-matrix-kddtest.png)

![ROC curves on KDDTest+](figures/roc-curves-kddtest.png)

![Random Forest feature importance, top 15](figures/feature-importance.png)

![Learning curve, XGBoost, 10% validation slice of KDDTrain+](figures/learning-curve.png)

## Files

- `25-nsl-kdd-99-illusion-github.ipynb` — the full analysis, 30 code cells, executed with stored outputs (0 errors).
- `REPORT.md` — the complete report: gap, innovation, methodology, dataset, results, validation, prediction demo, future plan, references, and rerun notes.
- `figures/` — the notebook's plot outputs: attack-groups.png, confusion-matrix-kddtest.png, correlation-heatmap.png, feature-importance.png, learning-curve.png, roc-curves-kddtest.png, src-bytes-count-by-target.png.

## Rerunning

Python 3.12 with NumPy, pandas, Matplotlib, Seaborn, scikit-learn and XGBoost. Place `KDDTrain+.txt` and `KDDTest+.txt` in the same folder as the notebook and run it top to bottom — it regenerates `results_summary.csv`. All random seeds are fixed (`random_state=42`); a local rerun reproduces the local verification run's numbers (HistGradientBoosting 0.7973), which differ slightly from the published Kaggle run's numbers above — see `REPORT.md` Section 12. No random split is used: KDDTrain+ is the training set and KDDTest+ is the test set, as distributed.
