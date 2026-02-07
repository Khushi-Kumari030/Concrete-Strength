# Concrete Compressive Strength

This project predicts **Concrete Compressive Strength (MPa)** using machine-learning models.  
It uses the UCI Concrete dataset and includes both **custom implementations** and **advanced ensemble methods** such as AdaBoost.R2 and XGBoost.

---

## Project Overview

Concrete strength depends on the proportions of its ingredients.  
This project explores how well different ML models can predict concrete strength based on:

- Cement  
- Blast Furnace Slag  
- Fly Ash  
- Water  
- Superplasticizer  
- Coarse Aggregate  
- Fine Aggregate  
- Age (days)

### It Includes:

- Data preprocessing  
- Exploratory data analysis  
- Correlation heatmaps  
- AdaBoost.R2 (from scratch)  
- AdaBoost Regressor (scikit-learn)  
- XGBoost Regressor  
- R² score evaluation  
- Visualization of model performance  

---

## Model Performance Summary

| Model | Test R² Score |
|-------|--------------|
| **AdaBoost (from scratch)** | ~0.46 |
| **AdaBoost (scikit-learn)** | ~0.42 |
| **XGBoost** | **~0.93** |

XGBoost clearly outperforms the other models due to its ability to learn complex nonlinear relationships.

---

## Key Highlights

### AdaBoost From-Scratch
Manually implemented:
- Weighted sampling  
- Weak learners (decision stumps)  
- Error computation  
- Alpha (α) calculation  
- Prediction aggregation  

### XGBoost Regressor
- Excellent performance  
- Handles nonlinear patterns  
- Robust to noise  

---

## Insights

- Cement, age, and water ratio strongly influence compressive strength.  
- Clear nonlinear relationships in the dataset → explains XGBoost’s superior performance.  
- AdaBoost with shallow trees underfits → lower R².

---

## Conclusion

This project demonstrates:
- Full ML workflow  
- Custom algorithm implementation  
- Comparison of boosting models  
- High performance using XGBoost  





