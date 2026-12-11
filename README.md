# Factors Associated with Cognitive Decline Among Hypertensive Adults in Hawaii

This project is completed as part of the **DS-495** Data Science Directed Research course, expanding upon the analysis I did for the Advanced Computing Student Collaborative (ACSC) @ Pacific.

---

## Research Questions
**Primary**: What factors are most associated with reported cognitive decline among hypertensive adults in Hawaii?

**Secondary:**
1. Do the most associated factors with reported cognitive decline differ by hypertension status?
2. What group of characteristics have a high prevalence of reported cognitive decline?

---

## Data
All data used is from the CDC's Behavioral Risk Factor Surveillance System (BRFSS). For the purposes of this project, I only analyzed the survey years that had variables for both hypertension status and cognitive decline, which are are 2011, 2015, 2017, 2021, and 2023.  

### Data Access

BRFSS data is publicly available through the CDC: [https://www.cdc.gov/brfss/](https://www.cdc.gov/brfss/)

The original survey data are in SAS Transport (.XPT) format. Due to file size exceeding 1 GB each, I am unable to push those files to the repository.

## Methods

![Methodology Flowchart](media/DS495-methods.png)

## Results

Depression, general health, and employment status were consistently associated with cognitive decline.

## Limitations

## Repository Structure

## How to Reproduce

Clone repository

```bash
git clone https://github.com/AshleySofiaAlfaro/DS495/tree/main
cd DS495
```

Create and acitivate a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # On Windows, use: venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```