
# ecs-container-orchestration-with step function

## Project Overview

This project demonstrates a production-style ecommerce order processing pipeline built using AWS cloud-native services. The solution validates incoming order data, moves approved data through the processing workflow, stores operational metrics, and provides orchestration and scheduling capabilities.

The architecture leverages Docker containers running on Amazon ECS Fargate, AWS Step Functions for orchestration, Amazon EventBridge for scheduling, Amazon S3 for storage, and Amazon DynamoDB for operational reporting.

---

# Business Problem

An ecommerce organization receives order files from multiple channels throughout the day. These files are delivered into a centralized data lake for processing and reporting.

The business faces several challenges:

* Invalid order records enter downstream systems.
* Duplicate orders affect revenue calculations.
* Missing customer or product information causes processing failures.
* Manual validation processes are time-consuming.
* Manual file movement increases operational overhead.
* Limited visibility into processing outcomes delays issue resolution.

As order volumes increase, the company requires a scalable, automated solution capable of validating, processing, and tracking incoming order data with minimal human intervention.

---

# Business Solution

The solution automates the entire order processing workflow.

The solution automates the entire ecommerce order processing workflow from ingestion through reporting and monitoring.
Order files arrive in Amazon S3 and are stored in the Raw area.
Amazon EventBridge triggers the workflow according to a predefined schedule.
AWS Step Functions initiates and orchestrates the end-to-end processing workflow.
Amazon ECS launches the Data Validation container as a task on AWS Fargate.
The Data Validation container validates file structure, mandatory fields, data types, and business rules.
AWS Step Functions evaluates the validation results and determines the next action.
If validation succeeds, Amazon ECS launches the ETL Wrangler container as a task on AWS Fargate.
The ETL Wrangler container performs data transformation, KPI generation, file movement, and archival processing.
Processing metrics and KPI summaries are stored in Amazon DynamoDB for operational reporting.
Failed files or validation errors are routed to designated failure locations for investigation and remediation.
Amazon CloudWatch captures container logs, workflow execution details, task performance metrics, and operational events for monitoring and troubleshooting

The result is a reliable, scalable, and repeatable data processing platform.

---

# Target Users

## Data Engineers

Responsible for:

* Maintaining data pipelines
* Monitoring workflow execution
* Troubleshooting failures
* Deploying new pipeline versions

## Data Analysts

Responsible for:

* Consuming processed order data
* Producing reports and dashboards
* Analyzing sales trends

## Operations Teams

Responsible for:

* Monitoring daily processing activities
* Reviewing failed records
* Tracking operational performance

## Business Managers

Responsible for:

* Monitoring order volumes
* Tracking revenue metrics
* Measuring operational efficiency

## Platform Engineers

Responsible for:

* Managing AWS infrastructure
* Monitoring ECS workloads
* Maintaining security and governance controls

---

# Expected Outputs

## Validated Orders

Clean order files successfully processed and stored within the processed S3 location.

## Failed Orders

Invalid records moved to a failure location for investigation and remediation.

## Operational Metrics

Stored in DynamoDB:

* Total Orders Processed
* Total Revenue
* Failed Record Count
* Processing Timestamp
* Daily Processing Summary

## Monitoring Information

Stored in CloudWatch:

* ECS Task Logs
* Validation Results
* Workflow Execution Status
* Processing Errors

---

# Architecture


# AWS Services Used

* Amazon S3
* Amazon ECS Fargate
* Amazon ECR
* AWS Step Functions
* Amazon DynamoDB
* Amazon EventBridge
* Amazon CloudWatch
* AWS IAM

---

# Project Structure

```text
Lab5-ecs-step-function-dynamodb/
│
├── data-validation/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── data-movement/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── step-function/
│   └── state-machine.json
│
├── iam/
│   └── task-role-policy.json
│
├── docs/
│   ├── architecture.png
│   └── screenshots/
│
├── README.md
│
└── commands.md
```

---

# Data Validation Container

Purpose:

Validate incoming ecommerce order data before processing.

Validation checks include:

* Null value checks
* Duplicate order detection
* Data type validation
* Mandatory field validation
* File existence validation
* Business rule validation

Output:

* Validation Passed
* Validation Failed

---

# Data Movement Container

Purpose:

Process validated order files and move them to the next stage.

Responsibilities:

* Move validated files
* Archive processed files
* Generate processing metrics
* Update DynamoDB summaries
* Write processing logs

Output:

* Processed Orders
* Archived Files
* Operational Metrics

---

# Benefits

## Improved Data Quality

* Prevents bad data entering downstream systems.
* Reduces reporting errors.

## Reduced Manual Effort

* Eliminates manual validation.
* Eliminates manual file movement.

## Increased Scalability

* Supports growing order volumes.
* Uses serverless infrastructure.

## Operational Visibility

* Centralized monitoring.
* Processing metrics available in DynamoDB.

## Cost Efficiency

* Pay-per-use execution model.
* No server management required.

---

# Future Enhancements

* SNS notifications for failures
* Athena reporting layer
* Redshift analytics layer
* Data quality scoring
* Automated anomaly detection
* Dashboard using QuickSight or Streamlit

---

# Author

Seun Fatinikun

Organizing Objects Ltd

Building scalable, governed, and intelligent data platforms using AWS Cloud technologies.
