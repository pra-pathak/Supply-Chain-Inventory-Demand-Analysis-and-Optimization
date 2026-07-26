# Supply-Chain-Inventory-Demand-Analysis-and-Optimization

> An end-to-end data analytics and predictive modeling framework designed to eliminate stockouts, streamline stock replenishment, and optimize supply distribution in healthcare environments.

![Project Banner](src/utils/ee.jpeg)

---

## Executive Summary

Medical inventory bottlenecks directly impact clinical services and business revenue. This repository delivers an intelligent inventory management pipeline that integrates statistical time-series forecasting, machine learning, and interactive visual dashboards. By transforming raw historical consumption logs into dynamic demand forecasts, the system reduces lost sales while maintaining essential stock availability.

### Business Impact & Key Results
* **< 10% MAPE** achieved using multi-model time-series forecasting to stabilize supply levels.
* **30% Reduction** in lost revenue by deploying an interactive performance tracking dashboard.
* **Automated Stock Alerting** integrated via SQL to proactively notify operations prior to critical inventory drops.

---

## System Architecture & Tech Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Data Processing & Analytics** | Python (`pandas`, `numpy`), Microsoft Excel |
| **Database & Automation** | SQL (Queries, Triggers, Automated Alerts) |
| **Business Intelligence** | Power BI, D-Tale (Automated EDA) |
| **Predictive Modeling** | ARIMA, Holt-Winters, VECM, Random Forest, Linear Regression |

---

## Core Analytics & Modeling Pipeline

### 1. Data Ingestion & Quality Control
* Cleaned raw consumption records, handled missing variables via targeted imputation, and normalized skewed distributions using logarithmic transformations.
* Engineered lag variables and rolling window statistics to capture underlying demand momentum.

### 2. Exploratory Data Analysis
* Conducted seasonality and trend decomposition on historical consumption data using **D-Tale** and custom Python visual charts (histograms, categorical distributions).
* Mapped demand variances and outlier bounds across variable lead times.

### 3. Forecasting Engine Performance
Multiple algorithms were benchmarked against historical demand test sets to isolate non-linear trends and localized variance:

| Model Strategy | Primary Metric | Score / Result | Key Observation |
| :--- | :--- | :--- | :--- |
| **Random Forest Regression** | **MSE** | **111.61** | **Best Performing**: Effectively managed non-linear variances and inventory noise. |
| **Linear Regression** | MSE | 159.58 | Served as baseline benchmark. |
| **Holt-Winters Exponential Smoothing** | RMSE | 5032.71 | Captured macro-seasonality effectively. |

### 4. Inventory Optimization
* **Dynamic Reorder Points (ROP):** Calculated dynamically using predicted demand trends and lead-time distributions to mitigate unexpected spikes.
* **Economic Order Quantities:** Derived optimal replenishment volumes to balance holding costs against potential stockout costs.

---

## Key Challenges Solved

* **Handling Product Returns:** Modeled complex return patterns that skew traditional baseline consumption metrics.
* **Data Privacy & Compliance:** Enforced strict data masking to adhere to medical data regulations.
* **Cold-Start Forecasting:** Addressed limited historical data for newly introduced pharmaceuticals through hybrid proxy modeling.
* **Exogenous Volatility:** Accounted for sudden shifts caused by external public health events and macro supply disruptions.

---

## Future Roadmap

- [ ] **Advanced ML Models:** Implement XGBoost, LightGBM, and LSTM deep learning architectures for fine-grained demand sequences.
- [ ] **End-to-End Logistics Integration:** Incorporate real-time route optimization and lead-time monitoring from external logistics APIs.
- [ ] **Pharmacy Bounce Rate Reduction:** Develop customer behavior algorithms to minimize product returns and improve stock throughput.

---
