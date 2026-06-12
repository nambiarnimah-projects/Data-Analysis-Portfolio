<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=200&section=header&text=Nimah%20Nambiar&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Analyst%20Portfolio&descAlignY=60&descAlign=50" />
</p>

<p align="center">
  <a href="http://linkedin.com/in/nimah-nambiar"><img src="https://img.shields.io/badge/LinkedIn-nimah--nambiar-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Location-Bengaluru%2C%20India-FF5722?style=for-the-badge&logo=googlemaps&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20To-Opportunities-22C55E?style=for-the-badge&logo=checkmarx&logoColor=white" />
</p>

---

## About Me

Final-year Computer Science student at SMVIT, Bengaluru, specializing in Cybersecurity with a CGPA of 8.71. I work on data projects that answer real business questions — the kind where the output is a decision, not just a chart.

Currently focused on SQL, Python, Power BI, and building end-to-end data pipelines.

---

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

---

## Projects

### E-Commerce Sales Analysis
`SQL` `Power BI`

An e-commerce store had years of order data but no clear view of where revenue actually came from. I wrote SQL queries to break down sales by category, region, and time period, then built a Power BI dashboard to present the findings.

Furniture generated the highest revenue (~10% of total) despite having fewer orders than other categories. Office Supplies had the highest order volume but lower per-transaction value. Technology sales fluctuated year-on-year, pointing to seasonal demand patterns.

[View Project →](https://github.com/nambiarnimah-projects/ecommerce-sales-analysis)

---

### Customer Segmentation using RFM Analysis
`SQL` `Power BI`

The problem with treating all customers the same is that your best buyers and your churned users get identical messaging. This project segments an e-commerce customer base using RFM analysis — Recency, Frequency, and Monetary value — calculated entirely in SQL using window functions and aggregations.

Customers were grouped into six segments: Best Customers, Loyal Customers, Big Spenders, Regular, At Risk, and Lost. Big Spenders contributed the largest revenue share but purchased infrequently. At Risk customers still showed purchase history, making them the most cost-effective retention target.

[View Project →](https://github.com/nambiarnimah-projects/customer_segmentation_using_RFM_analysis)

---

### AQI Prediction & Air Pollution Risk Analysis
`Python` `Scikit-Learn` `Streamlit` `Pandas`

Air quality is determined by a combination of pollutants and weather conditions that interact in non-obvious ways. This project analyses 13,979 records across variables including PM2.5, PM10, NO2, SO2, CO, O3, temperature, wind, and precipitation to predict AQI and identify which factors matter most.

Three models were built and compared:

| Model | R² | MAE |
|---|---|---|
| Linear Regression | 0.83 | 33.52 |
| Decision Tree | 0.77 | 32.41 |
| Random Forest | 0.88 | 23.05 |

Random Forest was deployed as a live Streamlit app. On test day it predicted an AQI of 112 against a real-world reading of 111.

[View Project →](https://github.com/nambiarnimah-projects/pollution-risk-prediction)

---

### Real-Time System Monitoring & Anomaly Detection Dashboard
`Python` `FastAPI` `Streamlit` `MySQL`

Fixed thresholds are a poor fit for systems where normal behaviour shifts depending on load. This project builds a full monitoring pipeline — data collector → FastAPI backend → MySQL storage → statistical monitoring layer → live Streamlit dashboard — that tracks CPU, memory, disk, and network usage in real time.

Instead of hardcoded alert limits, anomaly detection uses rolling mean and standard deviation. Values beyond mean + 1×std trigger a warning; beyond mean + 2×std trigger critical.

[View Project →](https://github.com/nambiarnimah-projects/Real-Time-System-Monitoring-Anomaly-Detection-Dashboard)

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nambiarnimah-projects&show_icons=true&theme=tokyonight&hide_border=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nambiarnimah-projects&layout=compact&theme=tokyonight&hide_border=true" width="40%" />
</p>

---

## Contact

<p align="center">
  <a href="http://linkedin.com/in/nimah-nambiar"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=footer" />
</p>
