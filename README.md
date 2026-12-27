<div align="center">

# Why Do KKBox Users Churn?

### Churn analysis of 970,960 music-streaming subscribers

Which users leave a subscription service, and what sets them apart: age, sign-up method, city and gender.

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20seaborn-3776AB?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square)
![Users](https://img.shields.io/badge/users-970%2C960-informational?style=flat-square)

<br>

<img src="demo.gif" width="720" alt="Churn charts: overall churn, churn by age group, and churn by sign-up method">

</div>

---

## Key findings

About **9% of users churned** (8.99%). Who leaves most:

| Factor | What the data shows |
|---|---|
| **Age** | Younger users leave the most. Under 18: over 25% churn. Ages 18 to 25: about 17%. Every older group: about 9% to 11% |
| **Sign-up method** | Method 4 loses 23.1% and method 3 loses 17.2%, against 12.7% for method 9 and just 4.5% for method 7. The difference is statistically significant (chi-square test, p < 0.0001) |
| **City** | City codes 21, 12 and 8 churn the most (14.7%, 13.9% and 13.5%). City 1, the biggest group with 442,598 users, churns the least (6.4%) |
| **Gender** | No difference among users who list a gender: 13.0% of women and 12.9% of men |

**What to do about it:** focus retention on users under 25, look at the sign-up flows for methods 3 and 4, and find out why a few cities lose more users.

## What to keep in mind

- **Many users have no profile.** 109,993 users have no demographic record, and about 60% of all users list no gender. Users with a missing gender or age churn much less (about 6%), so the findings above describe users who share those details.
- **Age uses a filter.** Ages below 10 or above 100 (mostly an age of 0) are treated as invalid and left out of the age chart.
- **City names are not in the data.** Cities appear only as numeric codes.
- **These are associations, not causes.** The data cannot tell us why a group leaves.

## The data

| File | What it holds |
|---|---|
| `train_v2.csv` | One row per user with a churn label (1 = left, 0 = stayed) |
| `members_v3.csv` | Age, gender, city and sign-up method |

The data comes from Kaggle's [*WSDM – KKBox's Churn Prediction Challenge*](https://www.kaggle.com/c/kkbox-churn-prediction-challenge). The full files are large, so this repo contains only 300-row samples in `data/` to show the columns. To run the full analysis, download the files from Kaggle.

## Tech stack

| Part | Tools |
|---|---|
| Language | Python |
| Analysis | pandas, NumPy, SciPy (chi-square test), scikit-learn (imputation) |
| Charts | seaborn, Matplotlib |
| Environment | Jupyter Notebook |

## Run it

```bash
git clone https://github.com/disha-jais/KKBox-Users-Analysis.git
cd KKBox-Users-Analysis
pip install -r requirements.txt
```

Put the two full files, `train_v2.csv` and `members_v3.csv`, in the `data/` folder, then open the notebook:

```bash
jupyter notebook kkbox_churn_analysis.ipynb
```

The notebook needs the full files. The 300-row samples only preview the columns.

## How the analysis was done

1. **Load and merge** churn labels with member details on the user ID.
2. **Handle missing values** (median for numbers, most common value for text) and filter invalid ages.
3. **Compare churn rates** by gender, city, sign-up method and age group.
4. **Test** whether the sign-up method difference is real (chi-square test).
5. **Recommend** where to focus retention work.

## Roadmap

**Done**
- [x] Merge, clean and explore the data
- [x] Churn rates by age, sign-up method, city and gender
- [x] Significance test for sign-up method

**Ideas for next**
- [ ] Build a churn prediction model
- [ ] Treat users with no profile as their own group, instead of filling gaps
- [ ] Add a verified mapping from city codes to city names
- [ ] Turn the findings into a short slide summary

## Project layout

| Path | What is inside |
|---|---|
| `kkbox_churn_analysis.ipynb` | The analysis: code, charts and written findings |
| `data/` | 300-row samples of the two files |
| `churn_by_age_group.png`, `churn_by_registration.png`, `churn_distribution.png` | Saved charts |
| `requirements.txt` | Python packages |

## Author

Disha Jaiswal, data analyst. [LinkedIn](https://www.linkedin.com/in/disha-jais/) · [GitHub](https://github.com/disha-jais)
