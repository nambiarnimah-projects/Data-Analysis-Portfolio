# Data-Analysis-Portfolio
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=28&duration=3000&pause=1000&color=6366F1&width=600&lines=Hi+%F0%9F%91%8B+I'm+Nimah+Nambiar;Data+Analyst+%7C+SQL+%7C+Power+BI+%7C+Python;Turning+Data+into+Decisions" alt="Typing SVG" />
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=200&section=header&text=Nimah%20Nambiar&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Analyst%20Portfolio&descAlignY=60&descAlign=50" />
</p>
<p align="center">
  <a href="http://linkedin.com/in/nimah-nambiar"><img src="https://img.shields.io/badge/LinkedIn-nimah--nambiar-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Location-Bengaluru%2C%20India-FF5722?style=for-the-badge&logo=googlemaps&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20To-Opportunities-22C55E?style=for-the-badge&logo=checkmarx&logoColor=white" />
</p>

👩‍💻 About Me
Final-year Computer Science student at SMVIT, Bengaluru with a specialization in Cybersecurity and a CGPA of 8.71. I build data projects that answer real business questions — not just visualizations, but analysis that drives decisions.
My focus: SQL · Python · Power BI · Streamlit · Data Analysis

🛠️ Tech Stack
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
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

📂 Table of Contents

📊 E-Commerce Sales Analysis
👥 Customer Segmentation — RFM Analysis
🌫️ AQI Prediction & Pollution Risk Analysis
🚨 Real-Time Anomaly Detection Dashboard
📈 GitHub Stats
📬 Contact


📊 E-Commerce Sales Analysis
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
Business Problem: An e-commerce store had no clear view of which categories and regions actually drive revenue despite having years of order data.
What I did: Wrote SQL queries to aggregate sales by category, region and time. Built a Power BI dashboard to surface the findings visually.
Key Insight: Furniture generates the highest revenue (~10% of total) despite fewer orders. Office Supplies has the highest order count but lower per-transaction value — showing that volume and value are not the same thing. Technology sales fluctuate year-on-year, suggesting seasonal demand.
🔗 View Project

👥 Customer Segmentation — RFM Analysis
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
Business Problem: Without customer segmentation, a business treats its best buyers and its churned customers exactly the same way.
What I did: Calculated Recency, Frequency and Monetary metrics per customer using SQL window functions and aggregations. Segmented customers into 6 groups: Best Customers, Loyal Customers, Big Spenders, Regular, At Risk, Lost. Visualized segment behaviour and revenue contribution in Power BI.
Key Insight: Big Spenders generate the largest revenue share but purchase less frequently. At Risk customers still show purchase history — making them the highest-ROI target for a retention campaign before they move to Lost.
🔗 View Project

🌫️ AQI Prediction & Pollution Risk Analysis
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" /> <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
Business Problem: Air quality is shaped by dozens of overlapping environmental factors — making it hard to predict or act on without a model.
What I did: Analysed 13,979 records of pollution and weather data. Performed EDA including correlation matrix, scatter plots and heatmaps. Built and compared 3 models. Deployed the best model as a live Streamlit app for real-time AQI prediction.
Results:
ModelR²MAELinear Regression0.8333.52Decision Tree0.7732.41Random Forest0.8823.05
Key Insight: PM2.5 and CO are the strongest AQI drivers. On test day, the model predicted AQI 112 against a real-world value of 111.
🔗 View Project

🚨 Real-Time Anomaly Detection Dashboard
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
Business Problem: Fixed threshold alerts miss anomalies in systems with naturally shifting baselines — flagging too much or too little depending on load patterns.
What I did: Built an end-to-end pipeline — data collector → FastAPI backend → MySQL storage → monitoring layer → live Streamlit dashboard. Tracks CPU, memory, disk and network usage in real time. Used dynamic statistical detection instead of hardcoded thresholds so the system adapts to changing patterns.
Detection Logic:

value > mean + 1×std → ⚠️ Warning
value > mean + 2×std → 🔴 Critical

Key Insight: Statistical thresholds outperform fixed limits in systems with variable load — the dashboard stays accurate across quiet and peak periods without manual reconfiguration.
🔗 View Project

📈 GitHub Stats
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nambiarnimah-projects&show_icons=true&theme=tokyonight&hide_border=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nambiarnimah-projects&layout=compact&theme=tokyonight&hide_border=true" width="40%" />
</p>

📬 Contact
<p align="center">
  <a href="http://linkedin.com/in/nimah-nambiar"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=6366f1&height=120&section=footer" />
</p>
