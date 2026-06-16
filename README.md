# Deloitte Data Analytics Virtual Experience Program

This repository contains my completed work for the **Deloitte Australia Data Analytics Virtual Experience Program (Forage)**.

## Overview

The project involved analyzing operational and HR datasets from **Daikibo Industrials** using Tableau and Excel to identify equipment downtime trends and gender pay equality patterns across multiple factories.

---

## Task 1: Factory Telemetry Analysis (Tableau)

### Objective

Analyze telemetry data collected from Daikibo's manufacturing facilities to answer:

1. Which factory experienced the most machine downtime?
2. Which machine type contributed most to downtime in that factory?

### Dataset

The telemetry dataset contained machine status updates from four factories:

* Daikibo Factory Meiyo (Tokyo, Japan)
* Daikibo Factory Seiko (Osaka, Japan)
* Daikibo Berlin (Germany)
* Daikibo Shenzhen (China)

Each machine transmitted a status message every 10 minutes during May 2021.

### Methodology

#### 1. Created Calculated Field

tableau
IF [Status] = "unhealthy" THEN 10 ELSE 0 END

This calculated the potential downtime (10 minutes) for each unhealthy machine status.

#### 2. Built Tableau Visualizations

**Down Time per Factory**

* Factory → Columns
* SUM(Unhealthy) → Rows

**Down Time per Device Type**

* Device Type → Columns
* SUM(Unhealthy) → Rows

#### 3. Dashboard Creation

* Combined both charts into a Tableau dashboard.
* Configured the factory chart as a dashboard filter.
* Selected the factory with the highest downtime.

### Results

| Factory               | Downtime (Minutes) |
| --------------------- | -----------------: |
| Daikibo Factory Seiko |                480 |
| Daikibo Shenzhen      |                420 |
| Daikibo Factory Meiyo |                110 |
| Daikibo Berlin        |                 20 |

### Findings

**Factory with highest downtime:**

* Daikibo Factory Seiko

**Machine contributing most downtime:**

* LaserWelder

### Dashboard Screenshot

<img width="632" height="683" alt="deloitte forage submission" src="https://github.com/user-attachments/assets/dd49b537-0a24-4838-8a01-c4c1cc2d0603" />


---

## Task 2: Gender Pay Equality Classification (Excel)

### Objective

Classify Equality Scores into categories based on pay equity analysis.

### Classification Rules

| Equality Score                    | Classification        |
| --------------------------------- | --------------------- |
| -10 to +10                        | Fair                  |
| -20 to -11 or +11 to +20          | Unfair                |
| Less than -20 or greater than +20 | Highly Discriminative |

### Deliverable

Updated Excel workbook with an additional column:

```text
Equality Class
```

containing the corresponding classification for every record.

---

## Skills Demonstrated

* Data Cleaning
* Data Classification
* Tableau Dashboard Development
* Data Visualization
* KPI Analysis
* Excel Data Processing
* Business Intelligence
* Root Cause Analysis

---

## Tools Used

* Tableau Public
* Microsoft Excel
* Data Analytics Techniques
* Forage Virtual Experience Platform

---

## Key Business Insights

1. Factory Seiko experienced the highest operational downtime.
2. LaserWelder machines were responsible for the majority of downtime within that factory.
3. Equality scores were successfully categorized to support HR investigations into potential pay disparities.

---

## Certificate Program

Deloitte Australia – Data Analytics Virtual Experience Program (Forage)

This project was completed as part of Deloitte's job simulation focused on practical data analytics and business intelligence workflows.

