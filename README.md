# House Price Analysis & Prediction — King County

A data science project analyzing factors affecting house prices and building regression models to predict sale prices with **R² ≈ 0.75**.

---

## Overview

This project simulates a real estate analysis scenario — identifying key drivers of house prices and building predictive models using King County housing data.

---

## Key Features

- End-to-end data analysis pipeline (EDA → modeling → insights)
- Feature correlation and multicollinearity analysis
- Multiple regression models comparison
- Best model: Polynomial Ridge Regression (R² ≈ 0.75)
- Business-driven insights and recommendations

---

## Tech Stack

- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## Dataset

- 21,613 house sales (2014–2015)  
- 21 features (size, location, grade, etc.)  
- Target: `price`  

---

## Models & Results

| Model | R² |
|---|---|
| Linear Regression | ~0.49 |
| Multiple Regression | ~0.65 |
| **Polynomial Ridge** | **~0.75** |

---

## Key Insights

- `sqft_living` is the strongest price predictor  
- House grade has a major impact on price  
- Waterfront properties have ~3× higher prices  
- Spring season increases sales volume (not price)

---

## Usage

```bash
jupyter notebook House_Price_Analysis.ipynb
```

---

## Project Structure

```
house-price-analysis/
├── House_Price_Analysis.ipynb
└── README.md
```



## License

MIT License
