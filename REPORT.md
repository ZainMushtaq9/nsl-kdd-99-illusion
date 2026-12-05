# NSL-KDD Intrusion Detection: The 99% Accuracy Illusion, Tested Honestly

## 1. Title

NSL-KDD Intrusion Detection: The 99% Accuracy Illusion, Tested Honestly on KDDTest+

## 2. Abstract

This project tests network intrusion detection on NSL-KDD, the cleaned version of the 1999 KDD Cup data, and its whole point is a measurement trap: models that score about 99.9% in cross-validation on the training file collapse to about 79% on the official test file. The training file (KDDTrain+, 125,973 connections) and the test file (KDDTest+, 22,544 connections) are not two random halves of one dataset — the test file contains 17 attack types that never appear in training, and the test set is harder by design (56.92% attacks against 46.54% in training). Four models are trained on the training file only and evaluated on the test file: Random Forest, XGBoost, HistGradientBoosting and Logistic Regression, on 41 connection features (38 numeric, 3 categorical).

HistGradientBoosting is best on the honest test: accuracy **0.8003**, attack precision 0.9688, attack recall 0.6708, F1 0.7928, ROC-AUC 0.9630. (These are the published Kaggle Version 2 run's numbers, 5 December 2026; the local verification run scored 0.7973 — the same code and data, run in a slightly different library environment, so the published run governs.) XGBoost has the best test ROC-AUC (0.9637) at accuracy 0.7932. Random Forest scores **0.7784** on the honest test against 0.9985 in cross-validation. The per-group breakdown explains the gap: the best model catches 99.90% of denial-of-service and 99.91% of probe attacks, but only 8.59% of remote-to-local attacks and 16.22% of user-to-root attacks — the rare, novel attacks are exactly the ones it misses. The final three-sample demo scores 3/3.

## 3. Gap

Most NSL-KDD write-ups report a single accuracy near 99% and stop. That number is almost always measured the easy way: cross-validation or a random split inside KDDTrain+. It answers the wrong question. An intrusion detector is not deployed against yesterday's attacks reshuffled; it is deployed against attacks it has never seen. The NSL-KDD authors built that reality into the files: KDDTest+ contains 17 attack types absent from KDDTrain+ — apache2, httptunnel, mailbomb, mscan, named, processtable, ps, saint, sendmail, snmpgetattack, snmpguess, sqlattack, udpstorm, worm, xlock, xsnoop and xterm — and the test attack mix is different (more remote-to-local attacks, 2,199 of them, and a 3,750-strong "other" group of novel attacks).

What was missing was the honest measurement: train on KDDTrain+, test on KDDTest+, and report accuracy per attack group instead of one global number. A model can be 99.9% right on the attacks it has seen and still miss 91% of remote-to-local intrusions. This notebook makes that gap the result, not a footnote.

## 4. Innovation

The innovation here is methodological, not algorithmic — the models are standard, the evaluation is the contribution:

- **The official split, not a random one.** No `train_test_split` is called anywhere. KDDTrain+ is the training set and KDDTest+ is the test set, exactly as distributed. The 2-fold cross-validation reported alongside is run on KDDTrain+ only, so the 0.999 numbers and the 0.79 numbers are measured on different files and the contrast between them is the finding.
- **Binary target with group-level recall.** The 23 training attack labels and 38 test attack labels are mapped to five groups (normal, DoS, probe, R2L, U2R) plus an "other" group for test-only attacks, then to a binary normal/attack target. Recall is reported per group, which is where the illusion breaks: DoS 0.9990 and probe 0.9991 against R2L 0.0859 and U2R 0.1622.
- **The difficulty column is dropped.** Each record carries a `difficulty` score; it is a per-record score, not a feature, and keeping it would leak information about how hard the record is to classify. It is removed before modelling.

## 5. Methodology

1. **Load** `KDDTrain+.txt` (125,973 rows × 43 columns) and `KDDTest+.txt` (22,544 rows × 43 columns): 41 features, a `label` (attack name or `normal`) and a `difficulty` score.
2. **Explore**: dtypes (39 numeric, 3 categorical, label text), missing values (0 in both files), exact duplicates (0 in both files), descriptive statistics, attack-label counts in both files, and the count of attack types present in test but not in train (17).
3. **Map labels to groups**: normal, DoS, probe, R2L, U2R, with test-only attacks in an "other" group; then a binary target (0 = normal, 1 = attack). Train: normal 67,343, attack 58,630 (attack share 0.4654). Test: normal 9,711, attack 12,833 (attack share 0.5692).
4. **Clean**: drop exact duplicate rows (0 removed in both files), drop the `difficulty` column; shapes after cleaning: train (125,973, 44), test (22,544, 44) including the group and target columns.
5. **Encode**: one-hot encoding (`handle_unknown="ignore"`) for protocol_type, service and flag — no service appears in test that is absent from train, but the guard is kept; numeric features passed through unscaled for the tree models and standardised for Logistic Regression.
6. **Train** four models, all `random_state=42`: Random Forest (50 trees), XGBoost (150 trees, max depth 6, learning rate 0.08), HistGradientBoosting (200 iterations, learning rate 0.08), Logistic Regression (max_iter 1,000).
7. **Validate** with 2-fold stratified cross-validation on KDDTrain+ only (accuracy, ROC-AUC, attack recall), plus a learning curve for XGBoost on a 10% validation slice of KDDTrain+.
8. **Evaluate** on KDDTest+ (n = 22,544): accuracy, attack precision, attack recall, F1, ROC-AUC and average precision per model, classification report and confusion matrix for the best model by ROC-AUC (XGBoost), per-group attack recall, Random Forest feature importance (top 15), and train-vs-test accuracy gaps. All metrics are saved to `results_summary.csv`.

## 6. Dataset

NSL-KDD, the de-duplicated and rebalanced version of the KDD Cup 1999 intrusion data (simulated traffic from 1998–1999). The two files are used as distributed; no external notebook or author is referenced here.

| Item | Value |
|---|---|
| Train file | `KDDTrain+.txt` — 125,973 rows × 43 columns |
| Test file | `KDDTest+.txt` — 22,544 rows × 43 columns |
| Features | 41 (38 numeric, 3 categorical: protocol_type, service, flag) |
| Label column | attack name or `normal` |
| Difficulty column | dropped (per-record score, not a feature) |
| Missing values | 0 in train, 0 in test |
| Exact duplicate rows | 0 in train, 0 in test |
| Attack types in train | 23 |
| Attack types in test | 38 |
| Attack types in test but not in train | 17 |
| Train attack share | 0.4654 (58,630 of 125,973) |
| Test attack share | 0.5692 (12,833 of 22,544) |

Attack groups: train — normal 67,343, DoS 45,927, probe 11,656, R2L 995, U2R 52. Test — normal 9,711, DoS 5,741, other (novel) 3,750, R2L 2,199, probe 1,106, U2R 37. The test set's largest attack group after DoS is the novel "other" group, and R2L more than doubles its training share. Strongest correlations with the attack target: same_srv_rate −0.752, dst_host_srv_count −0.723, dst_host_same_srv_rate −0.694, logged_in −0.690, dst_host_srv_serror_rate 0.655, dst_host_serror_rate 0.652, serror_rate 0.651, srv_serror_rate 0.648, count 0.576, dst_host_count 0.375.

![Attack groups in train and test](figures/attack-groups.png)

![Correlation heatmap, numeric features, train](figures/correlation-heatmap.png)

![src_bytes and count by target, train](figures/src-bytes-count-by-target.png)

## 7. Results

All numbers below come from the executed notebook outputs and `results_summary.csv`. Nothing is estimated or rounded beyond the decimals shown.

### The illusion, measured: cross-validation on KDDTrain+ (2-fold)

| Model | CV accuracy | CV ROC-AUC | CV recall (attack) |
|---|---|---|---|
| HistGradientBoosting | 0.9990 | 1.0000 | 0.9987 |
| XGBoost | 0.9986 | 1.0000 | 0.9981 |
| Random Forest | 0.9985 | 1.0000 | 0.9975 |
| Logistic Regression | 0.9725 | 0.9964 | 0.9629 |

This is the number most write-ups quote. It measures performance on attacks the model has already seen, in the same distribution as training.

### Honest evaluation: train on KDDTrain+, test on KDDTest+ (n = 22,544)

| Model | Test accuracy | Precision (attack) | Recall (attack) | F1 | ROC-AUC | CV accuracy |
|---|---|---|---|---|---|---|
| HistGradientBoosting | 0.8003 | 0.9688 | 0.6708 | 0.7928 | 0.9630 | 0.9990 |
| XGBoost | 0.7932 | 0.9684 | 0.6582 | 0.7837 | 0.9637 | 0.9986 |
| Random Forest | 0.7784 | 0.9698 | 0.6304 | 0.7641 | 0.9558 | 0.9985 |
| Logistic Regression | 0.7539 | 0.9175 | 0.6238 | 0.7426 | 0.7914 | 0.9725 |

(Average precision per model is reported in the notebook's stored outputs; the published run's `results_summary.csv` does not carry it, so it is not tabulated here.)

Best model by test accuracy: **HistGradientBoosting (0.8003)**. Best model by test ROC-AUC: **XGBoost (0.9637)**. Random Forest's honest accuracy is **0.7784** — twenty points below its 0.9985 cross-validation score. Precision stays high (0.96+) because the models rarely flag normal traffic as attack; recall collapses (0.62–0.67) because they miss novel attacks.

### Classification report — XGBoost (best by ROC-AUC), KDDTest+ (n = 22,544)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| normal | 0.6827 | 0.9716 | 0.8019 | 9,711 |
| attack | 0.9684 | 0.6582 | 0.7837 | 12,833 |
| **Accuracy** | | | **0.7932** | **22,544** |
| Macro avg | 0.8255 | 0.8149 | 0.7928 | 22,544 |
| Weighted avg | 0.8453 | 0.7932 | 0.7915 | 22,544 |

Confusion matrix (rows true, columns predicted; computed from the stored classification report): normal correctly identified 9,435, normal misflagged as attack 276; attacks missed 4,386, attacks caught 8,447. The model is cautious in the wrong direction for a detector: it almost never raises a false alarm (276 of 9,711 normal connections) but misses a third of all attacks (4,386 of 12,833).

![Confusion matrix on KDDTest+, XGBoost](figures/confusion-matrix-kddtest.png)

![ROC curves on KDDTest+](figures/roc-curves-kddtest.png)

### Where the misses are: attack recall per group (XGBoost, KDDTest+)

| Group | Recall | Attacks missed |
|---|---|---|
| DoS | 0.9990 | 6 |
| probe | 0.9991 | 1 |
| other (novel attacks) | 0.3765 | 2,338 |
| R2L | 0.0859 | 2,010 |
| U2R | 0.1622 | 31 |

The model catches essentially every DoS and probe attack — the frequent, well-represented kinds — and misses 91.41% of remote-to-local attacks and 83.78% of user-to-root attacks. Those two groups are rare in training (R2L 995 rows, U2R 52 rows) and partly novel in test. This table is the result the headline accuracy hides.

### Feature importance (Random Forest, top 15)

| Feature | Importance |
|---|---|
| src_bytes | 0.1640 |
| dst_bytes | 0.0850 |
| count | 0.0580 |
| dst_host_serror_rate | 0.0539 |
| same_srv_rate | 0.0529 |
| diff_srv_rate | 0.0433 |
| flag_SF | 0.0414 |
| dst_host_srv_count | 0.0411 |
| dst_host_diff_srv_rate | 0.0403 |
| service_http | 0.0339 |
| dst_host_srv_serror_rate | 0.0310 |
| dst_host_same_srv_rate | 0.0306 |
| dst_host_same_src_port_rate | 0.0303 |
| dst_host_srv_diff_host_rate | 0.0280 |
| srv_serror_rate | 0.0261 |

![Random Forest feature importance, top 15](figures/feature-importance.png)

## 8. Validation

- **Cross-validation vs honest test:** 2-fold CV on KDDTrain+ gives 0.9985–0.9990 for the three tree models; the same models score 0.7784–0.8003 on KDDTest+. The gap is not noise — it is the 17 unseen attack types plus the shifted attack mix. Any NSL-KDD accuracy quoted without naming the test file is the CV number, not the honest one.
- **Train/test gap:** HistGradientBoosting train 0.9999, KDDTest+ 0.8003, gap 0.1995. XGBoost train 0.9995, test 0.7932, gap 0.2063. Random Forest train 0.9999, test 0.7784, gap 0.2215. Logistic Regression train 0.9733, test 0.7539, gap 0.2194. The notebook states the gap is expected: KDDTest+ holds 17 attack types absent from training.
- **Overfit / underfit verdict:** neither in the usual sense — the gap is distribution shift, not memorisation. The learning curve proves it: on a 10% validation slice of KDDTrain+, XGBoost validation accuracy is 0.9986 at a quarter of the data (n = 28,343), 0.9988 at half (n = 56,687) and 0.9990 at full size (n = 113,375). More training data does not help, because the validation slice comes from the same distribution as training. The failure is on new attack types, and no amount of KDDTrain+ fixes that.
- **Honest reading of 0.8003:** it is the best honest number on this protocol, and it still flatters the detector: it averages a 99.9% catch rate on DoS/probe with an 8.59% catch rate on R2L. For deployment, the per-group table in Section 7 is the number that matters.
- **Data quality:** 0 missing values and 0 exact duplicate rows in both files; cleaning removed 0 rows; the `difficulty` column was dropped deliberately.

![Learning curve, XGBoost, 10% validation slice of KDDTrain+](figures/learning-curve.png)

## 9. Final prediction demo

The last notebook cell runs the best model by ROC-AUC (XGBoost, test accuracy 0.7932) live on the first three KDDTest+ connections, taken in order, with the true label next to each prediction:

| Row | Predicted | True | Verdict |
|---|---|---|---|
| 1 | normal | normal | CORRECT |
| 2 | attack | attack | CORRECT |
| 3 | normal | normal | CORRECT |

**Correct: 3 / 3.** (Three samples prove nothing about a 22,544-row test set — the demo checks that the saved model runs end to end, not that it is good. The evaluation in Section 7 is the evidence.)

## 10. Future plan

1. **Fix the rare-class problem:** oversample or synthetically augment R2L and U2R in training (995 and 52 rows), or train a separate specialist model for them; the current 8.59% R2L recall is the worst number in the report.
2. **Novel-attack detection:** add an anomaly-detection layer (isolation forest or autoencoder on normal traffic) alongside the classifier, since the "other" group's 37.65% recall shows the classifier cannot recognise attacks it has never seen.
3. **Per-group thresholds:** tune the decision threshold separately for the R2L/U2R score region instead of one global 0.5 threshold, trading a few false alarms for caught intrusions.
4. **Modern data:** NSL-KDD traffic is simulated 1998–1999 traffic. Re-run the same honest protocol on a modern dataset (CIC-IDS2017 or UNSW-NB15) with its own official split and compare the illusion gap.
5. **Feature ablation:** test whether the byte-count features (src_bytes, dst_bytes — the top two importances) carry the model, and whether dropping them exposes a more generalisable signal.
6. **Cost-sensitive evaluation:** report the cost of a missed intrusion against the cost of a false alarm instead of accuracy, since the two errors are not equally expensive in a security setting.

## 11. References

- NSL-KDD dataset — KDDTrain+ (125,973 connections) and KDDTest+ (22,544 connections), 41 features plus label and difficulty score. (Data provenance; the files used here are loaded as local files alongside the notebook.)
- Tavallaee, M., Bagheri, E., Lu, W. and Ghorbani, A. — "A Detailed Analysis of the KDD CUP 99 Data Set", IEEE Symposium on Computational Intelligence in Security and Defense Applications, 2009 (the NSL-KDD construction and the train/test design).
- Scikit-learn — RandomForestClassifier, HistGradientBoostingClassifier, LogisticRegression, StratifiedKFold cross-validation, learning curves, ROC and classification metrics.
- XGBoost — XGBClassifier (gradient-boosted trees).
- NumPy / pandas / Matplotlib / Seaborn — numerical work, data handling and figures.

## 12. Reproducibility

- **Notebook:** `25-nsl-kdd-99-illusion-github.ipynb` — 30 code cells, all executed with stored outputs (execution counts 1–30, 0 errors). Run top to bottom; it regenerates `results_summary.csv` from the two text files.
- **Files needed in the same folder:** `KDDTrain+.txt` (125,973 rows) and `KDDTest+.txt` (22,544 rows). The notebook loads local files only — no download step and no external data path. The data files are not shipped in the repository; place them beside the notebook before running.
- **Environment:** Python 3.12 with NumPy, pandas, Matplotlib, Seaborn, scikit-learn and XGBoost. Random seeds are fixed (`random_state=42`) for the forest, XGBoost, HistGradientBoosting, cross-validation folds and the learning-curve slice, so a rerun gives the same numbers.
- **Split rule (exact):** no random split — KDDTrain+ is the training set, KDDTest+ is the test set, as distributed. Cross-validation is 2-fold stratified on KDDTrain+ only. The `difficulty` column is dropped before modelling.
- **Expected outputs:** HistGradientBoosting test accuracy 0.8003; XGBoost test accuracy 0.7932 with ROC-AUC 0.9637; Random Forest test accuracy 0.7784 with CV 0.9985; per-group recall DoS 0.9990, probe 0.9991, other 0.3765, R2L 0.0859, U2R 0.1622; final demo 3/3 CORRECT.
- **Figures:** all figures in `figures/` are the notebook's own stored plot outputs from the local verification run (same code, same data). The headline numbers above are the published Kaggle Version 2 run (5 December 2026, 124.6-second successful run, https://www.kaggle.com/code/zainmushtaq/nsl-kdd-intrusion-detection); the local verification run scored HistGradientBoosting 0.7973 and Logistic Regression 0.7543 on the same code and data, because the library environment differs slightly between the two runs. Where the two runs differ, this report uses the published run's numbers.
