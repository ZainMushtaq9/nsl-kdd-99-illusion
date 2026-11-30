# NSL-KDD: The 99% Accuracy Illusion — Debunked by Honest Evaluation
An ML notebook, with a full 30-cell EDA,
7 models, and — the point of the whole repo — an honest evaluation that shows
why the famous 99% NSL-KDD accuracy is an illusion.
**0.9988** when tested on a split of the training data (the easy exam other
projects use) and **0.7775** on the official `KDDTest+`, which contains 17
attack types the model has never seen. On the unseen-attack rows alone it
scores **0.2997**. The honest headline is 0.8090, not 99%.
Training and results are identical to the checked baseline (same data files,
same preprocessing, same 7 models). Only the variable names were renamed
consistently throughout the notebook, and 10 extra EDA cells (EDA 21–30) were
added. No new models were added and nothing in the training pipeline was
changed. One real bug was fixed: the summary cell read a variable the
easy-mode cell had deleted (`y_test_easy`), which crashed the last cell — the
count is now captured before the delete, and no number changed.
- **Dataset:** NSL-KDD — train `KDDTrain+` 125,973 rows, test `KDDTest+` 22,544 rows, target `is_intrusion` (0 = normal, 1 = attack); 17 attack types in test never appear in train
- **Notebook:** `nsl-kdd-99-illusion.ipynb` (57 code cells, 0 markdown cells, executed, no errors)
- **Full report:** `REPORT.md`
## Results — the illusion vs the honest evaluation
Naive (easy) evaluation — Random Forest on a 70/30 split of the training data:
| Evaluation | Accuracy | n |
|---|---|---|
| Naive: RF, internal train split | **0.9988** | 37,792 |
| Honest: RF, KDDTest+ | 0.7775 | 22,544 |
| Honest: RF, unseen-attack rows only | 0.2997 | 3,750 |
Honest evaluation — train on `KDDTrain+`, test on `KDDTest+` (n=22,544):
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.7552 | 0.9174 | 0.6264 | 0.7444 | 0.8079 |
| Naive Bayes | 0.5123 | 0.9679 | 0.1481 | 0.2569 | 0.7940 |
| Decision Tree | **0.8090** | 0.9653 | 0.6892 | 0.8042 | 0.8283 |
| Random Forest | 0.7775 | 0.9689 | 0.6293 | 0.7630 | 0.9536 |
| AdaBoost | 0.7860 | 0.9649 | 0.6476 | 0.7751 | 0.9430 |
| Gradient Boosting | 0.7891 | 0.9703 | 0.6493 | 0.7780 | 0.9509 |
| XGBoost | 0.8021 | 0.9690 | 0.6740 | 0.7950 | 0.9619 |
80.90%) and Naive Bayes 0.5123 (source: ~51.2%).
Honest breakdown — accuracy by test group:
| Model | All (n=22,544) | Unseen attacks (n=3,750) | Seen attacks (n=9,083) | Normal (n=9,711) |
|---|---|---|---|---|
| Logistic Regression | 0.7552 | 0.4163 | 0.7131 | 0.9254 |
| Naive Bayes | 0.5123 | 0.1139 | 0.1623 | 0.9935 |
| Decision Tree | **0.8090** | 0.4293 | 0.7965 | 0.9673 |
| Random Forest | 0.7775 | 0.2997 | 0.7654 | 0.9733 |
| AdaBoost | 0.7860 | 0.4187 | 0.7422 | 0.9689 |
| Gradient Boosting | 0.7891 | 0.3197 | 0.7854 | 0.9737 |
| XGBoost | 0.8021 | **0.4341** | 0.7730 | 0.9715 |
Every model is good on normal traffic and decent on seen attacks, but all
collapse on unseen (zero-day) attacks. The Decision Tree catches **none** of
the unseen snmpguess (n=331), snmpgetattack (n=178) or mailbomb (n=293)
attacks. Strongest honest signal: connection *rates* (same_srv_rate,
serror_rate), not raw byte counts — though the winning tree still leans 74%
on `src_bytes` alone.
## The illusion, in one picture
![Naive vs honest evaluation](outputs/figures/naive_vs_honest.png)
![Honest evaluation by test group](outputs/figures/honest_breakdown.png)
![Decision Tree recall per unseen attack type](outputs/figures/unseen_recall_by_type.png)
![ROC curves on KDDTest+](outputs/figures/roc_curves.png)
![Confusion matrices on KDDTest+](outputs/figures/confusion_matrices.png)
## What's inside
- `nsl-kdd-99-illusion.ipynb` — clean notebook: 57 code cells only (0 markdown cells), 30 EDA code cells (EDA 1–EDA 30),
preprocessing, 7-model arena on the honest split, easy-mode proof, honest breakdown by test group, unseen-attack recall per type
- `data/KDDTrain+.txt`, `data/KDDTest+.txt` — NSL-KDD train/test files
- `outputs/figures/` — 24 PNG charts
- `outputs/tables/` — 22 CSV tables (model comparison, honest breakdown, naive vs honest, unseen recall, …)
- `outputs/bouncer_model.pkl` — the winning Decision Tree, fitted; `outputs/model_columns.pkl` — its 115 feature columns
## How to run
```bash
cd 25-nsl-kdd-99-illusion
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
nsl-kdd-99-illusion.ipynb \
--output nsl-kdd-99-illusion.ipynb \
--ExecutePreprocessor.timeout=3600
```
Runs in about 25–30 minutes and regenerates `outputs/figures/` and `outputs/tables/`.
The per-cell timeout must be 3600 s — 900 s is not enough for the 7-model arena
cell (Gradient Boosting alone takes ~460–660 s).
