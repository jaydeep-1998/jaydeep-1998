# Hi, I'm Jaydeep 👋

**Data Engineer**

I work across the data stack: from statistics and ML in Python to cloud data pipelines and lakehouses on **Azure** and **Databricks**.

📫 [LinkedIn](https://www.linkedin.com/in/jaydeep-bhalala/) · ✉️ jaydeepbhalala.ca@gmail.com 📞 +91 7405047637

💭 Seeking opportunities in Data Engineering, Azure data engineer, Databrick Developer, Pyspark developer

---

## 🛠️ Tech Stack

**Data & ML**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)

**Cloud & Data Engineering**  
![Azure Data Factory](https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![ADLS](https://img.shields.io/badge/ADLS_Gen2-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Azure SQL](https://img.shields.io/badge/Azure_SQL-0078D4?style=flat&logo=microsoftsqlserver&logoColor=white)
![Key Vault](https://img.shields.io/badge/Key_Vault-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Logic Apps](https://img.shields.io/badge/Logic_Apps-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Focus areas:** Medallion architecture (Bronze → Silver → Gold) · Incremental loads · SCD Type 1 & 2 · Star & snowflake modelling · Statistics · Deep learning & NLP · CI/CD with GitHub

---

## 🚀 Featured Projects

### 🏥 CareSync: End-to-End Azure Data Engineering Pipeline
A production-style pipeline moving data from PostgreSQL and ADLS CSV sources through landing, bronze, silver and gold layers.

- **Orchestration:** Azure Data Factory master pipeline on a daily schedule
- **Load patterns:** full and incremental loads using watermark + merge logic
- **Metadata-driven design:** config, watermark and audit-log tables in Azure SQL Database
- **Security:** secrets managed in Azure Key Vault
- **Transformation:** Azure Databricks notebooks following source-to-target mapping (STTM) docs
- **Monitoring:** audit logging and email notifications via Logic Apps
- **Analytics:** Databricks Genie and dashboards on the gold layer
- **CI/CD:** GitHub integration for both ADF and Databricks

**Repos:**
[caresync_adf_repo](https://github.com/jaydeep-1998/caresync_adf_repo) ·
[caresync-adb-repo](https://github.com/jaydeep-1998/caresync-adb-repo)

---

### 🧱 Data Modelling on Databricks
Dimensional modelling in a medallion lakehouse.

- Slowly Changing Dimensions: **SCD Type 1 and Type 2**
- Gold layer built as both **star** and **snowflake** schemas to compare trade-offs
- Seven notebooks plus catalog documentation

**Repo:** [data-modelling-project](https://github.com/jaydeep-1998/data-modelling-project)

---

### 🛒 RetailQ: Retail Lakehouse on Databricks *(in progress)*

- Ingestion from **Postgres and Salesforce** with Lakeflow Connect
- File ingestion from a Blob Storage volume with **Auto Loader**
- Bronze → Silver with **Lakeflow Spark Declarative Pipelines**
- **Star-schema** gold layer, Metric View semantic layer, dashboard and Genie space
- Orchestrated with Databricks Jobs

<!-- **Repo:** [databricks_course / 17_RetailQ_Project](https://github.com/databeli/databricks_course) -->

---

### 📈 Data Science Portfolio
A collection of data science projects showcasing a range of techniques and methodologies, in Jupyter notebooks.

**Repo:** [Data-Science-Portfolio](https://github.com/jaydeep-1998/Data-Science-Portfolio)

---

### 📊 Statistics for Data Science with Python
Statistical concepts applied in Python notebooks.

**Repo:** [Statistics-for-Data-Science-with-Python](https://github.com/jaydeep-1998/Statistics-for-Data-Science-with-Python)

---

## 📚 Learning & Study Repos

Forked course and reference material I work through:

- [tensorflow-deep-learning](https://github.com/jaydeep-1998/tensorflow-deep-learning): deep learning with TensorFlow
- [nlp-tutorial](https://github.com/jaydeep-1998/nlp-tutorial): NLP for deep learning
- [machine-learning-for-trading](https://github.com/jaydeep-1998/machine-learning-for-trading): ML for algorithmic trading

---

## 🎯 Currently

- Building the RetailQ lakehouse project end to end
- Deepening Databricks: declarative pipelines, Unity Catalog, Genie, metric views

---

⭐ If a project here is useful to you, a star is always appreciated.
