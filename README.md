# RCEL_506_Final
# Rice Housing Decision Support Tool

## Overview
This project builds a data-driven rental screening pipeline for Rice-affiliated renters in Houston.  
The goal is to move from simple heuristic filtering toward a more operational machine learning recommendation workflow that can support shortlist generation, threshold tuning, and model-based decision explanation.

This project was developed as the RCEL 506 final project.

---

## Business Problem
Finding rental housing near Rice University involves balancing multiple competing factors such as:

- affordability
- proximity to Rice University
- unit size
- number of bedrooms and bathrooms
- building age

A manual scoring rule can be inconsistent and difficult to justify.  
This project reframes the problem as a **binary rental suitability classification task** and produces a ranked shortlist of recommended listings.

---

## Midterm to Final Improvement
The final version addresses the main midterm issues by:

- clearly defining the topic as a binary rental suitability classification problem
- replacing manual weighted scoring with a machine learning workflow
- using cleaned and documented prepared datasets
- including location-based validation through distance-to-Rice features
- comparing naive baselines against optimized models
- adding threshold tuning and operational recommendation output

---

## Data Inputs
The final workflow uses prepared CSV files:

- `rice_housing_cleaned.csv`
- `rice_housing_model_df.csv`
- `rice_distance_cache.csv`

Key modeling features:

- `price`
- `area_sqft`
- `bedrooms`
- `baths_num`
- `building_age`
- `distance_to_rice`

Target label:

- `suitable_proxy`

---

## Modeling Workflow
The project compares several approaches:

1. **Majority Baseline**  
   Always predicts the majority class.

2. **Heuristic Baseline**  
   Uses a simple rule based on price and distance to Rice.

3. **Logistic Regression**  
   Provides an interpretable classification baseline.

4. **Random Forest**  
   Selected as the final deployed model because it provides the strongest overall balance of performance and operational shortlist quality.

---

## Final Model
**Final deployed model:** Random Forest  
**Default deployed threshold:** `0.30`  
**Strict mode threshold:** `0.40`

### Why Random Forest?
Random Forest outperformed the heuristic and logistic baselines on the most important evaluation metrics for shortlist quality, especially F1 and ROC-AUC.

### Why threshold = 0.30?
Although a lower threshold can maximize F1, the deployed threshold of `0.30` was chosen to provide a stronger precision-recall balance for practical shortlist recommendations.

---

## Current Results
### Model Comparison
- **Random Forest**: Accuracy = 0.960, Precision = 1.000, Recall = 0.700, F1 = 0.824, ROC-AUC = 0.989
- **Logistic Regression**: Accuracy = 0.760, Precision = 0.357, Recall = 1.000, F1 = 0.526, ROC-AUC = 0.902
- **Heuristic Baseline**: Accuracy = 0.720, Precision = 0.323, Recall = 1.000, F1 = 0.488
- **Majority Baseline**: Accuracy = 0.867, but Recall = 0.000 and F1 = 0.000

### Threshold Trade-off for Random Forest
- **0.20**: Precision = 0.818, Recall = 0.900, F1 = 0.857
- **0.30**: Precision = 0.889, Recall = 0.800, F1 = 0.842
- **0.40**: Precision = 1.000, Recall = 0.700, F1 = 0.824

This shows the operational trade-off between capturing more candidate listings and maintaining a cleaner shortlist.

---

## Recommendation Output
The pipeline generates:

- predicted suitability probability
- final predicted label
- top ranked shortlist
- simple recommendation reasons

Example recommendation factors include:
- lower price
- close to Rice
- larger area
- newer building