# AWS Cloud Engineering & DevOps Projects

This portfolio highlights the key projects I built to master AWS Cloud Engineering.

It documents my hands-on learning process, moving from core infrastructure to complex serverless and AI integrations. The goal was to take theoretical concepts and apply them to build secure, cost-effective, and automated systems using industry-standard tools.

## Core Tech Stack

I use a consistent, production-oriented stack across these projects:

* **Infrastructure as Code:** Terraform (Modular setup, remote state management).
* **Application Logic:** Python 3.11 (Boto3, Flask, Asyncio).
* **Compute & Database:** AWS Lambda (Serverless), EC2, DynamoDB, RDS (MySQL), S3.
* **Operations & AI:** Amazon Bedrock, CloudWatch, EventBridge, SNS.

---

## Featured Projects

### 1. [GenAI Customer Support Agent](https://github.com/xDaryamo/aws-ai-customer-support-agent)
**Focus:** Generative AI Integration, Hybrid Architecture

A ticket management system designed to reduce response times for critical issues. Instead of basic keyword matching, it uses Amazon Bedrock to analyze the sentiment and intent of incoming queries.

* **Architecture:** Hybrid setup. The backend runs on EC2 (Flask) for control, while RDS manages structured data persistence.
* **Key Technical Detail:** Automated intent classification tags tickets as "High Priority" or "Sales Opportunity," triggering immediate SES alerts to the relevant teams.

### 2. [Serverless FinOps Dashboard](https://github.com/xDaryamo/aws-cloud-cost-monitor)
**Focus:** Cost Optimization, Serverless

A monitoring tool built to bridge the gap between raw AWS billing logs and business insights. It automates the analysis of Cost Explorer data to visualize spending by category.

* **Architecture:** 100% Serverless. Uses Lambda for data fetching and processing, EventBridge for scheduling, and S3 to host the dashboard.
* **Key Technical Detail:** Includes custom logic to track AI/ML specific costs (e.g., Bedrock tokens) and alerts on usage spikes that exceed defined thresholds, preventing budget overruns.

### 3. [Website Uptime & Reliability Monitor](https://github.com/xDaryamo/aws-website-uptime-monitor)
**Focus:** SRE, Observability

A monitoring system that validates service availability beyond simple "ping" checks. It ensures the application is actually serving content correctly to users.

* **Architecture:** Event-driven design using Lambda and DynamoDB for logging time-series availability data.
* **Key Technical Detail:** Implements multi-layer health checks (Status Code + Latency + HTML Content). I added logic to suppress alerts during known maintenance windows to avoid false positives in the logging data.

### 4. [Automated S3 Backup System](https://github.com/xDaryamo/aws-s3-backup-automation)
**Focus:** Disaster Recovery, Automation

An off-site backup solution focused on data integrity and storage efficiency.

* **Architecture:** Python automation scripts integrated with S3 Lifecycle Policies.
* **Key Technical Detail:** Uses MD5 checksums to perform incremental backups (transferring only modified files) to save bandwidth. It automatically tiers older data to S3 Glacier to minimize storage costs while maintaining compliance.

---

## Contact

If you have questions about the implementation details or the architecture decisions behind these projects, feel free to reach out.

[LinkedIn Profile](https://www.linkedin.com/in/dario-mazza/) | [dariomazza.net](https://dariomazza.net)
