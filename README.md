# 🛒 Retail Return-Abuse Anomaly Detection

**Advanced Apex Project 2** · M.Sc. Data Science & AI, BITS Pilani (WILP)
Project profile P3: *Retail Transaction Anomaly & Return-Fraud Detection*

Which customers of an online retailer behave so differently from everyone else that their activity looks like **possible return abuse**? This project answers that at the **customer level** on about 1 million transactions from the **UCI Online Retail II** dataset (a UK retailer, December 2009 to December 2011), using **unsupervised anomaly detection**.

The dataset has **no fraud label**, so a flagged customer is a *candidate for human review*, never "confirmed fraud". For the same reason, the project deliberately reports no precision, recall or ROC-AUC against fraud.

## 🎯 Results at a glance

- **Three detectors** compared on **two feature sets** (six frozen models): a robust z-score rule, **Isolation Forest** and **One-Class SVM**
- **The feature set matters more than the algorithm.** Ratio-based features (behaviour relative to each customer's own activity) find return-like customers; size-based features mostly flag large accounts.
- Ratio-based models put **5–6 return-like customers in their top 20**, about **17–21× the base rate**, compared with 2 for size-based models
- **14 test customers** were flagged by all three methods, which makes them a natural first review tier
- **Recommended setup:** Isolation Forest (1,000 trees, `max_samples` = 256) on ratio-based features, with the robust rule as a transparent cross-check

| Features | Method | Stability (Jaccard) | Strict hits @20 | Lenient hits @20 |
|---|---|---|---|---|
| Size-based | Robust rule | 0.919 | 2 | 6 |
| Size-based | Isolation Forest | 0.918 | 2 | 4 |
| Size-based | One-Class SVM | 0.961 | 2 | 4 |
| **Ratio-based** | Robust rule | 0.927 | 5 | **12** |
| **Ratio-based** | **Isolation Forest** | 0.911 | **6** | 11 |
| **Ratio-based** | One-Class SVM | **0.966** | **6** | 10 |

*A random list of 20 would contain about 0.3 strict and 1.0 lenient hits.*

## 🔬 Method

1. **Data preparation:** removed the 22,523 rows duplicated across the two Excel sheets; split **by customer** (60/20/20, seed 42) so the same customer never appears in both train and test; tagged each line with a rule-based status instead of deleting rows. This leaves 805,828 usable lines and 5,875 customers.
2. **EDA (training customers only):** heavily skewed invoice values, rare and concentrated cancellations (the top 1% of customers hold 62% of cancelled value), a spike in January 2011
3. **Feature engineering:** two feature sets
   - *Size-based* (8 features): counts, values, basket size, product variety, frequency
   - *Ratio-based* (6 features): shrunk cancelled-value share, shrunk cancellation rate, largest cancellation ÷ average basket, products per invoice, unit price, invoice frequency. Features that still tracked account size were removed.
4. **Tuning:** 20 Isolation Forest and 30 One-Class SVM settings per feature set, chosen by **rank stability** across 10 refits, with a plateau rule to avoid over-tuning
5. **Evaluation without labels:** stability and agreement between methods, a **precision-at-k rubric** written before any results were seen, robustness across 10 split seeds, and a time-ordered check (fit on 2009–2010, score 2011)
6. **Generalisation:** train vs held-out score distributions are close (KS ≤ 0.034); One-Class SVM with gamma = 1.0 shows what overfitting looks like

## 📂 Repository structure

```
notebooks/
  01_week2_data_understanding.ipynb   Loading, merging both sheets, inspection
  02_week5_working_notebook.ipynb     Size-based features, first detectors
  03_final_notebook.ipynb             Final end-to-end analysis (Sections 1–11)
  data/                               Put the dataset here (not included, see below)
reports/
  week2_project_outline.pdf
  week5_progress_report.pdf
  final_report.pdf                    Full write-up with results and limitations
docs/
  data_dictionary.csv / .xlsx         Column descriptions
```

## 📊 Dataset

**UCI Online Retail II** (Chen, 2012), CC BY 4.0: 1,067,371 rows × 8 columns.
The dataset is **not included** because of its size (about 45 MB as Excel, 95 MB as CSV).

1. Download `online_retail_II.xlsx` from the [UCI repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (DOI: [10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D)).
2. Put it in `notebooks/data/`. The notebooks look for a `data/` folder next to themselves.

## 🚀 Running it

```bash
git clone https://github.com/Shazid08/retail-return-abuse-anomaly-detection.git
cd retail-return-abuse-anomaly-detection
pip install -r requirements.txt
# put online_retail_II.xlsx in notebooks/data/ (see above)
cd notebooks && jupyter notebook 03_final_notebook.ipynb
```

The Week 5 and final notebooks look in Google Drive when run in Colab and otherwise in `notebooks/data/`, so they run locally as-is. The Week 2 notebook was written for Colab only: to run it locally, point `RAW_XLSX_PATH` and `DATA_PATH` near the top at `data/online_retail_II.xlsx` and `data/online_retail_II_raw.csv`. It also writes that combined CSV, which the later notebooks can use. The final notebook runs top to bottom in about 8–10 minutes. Results were produced with Python 3.13, pandas 2.2.3, NumPy 2.1.3 and scikit-learn 1.6.1, with all randomness seeded at 42.

## 🛠️ Tech stack

Python · pandas · NumPy · scikit-learn (Isolation Forest, One-Class SVM, RobustScaler) · SciPy · Matplotlib · Google Colab

## ⚠️ Limitations

There is no ground truth. The precision rubric, the 2% flag share and the shrinkage constant are assumptions. Cancellations can't always be matched to their original purchases. Flags change a lot from year to year, so a flag describes a period, not a permanent trait. The data covers one retailer over two years.

---
*Author: Shazid Shaik · Coursework for BITS Pilani M.Sc. Data Science & AI*
