# Licenses & Contracts Compliance Dashboard

## Project Overview

This project presents a Power BI dashboard designed to monitor license and contract compliance, upcoming expirations, pending approvals, and renewal budgets.

The dashboard transforms license management data into visual indicators that support compliance monitoring, renewal planning, and operational decision-making.

The project complements the License Renewal & Approval Automation workflows developed using n8n.

> **Note:** The dashboard includes sample test records used during the license approval and rejection validation process.

## Technologies Used

- Microsoft Power BI
- Business Intelligence
- Data Visualization
- KPI Reporting
- Compliance Monitoring
- Google Sheets (operational data source)

## Project Objectives

- Monitor license and contract compliance.
- Identify licenses approaching expiration.
- Track pending renewal approvals.
- Summarize upcoming renewal budgets.
- Visualize license status distributions.
- Support proactive renewal planning.
- Present operational indicators through a structured Power BI dashboard.

## Key Performance Indicators

The latest documented dashboard presents the following KPIs:

| KPI | Value |
|-----|-------|
| Compliance Rate | 81.82% |
| Expiring Within 30 Days | 3 |
| Pending Approvals | 3 |
| Renewal Budget (Next 30 Days) | 55K |

These values represent the documented dashboard snapshot and may change when the underlying data is updated.

## Dashboard Visualizations

### 1. Compliance Rate

A KPI card displays the overall compliance percentage.

### 2. Upcoming License Expirations

A KPI card highlights licenses expiring within the next 30 days.

### 3. Pending Approvals

A KPI card displays the number of pending approval requests.

### 4. Renewal Budget

A KPI card summarizes the renewal budget for the upcoming 30-day period.

### 5. License Status Distribution

Charts present license records grouped by their current status.

### 6. Renewal Period Analysis

Visualizations categorize licenses according to their remaining renewal periods.

## Dashboard Preview

The following screenshot presents the Licenses & Contracts Compliance Dashboard.

![Licenses Compliance Dashboard](screenshots/01_Compliance_Dashboard.png)

## Repository Structure

```text
Licenses-Compliance-Dashboard/
│
├── README.md
│
├── dashboard/
│   └── Licenses_Compliance_Dashboard.pbit
│
├── documentation/
│   └── Licenses_Compliance_Dashboard.pdf
│
└── screenshots/
    └── 01_Compliance_Dashboard.png
```

## Project Files

### Power BI Template

[Download Power BI Template](dashboard/Licenses_Compliance_Dashboard.pbit)

The `.pbit` file contains the Power BI report template and can be opened in Power BI Desktop.

### Dashboard PDF Report

[View Dashboard PDF](documentation/Licenses_Compliance_Dashboard.pdf)

The PDF provides an exported view of the dashboard.

### Dashboard Screenshot

[View Dashboard Screenshot](screenshots/01_Compliance_Dashboard.png)

## How to Open the Project

1. Download the `.pbit` file from the `dashboard` folder.
2. Open Microsoft Power BI Desktop.
3. Select **File > Open**.
4. Choose the downloaded Power BI template.
5. Configure the required data source connection if prompted.
6. Load the data and explore the dashboard visualizations.

Alternatively, open the PDF report to view the exported dashboard without Power BI Desktop.

## Integration with n8n Automation

This dashboard complements the License Renewal & Approval Automation project.

The related n8n workflows:

1. Monitor license expiration stages.
2. Generate signed approval and rejection links.
3. Send renewal notifications through Gmail.
4. Process approval and rejection decisions.
5. Update license records in Google Sheets.
6. Maintain operational audit logs.

The dashboard presents related license compliance and approval indicators.

**Important:** A live automatic refresh connection between n8n and Power BI has not been independently verified.

### Related Automation Project

[License Renewal & Approval Automation](https://github.com/MohammedSumaili-beep/License-Renewal-Approval-Automation)

## Testing & Validation

The dashboard was reviewed using the available exported report and documented project evidence.

| Test Case | Expected Result | Documented Evidence |
|-----------|-----------------|---------------------|
| Compliance Rate | Display compliance percentage | 81.82% in the latest documented snapshot |
| Upcoming Expirations | Display licenses expiring within 30 days | 3 licenses |
| Pending Approvals | Display pending approval count | 3 approvals |
| Renewal Budget | Display upcoming renewal budget | 55K |
| Dashboard Visualizations | Display license status and renewal distributions | Charts documented |
| Automatic Refresh | Reflect updated operational data automatically | Not independently verified |

## Project Outcomes

- Developed a Power BI dashboard for monitoring license compliance.
- Presented upcoming expirations and pending approvals.
- Visualized renewal budgets and license status distributions.
- Applied KPI reporting and business intelligence concepts.
- Demonstrated the relationship between operational automation and analytical reporting.
- Produced a dashboard suitable for compliance monitoring and renewal planning.

## Project Limitations

- The dashboard includes sample records used during automation testing.
- KPI values represent a documented snapshot rather than continuously updated figures.
- Automatic refresh between n8n and Power BI has not been independently verified.
- The dashboard requires a valid data source connection for refreshed analysis.

## Project Status

**Completed | Business Intelligence & Data Analytics Project**

## Author

**Mohammed Sumaili**

GitHub: https://github.com/MohammedSumaili-beep

*Developed as a Power BI business intelligence portfolio project.*
