### Hi, I'm Peter D. Hart, PhD 👋

**Quantitative Methodologist | Psychometrics, Biometrics, Health Sciences & Open-Science R Software**

I develop transparent, zero-dependency **R Shiny** tools and interactive data-visualization workflows designed to uncover hidden subgroup bias, measurement error, and rater drift in behavioral, clinical, and health research.

---

### Open-Science Reliability & Agreement Suite

| Software Tool | Domain & Purpose | Live Web App | Zenodo Archive |
| :--- | :--- | :--- | :--- |
| **[`LoAapp`](https://github.com)** | Continuous method comparison, subgroup Bland-Altman Limits of Agreement (LoA), proportional bias, `ICC(2,1)`/`ICC(3,1)`, `SEM`, `MDC95`, and Lin's `CCC` | [Launch App](https://peterhart-loaapp.share.connect.posit.cloud) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25342567.svg)](https://doi.org/10.5281/zenodo.25342567) |
| **[`CatAgreeApp`](https://github.com)** | Pairwise ($R=2$) and multi-rater ($R \ge 3$) categorical subgroup agreement, 2-way mosaic plots, Gwet's `AC1`/`AC2`, weighted $\kappa$, Krippendorff's $\alpha$, and symmetry testing | [Launch App](https://peterhart-catagreeapp.share.connect.posit.cloud) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25348445.svg)](https://doi.org/10.5281/zenodo.25348445) |

---

### Quick Local Launch in RStudio (Privacy-First Mode)
Researchers working with confidential or HIPAA-protected clinical data can run either dashboard 100% locally on their own machine with zero external data transmission:

```r
install.packages(c("shiny", "plotly"))

# Continuous Subgroup Bland-Altman & Reliability Analyzer
shiny::runGitHub("LoAapp", "peterdhart")

# Categorical Subgroup Agreement & Mosaic Analyzer
shiny::runGitHub("CatAgreeApp", "peterdhart")
```

---

### Research Focus & Methods
* **Subgroup Psychometrics & Measurement Error:** Identifying demographic, clinical, and contextual moderators masked by aggregate reliability coefficients.
* **Interactive Statistical Graphics:** Translating complex variance decompositions, proportional bias diagnostics, and contingency residuals into browser-based visual tools.
* **Reproducible Base-R Computing:** Engineering transparent statistical engines verified against reference CRAN packages (`irrCAC`, `psych`, `vcd`) without heavy dependency chains.
