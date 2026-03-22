# MS Disability Progression Prediction

This repository contains the code and analysis for a PhD candidate assessment task.  
The goal is to explore longitudinal clinical and MRI data from patients with multiple sclerosis (MS) and to build predictive models for disability progression.

## Project Overview

Multiple sclerosis is a chronic disease of the central nervous system.  
One of the key measures of disease progression is the Expanded Disability Status Scale (EDSS).  
This project uses a real‑world dataset containing:

- **Clinical assessments:** EDSS scores at multiple time points, patient demographics, therapy information  
- **MRI‑derived features:** volumetric measures of brain structures (e.g., thalamus, hippocampus, lesion volumes)  
- **Temporal information:** dates of MRI, EDSS, therapy changes, and diagnosis  

The main tasks are:

1. **Data cleaning and exploratory analysis** – handling missing values, describing the cohort, visualising distributions and longitudinal trajectories.  
2. **Definition of disability progression** – using a 6‑month sustained EDSS change criterion to label patients as progressors or non‑progressors.  
3. **Feature engineering** – creating MRI‑based stratification (normalised volumes, asymmetry indices, z‑scores).  
4. **Predictive modeling** – building Random Forest classifiers to predict progression from baseline features.  
5. **Survival analysis** – applying Cox proportional hazards and Random Survival Forest models to time‑to‑progression data.  
6. **Evaluation and interpretation** – reporting performance metrics, feature importance, and discussing confounders such as therapy and disease duration.  

## Dataset

The original dataset (`data_original.xlsx`) is **not** provided in this repository due to privacy restrictions.  
It contains 1286 observations from 463 patients, with 869 columns including MRI‑derived features, clinical scores, and timestamps.

## Repository Contents

- `SLtask-5.ipynb` – the main Jupyter notebook with all analyses  
- `README.md` – this file  
## Key Results

- **Progression events:** only 16 out of 463 patients met the sustained progression criteria, resulting in a severely imbalanced dataset.  
- **Predictive performance:** binary classifiers (Random Forest) achieved an AUC of ~0.4, while survival models yielded c‑indices around 0.5, indicating no reliable predictive ability.  
- **Limitations:** the small number of events and the use of baseline MRI features only (without longitudinal changes) likely contributed to the poor performance.  

## Critical Discussion

Given the low event rate, the dataset cannot support robust prediction models for short‑term disability progression.  
Future work should focus on:

- Using longitudinal changes in MRI measures (e.g., lesion accumulation, brain atrophy rate)  
- Collecting larger cohorts with more progression events  
- Considering composite endpoints or longer follow‑up periods  

Despite these limitations, the exploratory analyses provide valuable insights into the cohort characteristics and the challenges of predicting progression in MS.
