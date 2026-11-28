# Open Source Repository Activity Analytics Platform

## 1. Project Overview

This project aims to build a data engineering platform that collects, processes, and stores activity data from selected public GitHub repositories.

The platform will collect information about issues and pull requests through the GitHub REST API.

## 2. Project Objectives

The primary objectives are to:

- Extract issue and pull request data from selected GitHub repositories.
- Implement an incremental data extraction mechanism.
- Store raw data for future processing and auditing.
- Clean and transform raw data into structured datasets.
- Load processed data into a cloud data warehouse.
- Automate and orchestrate pipeline execution.
- Enable analytical queries on repository activity.

## 3. Data Source

**Source:** GitHub REST API

**Selected repositories:**

- apache/airflow
- apache/spark
- pandas-dev/pandas
- dbt-labs/dbt-core
- duckdb/duckdb

**Data to be collected:**

- Issue details
- Pull request details
- Repository information
- User information associated with issues and pull requests
- Labels and other relevant metadata

## 4. Data Extraction Requirements

The ingestion process must:

- Extract data from the GitHub REST API.
- Support pagination to retrieve large result sets.
- Handle API errors and rate limits.
- Implement appropriate retry mechanisms.
- Perform an initial extraction covering the previous 90 days.
- Support incremental extraction based on the `updated_at` timestamp.
- Maintain a separate extraction watermark for each repository.
- Use an overlap window to reduce the possibility of missing updated records.

## 5. Data Storage Requirements

The platform will use Amazon S3 for data storage.

The storage process will follow a layered approach:

- **Bronze layer:** Store raw API responses in JSON format.
- **Silver layer:** Store cleaned and transformed data in Parquet format.

The processed data will subsequently be loaded into Amazon Redshift for analytical purposes.

## 6. Data Transformation Requirements

The transformation process must:

- Handle missing and invalid values.
- Standardise column names and data types.
- Flatten nested JSON structures where required.
- Remove duplicate records.
- Handle issues and pull requests appropriately.
- Maintain relevant timestamps.
- Produce structured datasets suitable for analytical queries.

Apache Spark with PySpark will be used for data transformations through AWS Glue.

## 7. Data Warehouse Requirements

Amazon Redshift Serverless will be used as the analytical data warehouse.

The warehouse should:

- Follow a suitable dimensional modelling approach.
- Maintain fact and dimension tables.
- Support incremental data loading.
- Prevent duplicate records during repeated pipeline executions.
- Maintain current issue and pull request states.
- Retain observed historical versions where applicable.

## 8. Pipeline Orchestration Requirements

Apache Airflow will be used to orchestrate the pipeline.

The orchestration process must:

- Execute pipeline tasks in the correct sequence.
- Support scheduled execution.
- Handle task failures and retries.
- Monitor task execution status.
- Maintain pipeline execution logs.
- Ensure that extraction watermarks are updated only after successful processing.

## 9. Testing Requirements

The project must include:

- Unit testing for Python ingestion logic.
- Unit testing for PySpark transformations.
- Integration testing for interactions between pipeline components.
- Validation of data quality rules.
- Testing of incremental extraction and repeated pipeline execution.

PySpark unit tests will run locally and through GitHub Actions using small datasets. Larger-scale transformation tests will be performed using AWS Glue.

## 10. Monitoring and Logging Requirements

The platform should maintain sufficient logs to monitor pipeline execution.

Amazon CloudWatch will be used to monitor AWS resources and relevant execution logs.

The pipeline should record:

- Execution start and end times.
- Execution status.
- Records extracted.
- Records processed.
- Records loaded.
- Errors and failure details.

## 11. Version Control and Automation

Git and GitHub will be used for version control and source code management.

GitHub Actions will be used to automate:

- Code quality checks.
- Unit tests.
- Selected integration tests.
- Deployment workflows.

Docker will be used to maintain consistent development and testing environments.

## 12. Scope Limitations

The initial implementation will focus on:

- Selected public GitHub repositories.
- Issues and pull requests.
- Initial 90-day historical extraction.
- Daily incremental extraction.
- AWS-based data storage, processing and warehousing.

The initial implementation will not attempt to capture every historical edit or every type of GitHub activity.
