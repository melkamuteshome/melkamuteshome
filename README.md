
## Featured Data Engineering Projects

My portfolio demonstrates the design and implementation of end-to-end data engineering solutions that address real-world business challenges across healthcare, retail, hospitality, real-time streaming, and digital marketing.

These projects showcase my expertise in cloud data engineering, distributed data processing, data warehousing, real-time streaming, dimensional modeling, data quality, automation, and business intelligence.

### 1. Healthcare Metrics Data Pipeline

**Business Problem**

Healthcare organizations need reliable insights into staffing adequacy, workforce composition, facility occupancy, and operational performance. Fragmented and complex healthcare datasets make consistent reporting and workforce planning challenging.

**Engineering Solution**

Designed and implemented an end-to-end AWS data engineering platform that transforms large-scale healthcare staffing records into reliable analytical datasets and interactive business intelligence dashboards.

**Key Achievements and Business Value**

- Processed over 1.3 million facility-day records across 14,564 healthcare facilities.
- Implemented Bronze, Silver, and Gold data layers to improve data organization and analytical accessibility.
- Developed dimensional data models supporting workforce and facility performance analysis.
- Successfully completed 58 data quality validation checks.
- Enabled analysis of staffing levels, workforce composition, occupancy, and capacity utilization.
- Developed seven interactive dashboard pages supporting operational decision-making.
- Implemented automated CI validation using GitHub Actions.

**Technologies:** Python, PySpark, AWS Lambda, Amazon S3, AWS Glue, Amazon Redshift, SQL, Streamlit, GitHub Actions.

[GitHub Repository](https://github.com/melkamuteshome/healthcare-metrics-data-pipeline) | [Live Dashboard](https://healthcare-staffing-analytics.streamlit.app/)

---

### 2. Walmart Retail Data Engineering Pipeline

**Business Problem**

Retail organizations generate large volumes of sales data across stores, departments, and reporting periods. Without centralized data management, businesses struggle to identify sales trends, compare store performance, and maintain accurate historical records.

**Engineering Solution**

Developed a cloud-based retail data warehouse using Snowflake and dbt to transform raw sales data into structured, reliable, and business-ready analytical models.

**Key Achievements and Business Value**

- Processed and modeled 421,570 weekly retail sales records.
- Designed dimensional data models for efficient analytical reporting.
- Automated data transformation workflows using dbt.
- Implemented Slowly Changing Dimensions (SCD Type 1 and Type 2) to manage historical changes.
- Established data quality testing to improve analytical reliability.
- Enabled sales trend analysis, store performance comparisons, and historical reporting.
- Developed interactive analytical reports supporting retail business decisions.

**Technologies:** Snowflake, dbt, SQL, Python, Plotly, Dimensional Modeling, Data Warehousing.

[GitHub Repository](https://github.com/melkamuteshome/walmart-retail-data-engineering-pipeline)

---

### 3. Restaurant Business Insights Data Pipeline

**Business Problem**

Restaurant businesses need to understand customer purchasing behavior, customer retention, sales performance, promotional effectiveness, and location profitability. Transactional systems alone provide limited visibility into these business opportunities.

**Engineering Solution**

Designed and implemented an end-to-end AWS analytics platform that transforms transactional restaurant data into actionable customer intelligence and business performance insights.

**Key Achievements and Business Value**

- Processed over 131,000 customer orders.
- Generated eight business-ready analytical datasets.
- Produced over 10.8 million customer daily snapshot records.
- Implemented Customer Lifetime Value (CLV), RFM segmentation, and customer churn analysis.
- Enabled evaluation of discount effectiveness and customer loyalty programs.
- Supported sales forecasting insights through historical trends and seasonality analysis.
- Developed interactive dashboards for sales, customer behavior, location performance, and marketing effectiveness.

**Technologies:** Python, SQL, Amazon RDS, SQL Server, AWS Glue, PySpark, Amazon S3, Amazon Athena, Streamlit.

[GitHub Repository](https://github.com/melkamuteshome/Restaurant-Business-insights-data-pipeline)

---

### 4. Wikimedia Real-Time Data Pipeline

**Business Problem**

Organizations increasingly generate continuous streams of data that require timely processing and analysis. Traditional batch-processing systems can introduce delays, limiting visibility into rapidly changing events and operational activities.

**Engineering Solution**

Developed a real-time data engineering pipeline using Apache Kafka, PySpark Structured Streaming, and Databricks to ingest, process, and organize continuous Wikimedia event streams.

**Key Achievements and Business Value**

- Implemented real-time event ingestion using Apache Kafka.
- Developed distributed stream-processing workflows using PySpark Structured Streaming.
- Implemented Medallion Architecture to progressively transform raw events into analytical datasets.
- Leveraged Delta Lake for reliable lakehouse data management.
- Implemented data governance using Unity Catalog.
- Enabled timely access to continuously generated event data.
- Demonstrated an architecture applicable to real-time monitoring, operational intelligence, and event-driven analytics.

**Technologies:** Apache Kafka, Python, PySpark Structured Streaming, Databricks, Delta Lake, Unity Catalog, Medallion Architecture.

---

### 5. Wistia Video Analytics Data Pipeline

**Business Problem**

Marketing teams and content creators need reliable insights into video performance, audience engagement, viewer behavior, and content effectiveness. Analytics distributed across multiple API endpoints make manual reporting time-consuming and difficult to maintain.

**Engineering Solution**

Designed, developed, and deployed an automated, serverless AWS data engineering platform that integrates Wistia REST APIs, incremental ingestion, distributed ETL processing, dimensional modeling, and interactive business intelligence.

**Key Achievements and Business Value**

- Automated REST API extraction with pagination, incremental loading, and persistent watermark management.
- Implemented serverless ingestion and scheduled processing using AWS Lambda and EventBridge.
- Developed distributed ETL workflows using AWS Glue and PySpark.
- Designed two dimension tables, three fact tables, and seven Athena analytical views.
- Validated eight consecutive days of production ingestion and processing.
- Successfully completed 40/40 production dataset checks with zero duplicate groups for evaluated keys.
- Achieved 100% statement and branch coverage for ingestion modules through 35 automated tests.
- Implemented automated CI and controlled deployment workflows using GitHub Actions.
- Deployed seven interactive Streamlit dashboard modules supporting video performance, audience segmentation, geographical analysis, device usage, and engagement analysis.

**Technologies:** Python, PySpark, SQL, REST API, AWS Lambda, Amazon EventBridge, Amazon S3, AWS Glue, Amazon Athena, CloudWatch, Parquet, Streamlit, GitHub Actions.

[GitHub Repository](https://github.com/melkamuteshome/wistia-video-analytics) | [Live Dashboard](https://wistia-video-analytics.streamlit.app)

---

## Engineering Capabilities Demonstrated

| Engineering Capability | Technologies and Methodologies |
|---|---|
| Cloud Data Engineering | AWS, Snowflake, Databricks |
| Batch Data Processing | Python, PySpark, AWS Glue, dbt |
| Real-Time Data Processing | Apache Kafka, Spark Structured Streaming |
| API Integration | REST APIs, Pagination, Incremental Extraction |
| Data Warehousing | Snowflake, Amazon Redshift, Dimensional Modeling |
| Data Lake and Lakehouse | Amazon S3, Delta Lake, Apache Parquet |
| Data Architecture | Medallion Architecture, Star Schema, SCD Type 1 and Type 2 |
| Workflow Automation | AWS Lambda, Amazon EventBridge |
| Data Quality | Automated Testing, Reconciliation, Duplicate Detection |
| DevOps and CI/CD | Git, GitHub Actions, Automated Quality Gates |
| Data Governance | Unity Catalog, AWS IAM |
| Monitoring and Observability | Amazon CloudWatch, Operational Logging |
| Business Intelligence | SQL, Streamlit, Plotly, KPI Development |

## Business Domains

- Healthcare Analytics and Workforce Planning
- Retail Sales and Performance Analytics
- Customer Intelligence and Marketing Analytics
- Real-Time Event Processing and Operational Intelligence
- Digital Media and Audience Engagement Analytics

My engineering approach combines cloud computing, software engineering, data analytics, and systems engineering to transform complex data into reliable, scalable, and business-ready solutions.
