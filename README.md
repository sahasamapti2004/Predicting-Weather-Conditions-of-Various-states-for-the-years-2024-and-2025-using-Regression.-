#  FOSOL: Predicting Weather Conditions of Various States (2024–2025) using Regression

*Student:* Samapti Saha  
*Course/Batch:* Four-Year Undergraduate Programme in Statistics  
*Institute:* VISVA-BHARATI University  
*Project Guide/Mentor:* Koulika Paul  
*Internship Period:* 25th August 2025 – 31st October 2025  
*Report Submitted To:* IDEAS – Institute of Data Engineering, Analytics and Science Foundation, ISI Kolkata  

---

##  Project Overview

*FOSOL* is a machine learning–based framework designed to predict key meteorological parameters — such as temperature and rainfall — for various Indian states for the years *2024 and 2025*.  
By integrating *state-level historical data* and employing *multiple regression algorithms*, this project aims to enhance the accessibility and efficiency of data-driven weather forecasting.

---

##  Abstract

This project introduces a *data-driven weather prediction system* utilizing regression models to forecast climatic variables across different Indian states.  
The system leverages *historical meteorological datasets* to identify relationships between climatic patterns and state-level environmental attributes.

Implemented entirely in *Python (Jupyter Notebook)*, FOSOL ensures a transparent, reproducible, and scalable approach to predictive weather analytics.  
Distributed under the *Apache License 2.0*, this open-source project encourages collaboration within the climate informatics and data science communities.

---

##  Objectives

- *Develop Predictive Regression Models:*  
  Implement Linear, Multiple, Random Forest, and Support Vector Regression (SVR) models for accurate weather prediction.

- *Establish State-Based Framework:*  
  Use state-level datasets to forecast temperature and rainfall for 2024–2025.

- *Enhance Data Quality:*  
  Perform cleaning, feature scaling, and outlier detection to ensure robust predictions.

- *Compare Model Performance:*  
  Evaluate models using *R², **MSE*, and visual residual analysis.

- *Promote Open Science:*  
  Release all datasets and code under open-source terms for reproducibility and educational use.

---

##  Technology Stack

| Category | Tools / Technologies |
|-----------|----------------------|
| *Language* | Python |
| *Environment* | Jupyter Notebook |
| *Libraries* | NumPy, Pandas, Matplotlib, Scikit-learn |
| *Techniques* | Linear Regression, Random Forest, SVR |

---

##  Key Insights

- *Best Model:* Support Vector Regression (SVR)  
  SVR achieved the *highest R² (≈0.99)* and *lowest MSE*, outperforming Linear and Random Forest models across all crops (Potato, Wheat, Rabi Rice).

- *Second Best:* Random Forest Regression  
  Consistent and reliable with slightly higher MSE.

- *Least Effective:* Simple Linear Regression  
  Performs poorly for nonlinear climatic relationships.

---

##  Repository Structure

```bash
FOSOL-Weather-Prediction/
├── data/                     # State-wise datasets (cleaned and processed)
├── notebooks/                # Jupyter notebooks for EDA & model building
├── models/                   # Trained regression models
├── results/                  # Plots, performance metrics, and outputs
├── report/                   # Project report and appendices
└── README.md                 # Project overview (this file)
