# Bangladesh Epidemic Modeling: Data Analysis and SIR Model

Data analysis and mathematical modeling of the **Omicron wave (Jan-Mar 2022) in Bangladesh**, combining
data cleaning, SIR model fitting, numerical methods and dynamical systems analysis.

## Objectives
- Clean and explore COVID-19 case data for Bangladesh
- Fit an SIR model and estimate transmission parameters
- Compare Euler and RK4 numerical solvers
- Analyze equilibria and stability of the SIR system

## Data
[Our World in Data](https://ourworldindata.org/coronavirus) COVID-19 compact dataset (Bangladesh, 2020-2026).

## Tools
Python, pandas, NumPy, SciPy, SymPy, Matplotlib, Google Colab

## Key Results
- **Data:** Bangladesh had several waves; the two largest (Delta, Aug 2021 and Omicron, Jan 2022) peaked at about 14,000 daily cases (7-day average).
- **SIR fit:** fitted to the Omicron wave with RMSE of 1,843 cases (peak about 183,000 on the active-case proxy).
  Effective R0 = **1.94**, infectious period about 5.2 days.
- **Numerical methods:** estimated convergence order **1.01 for Euler** and **3.90 for RK4**, matching theory (1 and 4).
- **Stability:** disease-free equilibria are unstable when s > 1/R0 = 0.52; the analytic peak (184,166) matches the simulated peak (184,163).

## Figures
![Daily cases](eda_cases.png)
![SIR fit](sir_fit.png)
![Convergence](convergence.png)
![Phase portrait](phase_portrait.png)
## Limitations
- R0 is an effective value for this wave, not the intrinsic R0 of Omicron.
- N_eff is far below the true population because reported cases undercount infections.
- Active cases are approximated by a 14-day rolling sum, which does not match the model's infectious period.

## Future work
Parameter confidence intervals, SEIR model, and dengue transmission modeling for Bangladesh.

## Files
- `bangladesh_epidemic_modeling.ipynb`: full analysis (data cleaning, SIR fit, Euler vs RK4, stability analysis)

## Author

**Santa Islam Shorme**
BSc Mathematics student, National University, Bangladesh

- 💼 LinkedIn: [santa-islam-shorme](https://www.linkedin.com/in/santa-islam-shorme)
- 🌐 Portfolio: [santaislam.web.app](https://santaislam.web.app)
- 📊 Kaggle: [santaislamshorme](https://www.kaggle.com/santaislamshorme)
