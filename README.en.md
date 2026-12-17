<p align="right">
  <a href="https://github.com/erikacatarina/erikacatarina/blob/main/README.md">🇧🇷 Português</a> | 🇺🇸 English
</p>

<h1 align="center">Hi, I'm Érika 👋⚖️</h1>

<p align="center">
  Junior Data Scientist | Generative AI • RAG • Machine Learning • Python • Databricks
</p>

---

### About me

I'm a junior data scientist with a law degree. My focus is **data science, generative AI and AI engineering**: preparing the data, training or connecting the model, and delivering something people can use.

I completed the **Lighthouse Program at Indicium AI**, where I worked on data ingestion, dbt modeling, demand forecasting and a RAG assistant.

My legal background shapes how I build AI: I plan for data privacy and confidentiality from the first design, I want answers that cite their source, and I write down the reason behind each technical decision.

---

### Tech stack

**Generative AI and AI Engineering**

![Databricks](https://img.shields.io/badge/Databricks_AI_Search-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)

**Data Science and Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-5C4B00?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**Data and Software Engineering**

![SQL](https://img.shields.io/badge/SQL-00758F?style=for-the-badge)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### Featured projects

#### ⚖️ [Legal Assistant with RAG](https://github.com/erikacatarina/chatbot_adv)

Internal research assistant for a fictional law firm. The goal is to answer questions about the firm's documents, always citing the source document and passage. **Work in progress.**

What is ready:

- PDF, DOCX and TXT readers, with OCR for scanned documents
- Personal data detection with check-digit validation (Brazilian CPF, CNPJ and court case numbers)
- Reversible pseudonymization, to protect data before any text goes to an external LLM
- Experiment with 8 setups for detecting people's names: the best spaCy setup found 26 of 26 names, with 87% precision, across 30 fictional documents
- PostgreSQL + pgvector database modeled with permissions by client, case and confidentiality level
- Documented architecture decisions (ADRs) and automated tests

Next steps: indexing, hybrid search, answer generation and API.

**Tech:** Python • PostgreSQL • pgvector • spaCy • Hugging Face • Docker • Pytest

#### ⚓ [LH Nautical: Data, Demand Forecasting and AI Assistant](https://github.com/erikacatarina/LH_Project_Indicium-AI-)

Team project from the Lighthouse Program. It covers the data journey of a nautical retailer, from SQL Server extraction to an assistant that answers questions in natural language.

My contribution:

- Ingestion of 13 tables into the Bronze layer with PySpark
- Development and production environments set up with Databricks Asset Bundles
- dbt models in the staging, intermediate and marts layers, including the returns fact table
- Exploratory analysis for demand forecasting and the choice of a monthly frequency
- Analysis of whether new distribution centers are needed
- Embeddings and vector indexing for the RAG assistant
- Automated monthly report with the forecast results

Team result: the CatBoost model beat the moving average by 11% to 21%, depending on the time of year.

**Tech:** Databricks • PySpark • dbt • MLflow • CatBoost • RAG • Power BI

#### 📈 [B3 Stock Dashboard](https://github.com/erikacatarina/consulta_streamlit)

Interactive dashboard to track and compare stocks on the Brazilian exchange.

- Base-100 return comparison, with stock and period filters
- Change, minimum, maximum and annualized volatility
- Price export to Excel
- Automated tests on simulated data, with no internet access needed

**Tech:** Python • Streamlit • Pandas • yfinance • Pytest

---

### Certifications

- ✅ Databricks Certified Generative AI Engineer Associate
- ✅ Databricks Certified Machine Learning Associate

---

### Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/erikasantacatarina)
