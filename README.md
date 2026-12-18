# Healthcare Data Analyst | Biostatistics & Medical ML

I turn clinical and healthcare data into statistics you can put in a paper, a report or a business decision: **Table 1, hypothesis tests, regression, survival analysis, risk models and dashboards**. Clear methods, honest limitations, reproducible code.

Open to freelance projects for researchers, clinicians, clinics and health-tech teams.

📧 **eveslayer420@gmail.com** &nbsp;|&nbsp; 🐙 [github.com/semiautomatic2](https://github.com/semiautomatic2) &nbsp;|&nbsp; 📊 [Tableau Public dashboard](https://public.tableau.com/app/profile/eva.berestova/viz/Healthcarefinancialsdashboard/Dashboard1?publish=yes)

---

## What I can help with

| You have | I deliver |
|---|---|
| A spreadsheet from a study and a deadline for the paper | **Statistical analysis for a publication**: Table 1, t-test / Mann-Whitney / chi-square, effect sizes with 95% CI, figures, a methods paragraph and a results section you can edit |
| A question like "which factors affect the outcome?" | **Regression models** (linear, logistic, Cox) with adjusted effects, model checks and a plain-language interpretation |
| Patient follow-up data with deaths or dropouts | **Survival analysis**: Kaplan-Meier curves, log-rank test, Cox regression, proportional-hazards checks |
| Hospital or registry data and a need to find high-risk patients | **Risk and readmission models**: validated on held-out data, with ROC, calibration and a practical "who to call first" table |
| A classification task (diagnosis support, screening) | **Medical machine learning** with leakage-free pipelines, class-imbalance handling and honest metrics |
| Messy tables from several sources | **Data cleaning and SQL / PostgreSQL databases**, automated loaders (ETL), data-quality checks |
| Numbers nobody reads | **Dashboards in Tableau** and clean reports for managers and clinicians |

**How I work:** you describe the question and send the data → I confirm the plan, the methods and the deadline before starting → you receive the report, the figures and the code that reproduces every number → one round of corrections is included.

**Why you can trust the results:** every project below states its limitations, shows what the data can and cannot prove, and runs from a single command. I do not oversell: a model with a modest AUC is reported as modest. I am happy to work under an NDA; please send de-identified data only.

---

## Featured projects

| Project | What it solves | Highlights |
|---|---|---|
| 🏥 [**healthcare_financials_postgres**](https://github.com/semiautomatic2/healthcare_financials_postgres) | Turning raw public filings into a clean analytical database and a dashboard | PostgreSQL schema, Python ETL from SEC EDGAR, window-function SQL, data-quality checks, live Tableau dashboard |
| 🩺 [**diabetes_readmission_risk**](https://github.com/semiautomatic2/diabetes_readmission_risk) | Who is readmitted within 30 days, and can a transparent model flag them before discharge? | ~70,000 patients, Table 1, logistic regression, ROC and calibration on a hold-out set, follow-up scenario for the top 10% risk |
| 🫁 [**lung_cancer_survival_analysis**](https://github.com/semiautomatic2/lung_cancer_survival_analysis) | How do sex and performance status affect survival with censored data? | Kaplan-Meier, log-rank test, Cox regression, proportional-hazards check |
| 👶 [**maternal_smoking_birthweight_stats**](https://github.com/semiautomatic2/maternal_smoking_birthweight_stats) | The standard "two groups plus adjustment" analysis for a medical paper | Table 1, assumption checks, Welch t-test and Mann-Whitney, odds ratios, adjusted linear and logistic regression |

More machine-learning work: [breast_cancer_mlp](https://github.com/semiautomatic2/breast_cancer_mlp) (neural-network classification of breast tumours) and [schizophrenia_knn](https://github.com/semiautomatic2/schizophrenia_knn) (k-NN with SMOTE in a leakage-free pipeline).

All projects use **open data only** and can be reproduced with `pip install -r requirements.txt` and one command.

---

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white)

- **Statistics:** SciPy, statsmodels, lifelines, pingouin (tests, GLM, survival analysis, effect sizes)
- **Machine learning:** scikit-learn (logistic regression, k-NN, MLP, gradient boosting), SMOTE, cross-validation, calibration
- **Data:** pandas, NumPy, SQL / PostgreSQL (window functions, CTEs), Docker
- **Visualisation:** matplotlib, seaborn, Tableau

---

## 🇷🇺 По-русски

**Healthcare Data Analyst | Биостатистика и медицинский ML.** Превращаю медицинские данные в понятные результаты: Таблица 1, статистические тесты, регрессия, анализ выживаемости, модели риска и дашборды. Пишу воспроизводимый код и честно указываю ограничения.

**С чем могу помочь**
- статистическая обработка данных для статьи, диссертации или отчёта (Таблица 1, t-критерий / Манна-Уитни / хи-квадрат, ОШ и ОР с доверительными интервалами, графики, текст разделов «Методы» и «Результаты»);
- регрессионные модели: линейная, логистическая, Кокса;
- анализ выживаемости (Каплан-Майер, лог-ранг, регрессия Кокса);
- модели риска (например, повторная госпитализация) с проверкой качества и калибровки;
- медицинское машинное обучение без утечки данных;
- очистка данных, базы PostgreSQL и дашборды Tableau.

**Как работаю:** вы описываете задачу и присылаете данные → я согласовываю план, методы и сроки → вы получаете отчёт, графики и код, который воспроизводит каждую цифру → одна итерация правок включена. Готова работать по NDA; присылайте, пожалуйста, только обезличенные данные.

**Контакты:** eveslayer420@gmail.com · [GitHub](https://github.com/semiautomatic2)

