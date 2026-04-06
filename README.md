# 🚖 GoodCabs Data Pipeline (Delta Live Tables)

## 📌 Overview

This project implements a **scalable data engineering pipeline** using **Databricks Delta Live Tables (DLT)** to process transportation (cab trips) data.
The pipeline follows the **Medallion Architecture (Bronze → Silver → Gold)** to ensure data quality, scalability, and efficient analytics.

---

## 🏗️ Architecture (Medallion Architecture)

<img width="872" height="289" alt="image" src="https://github.com/user-attachments/assets/c964abe9-69fb-438a-b6aa-4f6475831b2c" />

---

## 🔄 Pipeline Flow (DLT Graph)

<img width="1111" height="725" alt="image" src="https://github.com/user-attachments/assets/72fe78f7-7171-46c1-ba9c-60ed5e6d2351" /> -->

---

## ⚙️ Tech Stack

* **PySpark**
* **Databricks Delta Live Tables (DLT)**
* **AWS S3**
* **Delta Lake**
* **Structured Streaming (Auto Loader)**

---

## 📂 Project Structure

```
.
├── bronze/
├── silver/
├── gold/
├── notebooks/
│   └── project_setup.ipynb
├── assets/
│   ├── architecture.png
│   └── pipeline_graph.png
└── README.md
```

---

## 🔶 Data Pipeline Layers

### 🥉 Bronze Layer (Raw Data Ingestion)

* Ingests raw CSV data from AWS S3
* Uses **Auto Loader** for incremental streaming ingestion
* Captures metadata like file name and ingestion timestamp

---

### 🥈 Silver Layer (Data Cleaning & Transformation)

* Cleans and standardizes data
* Applies **data quality checks** using DLT expectations
* Implements **Change Data Capture (CDC)**

---

### 🥇 Gold Layer (Analytics & Business Logic)

* Builds **fact tables** for analysis
* Joins:

  * Trips data
  * City dimension
  * Calendar dimension

---

## 🔄 CDC Implementation

* Implemented using:

  ```python
  dp.create_auto_cdc_flow(...)
  ```
* Strategy:

  * **SCD Type 1**
  * Maintains latest version of records

---

## 📅 Calendar Dimension

Includes:

* Year, Month, Quarter
* Day of week, Weekends
* Indian Holidays 🇮🇳

---

## ✅ Data Quality Checks

* Valid date range
* Driver rating (1–10)
* Passenger rating (1–10)

---

## 🚀 Key Features

* Real-time ingestion using Auto Loader
* Scalable pipeline using DLT
* CDC handling (SCD Type 1)
* Dimensional modeling

---

## 📊 Use Cases

* Revenue analysis by city
* Trip trends over time
* Rating-based insights

---

📝 License & Author

This project is released under the MIT License.
See the MIT License for details.

## 📝 License & Author

This project is released under the MIT License. See [MIT License](LICENSE) for details.

**Author:**
Abhay Kumar
B.Tech CSE — CGC Landran
📧 [abheykumar7860@gmail.com](mailto:abheykumar7860@gmail.com)
🔗[[LinkedIn](https://www.linkedin.com/in/abheykumar07/)]
