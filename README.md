# 👋 Hello, I'm Prerna!

I'm an **AWS Certified Data Engineer** with 4+ years in industry (digital banking and financial services) and 3 years building data products in research. I'm completing my M.Sc. in Web and Data Science at the University of Koblenz. I build tested, observable pipelines that make messy, real-world data trustworthy. Lately I've been working on **pharma master data**: ISO IDMP, knowledge graphs and regulatory data quality.

---

## 🌟 Featured Project

**[IDMP Graph Forge](https://github.com/prernt/idmp-graph-forge)**: ISO IDMP knowledge graph and data quality assessment
🔗 [Live dashboard](https://idmp-graph-forge.streamlit.app)

- Tested Python pipeline that ingests public EMA (Excel) and openFDA (JSON) medicinal product data and harmonises 344 products across 5 substances. 271 records are quarantined with a reason, never dropped silently
- RDF knowledge graph on the IDMP Ontology (IDMP-O): 9,552 triples validated with SHACL (0 violations), with salts linked to their parent substances through UNII codes
- 8 SPARQL queries for business questions and a Streamlit dashboard that scores EMA PMS readiness (EU 19.6% vs US 100%). CI on GitHub Actions runs ruff, mypy and 36 tests

---

## 🛠️ Technical Skills

#### Data Engineering:
```
ETL/ELT pipeline design, Apache Airflow, Apache Spark (PySpark), dbt, Delta Lake, data modelling
```

#### Databases & Warehousing:
```
PostgreSQL, MongoDB, Amazon Redshift, AWS Athena
```

#### Knowledge Graphs & Data Quality:
```
RDF, SPARQL, SHACL, rdflib, ISO IDMP / IDMP-O, Pydantic, data validation and cleansing
```

#### Cloud & DevOps:
```
AWS (S3, EC2, Lambda, Athena), Docker, Kubernetes, GitHub Actions, GitLab CI/CD
```

#### Programming & APIs:
```
Python, SQL, FastAPI, Flask, REST APIs, React
```

#### ML & AI:
```
Scikit-learn, OpenAI Whisper, GPT-4 integration, Hugging Face
```

#### Visualisation & Monitoring:
```
Streamlit, Plotly, Grafana, Tableau, Amazon QuickSight, KPI dashboarding
```

---

## 🏢 Experience

### 🔬 Goethe University Frankfurt: Research Assistant, Database and Data Analytics (05/2023 – 03/2026)
- Built data features for an athlete analytics platform used by sports scientists and coaches across seven German Olympic sports federations
- Integrated a Whisper transcription service that turns athletes' spoken answers into structured data, cutting data entry effort by ~60%
- Built a GPT-4 interface that generates and runs pandas code from plain-language requests, saving trainers 3-4 hours per week
- Containerised the system with Docker and Nginx and added role-based access control

### 💳 Finnew Solutions (Digital Banking): Data Quality & Platform Engineer (03/2019 – 03/2022)
- Built Python and SQL pipelines moving partner-bank customer and transaction data into AWS (S3, Lambda, Athena), with fresh data available the same day
- Automated 20+ daily pipelines with Apache Airflow (scheduling, monitoring, retries)
- Modelled clean datasets for product and finance teams with dbt
- Migrated reporting from Amazon Redshift to AWS Athena, cutting cloud data costs by 35% (~$4.9K per month)
- Processed large MongoDB volumes with PySpark on Databricks and Delta Lake

### 🏦 Tata Consultancy Services: Assistant System Engineer (10/2017 – 02/2019)
- Validated client financial datasets in Python and SQL for goal-based financial planning models
- Automated weekly KPI reporting, from 2 days to under 4 hours

---

## 🗞️ More Projects & Publications

**GrowthQA**: automated quality assurance and model selection for biological growth curves (M.Sc. thesis)
ML ensemble plus rule-based checks (0.84 balanced accuracy, 0.92 ROC-AUC). Reimplemented the Grofit R package in Python and deployed it as a library and Streamlit app
🔗 [Live app](https://curveqc.streamlit.app)

**🥇 Industrial AI Challenge Winner**: ADIGE S.p.A. - BLM Group (Trento, Italy, 2024)
Demand forecasting for three machine models at 83–92% accuracy
🔗 [Project files](https://drive.google.com/drive/folders/1FizMPRnG_CWfZNPQPKcWueu73Aw4pwn6?usp=sharing)

**Predicting Performance, Risking Fairness: The Ethical Dilemma of Educational Analytics**
Springer Nature, 2026 · 🔗 [DOI 10.1007/978-3-032-18888-5_22](https://doi.org/10.1007/978-3-032-18888-5_22)

---

## 🎓 Education & Certifications

- **M.Sc. Web and Data Science**, University of Koblenz (2022 – 2026), incl. Erasmus semester at the University of Trento
- **B.Tech Information Technology**, Banasthali University (2013 – 2017)
- **AWS Certified Data Engineer – Associate** · [verify on Credly](https://www.credly.com/badges/f146c23a-d477-494f-bf69-604ff8b34178/public_url)
- **AWS Microcredential: Data Streaming Demonstrated** · [verify on Credly](https://www.credly.com/badges/fbdfd5f7-5328-430b-bc57-9bf1ff0f8365/public_url)

🗣️ English (fluent) · Hindi (native) · German (A2, actively improving)

---

## 📫 Let's Connect

📍 Germany. Open to Data Engineer roles in Germany and across the EU

🔗 [LinkedIn](https://www.linkedin.com/in/prernt) · 🐙 [GitHub](https://github.com/prernt)
