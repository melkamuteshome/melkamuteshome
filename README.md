
# Melkamu Teshome

**Data Engineer | Cloud Data Platforms | Distributed Systems | Analytics Engineering | Industrial & Systems Engineer**

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900)
![Snowflake](https://img.shields.io/badge/Snowflake-Data_Warehouse-29B5E8)
![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-FF3621)
![Python](https://img.shields.io/badge/Python-Programming-3776AB)

![SQL](https://img.shields.io/badge/SQL-Data_Modeling-0078D4)
![PySpark](https://img.shields.io/badge/PySpark-Processing-E25A1C)
![Kafka](https://img.shields.io/badge/Kafka-Streaming-231F20)
![dbt](https://img.shields.io/badge/dbt-Transformation-FF694B)


## Featured Data Engineering Projects

End-to-end data engineering solutions addressing business and operational challenges across healthcare, retail, hospitality, digital marketing, and real-time event analytics.

The portfolio spans the architecture, design, development, deployment, and validation of cloud-based data platforms using **AWS, Snowflake, Databricks, Apache Kafka, and Apache Spark**, incorporating batch processing, real-time streaming, API integration, data warehousing, and lakehouse architectures.

Business requirements, data characteristics, processing patterns, and analytical objectives guide architectural decisions, with particular emphasis on scalability, reliability, maintainability, cost efficiency, and data integrity.

The projects integrate software engineering, distributed computing, data modeling, and systems engineering principles to deliver reliable data pipelines, automated workflows, and analytical solutions that support operational and strategic decision-making.

---
## Portfolio Highlights

| Project | Architecture & Engineering | Scale & Validation |
|---|---|---|
| [Healthcare Staffing Analytics Platform](https://github.com/melkamuteshome/healthcare-metrics-data-pipeline) | AWS Data Warehouse, Distributed ETL, Dimensional Modeling | 1.3M+ records, 14,564 facilities, 58/58 validation checks passed |
| [Wistia Video Analytics Pipeline](https://github.com/melkamuteshome/wistia-video-analytics) | Serverless Architecture, Incremental API Ingestion, CI/CD | 8 consecutive production days, 40/40 dataset checks passed, 35 automated tests |
| [Wikimedia Real-Time Streaming Pipeline](https://github.com/melkamuteshome/wikimedia-realtime-data-pipeline) | Apache Kafka, Spark Structured Streaming, Databricks, Delta Lake | 4,610 Silver-layer events, three-tier Medallion Architecture |
| [Walmart Retail Data Warehouse](https://github.com/melkamuteshome/walmart-retail-data-engineering-pipeline) | Snowflake, dbt, Dimensional Modeling, SCD Type 1 & 2 | 421,570 sales records, historical change tracking |
| [Restaurant Business Intelligence Platform](https://github.com/melkamuteshome/Restaurant-Business-insights-data-pipeline) | AWS Glue, PySpark, SQL Server, Athena | 131K+ orders, 10.8M+ snapshot records, 8 analytical datasets |

---

## Project Portfolio

### 1. Healthcare Staffing Analytics — End-to-End AWS Data Engineering Pipeline

**Business Challenge**

Healthcare workforce planning requires consistent visibility into staffing levels, workforce composition, facility occupancy, and capacity utilization. Fragmented staffing and facility datasets complicate performance comparisons and resource allocation decisions.

**Architecture & Design**

An AWS-based data platform integrates distributed ETL processing, dimensional data warehousing, and interactive business intelligence.

A Medallion Architecture separates raw, validated, and business-ready datasets into Bronze, Silver, and Gold layers. AWS Glue and PySpark handle distributed transformations, while Amazon Redshift supports dimensional modeling and analytical queries.

Validated analytical snapshots support dashboard deployment without requiring continuous warehouse compute resources.

**Data Flow**

`Source Data → Amazon S3 → AWS Glue / PySpark → Amazon Redshift → Analytical Views → Streamlit`

**Implementation & Validation**

- Processed over **1.3 million facility-day records** across **14,564 healthcare facilities**.
- Designed dimensional models supporting facility, workforce, and time-based analysis.
- Implemented data profiling, business rule validation, and KPI reconciliation.
- Passed **58/58 data quality and validation checks**.
- Automated continuous integration checks using GitHub Actions.
- Developed **seven interactive dashboard pages** covering operational performance and data quality.

**Business Value**

- Supports workforce planning and staffing adequacy assessment.
- Enables facility-level and state-level performance comparisons.
- Identifies capacity utilization patterns and potential operational constraints.
- Provides visibility into workforce composition and staffing trends.

**Technology Stack**

`Python` `SQL` `PySpark` `AWS Lambda` `Amazon S3` `AWS Glue` `Amazon Redshift` `Streamlit` `GitHub Actions`

[GitHub Repository](https://github.com/melkamuteshome/healthcare-metrics-data-pipeline) | [Live Dashboard](https://healthcare-staffing-analytics.streamlit.app/)

---
### 2. Wistia Video Analytics — Serverless Data Engineering Pipeline

**Business Challenge**

Video engagement data distributed across multiple REST API endpoints makes it difficult to maintain consistent reporting, evaluate content performance, and understand audience behavior. Manual extraction introduces delays, repeated processing, and potential data inconsistencies.

**Architecture & Design**

A serverless AWS data platform automates the ingestion, transformation, validation, and analysis of video engagement data from Wistia REST APIs.

Amazon EventBridge schedules AWS Lambda extraction workflows, while persistent watermarks and overlapping extraction windows accommodate incremental processing and delayed source updates. Downstream deduplication prevents repeated records from affecting analytical results.

AWS Glue and PySpark transform raw datasets into dimensional models stored in Apache Parquet. Amazon Athena provides the SQL analytics layer, supporting interactive Streamlit dashboards.

**Data Flow**

`Wistia REST APIs → AWS Lambda → Amazon S3 → AWS Glue / PySpark → Parquet → Amazon Athena → Streamlit`

**Implementation & Validation**

- Automated REST API ingestion with pagination and incremental extraction.
- Implemented persistent watermark management and execution manifests.
- Designed **two dimension tables, three fact tables, and seven analytical views**.
- Validated **eight consecutive days of production ingestion and processing**.
- Passed **40/40 production dataset count checks**.
- Verified zero duplicate groups across evaluated business keys.
- Achieved **100% statement and branch coverage** across two ingestion modules through **35 automated tests**.
- Implemented continuous integration and controlled deployment workflows using GitHub Actions.
- Integrated Amazon CloudWatch for execution monitoring and operational logging.
- Developed seven interactive dashboard modules.

**Business Value**

- Enables consistent monitoring of video performance and audience engagement.
- Supports audience segmentation and viewer behavior analysis.
- Provides geographical and device-level engagement insights.
- Reduces reliance on manual data extraction and reporting.
- Supports evidence-based content and digital marketing decisions.

**Technology Stack**

`Python` `SQL` `PySpark` `REST APIs` `AWS Lambda` `Amazon EventBridge` `Amazon S3` `AWS Glue` `Amazon Athena` `CloudWatch` `Parquet` `Streamlit` `GitHub Actions`


[GitHub Repository](https://github.com/melkamuteshome/wistia-video-analytics) |
[Live Dashboard](https://wistia-video-analytics.streamlit.app)


---

### 3. Wikimedia — Real-Time Streaming and Lakehouse Architecture

**Business Challenge**

Continuously generated event data requires timely ingestion, processing, and analysis. Periodic batch processing can delay visibility into emerging trends, user activities, and operational events.

**Architecture & Design**

An event-driven data pipeline integrates Wikimedia EventStreams, Apache Kafka, and PySpark Structured Streaming to process continuously generated events within a Databricks lakehouse environment.

Apache Kafka decouples event ingestion from downstream processing, while Spark Structured Streaming supports distributed transformations. Delta Lake provides persistent storage, and Unity Catalog supports centralized data governance.

The Medallion Architecture organizes data into three processing layers.

- **Bronze:** Raw event ingestion and preservation.
- **Silver:** Data cleaning, transformation, and standardization.
- **Gold:** Aggregated datasets and analytical metrics.

**Data Flow**

`Wikimedia EventStreams → Apache Kafka → Spark Structured Streaming → Databricks → Delta Lake → Analytical Dashboards`

**Implementation & Validation**

- Implemented continuous event ingestion using Apache Kafka.
- Developed distributed streaming transformations using PySpark Structured Streaming.
- Processed **4,610 Silver-layer events** during the documented execution.
- Implemented Bronze, Silver, and Gold data layers.
- Integrated Delta Lake for persistent lakehouse storage.
- Implemented centralized data governance using Unity Catalog.
- Developed analytical datasets and interactive visualizations for event monitoring.

**Business Value**

- Enables timely visibility into event activity and emerging trends.
- Supports analysis of event frequency and activity patterns.
- Provides a reusable architectural approach for operational monitoring, clickstream analytics, and event-driven applications.

**Technology Stack**

`Python` `SQL` `Apache Kafka` `PySpark` `Spark Structured Streaming` `Databricks` `Delta Lake` `Unity Catalog` `Medallion Architecture`

[GitHub Repository](https://github.com/melkamuteshome/wikimedia-realtime-data-pipeline)

---
### 4. Walmart Retail — Cloud Data Warehousing and Analytics Engineering

**Business Challenge**

Retail organizations generate large volumes of sales data across stores, departments, and reporting periods. Maintaining consistent performance metrics while preserving historical changes requires a centralized data warehouse and reliable transformation processes.

**Architecture & Design**

A cloud-based data warehouse built on Snowflake integrates retail sales data through modular dbt transformation workflows.

Dimensional modeling organizes sales transactions and descriptive attributes into analytical fact and dimension tables, supporting consistent reporting across stores, departments, and time periods.

Two historical data management strategies address different reporting requirements.

- **SCD Type 1:** Maintains the latest dimension attributes by overwriting previous values.
- **SCD Type 2:** Preserves historical versions of sales records through dbt snapshots, enabling change tracking and historical analysis.

**Data Flow**

`Retail Source Data → Snowflake → dbt Transformations → Dimensional Models → Analytical Queries → Plotly Reports`

**Implementation & Validation**

- Processed and modeled **421,570 weekly retail sales records**.
- Developed modular SQL transformation workflows using dbt.
- Designed fact and dimension tables for multidimensional sales analysis.
- Implemented two SCD Type 1 dimensions and an SCD Type 2 fact model.
- Configured dbt snapshots to preserve historical record changes.
- Implemented data quality tests to validate analytical models.
- Evaluated historical change tracking through controlled updates to sales records.
- Developed interactive analytical reports using Python and Plotly.

**Business Value**

- Enables store-level and department-level performance comparisons.
- Supports historical sales analysis and seasonal trend identification.
- Preserves historical changes for traceability and reporting.
- Provides consistent sales metrics for operational planning and performance evaluation.

**Technology Stack**

`Snowflake` `dbt` `SQL` `Python` `Plotly` `Dimensional Modeling` `Data Warehousing` `SCD Type 1` `SCD Type 2`

[GitHub Repository](https://github.com/melkamuteshome/walmart-retail-data-engineering-pipeline)

---

### 5. Restaurant Business Intelligence — AWS Data Engineering and Analytics Platform

**Business Challenge**

Restaurant businesses require consistent visibility into customer purchasing behavior, revenue trends, customer retention, promotional effectiveness, and location performance. Transactional databases capture operational activities but require additional transformation and analytical modeling to support strategic business decisions.

**Architecture & Design**

An AWS-based analytics platform transforms transactional restaurant data from SQL Server hosted on Amazon RDS into structured analytical datasets.

AWS Glue and PySpark perform distributed data transformations, while Amazon S3 provides analytical storage and Amazon Athena enables serverless SQL queries. Streamlit delivers interactive dashboards for business performance monitoring and customer analytics.

Customer-level daily snapshots preserve historical purchasing behavior, enabling longitudinal analysis of customer engagement, spending patterns, and retention.

**Data Flow**

`SQL Server / Amazon RDS → AWS Glue / PySpark → Amazon S3 → Amazon Athena → Streamlit`

**Implementation & Validation**

- Processed over **131,000 customer orders**.
- Generated **10,835,964 customer daily snapshot records**.
- Developed **eight analytical datasets** supporting customer and business performance analysis.
- Performed customer segmentation and churn analysis across **20,174 identified customers**.
- Implemented Recency, Frequency, and Monetary (RFM) analysis.
- Developed analytical models for Customer Lifetime Value (CLV), sales seasonality, and promotional effectiveness.
- Reconciled source transaction revenue with dashboard revenue, accounting for approximately **$1.78 million in total sales**.
- Validated revenue and order counts across source and reporting layers.

**Business Value**

- Identifies high-value customers and customers at risk of churn.
- Supports customer retention and targeted marketing strategies.
- Enables evaluation of discount effectiveness and loyalty programs.
- Provides visibility into sales trends and seasonal demand patterns.
- Supports performance comparisons across restaurant locations.
- Improves confidence in financial reporting through revenue reconciliation.

**Technology Stack**

`Python` `SQL` `PySpark` `SQL Server` `Amazon RDS` `AWS Glue` `Amazon S3` `Amazon Athena` `Streamlit`

[GitHub Repository](https://github.com/melkamuteshome/Restaurant-Business-insights-data-pipeline)

---


## Data Architecture & Engineering Practices

| Engineering Area | Technologies & Practices |
|---|---|
| **Programming Languages** | Python, SQL |
| **Cloud Data Platforms** | AWS, Snowflake, Databricks |
| **Data Architecture** | Data Warehousing, Data Lakes, Lakehouse Architecture, Medallion Architecture |
| **Data Modeling** | Dimensional Modeling, Star Schema, Fact and Dimension Tables, SCD Type 1 & Type 2 |
| **Data Integration** | ETL/ELT, REST APIs, Pagination, Incremental Ingestion, Watermarking |
| **Distributed Processing** | Apache Spark, PySpark, AWS Glue |
| **Real-Time Streaming** | Apache Kafka, Spark Structured Streaming, Event-Driven Architecture |
| **Data Storage** | Amazon S3, Delta Lake, Apache Parquet |
| **Databases & Warehousing** | SQL Server, Amazon RDS, Amazon Redshift, Snowflake |
| **Analytics Engineering** | dbt, SQL Transformations, Snapshots, Analytical Views |
| **Serverless Computing** | AWS Lambda, Amazon Athena |
| **Workflow Automation** | Amazon EventBridge, Scheduled Data Pipelines |
| **Data Quality & Reliability** | Data Profiling, Schema Validation, Business Rule Validation, Deduplication, Reconciliation |
| **Software Engineering** | Modular Programming, Automated Testing, Version Control, Code Coverage |
| **DevOps & CI/CD** | Git, GitHub Actions, Automated Quality Gates, Deployment Workflows |
| **Monitoring & Observability** | Amazon CloudWatch, Execution Logs, Ingestion Manifests |
| **Data Governance & Security** | Unity Catalog, AWS IAM, Access Management |
| **Business Intelligence** | Streamlit, Plotly, Interactive Dashboards, KPI Development |
| **Business Analytics** | Customer Segmentation, Churn Analysis, Revenue Analysis, Workforce Analytics, Trend Analysis |

---

## Engineering Design Considerations

Architectural decisions across these projects reflect business requirements, data characteristics, processing frequency, operational reliability, and infrastructure costs.

| Design Consideration | Engineering Decision | Project Application |
|---|---|---|
| **Scalability** | Distributed data transformations using Spark and AWS Glue | Healthcare, Restaurant |
| **Processing Latency** | Event-driven ingestion and continuous stream processing | Wikimedia |
| **Incremental Processing** | Persistent watermarks and overlapping extraction windows | Wistia |
| **Historical Tracking** | SCD Type 1 and Type 2 change management using dbt | Walmart |
| **Data Integrity** | Source-to-target reconciliation and business rule validation | Healthcare, Restaurant |
| **Fault Recovery** | Execution manifests, persistent state, and deduplication | Wistia |
| **Cost Optimization** | Serverless processing and validated analytical snapshots | Healthcare, Wistia |
| **Maintainability** | Modular transformations, version control, and automated testing | Walmart, Wistia |
| **Data Governance** | Centralized metadata management and access controls | Wikimedia |
| **Observability** | Execution logging, monitoring, and ingestion validation | Wistia |

---
## Engineering & Industry Focus

Data engineering is the primary focus of this portfolio, encompassing the architecture, development, deployment, and maintenance of cloud-based data platforms, distributed data pipelines, and enterprise analytics solutions.

Engineering priorities include scalable infrastructure, reliable data processing, automated workflows, data quality, observability, and cost-efficient system design.

Integration with data science, artificial intelligence, and industrial systems engineering extends these platforms into predictive analytics, intelligent automation, and operational optimization.

### Core Engineering Areas

- Cloud Data Engineering and Enterprise Data Platforms
- ETL/ELT Pipeline Design and Development
- Distributed Data Processing and Big Data Technologies
- Data Warehousing and Lakehouse Architecture
- Real-Time Streaming and Event-Driven Systems
- Data Modeling and Analytics Engineering
- Data Quality, Governance, and Observability
- Workflow Orchestration and Automation
- Data Infrastructure and CI/CD
- Business Intelligence and Decision Support

