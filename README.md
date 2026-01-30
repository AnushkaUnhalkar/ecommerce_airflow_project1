# Workflow Automation for E-Commerce Data Pipeline using Apache Airflow

## 📌 Project Overview
This project automates an end-to-end ETL (Extract, Transform, Load) workflow for an e-commerce company using **Apache Airflow**.  
The system processes data from multiple sources, transforms it, loads it into a data warehouse, and generates daily reports with monitoring and alerting.

---

## 🎯 Objectives
- Automate daily ETL workflows
- Reduce manual intervention
- Improve data consistency
- Enable centralized scheduling and monitoring
- Implement retries and failure alerts

---

## 🏗️ Architecture Overview
Data Sources:
- MySQL (transactions)
- REST API (payment data)
- CSV files (inventory data)

Processing:
- Data extraction
- Data transformation and cleaning
- Data loading into PostgreSQL Data Warehouse
- Daily report generation

Monitoring:
- Airflow UI
- Logs
- Email alerts on failures

---

## 📂 Project Structure
ecommerce-airflow-project/
│
├── airflow/
│ ├── dags/
│ │ └── ecommerce_etl_dag.py
│ │
│ ├── scripts/
│ │ ├── extract_mysql.py
│ │ ├── extract_api.py
│ │ ├── extract_csv.py
│ │ ├── transform_data.py
│ │ ├── load_data.py
│ │ └── generate_report.py
│ │
│ ├── data/
│ │ ├── raw/
│ │ │ ├── mysql_data.csv
│ │ │ └── inventory.csv
│ │ └── processed/
│ │
│ ├── logs/
│ └── config/
│ └── connections.py
│
├── requirements.txt
└── README.md

---

## ⚙️ Technologies Used
- Apache Airflow
- Python
- MySQL
- PostgreSQL
- Pandas
- REST APIs
- CSV Files

---

## ⏰ DAG Scheduling
- Runs **daily at 2:00 AM**
- Cron expression: `0 2 * * *`

---

## 🔄 Workflow Steps
1. Extract data from MySQL
2. Extract data from REST API
3. Extract inventory data from CSV
4. Transform and clean data
5. Load data into PostgreSQL data warehouse
6. Generate daily summary report
7. Send email alerts on failure

---

## ❗ Failure Handling
- Automatic retries (3 times)
- 5-minute retry delay
- Email alerts on task failure
- Detailed logs in Airflow UI

---

## 🚀 How to Run the Project

### 
1. Set Airflow Home
export AIRFLOW_HOME=~/ecommerce-airflow-project/airflow
2. Install Dependencies
pip install -r requirements.txt
3. Initialize Airflow
airflow db init
4. Start Airflow Services
airflow scheduler
airflow webserver -p 8080
5. Trigger the DAG
airflow dags trigger ecommerce_etl_pipeline

📊 Monitoring
Graph View: Task dependencies
Gantt View: Execution time
Logs: Debugging and auditing
Email alerts: Failure notification

✅ Expected Outcome
Fully automated ETL pipeline
Reliable and scalable workflow
Centralized monitoring and logging
Daily business-ready reports

📌 Conclusion
This project demonstrates how Apache Airflow can be used to build a robust, scalable, and production-ready ETL pipeline for an e-commerce business.

👩‍💻 Author
Anushka Unhalkar