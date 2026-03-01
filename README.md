🚀 AI-Powered Data Governor System (n8n + SQL + AI Agents)
## 📄 Executive Summary Output

![Executive Summary](https://raw.githubusercontent.com/SambhavNath/N8N-workflow-/c67cda5aef3b028566ece9b1c157db96a1551b0b/Screenshot%202026-02-28%20163606.png)

An automated Data Governance workflow built using n8n, PostgreSQL, AI Agents, and Google Workspace APIs.

This system detects database quality issues, requests approval before applying fixes, executes controlled SQL updates, and automatically generates an executive summary report.

📌 Problem Statement

Manual database monitoring is:

Time-consuming

Error-prone

Lacking structured approval

Poorly documented

This project solves that by creating a governed, automated data quality pipeline.

🧠 Solution Overview

The Data Governor system follows four structured phases:

Investigate Database

Approval Process

SQL Fix Execution

Executive Summary Generation

It ensures safe automation with human oversight and audit tracking.

🏗 System Architecture
Trigger → Investigate Issues → Approval Email → Execute SQL Fix → Generate Report → Share Docs
🔍 Phase 1 – Investigate Database

AI-powered Master Data Investigator Agent

Calls SQL execution tool

Detects:

NULL values

Inconsistent records

Critical data issues

Outputs structured JSON objects

Splits issues into individual workflow items

Tech Used:

AI Agent (Tool Calling)

PostgreSQL Node

Structured Output Parser

📩 Phase 2 – Human-in-the-Loop Approval

Sends automated approval email

Uses "Send and Wait for Response"

User replies YES / Approve

Conditional logic controls execution

Why Important?

Prevents unsafe auto-updates

Adds governance layer

Ensures accountability

Tech Used:

Gmail Integration

IF Node Logic

Controlled branching

🛠 Phase 3 – SQL Fix Execution

Data Cleaner Agent receives approved issues

Executes SQL update statements

Processes issues one by one using loop logic

Logs executed queries

Example Fix:

UPDATE employees 
SET name = 'Unknown' 
WHERE name IS NULL;

Tech Used:

PostgreSQL Node

Loop Over Items

Conditional Execution

📄 Phase 4 – Executive Summary Generation

Merge + Aggregate nodes summarize results

AI generates executive-level summary

Google Docs file created/updated automatically

Report link shared with user

Includes:

Total issues found

Issues resolved

Pending issues

Executed SQL logs

Tech Used:

Google Gemini Chat Model

Google Docs API

Google Drive Integration

⚙️ Technology Stack

n8n (Workflow Automation)

PostgreSQL

AI Agents (Tool Calling)

Gmail API

Google Docs API

Google Drive API

Structured Output Parsers

🔐 Governance & Safety

Human approval before execution

Structured SQL execution

Issue-level processing (no bulk blind updates)

Automatic audit documentation

📈 Business Impact

Reduces manual effort

Improves data quality

Prevents production risk

Creates audit-ready documentation

Scalable for enterprise use

🔮 Future Improvements

Role-based approval

Error alerting system

Dashboard for issue tracking

Scheduled health checks

Power BI monitoring integration

📂 How to Use

Import the workflow JSON into n8n.

Configure:

PostgreSQL credentials

Gmail OAuth

Google Docs/Drive credentials

Execute workflow.

Approve fix via email.

Review generated executive report.
