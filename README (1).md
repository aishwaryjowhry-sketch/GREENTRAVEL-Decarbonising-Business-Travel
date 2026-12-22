# GREENTRAVEL: Decarbonising Business Travel

Celonis Summer Analytics 2026 capstone by **Aishwary Datt Jowhry**, Chemical Engineering, IIT Guwahati.

The project has two parts: a sustainability analysis that turns travel data into a Net Zero by 2030 roadmap, and a model that predicts high-carbon business trips. The scenario and data are fictional, as stated in the capstone brief.

## Business questions
1. What is the current carbon footprint?
2. How do regions compare?
3. Where are the emission hotspots?
4. What are the process pain points?
5. Which policy changes should be made?

## Key findings (from the deck)
| Measure | Value |
|---|---|
| Total footprint | 178,090 t CO2e |
| Trips | 65,289 |
| Travel spend | $140.5M |
| Business + First Class | 44.8% of emissions, 24.5% of trips |
| Oceania-origin trips | 50.2% of emissions |
| Sales | 33.8% of emissions |
| Customer visits + conferences | 78.6% of emissions |
| Out-of-policy trips | 43.5% higher emissions per trip |

## Recommendations
1. **Default to Economy:** estimated 24.9% CO2e reduction.
2. **Default to EV/hybrid rentals:** estimated 3.3% reduction.
3. **Add approval for bookings under 14 days out:** targets out-of-policy trips.

Roadmap: foundation (0–6 months), policy (6–18), fleet and scale (18–30), reporting and refinement (30–48).
These estimates come from the deck's analysis, not from the notebook.

## Modelling approach
1. Data quality checks, duplicate removal and missing-value imputation.
2. Outlier and correlation plots.
3. Process features from the event logs (event counts, activities, steps, timing).
4. Median imputation and one-hot encoding.
5. Stratified 80/20 split (seed 42).
6. Random Forest, Extra Trees, XGBoost and CatBoost, compared by ROC-AUC.
7. 5-fold stratified cross-validation and submission with Random Forest.

## Known limitations
- **Target leakage:** the handbook prohibits the CO2e columns as features, but the notebook trains on CO2e columns. Its ROC-AUC (close to 1.0) is therefore not valid.
- Features missing from the private test set are filled by imputation at prediction time.
- The Random Forest has validation recall of 0.32 at a 0.5 threshold.

**Next steps:** remove prohibited columns, check train and test have matching features, re-evaluate, then tune the threshold.

## Repository structure
```
data/        trip data, event logs, event attributes
docs/        capstone brief, README and ML handbook
notebooks/   analysis and modelling notebook
reports/     presentation deck
```

## How to run
```bash
pip install -r requirements.txt
pip install notebook
cd notebooks
jupyter notebook greentravel_high_carbon.ipynb
```
Outputs (metrics, figures, model and `submission.csv`) are written inside `notebooks/`.

## Tools
Celonis, Python, pandas, scikit-learn, XGBoost, CatBoost, Matplotlib, Seaborn.
