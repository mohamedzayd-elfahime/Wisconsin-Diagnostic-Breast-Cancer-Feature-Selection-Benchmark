# WDBC — Feature Selection Benchmark

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![Research](https://img.shields.io/badge/Project-Data%20Mining-2E8B57)

## Overview

This project presents a comparative experimental study of three feature selection paradigms applied to the Wisconsin Diagnostic Breast Cancer (WDBC) dataset.

The objective is to investigate the trade-offs between dimensionality reduction, predictive performance, information relevance, redundancy, selection stability, and computational cost.

Rather than focusing exclusively on classification performance, this study aims to assess the ability of feature selection algorithms to identify informative, compact, and interpretable subsets of the original features.

## Feature Selection Methods

| Paradigm | Method | Selection principle |
|---|---|---|
| Filter | mRMR | Maximum relevance and minimum redundancy |
| Wrapper | RFECV | Recursive feature elimination with cross-validation |
| Embedded | L1-regularized logistic regression | Sparse coefficient estimation |

## Dataset

The experiments are conducted on the Wisconsin Diagnostic Breast Cancer dataset.

| Property | Value |
|---|---|
| Observations | 569 |
| Numerical features | 30 |
| Classes | 2 |
| Benign observations | 357 |
| Malignant observations | 212 |
| Missing values | 0 |

The original features describe morphological and textural characteristics of cell nuclei extracted from digitized fine needle aspirate images.

Dataset source: [UCI Machine Learning Repository — WDBC](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic).

## Experimental Framework

To ensure a consistent comparison, all three methods are evaluated using the same experimental framework:

- Repeated stratified nested cross-validation.
- Five outer folds and five repetitions.
- Three inner folds for hyperparameter optimization.
- ROC-AUC as the primary optimization criterion.
- L2-regularized logistic regression as the common evaluation classifier.
- A baseline model trained on all 30 original features.
- Training-only feature selection and preprocessing within the cross-validation pipeline.
- Random seed: 42.

### Evaluation Criteria

The comparison considers five complementary dimensions:

- **Predictive performance:** ROC-AUC, accuracy, balanced accuracy, precision, recall and F1-score.
- **Dimensionality reduction:** number and proportion of retained features.
- **Information quality:** mutual information-based relevance, redundancy and the D − R criterion.
- **Selection stability:** feature selection frequency, Jaccard similarity and Nogueira stability.
- **Computational efficiency:** optimization and training time.

## Experimental Results

The following results are averaged over 25 outer cross-validation folds.

| Metric | Baseline | mRMR | RFECV | LASSO |
|---|---:|---:|---:|---:|
| Mean number of features | 30 | 20.60 | 20.40 | **17.32** |
| Dimensionality reduction | 0% | 31.33% | 32.00% | **42.27%** |
| ROC-AUC | 0.9950 | **0.9951** | 0.9933 | 0.9938 |
| Accuracy | **0.9779** | 0.9740 | 0.9712 | 0.9708 |
| F1-score | **0.9696** | 0.9640 | 0.9603 | 0.9602 |
| Mean relevance | — | 0.2292 | **0.2694** | 0.2260 |
| Mean redundancy ↓ | — | **0.2284** | 0.4005 | 0.2376 |
| D − R criterion | — | **0.0008** | −0.1311 | −0.0116 |
| Jaccard stability | — | **0.6002** | 0.5851 | 0.5049 |
| Nogueira stability | — | **0.2285** | 0.2029 | 0.1991 |

### Key Findings

- **mRMR** achieves the highest observed mean ROC-AUC among the feature selection methods, the lowest information redundancy, and the highest selection stability.
- **RFECV** identifies features with higher marginal relevance but produces substantially more redundant subsets.
- **LASSO** achieves the greatest dimensionality reduction, retaining approximately 17 features on average while maintaining strong predictive performance.
- The three methods identify several common features despite their fundamentally different selection mechanisms.

The results highlight the importance of evaluating feature selection beyond predictive accuracy alone.

These findings are descriptive and do not establish statistically significant superiority or causal relationships.

## Repository Structure

```text
WDBC-Feature-Selection-Benchmark/
│
├── notebooks/
│   ├── 01_WDBC_Exploratory_Analysis.ipynb
│   ├── 02_mRMR_Filter.ipynb
│   ├── 03_RFECV_Wrapper.ipynb
│   ├── 04_LASSO_Embedded.ipynb
│   └── 05_Comparative_Analysis.ipynb
│
├── figures/
│   ├── eda/
│   ├── mrmr/
│   ├── rfecv/
│   ├── lasso/
│   └── comparative/
│
├── results/
│   ├── mrmr/
│   ├── rfecv/
│   ├── lasso/
│   └── baseline_results.csv
│
├── report/
├── requirements.txt
└── README.md
```

## Installation and Reproducibility

Clone the repository:

```bash
git clone https://github.com/USERNAME/WDBC-Feature-Selection-Benchmark.git
cd WDBC-Feature-Selection-Benchmark
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Execute the notebooks in numerical order to reproduce the experimental workflow.

Intermediate results are exported as CSV files, allowing the comparative analysis to be performed without repeating the individual experiments.

## Scientific Report

The accompanying scientific report presents the theoretical foundations, experimental methodology, selection pipelines, comparative results, and interpretation of the findings.

[Read the scientific report (PDF)](report/Rapport_scientifique_WDBC.pdf)

## Authors

- ELFAHIME Mohamed Zayd
- Aoutmani Mohamed Amine
- Wassim Mchichi

**Academic Supervisor:** Prof. Mohamed Hosni

**Academic Year:** 2026–2027

## References

1. Peng, H., Long, F., & Ding, C. (2005). Feature selection based on mutual information: Criteria of max-dependency, max-relevance, and min-redundancy. IEEE Transactions on Pattern Analysis and Machine Intelligence. [DOI](https://doi.org/10.1109/TPAMI.2005.159)

2. Guyon, I., Weston, J., Barnhill, S., & Vapnik, V. (2002). Gene selection for cancer classification using support vector machines. Machine Learning. [DOI](https://doi.org/10.1023/A:1012487302797)

3. Tibshirani, R. (1996). Regression shrinkage and selection via the Lasso. Journal of the Royal Statistical Society: Series B. [DOI](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x)

4. Nogueira, S., Sechidis, K., & Brown, G. (2018). On the stability of feature selection algorithms. Journal of Machine Learning Research. [Article](https://jmlr.org/papers/v18/17-514.html)

## Disclaimer

This project is conducted for academic and research purposes. It is not intended to serve as a clinical diagnostic tool.
