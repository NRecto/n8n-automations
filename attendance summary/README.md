# 🚀 Automated HR Attendance & Payroll Calculation System

**Role:** Automation Engineer / Technical VA
**Tools:** n8n, JavaScript (ES6), Google Sheets API (v4), Gmail API

![Workflow Architecture](https://img.shields.io/badge/Status-Production-green)

![n8n Workflow Screenshot](../images/AttendanceSummary.png)

## 📋 Executive Summary
**The Problem:**
An internal HR team was manually calculating employee attendance summaries. The process involved exporting unsanitized data from legacy software and manually calculating Night Differentials, Overtime, and Holiday pay.
* **Time Spent:** Overnight processing (8+ hours).
* **Error Rate:** High risk of human calculation errors.

**The Solution:**
I engineered a full-stack automation workflow in n8n that ingests raw data, performs complex labor code calculations using JavaScript, and programmatically formats a Google Sheet report.
* **New Processing Time:** < 2 minutes.
* **Data Integrity:** 100% automated sanitization and calculation.

---

## ⚙️ System Architecture

This workflow follows an **ETL (Extract, Transform, Load)** pattern:

```mermaid
graph TD
    A[Form Trigger: Date Range] -->|Fetch Raw Data| B(Legacy API Mock)
    B --> C{Data Cleaning JS}
    C -->|Calculate Night Diff/OT| D[Aggregation Logic]
    D -->|Group by Client| E[Sort & Structure]
    E --> F[Google Sheets API]
    F -->|Batch Update| G[Format Headers & formulas]
    G --> H[Email Notification]
```
## Key Technical Highlights
1. Advanced Logic with JavaScript (Code Nodes)

    Unlike simple "drag-and-drop" automations, this workflow uses extensive JavaScript to handle complex business logic:

    **Complex Time Calculations:** Custom functions to calculate Night Differential (10 PM - 6 AM), accounting for breaks and shifts crossing midnight.

    **Holiday & Rest Day Logic:** Automatic detection of holidays vs. regular days to apply correct pay multipliers (e.g., determining legal_holiday_overtime vs regular_overtime).

    **Data Structure:** Transforming flat JSON arrays into nested objects grouped by Company and Employment Status.

2. Programmatic Google Sheets Formatting

    Instead of simply appending rows, this workflow acts as a software application:

    **Dynamic Sheet Management:** Checks if a sheet exists, duplicates templates, and renames tabs based on the dataset.

    **Formula Injection:** Dynamically writes Excel formulas (e.g., =SUM(E8,F8...)) into the cells during the upload process.

    **Batching:** Uses SplitInBatches to handle API rate limits when processing large employee rosters.

## 🛠️ How to Use This Workflow
**Prerequisites**

**n8n Instance:** Self-hosted or Cloud.

**Google Cloud Console:** OAuth2 credentials with scopes for Drive and Sheets.

**Input Data:** Expects a JSON array containing TimeIn, TimeOut, and WorkDate.

### **Configuration**
**Import:** Download the workflow.json from this repository and import it into n8n.

**Credentials:** Update the Google Sheets and Gmail credential nodes with your own OAuth Client IDs.

**Spreadsheet ID:** Replace the placeholder spreadsheetId in the "Create Spreadsheet" node with your template file ID.