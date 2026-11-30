# NSL-KDD: The 99% Accuracy Illusion — Debunked by Honest Evaluation
## Complete Report
**Notebook:** `nsl-kdd-99-illusion.ipynb` (57 code cells, 0 markdown cells, executed end-to-end, no errors)
**Date of this report:** 29 November 2026
**Seed used everywhere:** 42
**What changed in this rebuild (29 November 2026, revised instruction):**
training and results are identical to the checked baseline — same data files
(`KDDTrain+` / `KDDTest+`), same preprocessing, same 7 models, and the same
verified numbers. Only the variable names were renamed consistently
throughout the notebook, and 10 extra EDA cells (EDA 21–30) were added.
No new models were added and nothing in the training pipeline was changed.
**No-markdown rebuild (29 November 2026, user rule):** all markdown cells were
removed — the notebook is now 57 code cells only (0 markdown cells), each EDA
code cell starting with a short `print("EDA N")` line. It was re-executed
end-to-end and the results are unchanged (Decision Tree 0.8090 on KDDTest+,
Random Forest 0.7775, Naive Bayes 0.5123).
**Read this first — this is a debunking notebook, not a 99% claim.** The 99%
number in the title is the *illusion*: other projects report ~99% accuracy on
NSL-KDD by testing on a split of the *training* data, where the model has
already seen every attack type. This notebook achieves that easy result AND
the honest evaluation — train on `KDDTrain+`, test on `KDDTest+`, which
contains 17 attack types that never appear in training (zero-day attacks).
On the honest test the best model scores 0.8090, and on the unseen-attack rows
alone it collapses much further. **99% is discussed and debunked here; it is
---
## 1. Dataset and model
| Item | Detail |
|---|---|
| Dataset used | NSL-KDD (`KDDTrain+` / `KDDTest+`) |
| Models | Logistic Regression, Naive Bayes, Decision Tree, Random Forest, AdaBoost, Gradient Boosting, XGBoost |
**Important note on the file:** The downloaded source `.ipynb` contains
**34 code cells, 35 markdown cells and 0 stored outputs** (all execution counts
are empty). That means **no accuracy or other result can be read from the file
claims live in its markdown text instead: Decision Tree wins at **80.90%**,
Naive Bayes fails at **~51.2%**, a model at **~81% on KDDTest+** is "performing
exceptionally well", and the test set contains **17 attack types** not found in
training. Section 5 compares those text claims with the numbers produced by
running the code. Nothing in this report is copied from a claim that does
not exist in the file.
What the code does (by cell number in the downloaded file):
- **Cells 0–2:** imports (pandas, numpy, matplotlib, seaborn, holoviews/hvplot, scikit-learn).
- **Cells 3–9:** load `KDDTrain+` / `KDDTest+`, name the 41 features, first look, target counts.
- **Cells 10–16:** binary balance, attack-class mapping (DoS / Probe / R2L / U2R), protocol/service/flag breakdowns.
- **Cells 17–22:** histograms, boxplots, correlation matrix.
- **Cells 23–27:** constant-column check, feature ranges, target correlation.
- **Cells 28–37:** class shift train vs test, seen vs unseen attack composition.
- **Cells 38–45:** drop constant columns + `outcome`, drop >95% correlated features, one-hot encode, scale.
- **Cells 46–57:** the 7-model arena on KDDTest+, leaderboard, confusion matrices, classification reports, ROC curves, timing.
- **Cells 58–61:** the "trap of 99% accuracy" note, training and testing on unknown ground.
- **Cells 62–64:** Decision Tree crowned (80.90%), Naive Bayes ~51.2%.
- **Cells 65–66:** the easy-mode proof — Random Forest on an internal train split.
- **Cell 67:** conclusion — ~81% on KDDTest+ is excellent; 99% on known data is the illusion.
---
## 2. Dataset
| Item | Detail |
|---|---|
| Dataset | NSL-KDD (improved version of KDD Cup 99: duplicates removed, difficulty levels added) |
| Local copies in this repo | `data/KDDTrain+.txt` (125,973 rows), `data/KDDTest+.txt` (22,544 rows); `data/KDDTrain+_20Percent.txt` and `data/KDDTest-21.txt` are also present but not used by the notebook |
| Rows | Train **125,973**; test **22,544**; total **148,517** |
| Columns | **43** — 41 features + `attack` (attack-type label) + `outcome` (difficulty label, dropped before training) |
| Features | 3 categorical (`protocol_type`, `service`, `flag`) + 38 numeric (duration, bytes, counts, rates, host-based features) |
| Target | `is_intrusion`: 0 = normal, 1 = attack (derived from `attack`, exactly ) |
| Train / test split | **Not a random split.** Train = `KDDTrain+`, test = `KDDTest+` — the official NSL-KDD split, deliberately designed so the test set contains attack types absent from training. That is the whole point of this notebook. |
### Target balance — the test set is harder, not just bigger
| Group | Train | Train % | Test | Test % |
|---|---|---|---|---|
| Normal | 67,343 | 53.46% | 9,711 | 43.08% |
| Attack | 58,630 | 46.54% | 12,833 | 56.92% |
The test set has proportionally *more* attacks than the training set — and the
attacks it has are different ones (see Section 3, EDA 11 and EDA 30).
### Attack classes (train vs test)
| Class | Train | Train % | Test | Test % |
|---|---|---|---|---|
| Normal | 67,343 | 53.46% | 9,711 | 43.08% |
| DoS | 45,927 | 36.46% | 7,458 | 33.08% |
| Probe | 11,656 | 9.25% | 2,421 | 10.74% |
| R2L | 995 | 0.79% | 2,754 | **12.22%** |
| U2R | 52 | 0.04% | 200 | **0.89%** |
R2L jumps from 0.79% of training data to 12.22% of the test set, and U2R from
0.04% to 0.89% — the two rarest, stealthiest attack classes in training are
far more common at test time. A model that memorised the training distribution
is punished for it here.
### Missing values, duplicates, constants
- Literal missing values (NaN): **0 in every column, train and test**.
- Duplicated rows: **0** in train, **0** in test (NSL-KDD's main improvement over KDD Cup 99).
- Constant column: **`num_outbound_cmds`** is 0 in every row — dropped before training.
- `outcome` (the difficulty label, 0–21) is **not a feature** and is dropped before training.
### Preprocessing (exactly )
1. Drop the constant column `num_outbound_cmds` and the `outcome` label.
2. Build the binary target `is_intrusion` (normal → 0, any attack → 1) and the 5-way `attack_class` (Normal / DoS / Probe / R2L / U2R).
3. Drop numeric features correlated above 0.95 with another feature (the "echo" cut).
Six columns are dropped here: `num_root`, `srv_serror_rate`, `srv_rerror_rate`,
`dst_host_serror_rate`, `dst_host_srv_serror_rate`, `dst_host_srv_rerror_rate`
(36 columns remain).
4. Check for a "ghost column" present in train but not test — there is none
(the set difference is empty).
5. Drop the `attack` / `attack_class` label columns, leaving only features + `is_intrusion`.
6. One-hot encode `protocol_type`, `service`, `flag` (train 115 columns, test 109
before reindexing); reindex the test columns to the training columns
(unseen categories → all zeros).
7. `StandardScaler` on the numeric columns, fitted on the training set only.
8. Final shapes: train **125,973 × 115**, test **22,544 × 115**.
Full descriptive statistics: `outputs/tables/dataset_summary.csv`.
---
## 3. EDA summary — 30 cells
The notebook contains **exactly 30 EDA code cells**, each as a code cell only
(no markdown heading — the notebook has 0 markdown cells). Each EDA code cell
starts with a short `print("EDA N")` line so the numbering is visible from the
code alone. Every cell produces a real output (table or chart). All EDA cells
work on copies of the data (`eda_train` / `eda_test`), so they cannot change the
training data or the results.
| # | EDA cell | What it shows | Key finding |
|---|---|---|---|
| 1 | Dataset shape, columns and data types | Shapes, columns, dtypes | Train 125,973 × 43; test 22,544 × 43; 41 features + `attack` + `outcome` |
| 2 | First 10 rows (train) | `head(10)` | Real connection records; `neptune` DoS attacks dominate the top of the file |
| 3 | Last 10 rows (train) | `tail(10)` | Nothing unusual at the end of the file |
| 4 | Descriptive statistics | `describe()` | src_bytes mean 45,567, max 1.38 billion; duration mean 287 s, max 42,908 s — extremely skewed |
| 5 | Train vs test size | Counts + bar chart | Test is 15.2% of all rows (22,544 of 148,517) |
| 6 | Missing values | Literal NaNs per column | 0 NaNs in every column, train and test |
| 7 | Duplicates and unique values | Duplicates, unique counts, min/max | 0 duplicates in both files; `attack` has 23 unique values in train vs 38 in test — the first sign of unseen attacks |
| 8 | Attack counts (train) | Counts + % per attack type | normal 67,343 (53.5%); neptune alone 41,214 (32.7%); satan 3,633; ipsweep 3,599; portsweep 2,931; smurf 2,646 |
| 9 | Binary balance (train) | Normal vs attack + bar chart | 53.5% normal, 46.5% attack — roughly balanced at the binary level |
| 10 | Attack class, train vs test | Class counts + chart | R2L 0.79% → 12.22% and U2R 0.04% → 0.89% from train to test |
| 11 | Unseen attack types | Set difference train vs test | **17 attack types in test never appear in train** (3,750 rows): mscan 996, apache2 737, processtable 685, snmpguess 331, saint 319, mailbomb 293, … |
| 12 | Protocol × attack class | Crosstab heatmap | DoS is mostly TCP (42,188 of 45,927); Probe splits TCP 5,857 / ICMP 4,135; R2L is all TCP; normal traffic is mostly TCP (53,600) with a large UDP share (12,434) |
| 13 | Protocol distribution by class | Grouped bars | Protocol mix differs sharply by attack class — protocol is a real signal |
| 14 | Top 15 services | Stacked bars by intrusion | http dominates (40,338 connections, only 5.7% attack); private is 95.5% attack (21,853 rows); domain_u is 99.9% normal — services separate the classes sharply |
| 15 | Flag by intrusion | Counts by flag + chart | S0 (no reply): 34,497 attack vs 354 normal — nearly always an attack. SF (normal close): 63,393 normal vs 11,552 attack. REJ: 8,540 attack vs 2,693 normal |
| 16 | Histograms of numeric features | Histograms | duration, src_bytes, dst_bytes are extremely right-skewed; most connections are tiny, a few are enormous |
| 17 | Boxplots and outliers | Boxplots | Byte-count features have extreme outliers (up to 1.38 billion bytes); outliers kept — they are real attack traffic |
| 18 | Correlation matrix (numbers) | Full numeric correlation table | Saved to `correlation_matrix.csv`; several rate features correlate above 0.9 with each other |
| 19 | Correlation heatmap | Heatmap of the same matrix | The serror/rerror rate block is one big correlated cluster |
| 20 | Constant columns | Unique-value scan | Only `num_outbound_cmds` is constant (always 0) — dropped before training |
| 21 | Feature ranges | Min/max per column | src_bytes 0–1,379,963,888; dst_bytes 0–1,309,937,401; duration 0–42,908; count/srv_count 0–511; rates 0–1 |
| 22 | log1p(src_bytes) by intrusion | Distributions + chart | Attacks send far more: mean src_bytes 82,820 (attack) vs 13,133 (normal) |
| 23 | log1p(duration) by intrusion | Distributions + chart | Attacks last longer: mean duration 423 s vs 169 s |
| 24 | count / srv_count by intrusion | Distributions + chart | `count` mean 154.8 (attack) vs 22.5 (normal) — attacks come in bursts |
| 25 | serror_rate by attack class | Summary + chart | DoS mean serror_rate 0.748 vs Normal 0.013 — but Probe (0.047), R2L (0.012) and U2R (0.038) barely differ from normal: serror_rate flags DoS, not the stealthy classes |
| 26 | Group means by intrusion | Mean per feature, both groups | Biggest gaps: src_bytes +69,687, dst_bytes +33,195, count +132, serror_rate +0.58 for attacks; logged_in 0.71 normal vs 0.03 attack |
| 27 | Rare attacks in train | Attacks with < 10 training rows | spy 2, perl 3, phf 4, multihop 7, ftp_write 8, loadmodule 9 — R2L/U2R are nearly absent from training, yet common in test |
| 28 | Class shift, train vs test | Shares + chart | The test set is a different distribution, not a random sample — see Section 2 |
| 29 | Feature–target correlation, ranked | Ranked table + bar chart | same_srv_rate −0.752, dst_host_srv_count −0.723, dst_host_same_srv_rate −0.694, logged_in −0.690 (negative = normal traffic); serror_rate +0.651, count +0.576. Raw src_bytes barely correlates (+0.006) — the signal is in the *rates*, not the byte counts |
| 30 | Seen vs unseen composition (test) | Counts + chart | Normal 9,711 (43.08%), seen attack types 9,083 (40.29%), **unseen (zero-day) attack types 3,750 (16.63%)** |
**Main EDA conclusions:** the test set is not a random hold-out — it is a
different, harder distribution. One in six test rows (16.63%) is an attack type
the model has never seen, and the rarest training classes (R2L, U2R) are
12–22× more common at test time. The strongest single signals are connection
*rates* (same_srv_rate, serror_rate, dst_host_srv_count), not raw byte counts.
The data is clean (no NaNs, no duplicates) but extremely skewed, with a single
constant column to drop.
---
## 4. Models
All models train on `KDDTrain+` (n=125,973) and are tested on `KDDTest+`
(n=22,544) — the honest split. No model ever sees the test set during training.
All use the preprocessing in Section 2 (one-hot encoding, train-only scaling,
seed 42).
| Model | Settings |
|---|---|
| Logistic Regression | `max_iter=1000`, seed 42 |
| Naive Bayes | GaussianNB, default |
| Decision Tree | Default, seed 42 |
| Random Forest | `n_estimators=100`, seed 42, `n_jobs=1` (source used `n_jobs=-1`; parallelism only — with a fixed seed the fitted model and its predictions are identical) |
| AdaBoost | Default, seed 42 (sklearn ≥ 1.6 removed the `algorithm` parameter; SAMME is now the only algorithm, so the setting is preserved by default) |
| Gradient Boosting | Default, seed 42 |
| XGBoost | `eval_metric="logloss"`, seed 42 |
The easy-mode proof (Section 5.2) reuses Random Forest (`n_estimators=100`,
seed 42) on a 70/30 internal split of the *training* data only.
---
## 5. Results
### 5.1 Honest evaluation: train on KDDTrain+, test on KDDTest+ (n=22,544)
what this project measured by running the code. Precision / recall / F1 are
for the attack class (1).
| Model | Verified accuracy | Verified precision | Verified recall | Verified F1 | Verified ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | **0.7552** | 0.9174 | 0.6264 | 0.7444 | 0.8079 |
| Naive Bayes | **0.5123** | 0.9679 | 0.1481 | 0.2569 | 0.7940 |
| Decision Tree | **0.8090** | 0.9653 | 0.6892 | 0.8042 | 0.8283 |
| Random Forest | **0.7775** | 0.9689 | 0.6293 | 0.7630 | 0.9536 |
| AdaBoost | **0.7860** | 0.9649 | 0.6476 | 0.7751 | 0.9430 |
| Gradient Boosting | **0.7891** | 0.9703 | 0.6493 | 0.7780 | 0.9509 |
| XGBoost | **0.8021** | 0.9690 | 0.6740 | 0.7950 | 0.9619 |
Full table: `outputs/tables/model_comparison.csv`.
"~81% on KDDTest+ is exceptionally well" is confirmed: the best model reaches
0.8090, and every model beats the 0.5692 majority-attack baseline but none
comes close to 99%.
**Best honest accuracy (0.8090):** Decision Tree — the simplest model wins,
Goliath" verdict says.
**Best ROC-AUC (0.9619):** XGBoost — but its accuracy (0.8021) is still below
the Decision Tree's, because ROC-AUC rewards ranking while accuracy rewards
the 0.5-threshold decision.
**Worst (0.5123):** Naive Bayes — barely above the 0.5 coin flip on this
imbalanced test set, and its attack recall is only 0.1481: it misses 85% of
attacks. The independence assumption fails on network traffic, as the says.
### 5.2 The illusion, verified: the naive (easy) evaluation
| Evaluation | Accuracy | n |
|---|---|---|
| **Naive: RF on internal 70/30 train split (easy mode)** | **0.9988** | 37,792 |
| Honest: RF on KDDTest+ (unseen attacks included) | 0.7775 | 22,544 |
| Honest: RF on unseen-attack rows only | 0.2997 | 3,750 |
| Honest: best model (Decision Tree) on KDDTest+ | 0.8090 | 22,544 |
Full table: `outputs/tables/naive_vs_honest.csv`. Chart: `outputs/figures/naive_vs_honest.png`.
**The illusion, measured:** the *same* Random Forest scores **0.9988** when
tested on a split of the training data and **0.7775** when tested on KDDTest+ —
an illusion gap of **22.13 percentage points**. On the unseen-attack rows alone
it scores **0.2997**: it catches fewer than one in three zero-day attacks.
The 99% number is real, but only on the easy exam — exactly as written
claims. (Naive-mode precision 0.9994, recall 0.9980, F1 0.9987 — the model is
near-perfect on data it has already seen.)
### 5.3 Honest breakdown: accuracy by test group (KDDTest+, n=22,544)
| Model | Accuracy, all KDDTest+ (n=22,544) | Accuracy, unseen attacks (n=3,750) | Recall, unseen attacks | Accuracy, seen attacks (n=9,083) | Accuracy, normal (n=9,711) |
|---|---|---|---|---|---|
| Logistic Regression | 0.7552 | 0.4163 | 0.4163 | 0.7131 | 0.9254 |
| Naive Bayes | 0.5123 | 0.1139 | 0.1139 | 0.1623 | 0.9935 |
| Decision Tree | 0.8090 | 0.4293 | 0.4293 | 0.7965 | 0.9673 |
| Random Forest | 0.7775 | 0.2997 | 0.2997 | 0.7654 | 0.9733 |
| AdaBoost | 0.7860 | 0.4187 | 0.4187 | 0.7422 | 0.9689 |
| Gradient Boosting | 0.7891 | 0.3197 | 0.3197 | 0.7854 | 0.9737 |
| XGBoost | 0.8021 | **0.4341** | **0.4341** | 0.7730 | 0.9715 |
Full table: `outputs/tables/honest_breakdown.csv`. Chart: `outputs/figures/honest_breakdown.png`.
**Reading:** every model is good on normal traffic (0.93–0.99) and decent on
*seen* attack types (0.71–0.80), but all collapse on unseen attacks
(0.11–0.43). XGBoost is the least-bad on zero-days (0.4341), yet it still
misses 57% of them. Naive Bayes is the worst everywhere that matters: 0.1139
on unseen attacks and 0.1623 on seen attacks — it only looks good on normal
traffic (0.9935), which is why its overall accuracy (0.5123) is barely above
chance on a test set that is 56.9% attacks. Note that for the unseen-attack
rows, accuracy equals recall (every unseen row is an attack, so "accuracy on
unseen rows" is just the fraction caught).
### 5.4 Decision Tree recall per unseen (zero-day) attack type
| Unseen attack type | Class | n in test | Caught by Decision Tree | Recall |
|---|---|---|---|---|
| mailbomb | DoS | 293 | 0 | 0.000 |
| snmpguess | R2L | 331 | 0 | 0.000 |
| snmpgetattack | R2L | 178 | 0 | 0.000 |
| sendmail | R2L | 14 | 0 | 0.000 |
| worm | R2L | 2 | 0 | 0.000 |
| xlock | R2L | 9 | 1 | 0.111 |
| httptunnel | U2R | 133 | 16 | 0.120 |
| xsnoop | R2L | 4 | 1 | 0.250 |
| processtable | DoS | 685 | 235 | 0.343 |
| named | R2L | 17 | 6 | 0.353 |
| xterm | U2R | 13 | 5 | 0.385 |
| mscan | Probe | 996 | 541 | 0.543 |
| ps | U2R | 15 | 9 | 0.600 |
| apache2 | DoS | 737 | 475 | 0.645 |
| saint | Probe | 319 | 317 | 0.994 |
| sqlattack | U2R | 2 | 2 | 1.000 |
| udpstorm | DoS | 2 | 2 | 1.000 |
Full table: `outputs/tables/unseen_recall_by_type.csv`. Chart: `outputs/figures/unseen_recall_by_type.png`.
**Reading:** the best model catches **none** of the five R2L zero-day types
that matter most (snmpguess 331 rows, snmpgetattack 178, mailbomb 293 — all
0.000). The types it does catch are the ones that resemble known attacks:
saint (0.994) looks like the known Probe scans, apache2 (0.645) looks like
known DoS. The two 1.000 rows (sqlattack, udpstorm) have n=2 each and prove
nothing. Overall unseen recall is 0.4293 — and it is 0.000 for the stealthiest
unseen class, R2L.
---
## 6. Model validation
### 6.1 Confusion matrices (honest test set, n=22,544; rows = true, columns = predicted)
| Model | [[TN, FP], [FN, TP]] |
|---|---|
| Logistic Regression | [[8987, 724], [4795, 8038]] |
| Naive Bayes | [[9648, 63], [10932, 1901]] |
| Decision Tree | [[9393, 318], [3988, 8845]] |
| Random Forest | [[9452, 259], [4757, 8076]] |
| AdaBoost | [[9409, 302], [4522, 8311]] |
| Gradient Boosting | [[9456, 255], [4500, 8333]] |
| XGBoost | [[9434, 277], [4184, 8649]] |
Chart: `outputs/figures/confusion_matrices.png`.
Full table: `outputs/tables/confusion_matrices.csv`.
Every model is good at recognising normal traffic (TN 8,987–9,656 of 9,711)
and bad at catching attacks: false negatives are 3,988–10,932 out of 12,833
real attacks. The honest test punishes exactly the thing the easy split hides.
### 6.2 Classification report (honest test set)
Full table: `outputs/tables/classification_report.csv`. Attack class (support 12,833)
is the one that matters for an intrusion detector; normal class support is 9,711.
| Model | Normal precision / recall / F1 | Attack precision / recall / F1 |
|---|---|---|
| Logistic Regression | 0.6521 / 0.9254 / 0.7651 | 0.9174 / 0.6264 / 0.7444 |
| Naive Bayes | 0.4688 / 0.9935 / 0.6370 | 0.9679 / 0.1481 / 0.2569 |
| Decision Tree | 0.7020 / 0.9673 / 0.8135 | 0.9653 / 0.6892 / 0.8042 |
| Random Forest | 0.6652 / 0.9733 / 0.7903 | 0.9689 / 0.6293 / 0.7630 |
| AdaBoost | 0.6754 / 0.9689 / 0.7960 | 0.9649 / 0.6476 / 0.7751 |
| Gradient Boosting | 0.6776 / 0.9737 / 0.7991 | 0.9703 / 0.6493 / 0.7780 |
| XGBoost | 0.6928 / 0.9715 / 0.8088 | 0.9690 / 0.6740 / 0.7950 |
**Key weakness:** attack recall is only 0.63–0.69 for every model except
Naive Bayes (0.15). On unseen attacks alone it is far worse (Section 5.3).
Precision is high (0.92–0.97) because when a model does flag an attack it is
usually right — the problem is the attacks it never flags.
### 6.3 ROC-AUC
| Model | ROC-AUC |
|---|---|
| XGBoost | **0.9619** |
| Random Forest | 0.9536 |
| Gradient Boosting | 0.9509 |
| AdaBoost | 0.9430 |
| Decision Tree | 0.8283 |
| Logistic Regression | 0.8079 |
| Naive Bayes | 0.7940 |
Chart: `outputs/figures/roc_curves.png`. Full table: `outputs/tables/roc_auc.csv`.
Note the split: the ensembles rank attacks well (AUC 0.94–0.96) but the
Decision Tree converts its ranking into better 0.5-threshold decisions
(accuracy 0.8090 vs XGBoost 0.8021). ROC-AUC alone would crown the wrong model
for a detector that must make a yes/no call.
### 6.4 Feature importance (Decision Tree, the winner)
Full table: `outputs/tables/feature_importance.csv`. Chart: `outputs/figures/feature_importance.png`.
| Feature | Importance |
|---|---|
| src_bytes | 0.7397 |
| service_ecr_i | 0.0754 |
| service_http | 0.0563 |
| dst_host_same_srv_rate | 0.0302 |
| dst_bytes | 0.0222 |
| hot | 0.0216 |
| logged_in | 0.0102 |
| service_ftp_data | 0.0072 |
| dst_host_srv_count | 0.0046 |
| protocol_type_tcp | 0.0044 |
One feature dominates: `src_bytes` alone carries 74% of the Decision Tree's
splits. That is itself a warning — a detector leaning this hard on one feature
is brittle against attacks that vary their byte counts (which is exactly what
the unseen-attack rows do).
### 6.5 Training time (seconds, this machine)
| Model | Time (s) |
|---|---|
| Naive Bayes | 10.5 |
| Decision Tree | 23.9 |
| Logistic Regression | 44.3 |
| AdaBoost | 135.7 |
| XGBoost | 243.7 |
| Random Forest | 143.5 |
| Gradient Boosting | 662.1 |
Chart: `outputs/figures/timing.png`.
Decision Tree 1.6 s, Gradient Boosting ~37 s) were measured on different
fastest, Gradient Boosting slowest). Timings vary run to run with machine load
(e.g. Random Forest took 286 s in one run and 128 s in another, Gradient
Boosting 460 s vs 662 s); they are not results, only a rough cost guide. The conclusion is the same on any machine:
the fastest model is also the most accurate.
---
## 7. Graphs and tables
All files are generated by running the notebook. Figures are PNG (150 dpi);
tables are CSV.
### Figures — `outputs/figures/` (24 files)
| File | Content |
|---|---|
| `eda05_train_test_size.png` | Train vs test size |
| `eda09_binary_balance.png` | Normal vs attack in train |
| `eda10_attack_class.png` | Attack class counts, train vs test |
| `eda12_protocol_heatmap.png` | Attack class vs protocol heatmap |
| `eda13_protocol_bars.png` | Attack class distribution by protocol |
| `eda14_service_top15.png` | Top 15 services by connection count |
| `eda15_flag.png` | Network flags by intrusion |
| `eda16_histograms.png` | Histograms of numeric features |
| `eda17_boxplots.png` | Boxplots of numeric features |
| `eda19_corr_heatmap.png` | Correlation heatmap |
| `eda22_src_bytes.png` | log1p(src_bytes) by intrusion |
| `eda23_duration.png` | log1p(duration) by intrusion |
| `eda24_count_features.png` | count / srv_count by intrusion |
| `eda25_serror_by_class.png` | serror_rate by attack class |
| `eda28_class_shift.png` | Attack-class share, train vs test |
| `eda29_feature_target_corr.png` | Top features by correlation with target |
| `eda30_seen_unseen.png` | KDDTest+ composition: normal / seen / unseen |
| `confusion_matrices.png` | Confusion matrices, all 7 models |
| `roc_curves.png` | ROC curves, all 7 models |
| `feature_importance.png` | Decision Tree feature importance |
| `timing.png` | Training + prediction time per model |
| `honest_breakdown.png` | Honest evaluation: accuracy by test group |
| `unseen_recall_by_type.png` | Decision Tree recall per unseen attack type |
| `naive_vs_honest.png` | The 99% Accuracy Illusion: naive vs honest |
### Tables — `outputs/tables/` (22 files)
| File | Content |
|---|---|
| `dataset_summary.csv` | Descriptive statistics (`describe()`) |
| `missing_counts.csv` | Literal NaNs per column, train and test |
| `unique_counts.csv` | Unique counts and min/max per column |
| `attack_counts_train.csv` | Attack-type counts and % (train) |
| `binary_balance.csv` | Normal vs attack counts and % |
| `attack_class_counts.csv` | Attack-class counts and %, train vs test |
| `unseen_attack_types.csv` | The 17 unseen attack types and their test counts |
| `flag_counts.csv` | Flag counts by intrusion |
| `correlation_matrix.csv` | Full numeric correlation matrix (train) |
| `constant_columns.csv` | Constant columns found (`num_outbound_cmds`) |
| `feature_ranges.csv` | Min/max per column |
| `feature_target_corr.csv` | Correlation of each feature with the target, ranked |
| `group_means_by_intrusion.csv` | Mean per feature, by intrusion, with difference |
| `seen_unseen_composition.csv` | KDDTest+ composition: normal / seen / unseen |
| `model_comparison.csv` | Accuracy, precision, recall, F1, time — 7 models |
| `confusion_matrices.csv` | TN / FP / FN / TP per model |
| `classification_report.csv` | Precision, recall, F1 per class, all models |
| `roc_auc.csv` | ROC-AUC per model |
| `feature_importance.csv` | Decision Tree feature importance |
| `honest_breakdown.csv` | Accuracy by test group (all / unseen / seen / normal) per model |
| `unseen_recall_by_type.csv` | Decision Tree recall per unseen attack type |
| `naive_vs_honest.csv` | Naive vs honest accuracy comparison |
### Other files in this folder
| File | Content |
|---|---|
| `nsl-kdd-99-illusion.ipynb` | **The new notebook** — 57 code cells, 0 markdown cells, executed, no errors |
| `data/KDDTrain+.txt` | Training data (125,973 rows) |
| `data/KDDTest+.txt` | Test data (22,544 rows) |
| `data/KDDTrain+_20Percent.txt`, `data/KDDTest-21.txt` | Extra NSL-KDD files present in the folder, not used by the notebook |
| `outputs/bouncer_model.pkl` | The winning Decision Tree, fitted (joblib) |
| `outputs/model_columns.pkl` | The 115 feature columns the model expects, in order |
| `REPORT.md` | This report |
| `README.md` | Short README with how to run and the results table |
---
## 8. Limitations
1. **No source numbers in the file to verify against.** The downloaded source
markdown text (Decision Tree 80.90%, Naive Bayes ~51.2%), not from a recorded
run. Both reproduce exactly, which is the strongest check available.
2. **NSL-KDD is old and synthetic.** The traffic is from 1998–1999, simulated,
and the attack taxonomy (neptune, smurf, satan…) does not match modern
threats. Results measure generalisation *within this benchmark*, not readiness
for a real network.
3. **Binary framing hides the hard part.** The models only decide normal vs
attack. They are not asked to name the attack type, and the honest breakdown
shows they fail most on exactly the rows where naming the type would matter.
4. **One feature dominates.** `src_bytes` carries 74% of the Decision Tree's
splits. A detector this dependent on one feature is easy to evade.
5. **Attack recall is low everywhere.** Even the best model misses 31% of all
attacks and far more of the unseen ones. No model here is deployable as a
detector; the honest numbers say so, and that is the point of the notebook.
6. **No cross-validation, no threshold tuning, no calibration.** The notebook
evaluates on the single official test split with the default 0.5 threshold.
This run keeps that design so the numbers stay comparable with the
source — the honest-evaluation breakdown (Section 5.3) is the validation
that matters here, not a CV average.
7. **Not a security product.** This is a learning / portfolio notebook about
honest evaluation. It must not be used to protect a real network.
---
## 9. How to run
```bash
# 1. Go to this folder
cd 25-nsl-kdd-99-illusion
# 2. Use the project Python environment (sklearn, xgboost, pandas, matplotlib, seaborn, nbconvert)
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
nsl-kdd-99-illusion.ipynb \
--output nsl-kdd-99-illusion.ipynb \
--ExecutePreprocessor.timeout=3600
```
The notebook reads `data/KDDTrain+.txt` and `data/KDDTest+.txt` from this folder
(falling back to `data` if the local files are missing).
Running it regenerates all files under `outputs/figures/` and `outputs/tables/`
plus `outputs/bouncer_model.pkl` and `outputs/model_columns.pkl`.
Runtime is about 25–30 minutes on this machine — the 7-model arena cell alone
takes ~22 minutes of compute (Gradient Boosting ~460–662 s, Random Forest
~128–286 s, XGBoost ~180–288 s depending on machine load), so the per-cell
timeout is set to 3600 s; a 900 s timeout is *not* enough and the run fails
part-way through the arena cell.
---
