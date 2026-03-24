# Healthcare Claims ETL Pipeline 

## Overview

This project demonstrates the design of a scalable, event-driven ETL pipeline for processing healthcare claims data. It is inspired by real-world data engineering workflows used in healthcare organizations, where large volumes of sensitive data need to be processed reliably, efficiently, and with strong data quality controls.

The pipeline ingests raw claims data, validates it, transforms it into an optimized format, and makes it available for analytics.

---

## Problem Statement

Healthcare data, especially claims data, is often inconsistent, incomplete, and high in volume.
Some common challenges include:

* Missing patient or claim information
* Inconsistent data formats
* High processing latency for large datasets
* Lack of monitoring and failure handling

This project focuses on building a pipeline that addresses these challenges while maintaining scalability and reliability.

---

## Solution Architecture

The pipeline follows a serverless, event-driven architecture:

S3 (Raw Data)
→ Lambda (Validation + Trigger)
→ AWS Glue (PySpark ETL)
→ S3 (Processed Parquet Data)
→ Athena (Query Layer)

Supporting components:

* CloudWatch for logging and monitoring
* SNS for alert notifications
* SQS Dead Letter Queue for failed records

---

## Tech Stack

* AWS S3
* AWS Lambda
* AWS Glue (PySpark)
* AWS Athena
* AWS CloudWatch
* AWS SNS
* AWS SQS

---

## Dataset

The dataset represents synthetic healthcare claims data with fields such as:

* patient_id
* claim_id
* diagnosis_code
* procedure_code
* claim_amount
* admission_date

---

## ETL Process

### 1. Ingestion

Raw CSV files are uploaded to an S3 bucket.

### 2. Validation (Lambda)

* Ensures required fields are present
* Rejects malformed records
* Triggers the Glue job

### 3. Transformation (Glue - PySpark)

* Removes null or invalid records
* Filters high-value claims for analysis
* Converts data from CSV to Parquet
* Applies partitioning to improve performance

### 4. Storage

Processed data is stored in S3 in Parquet format for efficient querying.

### 5. Analytics

Amazon Athena is used to query the processed dataset.

---

## Data Quality & Reliability

This pipeline includes multiple layers of reliability:

* Schema validation at ingestion
* Filtering of invalid or incomplete records
* Retry mechanisms using AWS services
* Dead Letter Queue (SQS) for failed records
* CloudWatch logging for debugging and monitoring
* SNS alerts for failure notifications

---

## Performance Optimization

* Partitioning based on admission_date
* Reduced data shuffling during transformations
* Use of columnar storage (Parquet) for faster queries
* Efficient Spark transformations

---

## Example Query (Athena)

```sql
SELECT diagnosis_code, COUNT(*) AS total_claims
FROM healthcare_claims_processed
WHERE claim_amount > 10000
GROUP BY diagnosis_code;
```

---

## My Learnings

Through this project, I focused on:

* Designing event-driven data pipelines
* Handling data quality issues in large datasets
* Understanding how to optimize Spark jobs
* Implementing monitoring and failure handling in distributed systems

One key challenge was ensuring efficient data processing while minimizing shuffle operations. This was addressed by improving partitioning strategies and restructuring transformations.

---

## Future Improvements

* Add real-time streaming using Kafka or Kinesis
* Implement data governance and compliance checks (HIPAA-like controls)
* Integrate a dashboard for monitoring pipeline health
* Automate infrastructure using Terraform

---

## Conclusion

This project reflects how modern healthcare data pipelines are designed using cloud-native services. It emphasizes scalability, reliability, and data quality, which are critical in healthcare and enterprise data engineering environments.
