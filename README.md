# Multiple Linear Regression Modeling of Anti-Müllerian Hormone (AMH) Levels in Polycystic Ovary Syndrome (PCOS)

Statistical analysis and multiple linear regression modeling evaluating clinical predictors of serum Anti-Müllerian Hormone (AMH) levels in women assessed for Polycystic Ovary Syndrome (PCOS).

📊 **[View Interactive HTML Report](https://htmlpreview.github.io/?https://github.com/javierpramos6/pcos-amh-linear-modeling/blob/main/reports/amh_pcos_regression.html)** | 📄 **[View PDF Report](reports/amh_pcos_regression.pdf)**

## Overview
This project explores the relationship between AMH concentration and key clinical variables—age, body mass index (BMI), menstrual cycle regularity, total antral follicle count, and PCOS diagnosis—with particular focus on interaction effects between PCOS status and follicle count.

## Key Findings
- **Response Transformation:** Box-Cox analysis ($\lambda \approx 0$) confirmed the necessity of a natural logarithmic transformation ( $\log(\text{AMH})$ ) to correct right-skewness and heteroscedasticity in raw AMH concentrations.
- **Significant Interaction (`PCOS × Follicles`):** Partial $F$-tests across nested models retained the interaction between PCOS diagnosis and total follicle count ($p = 0.0002$).
  - **Without PCOS:** Follicle count exhibits a significant positive association with $\log(\text{AMH})$ ($\hat{\beta} = 0.0435$, $p = 2.82 \times 10^{-6}$).
  - **With PCOS:** The slope flattens to near zero ($\hat{\beta} = -0.0055$, $p = 0.555$), indicating that baseline elevation associated with PCOS dominates over incremental follicle count.
- **Other Clinical Predictors:** Age shows a negative effect on AMH ($p = 0.0011$), irregular menstrual cycles are associated with higher AMH levels ($p = 0.0084$), and BMI shows no statistically significant effect ($p = 0.746$).

## Repository Structure
```text
├── analysis/
│   └── amh_pcos_regression.Rmd             # Full R Markdown source code and statistical workflow
├── data/
│   └── PCOS_data_without_infertility.xlsx  # Clinical dataset (Kaggle, Kottarathil 2020)
├── reports/
│   ├── amh_pcos_regression.html            # Compiled interactive HTML report
│   └── amh_pcos_regression.pdf             # Compiled PDF report
├── LICENSE
└── README.md
```

## Requirements & Reproducibility
To reproduce the HTML report locally in R ($\ge 4.2$) without requiring a LaTeX installation, run the following commands from the repository root:

```r
install.packages(c("readxl", "dplyr", "tidyr", "tibble", "ggplot2", "patchwork", "MASS", "car", "knitr", "rmarkdown"))
rmarkdown::render(
  input = "analysis/amh_pcos_regression.Rmd",
  output_format = "html_document",
  output_dir = "reports",
  intermediates_dir = tempdir()
)
```

*(Optional: to also compile the PDF report, set `output_format = "pdf_document"` if you have a local TeX distribution such as TinyTeX or TeX Live installed).*


## Data Source & References
- Kottarathil, P. (2020). *Polycystic Ovary Syndrome (PCOS)*. Kaggle. [https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos](https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos)
- Carmona, F. (2024). *Modelos lineales*. Universitat de Barcelona. [https://www.ub.edu/stat/docencia/EADB/Modelos%20lineales.pdf](https://www.ub.edu/stat/docencia/EADB/Modelos%20lineales.pdf)
- Faraway, J. J. (2014). *Linear Models with R* (2nd ed.). CRC Press.