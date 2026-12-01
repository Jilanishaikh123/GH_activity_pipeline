# GitHub Source Data Contract

## 1. Purpose

This document defines the data we collect from the GitHub REST API for the Open Source Repository Activity Analytics Platform.

It describes:

- The source API endpoint.
- The repositories included in the project.
- The extraction approach.
- The fields collected from GitHub.
- Additional metadata added by our ingestion pipeline.
- Data types and important limitations.

## 2. Data Source

**Source:** GitHub REST API

**Endpoint:**

`GET /repos/{owner}/{repo}/issues`

This endpoint returns issues and pull requests belonging to a repository.

We identify pull requests by checking whether the response contains the `pull_request` field:

- If `pull_request` exists, the record is a pull request.
- If `pull_request` does not exist, the record is an issue.

We collect both issues and pull requests because they provide useful information about repository activity.

## 3. Repositories

The initial project will collect data from these public GitHub repositories:

| Repository Owner | Repository Name |
| ---------------- | --------------- |
| apache           | airflow         |
| apache           | spark           |
| pandas-dev       | pandas          |
| dbt-labs         | dbt             |
| duckdb           | duckdb          |

The repository owner and name will be maintained in the project configuration.

## 4. Extraction Strategy

### Initial Load

For the initial load, we will collect issues and pull requests that were updated within the previous 90 days.

The extraction will use the `since` parameter with the `updated_at` field.

This means records created before the 90-day period may still be collected if they were updated during that period.

### Incremental Load

After the initial load, the pipeline will run daily.

For each repository, we will maintain a watermark based on the `updated_at` timestamp of the last successfully processed extraction.

The next extraction will use this watermark as its starting point, with a small overlap window to reduce the possibility of missing updates.

The watermark will only advance after the pipeline run has completed successfully.

### Pagination

The API returns a limited number of records per response.

We will use:

- `per_page=100` to request up to 100 records per page.
- Pagination to retrieve subsequent pages.
- `state=all` to include both open and closed records.

The ingestion process must retrieve all available pages for the requested extraction window.

## 5. Source Fields

The following fields will be collected from the GitHub API response.

| Field          | Data Type           | Description                                            |
| -------------- | ------------------- | ------------------------------------------------------ |
| `id`           | BIGINT              | Unique GitHub issue resource ID.                       |
| `number`       | INTEGER             | Issue or pull request number within its repository.    |
| `title`        | STRING              | Title of the issue or pull request.                    |
| `state`        | STRING              | Current state: open or closed.                         |
| `body`         | STRING              | Description or content of the issue or pull request.   |
| `created_at`   | TIMESTAMP           | Date and time when the record was created.             |
| `updated_at`   | TIMESTAMP           | Date and time when the record was last updated.        |
| `closed_at`    | TIMESTAMP, nullable | Date and time when the record was closed.              |
| `comments`     | INTEGER             | Number of comments on the record.                      |
| `user.id`      | BIGINT              | GitHub user ID of the record's creator.                |
| `user.login`   | STRING              | GitHub username of the record's creator.               |
| `labels`       | ARRAY               | Labels assigned to the record.                         |
| `pull_request` | OBJECT, nullable    | Present for pull requests; absent for ordinary issues. |
| `html_url`     | STRING              | URL of the issue or pull request on GitHub.            |
| `locked`       | BOOLEAN             | Indicates whether the conversation is locked.          |

Some fields may be null or absent depending on the record and its current state.

## 6. Additional Ingestion Metadata

Our ingestion pipeline will add the following fields to the collected records.

| Field                 | Data Type | Description                                                             |
| --------------------- | --------- | ----------------------------------------------------------------------- |
| `repository_owner`    | STRING    | Owner of the repository, obtained from project configuration.           |
| `repository_name`     | STRING    | Repository name, obtained from project configuration.                   |
| `ingestion_timestamp` | TIMESTAMP | Date and time when our pipeline collected the record.                   |
| `run_id`              | STRING    | Unique identifier for the pipeline execution that collected the record. |

These fields are not part of the original issue data. They are added to support tracking, auditing, and troubleshooting.

## 7. Data Handling and Modelling

### Issue and Pull Request Identification

The GitHub `id` field will be used as the unique identifier for a record.

The `number` field is only unique within a repository. Therefore, it should not be treated as a globally unique identifier.

We will also use the repository owner and name to identify the repository associated with each record.

### Labels

A record can have multiple labels.

Labels will be extracted from the API response and handled separately in the transformation layer so that we can analyse categories such as bugs, enhancements, and other types of work.

Label names are defined by individual repository maintainers. They may differ between repositories, so cross-repository category analysis may require a standardised mapping.

### Current and Historical Records

We will maintain two different representations:

**Current records**

- Store the latest observed version of each issue or pull request.
- When an existing record is updated, its current representation will be updated with the latest values.

**Historical records**

- Store the different versions of a record that our pipeline has observed.
- A new version will be identified using the record ID and its `updated_at` timestamp.
- Repeated ingestion of the same version should not create duplicate historical records.

The historical table will only contain versions observed by our pipeline. It will not contain every change made to an issue before our initial extraction.

## 8. Historical Data Limitation

The initial extraction covers records updated within the previous 90 days.

As a result:

- We will not have the complete historical versions of older issues.
- Issues updated and closed before the initial extraction window may not be collected.
- We cannot reconstruct changes that occurred before our pipeline started collecting data.
- Historical records will grow as our daily incremental pipeline observes new versions.

Therefore, historical analysis will represent the history captured by our pipeline, not the complete lifetime history of GitHub issues and pull requests.

## 9. API and Extraction Considerations

The ingestion process must account for the following:

- GitHub API pagination.
- API rate limits.
- Authentication where required.
- Temporary API failures and retries.
- HTTP 403 and 429 responses.
- Duplicate records caused by the overlap window.
- Records updated while an extraction is running.

The extraction process must be idempotent, meaning that retrying a pipeline run should not create duplicate or inconsistent records.

The `updated_at` field will be used for incremental extraction, but the API is not a complete change-event log. If a record changes multiple times between two extractions, we may only observe its latest state.

## 10. Scope

This data contract covers the initial source data collected from the GitHub issues endpoint.

The project will focus on:

- Issue and pull request activity.
- Open and closed record counts.
- Creation and update trends.
- Issue and pull request labels.
- Comment activity.
- Contributor activity.
- Repository-level comparisons.

Additional source fields may be introduced later if they provide clear value to the project's analytical requirements.

---

**Document status:** Initial version  
**Source:** GitHub REST API  
**Extraction frequency:** Daily after initial load  
**Initial extraction window:** Previous 90 days based on `updated_at`
