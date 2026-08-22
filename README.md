# Operations Performance & Client Insights Dashboard

An interactive Power BI project designed to analyse operational performance, monitor SLA compliance, identify client and process bottlenecks, and prioritise cases requiring management attention.

The project demonstrates how operational data can be transformed into decision-ready reporting using **Power BI, Power Query, DAX and data modelling**.

## Project Overview

The dashboard provides both a management-level view of overall operational performance and a detailed investigation layer for client and case-level exceptions.

It was designed around a simple business question:

**Where is operational performance breaking down, which clients or cases require attention, and what should the operations team investigate first?**

The report contains three interactive pages:

1. **Service Operations Overview** — overall operational health and KPI monitoring
2. **Client & Exception Investigation** — identification and prioritisation of operational exceptions
3. **Client Detail** — drill-through analysis of individual client performance and case history

## Business Problem

Operational teams often manage large volumes of service cases across different clients, priorities and issue types.

Looking only at overall case volumes can hide important problems such as:

* SLA breaches
* ageing unresolved cases
* high-priority backlogs
* slower issue categories
* differences in client performance
* declining customer satisfaction

The purpose of this dashboard is to bring those signals together in one interactive reporting environment so that managers can identify problems quickly and investigate the underlying cases.

## Business Objectives

The dashboard was built to:

* Monitor overall case volumes and resolution performance
* Track SLA compliance and SLA breaches
* Identify unresolved and high-priority cases
* Compare performance across client segments
* Identify issue categories associated with operational delays
* Analyse the relationship between SLA performance and satisfaction
* Prioritise individual cases for operational follow-up
* Allow users to drill from exception reporting into individual client history

## Dataset

The project uses synthetic operational data created specifically for portfolio analysis.

### Client data

`clients.csv`

Contains:

* Client ID
* Client name
* Client segment
* Industry
* Region

### Service case data

`service_cases.csv`

Contains:

* Case ID
* Client ID
* Created date
* Resolved date
* Issue category
* Priority
* Channel
* Status
* Resolution hours
* SLA target hours
* SLA result
* Satisfaction score

The dataset deliberately contains SLA breaches, unresolved cases, high-priority cases and performance differences so that meaningful operational exceptions can be investigated.

## Data Model

A basic star-schema-style model was created in Power BI.

**DimClient → FactServiceCases ← DimDate**

* `DimClient` stores client attributes
* `FactServiceCases` stores case-level operational activity
* `DimDate` supports date-based reporting and trend analysis

The tables are connected through appropriate relationships to allow filtering and reusable measures across the report.

## Power Query Transformations

Power Query was used to prepare the source data before analysis.

Key preparation steps included:

* Setting appropriate data types
* Checking null and blank values
* Standardising categorical fields
* Cleaning date fields
* Checking and removing duplicates where appropriate
* Preparing the data for relational modelling and analysis

## DAX Measures

Reusable DAX measures were created for operational KPIs including:

* Total Cases
* Open Cases
* Resolved Cases
* Resolution Rate %
* SLA Compliance %
* SLA Breaches
* Average Resolution Hours
* Average Satisfaction Score
* High-Priority Open Cases
* Case ageing / Days Open

Additional business logic was used to support SLA status and recommended operational actions.

## Dashboard Pages

### 1. Service Operations Overview

Provides a management-level summary of service performance.

Key components include:

* Total Cases
* Open Cases
* Resolution Rate
* SLA Compliance
* Average Resolution Hours
* Average Satisfaction Score
* Case-volume trends
* SLA trends
* Cases by issue category
* Performance by client segment
* Open vs resolved cases
* Interactive slicers

![Service Operations Overview](screenshots/service_operations_overview.png)

### 2. Client & Exception Investigation

Focuses on operational exceptions and cases requiring attention.

The page includes:

* SLA Breaches
* High-Priority Open Cases
* Case ageing
* SLA status
* Recommended Action
* SLA breaches by client
* SLA breaches by issue category
* Satisfaction by SLA status

Conditional formatting and rule-based actions make the page useful for prioritisation rather than simply reporting historical performance.

![Client Exception Analysis](screenshots/client_exception_analysis.png)

### 3. Client Detail

An interactive drill-through page allows a user to select a client from the exception analysis and investigate that client's performance in more detail.

The page includes:

* Selected client
* Total Cases
* SLA Compliance %
* Average Satisfaction Score
* Full case history
* Priority slicer
* Issue Category slicer

The KPI cards and case table dynamically recalculate for the selected client and slicer selections.

![Client Drill-through](screenshots/client_drillthrough.png)

## Key Findings

Analysis of the dataset identified five key operational findings:

1. **Overall SLA compliance was 42.3%.** Of 442 resolved cases, 187 met SLA while 255 breached their target.

2. **Implementation Support was the most problematic issue category**, with an SLA breach rate of **80.5%**, followed closely by Technical Issues at **78.5%**.

3. **Enterprise clients experienced the longest average resolution time at 61.7 hours**, compared with 53.6 hours for Mid-Market clients and 52.5 hours for SMB clients.

4. **SLA performance was strongly associated with customer satisfaction.** Cases meeting SLA achieved an average satisfaction score of **4.51/5**, compared with **2.67/5** for breached cases.

5. **All 24 unresolved High/Critical-priority cases were already beyond their SLA target**, highlighting an urgent backlog requiring operational attention.

Together, these findings suggest that service-performance problems are concentrated in more complex issue categories, while SLA failures are also associated with materially poorer client experience.

## Recommended-Action Logic

The exception analysis includes rule-based operational recommendations to help users prioritise cases.

Examples include:

* **Escalate** — urgent open cases requiring immediate attention
* **Prioritise Review** — open cases approaching or exceeding operational thresholds
* **Monitor** — open cases that remain within acceptable thresholds
* **No Action** — resolved cases requiring no current operational intervention

This converts the dashboard from passive reporting into a simple decision-support tool.

## Skills Demonstrated

This project demonstrates practical experience with:

* Power BI Desktop
* Power Query
* DAX
* Data cleaning and transformation
* Relational data modelling
* KPI development
* SLA and exception analysis
* Operational performance reporting
* Conditional business logic
* Drill-through reporting
* Interactive slicers and cross-filtering
* Data visualisation
* Business insight generation
* Management reporting

## Repository Structure

```text
operations-performance-powerbi/
│
├── README.md
│
├── data/
│   ├── clients.csv
│   └── service_cases.csv
│
├── dashboard/
│   └── service_operations_client_performance.pbix
│
└── screenshots/
    ├── service_operations_overview.png
    ├── client_exception_analysis.png
    └── client_drillthrough.png
```

## Tools Used

**Power BI Desktop | Power Query | DAX | CSV | GitHub**

---

*Portfolio project using synthetic data for demonstration and analysis purposes.*
