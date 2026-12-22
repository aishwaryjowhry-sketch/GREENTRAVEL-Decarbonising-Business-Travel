# GREENTRAVEL: Decarbonising Business Travel

Celonis sustainability capstone by Aishwary Datt Jowhry (IIT Guwahati).
It analyses 65,289 business trips and proposes a travel roadmap towards Net Zero by 2030.

## Contents
- `notebooks/` : data cleaning, process-mining features and `HighCarbon` classifiers
- `reports/` : analysis and recommendations deck
- `data/` : trip data, event logs and attributes (largest log gzipped)
- `docs/` : capstone brief and ML challenge handbook

The scenario and data are fictional, per the capstone brief.

## Headline findings (from the deck)
- 178,090 t CO2e total footprint
- Business and First Class: 44.8% of emissions from 24.5% of trips
- Oceania-origin trips: 50.2% of emissions

## Model status
**Known leakage.** The handbook prohibits `Departure_CO2e`, `Return_CO2e`, `Hotel_CO2e`, `Spend_CO2e` and `TotalCO2e`
as features. The current notebook trains on CO2e columns, so its validation ROC-AUC (close to 1.0) is not valid.
The submission model (Random Forest) has validation recall of 0.32 at a 0.5 threshold.

## Run
`pip install -r requirements.txt`, then run the notebook from the `notebooks/` folder.
