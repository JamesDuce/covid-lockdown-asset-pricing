# Dynamic Asset Pricing with the Weekly Economic Index

**Author:** James Duce  
**Project type:** Applied data science / quantitative economic modeling  
**Core skills:** Python, time-series analysis, Markov chains, simulation, asset pricing, reproducible notebooks, technical writing

## Overview

This project analyzes the macroeconomic and asset-pricing consequences of the COVID-era economic collapse using the Weekly Economic Index (WEI). The notebook converts weekly macroeconomic observations into a discrete-state Markov model, estimates transition probabilities, prices bonds and equity claims under a CRRA stochastic discount factor, and compares baseline versus prolonged-lockdown dynamics through simulation and welfare analysis.

The goal is to turn an economic question into a structured data science workflow: acquire data, define state variables, estimate transition dynamics, build interpretable models, simulate counterfactuals, and communicate the results clearly.

## Why this project is relevant

This project demonstrates several capabilities that are directly relevant to applied data science and alternative-data research roles:

- **Ambiguous question framing:** Translates a broad policy/economic question into a tractable quantitative model.
- **Time-series feature construction:** Converts weekly macroeconomic data into a state-space representation.
- **Panel/state transition modeling:** Estimates a Markov transition matrix and ergodic distribution from observed data.
- **Financial outcome modeling:** Links macroeconomic states to bond yields, equity prices, and price-dividend ratios.
- **Counterfactual simulation:** Compares baseline dynamics against a prolonged-lockdown transition matrix.
- **Technical communication:** Combines code, equations, plots, and written interpretation in a reproducible notebook.

## Methods

1. **Data ingestion**
   - Downloads the Weekly Economic Index from FRED using `pandas_datareader`.
   - Includes an embedded fallback dataset so the notebook remains reproducible without internet access.

2. **State-space construction**
   - Discretizes weekly WEI observations into 20 economic states.
   - Treats the lowest state as the COVID-collapse state.

3. **Transition-matrix estimation**
   - Estimates weekly transition probabilities between states.
   - Computes the ergodic distribution of long-run state probabilities.

4. **Asset-pricing model**
   - Defines state-level consumption as an exponential function of WEI.
   - Constructs a CRRA stochastic discount factor.
   - Prices zero-coupon bonds and a Lucas-tree equity claim.

5. **Counterfactual simulation**
   - Modifies the COVID-state transition probability to represent a 52-week expected lockdown duration.
   - Simulates 25-year economic paths under baseline and lockdown regimes.

6. **Welfare and policy analysis**
   - Compares long-run consumption, state probabilities, life-year valuation, and Rawlsian welfare considerations.

## Repository contents

| File | Description |
|---|---|
| `asset_pricing_covid_lockdown.ipynb` | Main notebook with code, plots, equations, and written analysis |
| `requirements.txt` | Python dependencies |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook asset_pricing_covid_lockdown.ipynb
```

The notebook attempts to download data from FRED. If the download fails, it automatically falls back to an embedded historical WEI series.

## Suggested interview walkthrough

In an interview, I would walk through this project as an example of end-to-end analytical ownership:

1. I started with a broad economic question and converted it into a model with measurable states and outcomes.
2. I used weekly data to estimate transition dynamics rather than assuming them by hand.
3. I linked state dynamics to financial quantities: bond yields, equity prices, and price-dividend ratios.
4. I simulated a counterfactual policy scenario and interpreted both economic and welfare implications.
5. I documented the modeling assumptions, equations, and limitations directly in the notebook.

## Limitations and improvements

This was originally completed as an academic final project, so several improvements would make it stronger as a professional artifact:

- Add formal train/test validation for transition dynamics.
- Include sensitivity analysis over risk aversion, discount factors, and state discretization choices.
- Refactor repeated logic into typed Python functions.
- Add unit tests for transition-matrix construction and bond-pricing recursion.
- Add clearer source citations for epidemiological and life-year assumptions.
- Convert the notebook into a short technical white paper for non-technical readers.

