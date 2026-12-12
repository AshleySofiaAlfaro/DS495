# Factors Associated with Cognitive Decline Among Hypertensive Adults in Hawaii

This project was completed for **DS-495 Data Science Directed Research**. It builds on the analysis I started with the Advanced Computing Student Collaborative (ACSC) @ Pacific.

I used survey data from the CDC's Behavioral Risk Factor Surveillance System (BRFSS) to look at who reports subjective cognitive decline (SCD) among adults aged 45 and older in Hawaii. The data covers 19,112 adults from five survey years (2011, 2015, 2017, 2021, and 2023), including 8,887 adults with high blood pressure. I compared adults with and without high blood pressure (and all adults to act as a baseline) across factors like age, income, employment, general health, depression, and other health conditions. Depression, poor general health, and being unable to work were most linked to SCD in every group. High blood pressure on its own was no longer linked to SCD once these other factors were taken into account.

**Why it matters:** Hypertension is a known risk factor for cognitive decline. In Hawaii, 18.6% of adults aged 45 and older report SCD [[1](https://www.alz.org/getmedia/a054a039-341e-4503-97a1-44e8be02e942/hawaii-cog-brfss-fact-sheet.pdf)]. With Hawaii's diverse population, examining this relationship locally may provide extra insights into factors associated with SCD. 

---

## Research Questions

**Primary:** Which factors are most associated with reported SCD among hypertensive adults in Hawaii?

**Secondary:**
1. Do the factors most associated with SCD differ by hypertension status?
2. Which groups of characteristics have a high prevalence of SCD?

---

## Data

All of the data comes from the CDC's Behavioral Risk Factor Surveillance System (BRFSS). I only used the survey years that included questions on both hypertension and cognitive decline.

| Item | Details |
|----|----|
| **Source** | CDC's BRFSS, [https://www.cdc.gov/brfss/](https://www.cdc.gov/brfss/) |
| **Years / coverage** | 2011, 2015, 2017, 2021, and 2023; Hawaii only; adults aged 45+ |
| **Unit of observation** | One BRFSS survey respondent |
| **Sample size** | 19,112 respondents after cleaning (8,887 hypertensive and 10,225 non-hypertensive) |
| **Outcome** | Self-reported subjective cognitive decline (`Cog_Decline`: yes or no), based on confusion or memory loss that is happening more often or getting worse in the past 12 months |
| **Predictors** | 19 factors in three groups:<br>**Demographics and socioeconomic status:** age, sex, race, education, employment, income, health insurance, medical cost barriers<br>**Health conditions:** diabetes, high cholesterol, heart attack, heart disease, stroke<br>**Overall health and lifestyle:** general health, physical activity, BMI, smoking, heavy drinking, depression |
| **Grouping variable** | Hypertension status (`High_BP`), used to run analyses separately for hypertensive and non-hypertensive adults |
| **Survey design variables** | Survey weight (`LLCPWT`), stratum, and primary sampling unit (`PSU`), used to account for BRFSS's complex survey design |

### Data Availability

**Included:** The original BRFSS survey files (`.XPT`) are too large to upload to this repository, so parquet versions of each year are included in `data/raw/`, along with the cleaned datasets (`BRFSS_numeric.parquet` and `BRFSS_labeled.parquet`) in `data/`. BRFSS is a public CDC dataset, so these files may be shared under the CDC's terms of use for BRFSS data: [https://www.cdc.gov/brfss/](https://www.cdc.gov/brfss/).

To start from the original files, download each year's file (e.g., `LLCP2011.XPT`) from the CDC link above and save it in `data/raw/`. The first cell of `preprocess/cleaning.ipynb` converts each `.XPT` file to the parquet format used in this project.

---

## Methods

![Methodology Flowchart](media/methods_flowchart.png)

[![VS Code][vscode-shield]][vscode-url]
[![Python][python-shield]][python-url]
[![Jupyter][jupyter-shield]][jupyter-url]

**Approach:** The goal is to find which factors are associated with SCD, not to predict who will have it, so I used association methods (tests, odds ratios) and clustering instead of a predictive model with a train/test split. I first described the data, then tested and ranked each factor, then used clustering to find high-prevalence groups and logistic regression to estimate adjusted effects. Everything was run separately for all adults, hypertensive adults, and non-hypertensive adults so I could compare them.

| Model / technique | What it answered | Outcome | Predictors / features | How it was evaluated |
|----|----|----|----|----|
| Survey-weighted percentages | Context for all questions | Reported SCD (yes/no) | 19 factors (demographics and socioeconomic status, health conditions, overall health and lifestyle) | Weighted % of SCD within each category (descriptive only) |
| Rao-Scott chi-square + Cramér's V | Primary RQ, Secondary RQ 1 | Reported SCD (yes/no) | Same 19 factors | Adjusted p-values (< 0.05) for significance; Cramér's V for strength; factors ranked by V |
| K-Modes clustering | Secondary RQ 2 | None (unsupervised) | Age group, race, income, employment, general health, depression, high cholesterol, heart disease, physical activity | Cost and silhouette scores for k = 2 to 8; profile and weighted % SCD of each cluster |
| Survey-weighted logistic regression | Primary RQ, Secondary RQ 1 | Reported SCD (yes/no) | Age group, race, sex, employment, depression, high blood pressure, high cholesterol, heart disease, physical activity, medical cost barriers, diabetes, BMI, smoking | Adjusted odds ratios with 95% CIs and p-values; crude vs. adjusted odds ratio for hypertension |

**Key decisions:**
- **Survey weights and design:** BRFSS has a complex survey design, so all percentages use the survey weights, and the tests and models use the strata and PSUs for standard errors. Subgroups were analyzed with the full survey design kept in.
- **Age 45+:** The cognitive decline question is only asked of adults 45 and older.
- **Missing data:** Respondents missing the outcome were dropped, since the missing responses were not concentrated in one group and the outcome can't be reasonably filled in. Categorical predictors were filled in with the mode within each survey year only when 5% or less was missing. Variables with too much missing data (`_PHYS14D`, `_MENT14D`, `BPMEDS1`) were dropped, and remaining incomplete rows were removed (final n = 19,112).
- **Sparse categories:** Small education and unemployment categories were combined. Race was kept separate in the descriptive analysis and tests, but Black and AI/AN were combined into "Other" in the logistic models, which are split by hypertension status.
- **Choice of k:** I used k = 5 for both groups, chosen separately for hypertensive and non-hypertensive adults. Silhouette scores were low (about 0.08 to 0.09 at k = 5), so the clusters are rough profiles and not clearly separated groups.

---

## Results

**Poster:** [media/DS495_poster.pdf](media/DS495_poster.pdf)

### Groups with a high prevalence of SCD
- The clusters with the highest prevalence among all adults (18.5%) and non-hypertensive adults (15.4%) were made up of retired adults aged 75+.
- Among hypertensive adults, the highest-prevalence cluster (27.9%) was made up of employed adults aged 55-64.

### Factors associated with SCD
- Depression, general health, and employment status were associated with SCD in every group. 
- Depression had the largest adjusted odds of SCD (OR ≈ 3.5), followed by being unable to work (OR ≈ 2.4), in all groups.
- Hypertension was associated with SCD before adjustment (OR = 1.32), but not after adjusting for the other factors (OR = 0.94).

### What this suggests
- The hypertensive adults with a high prevalence of SCD tend to be younger and still working compared to the high-prevalence groups of non-hypertensive adults and all adults.
- Since the association with hypertension went away after adjustment, other factors probably explain much of the difference.
- Depression, general health, and employment status were associated with SCD throughout, which suggests that mental health, overall health, and socioeconomic status should be considered alongside SCD in Hawaii.
- Local clinics and public health programs could consider adding mental health screening and memory check-ins to routine hypertension care, and these should include midlife adults and not only older patients.

---

## Limitations

When reading these results, keep in mind that:
1. Some demographic and cluster groups have small sample sizes, which can make their estimates less stable.
2. BRFSS is self-reported, so the results may be affected by recall and reporting bias.
3. The data is cross-sectional, so the results show associations and not causes.

---

## Repository Structure

```text
DS495/
├── analysis/
│   ├── 01_inferential_statistics.ipynb  # descriptive stats, chi-square, Cramér's V
│   └── 02_machine_learning.ipynb        # K-Modes clustering, logistic regression
│
├── data/
│   ├── raw/                             # parquet versions of the BRFSS files
│   │   
│   ├── BRFSS_numeric.parquet            # cleaned data (numeric codes)
│   └── BRFSS_labeled.parquet            # cleaned data (readable labels)
│
├── media/
│   ├── DS495_poster.pdf                 # research poster
│   └── methods_flowchart.png            # methodology flowchart
│
├── preprocess/
│   ├── 01_cleaning.ipynb                # filtering, missing data, imputation
│   ├── 02_labeling.ipynb                # numeric codes to labels
│   └── mapping.py                       # recoding dictionaries
│
├── README.md                            # project overview
└── requirements.txt                     # Python dependencies
```

---

## How to Reproduce

**1. Clone the repository**

```bash
git clone https://github.com/AshleySofiaAlfaro/DS495.git
cd DS495
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate   # On Windows, use: venv\Scripts\activate
```

**3. Install the dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the notebooks in this order**

1. `preprocess/cleaning.ipynb`
2. `preprocess/labeling.ipynb`
3. `analysis/01_inferential_statistics.ipynb`
4. `analysis/02_machine_learning.ipynb`

The cleaned data files are already included in `data/`, so you can also skip straight to the notebooks in `analysis/`. Select the virtual environment you just created as the kernel when you open them.

> **Note:** The static plots are exported with `kaleido`, which needs Chrome or Chromium installed. If you get an error when a plot is displayed, run `plotly_get_chrome` in your terminal.

## Acknowledgements

A huge thank you to my DS-495 professor, Dr. Amber Camp, for all the feedback and assistance! I would also like to thank the CDC BRFSS program for providing the data, and to ACSC for serving as the foundation for this project.

<!-- Badges -->
[vscode-shield]: https://img.shields.io/badge/visual%20studio%20code-0085D0?style=for-the-badge
[vscode-url]: https://code.visualstudio.com/
[python-shield]: https://img.shields.io/badge/python-306998?style=for-the-badge&logo=python&logoColor=ffffff
[python-url]: https://www.python.org/
[jupyter-shield]: https://img.shields.io/badge/jupyter-fc722d?style=for-the-badge&logo=jupyter&logoColor=ffffff
[jupyter-url]: https://jupyter.org/