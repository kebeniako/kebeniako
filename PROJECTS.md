<div align="center">

# 📊 Projets Data Engineering

Architectures Lakehouse, pipelines batch et temps réel, modélisation analytique.

[← Retour au profil](README.md) · [LinkedIn](https://www.linkedin.com/in/niako-kebe-60819a284/) · [Email](mailto:kebeniako17@gmail.com)

</div>

---

## 🏦 Bank360 Data Platform

<a href="https://github.com/kebeniako/bank360-data"><img src="assets/projects/cover-bank360.svg" alt="Bank360 Data Platform" width="100%"/></a>
<a href="https://github.com/kebeniako/bank360-data"><img src="assets/projects/card-bank360.svg" alt="Bank360 Data Platform" width="100%"/></a>

Lakehouse bancaire en architecture Medallion : **150K+ enregistrements sur 15 tables**, pipelines batch PySpark, modélisation dbt, orchestration Airflow et pipeline temps réel Kafka + Spark Structured Streaming.

```mermaid
flowchart LR
    A[Sources bancaires] --> B[PySpark batch]
    B --> C[(Bronze)]
    C --> D[(Silver)]
    D --> E[(Gold)]
    E --> F[dbt : modèles analytiques]
    K[Kafka] --> S[Spark Structured Streaming]
    S --> C
    AF{{Airflow}} -.orchestre.-> B
    AF -.orchestre.-> F
    subgraph Stockage
    C
    D
    E
    end
```

**Stack :** Python · PySpark · Apache Iceberg · MinIO/S3 · Project Nessie · dbt · Airflow · Kafka · Docker

---

## 🌊 Lakehouse Project

<a href="https://github.com/kebeniako/lakehouse-project"><img src="assets/projects/cover-lakehouse.svg" alt="Lakehouse Project" width="100%"/></a>
<a href="https://github.com/kebeniako/lakehouse-project"><img src="assets/projects/card-lakehouse.svg" alt="Lakehouse Project" width="100%"/></a>

Plateforme Data Lakehouse de bout en bout : ingestion avec NiFi, stockage MinIO, transformations Spark/Iceberg en couches Bronze / Silver / Gold, catalogue Nessie et exploration avec Dremio, le tout orchestré par Airflow.

```mermaid
flowchart LR
    N[NiFi : ingestion] --> M[(MinIO)]
    M --> SP[Spark + Iceberg]
    SP --> BR[(Bronze)] --> SI[(Silver)] --> GO[(Gold)]
    NE[Nessie : catalogue] -.versionne.-> SP
    GO --> DR[Dremio : exploration]
    AF{{Airflow}} -.orchestre.-> SP
```

**Stack :** NiFi · MinIO · Spark · Apache Iceberg · Project Nessie · Dremio · Airflow

---

## 📚 Bookshop Data Pipeline

<a href="https://github.com/kebeniako/bookshop-data-pipeline"><img src="assets/projects/cover-bookshop.svg" alt="Bookshop Data Pipeline" width="100%"/></a>
<a href="https://github.com/kebeniako/bookshop-data-pipeline"><img src="assets/projects/card-bookshop.svg" alt="Bookshop Data Pipeline" width="100%"/></a>

Pipeline ETL/ELT de PostgreSQL vers Snowflake pour l'analyse des ventes d'une librairie : modélisation dbt en quatre couches, orchestration Airflow et dashboard Streamlit.

```mermaid
flowchart LR
    PG[(PostgreSQL)] --> RAW[RAW]
    RAW --> STG[STAGING] --> WH[WAREHOUSE] --> MA[MARTS]
    MA --> ST[Dashboard Streamlit]
    AF{{Airflow}} -.orchestre.-> RAW
    DBT[dbt] -.transforme.-> STG
    DBT -.transforme.-> WH
    DBT -.transforme.-> MA
```

**Stack :** Python · SQL · Snowflake · dbt · Airflow · Docker · Streamlit

---

<div align="center">

[← Retour au profil](README.md)

</div>
