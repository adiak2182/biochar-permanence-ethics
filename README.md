# Biochar permanence: validation on unseen studies and ethical crediting analysis

Code for: "Scientific Responsibility, Epistemic Uncertainty, and Environmental Ethics in
Biochar Carbon-Credit Certification: Predicting Permanence Across Unseen Studies"
(Adithyan K, G. Kirubhavathi).

## Contents
- `biochar_permanence_v2.ipynb`: full reproducible pipeline (labels, validation, intervals,
  crediting rules, accountability metrics). Runs in Google Colab, about 1 minute.
- `[original notebook name].ipynb`: original analysis notebook used for the reported tables.

## Data
Uses the open SLU biocharStability repository (CC BY-SA 4.0),
https://github.com/SLU-biochar/biocharStability, commit 8bd7b45.
The notebook downloads it automatically; the data are not redistributed here.

## How to run
Open the notebook in Google Colab, then Runtime > Run all.
Python 3, scikit-learn, statsmodels, pandas, numpy, matplotlib, scipy. Seeds are fixed.

## Licence
Code: MIT. Data: see the SLU repository.
