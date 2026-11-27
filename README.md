<h1 align="center">
WDBC — Feature Selection Benchmark
</h1>

<p align="center">
  <b>A Comparative Study of Filter, Wrapper and Embedded Feature Selection Methods</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue">
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626">
  <img src="https://img.shields.io/badge/Research-Data%20Mining-2E8B57">
  <img src="https://img.shields.io/badge/Dataset-WDBC-007ACC">
</p>

<p align="center">
  <a href="report/Rapport_scientifique_WDBC_enrichi.pdf"><b>Scientific Report</b></a> •
  <a href="notebooks/"><b>Notebooks</b></a> •
  <a href="results/"><b>Experimental Results</b></a> •
  <a href="figures/"><b>Figures</b></a>
</p>

---

## Research Highlights

<p align="center">
  <img src="figures/readme/comparative_01_performance_dimension_tradeoff.png" width="85%">
</p>

<p align="center">
  <i>Trade-off between dimensionality reduction and predictive performance.</i>
</p>

| Best observed ROC-AUC | Maximum mean dimensionality reduction | Experimental protocol |
|:---:|:---:|:---:|
| **0.9951** | **42.27%** | **25 outer folds** |
| mRMR | LASSO | Repeated nested cross-validation |

### Feature Selection Patterns

<table>
  <tr>
    <th>Filter — mRMR</th>
    <th>Wrapper — RFECV</th>
    <th>Embedded — LASSO</th>
  </tr>
  <tr>
    <td><img src="figures/readme/mrmr_selection_frequency.png" width="100%"></td>
    <td><img src="figures/readme/rfecv_08_selection_frequency.png" width="100%"></td>
    <td><img src="figures/readme/lasso_12_selection_frequency.png" width="100%"></td>
  </tr>
</table>

<p align="center">
  <i>Feature selection frequencies across 25 outer cross-validation folds.</i>
</p>

---

## Overview

This research project investigates three fundamental feature selection paradigms on the Wisconsin Diagnostic Breast Cancer (WDBC) dataset.

The objective is to identify informative, compact and interpretable feature subsets while investigating the trade-offs between:

- Predictive performance
- Dimensionality reduction
- Information relevance and redundancy
- Feature selection stability
- Computational efficiency
- Feature interpretability

Unlike conventional classification benchmarks, this study focuses primarily on the quality and reproducibility of feature selection.

## Feature Selection Methods

| Paradigm | Method | Fundamental principle |
|---|---|---|
| Filter | **mRMR** | Maximum relevance and minimum redundancy |
| Wrapper | **RFECV** | Recursive feature elimination guided by cross-validation |
| Embedded | **LASSO** | Sparse coefficient estimation through L1 regularization |

### Filter — mRMR

Selects features by maximizing their mutual information with the target variable while minimizing redundancy among selected features.

### Wrapper — RFECV

Recursively removes features according to their importance in a logistic regression model and determines the retained subset size through cross-validation.

### Embedded — LASSO

Integrates feature selection into the optimization process through L1 regularization, allowing model coefficients to become exactly zero.

<p align="center">
  <img src="figures/readme/lasso_02_regularization_path.png" width="90%">
</p>

<p align="center">
  <i>L1 regularization path illustrating coefficient activation and sparsity.</i>
</p>

---

## Dataset

The experiments are conducted on the Wisconsin Diagnostic Breast Cancer dataset, available through Scikit-learn and the UCI Machine Learning Repository.

| Property | Value |
|---|---:|
| Observations | 569 |
| Original features | 30 |
| Benign observations | 357 |
| Malignant observations | 212 |
| Missing values | 0 |
| Classification task | Binary |

The features describe morphological and textural characteristics of cell nuclei extracted from digitized fine needle aspirate images.

<p align="center">
  <img src="figures/readme/eda_correlation_matrix.png" width="80%">
</p>

<p align="center">
  <i>Exploratory analysis of the correlation structure and feature redundancy.</i>
</p>

**Dataset source:** [UCI Machine Learning Repository — WDBC](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)

---

## Experimental Framework

All three methods are evaluated using a common experimental protocol to ensure consistent comparisons.

```mermaid
flowchart TD
    A[WDBC Dataset: 569 × 30] --> B[Repeated Stratified Outer CV]
    B --> C[Outer Training Set]
    B --> D[Outer Test Set]
    C --> E[Inner Cross-Validation: 3 Folds]
    E --> F[mRMR - Filter]
    E --> G[RFECV - Wrapper]
    E --> H[LASSO - Embedded]
    F --> I[Hyperparameter Optimization]
    G --> I
    H --> I
    I --> J[Refit Selector on Outer Training Set]
    J --> K[Selected Feature Subset]
    K --> L[L2 Logistic Regression]
    L --> M[External Evaluation]
    D --> M
    M --> N[Comparative Analysis]
```

| Experimental parameter | Configuration |
|---|---|
| Outer cross-validation | 5 stratified folds |
| Repetitions | 5 |
| Total outer evaluations | 25 |
| Inner cross-validation | 3 stratified folds |
| Optimization criterion | ROC-AUC |
| Common evaluation classifier | L2 logistic regression |
| Baseline | All 30 original features |
| Random seed | 42 |

Feature selection, standardization and model fitting are performed within the training partitions to prevent data leakage.

### Hyperparameter Optimization

- **mRMR:** number of retained features.
- **RFECV:** number of retained features through recursive elimination and cross-validation.
- **LASSO:** inverse regularization strength C.

---

## Experimental Results

The reported metrics are averaged over the 25 outer cross-validation folds.

### Global Benchmark

| Metric | Baseline | mRMR | RFECV | LASSO |
|---|---:|---:|---:|---:|
| Mean number of features ↓ | 30 | 20.60 | 20.40 | **17.32** |
| Dimensionality reduction ↑ | 0% | 31.33% | 32.00% | **42.27%** |
| ROC-AUC ↑ | 0.9950 | **0.9951** | 0.9933 | 0.9938 |
| Accuracy ↑ | **0.9779** | 0.9740 | 0.9712 | 0.9708 |
| Balanced accuracy ↑ | **0.9733** | 0.9685 | 0.9654 | 0.9658 |
| Precision ↑ | **0.9847** | 0.9826 | 0.9800 | 0.9757 |
| Recall ↑ | **0.9557** | 0.9471 | 0.9425 | 0.9463 |
| F1-score ↑ | **0.9696** | 0.9640 | 0.9603 | 0.9602 |
| Mean relevance ↑ | — | 0.2292 | **0.2694** | 0.2260 |
| Mean redundancy ↓ | — | **0.2284** | 0.4005 | 0.2376 |
| D − R criterion ↑ | — | **0.0008** | −0.1311 | −0.0116 |
| Jaccard stability ↑ | — | **0.6002** | 0.5851 | 0.5049 |
| Nogueira stability ↑ | — | **0.2285** | 0.2029 | 0.1991 |

### Information Quality

<p align="center">
  <img src="figures/readme/comparative_information_quality.png" width="85%">
</p>

<p align="center">
  <i>Comparison of mutual information-based relevance and redundancy.</i>
</p>

### Feature Selection Stability

<p align="center">
  <img src="figures/readme/comparative_selection_stability.png" width="85%">
</p>

<p align="center">
  <i>Comparison of Jaccard similarity and chance-corrected Nogueira stability.</i>
</p>

---

## Key Findings

### mRMR — Information Quality

- Highest observed mean ROC-AUC among the three feature selection methods.
- Lowest mean information redundancy.
- Highest observed selection stability.
- Preserves predictive discrimination while reducing dimensionality.

### RFECV — Predictive Relevance

- Highest mean marginal information relevance.
- Greater redundancy among selected features.
- Moderate dimensionality reduction.
- Selection depends on the evaluation estimator.

### LASSO — Parsimony

- Highest mean dimensionality reduction: 42.27%.
- Retains 17.32 features on average.
- Lowest observed optimization and training time among the evaluated selection methods.
- Maintains high predictive discrimination despite stronger dimensionality reduction.

### Common Informative Features

Five features are selected in at least 80% of the outer folds by all three methods.

| Feature | mRMR | RFECV | LASSO |
|---|---:|---:|---:|
| worst texture | 96% | 96% | 100% |
| worst concave points | 100% | 100% | 92% |
| mean concave points | 92% | 88% | 88% |
| worst concavity | 84% | 84% | 88% |
| worst smoothness | 84% | 80% | 92% |

These findings highlight consistent selection patterns across fundamentally different feature selection mechanisms.

They do not establish causal relationships or constitute a validated final feature subset.

---

## Repository Structure

```text
Wisconsin-Diagnostic-Breast-Cancer-Feature-Selection-Benchmark/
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
│   ├── comparative/
│   └── readme/
│
├── results/
│   ├── mrmr/
│   ├── rfecv/
│   ├── lasso/
│   └── baseline_results.csv
│
├── report/
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Reproducibility

Clone the repository:

```bash
git clone https://github.com/mohamedzayd-elfahime/Wisconsin-Diagnostic-Breast-Cancer-Feature-Selection-Benchmark.git

cd Wisconsin-Diagnostic-Breast-Cancer-Feature-Selection-Benchmark
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Execute the notebooks in numerical order to reproduce the experimental workflow.

The individual experiments export their results as CSV files, allowing comparative analyses without repeating the model training procedures.

---

## Scientific Report

The accompanying scientific report provides a detailed description of:

- Theoretical foundations and mathematical formulations.
- Exploratory data analysis.
- Feature selection pipelines.
- Experimental methodology.
- Comparative results and scientific interpretation.
- Conclusions and methodological limitations.

<p align="center">
  <a href="report/Rapport_scientifique_WDBC_enrichi.pdf">
    <img src="https://img.shields.io/badge/Scientific_Report-Read_PDF-B31B1B?style=for-the-badge">
  </a>
</p>

## Conclusion

The experimental results demonstrate that feature selection should not be assessed solely through predictive performance.

mRMR provides a favorable balance between predictive discrimination, information quality and selection stability, while LASSO offers greater dimensionality reduction and computational efficiency.

RFECV identifies highly relevant features but exhibits greater information redundancy under the evaluated configuration.

The results emphasize the multidimensional nature of feature selection and the importance of selecting an appropriate method according to the objectives of the data mining process.

These conclusions remain specific to the dataset, evaluation classifier and experimental configurations considered. The observed differences do not establish statistical superiority.

---

## Authors

| Author |
|---|
| ELFAHIME Mohamed Zayd |
| Aoutmani Mohamed Amine |
| Wassim Mchichi |

**Academic Supervisor:** Prof. Mohamed Hosni

**Academic Year:** 2026–2027

**Research Area:** Data Mining and Knowledge Discovery

---

## References

1. Peng, H., Long, F., & Ding, C. (2005). Feature selection based on mutual information: Criteria of max-dependency, max-relevance, and min-redundancy. IEEE TPAMI. [DOI](https://doi.org/10.1109/TPAMI.2005.159)

2. Guyon, I., Weston, J., Barnhill, S., & Vapnik, V. (2002). Gene selection for cancer classification using support vector machines. Machine Learning. [DOI](https://doi.org/10.1023/A:1012487302797)

3. Tibshirani, R. (1996). Regression shrinkage and selection via the Lasso. JRSS Series B. [DOI](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x)

4. Nogueira, S., Sechidis, K., & Brown, G. (2018). On the stability of feature selection algorithms. JMLR. [Article](https://jmlr.org/papers/v18/17-514.html)

---

<p align="center">
  <i>Academic research project in Data Mining and Knowledge Discovery.</i>
</p>

<p align="center">
  This project is intended for research and educational purposes, not clinical diagnosis.
</p>
