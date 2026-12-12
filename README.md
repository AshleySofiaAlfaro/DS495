# Factors Associated with Cognitive Decline Among Hypertensive Adults in Hawaii

This project was completed for **DS-495 Data Science Directed Research**. It builds on the analysis I started with the Advanced Computing Student Collaborative (ACSC) @ Pacific.

## Background

In Hawaii, 18.6% of adults aged 45 and older report subjective cognitive decline (SCD) [[1]](https://www.alz.org/getmedia/a054a039-341e-4503-97a1-44e8be02e942/hawaii-cog-brfss-fact-sheet.pdf).

- Hypertension is a known risk factor for cognitive decline and a major public health concern.
- In Hawaii, Native Hawaiian, Pacific Islander, and Filipino adults, as well as low-income adults, have high rates of hypertension [[2]](https://www.cdc.gov/heart-disease-and-stroke-data/data-vis/hi-healthy-now.html).

Past research on hypertension and cognitive decline has found mixed results across different populations, so the relationship between them is still not fully understood. Hawaii has a very diverse population that may be underrepresented in national studies, so looking at this relationship locally could help show which factors are linked to SCD among Hawaii adults.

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
| **Source** | CDC Behavioral Risk Factor Surveillance System (BRFSS), [https://www.cdc.gov/brfss/](https://www.cdc.gov/brfss/) |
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

- **Descriptive analysis:** Survey-weighted percentages of reported SCD across each factor.
- **Inferential analysis:** Survey-adjusted (Rao-Scott) chi-square tests and Cramér's V to rank how strongly each factor is associated with SCD, for all adults, hypertensive adults, and non-hypertensive adults.
- **Machine learning:** K-Modes clustering to find groups of characteristics with a high prevalence of SCD, and survey-weighted logistic regression to estimate adjusted odds ratios.

---

## Results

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

You can view the poster [here](media/DS495_poster.pdf)!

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
│   │   ├── 2011BRFSS.parquet
│   │   ├── 2015BRFSS.parquet
│   │   ├── 2017BRFSS.parquet
│   │   ├── 2021BRFSS.parquet
│   │   └── 2023BRFSS.parquet
│   ├── BRFSS_numeric.parquet            # cleaned data (numeric codes)
│   └── BRFSS_labeled.parquet            # cleaned data (readable labels)
│
├── media/
│   ├── DS495_poster.pdf                 # research poster
│   └── methods_flowchart.png            # methodology flowchart
│
├── preprocess/
│   ├── cleaning.ipynb                   # filtering, missing data, imputation
│   ├── labeling.ipynb                   # numeric codes to labels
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