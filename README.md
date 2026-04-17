# Counterfeit Drug Risk Surveillance Dashboard (Power BI)

> A Power BI dashboard designed to detect and monitor counterfeit pharmaceutical activity using mobile verification data across Nigeria.

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Formulas-orange)](https://dax.guide/)
[![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)]()
[![Data Modeling](https://img.shields.io/badge/Data%20Model-Star%20Schema-green)]()
[![Project Type](https://img.shields.io/badge/Project-Fraud%20Analytics-red)]()

---

## Overview

This project presents a Power BI dashboard built to analyze pharmaceutical verification data and detect counterfeit risk patterns.

Using simulated mobile verification logs, the dashboard identifies suspicious activity such as invalid and duplicate codes, tracks fraud trends over time, and highlights high-risk states, product categories, and batches.

The solution demonstrates how data analytics can support supply chain monitoring and public health risk detection.

---

## Business Problem

Counterfeit medicines entering the supply chain pose serious risks to patient safety.

Although verification systems capture large volumes of data, organizations often lack visibility into:

- Where counterfeit activity is concentrated  
- Which products are most targeted  
- Which batches show abnormal behavior  
- Whether fraud activity is increasing over time  

Without this insight, decision-making remains reactive instead of proactive.

---

## Solution

An interactive Power BI dashboard that transforms raw verification data into actionable fraud intelligence.

The dashboard answers key questions:

- How is fraud activity trending over time?  
- Which states have the highest risk?  
- Which product categories are most vulnerable?  
- Which batches require investigation?  

---

## Key Metrics

| Metric | Description |
|------|------------|
| Total Verifications | Total number of verification attempts |
| Total Invalid Attempts | Failed verifications indicating potential counterfeit |
| Total Duplicate Attempts | Repeated code usage suggesting fraud |
| Total Fraud Attempts | Invalid + Duplicate activity |
| Fraud Rate (%) | Proportion of suspicious verifications |


---

## Dashboard Components

### Executive KPI Layer
- Total Verifications  
- Fraud Rate  
- Invalid Attempts  
- Duplicate Attempts  

Each KPI includes:
- Current value  
- Month-over-Month (MoM) change  
- Trend indicators with conditional formatting  

---

### Fraud Trend Analysis
- Line chart showing fraud activity over time  
- Detects spikes and abnormal patterns  

---

### Verification Volume Trend
- Tracks total verification activity  
- Provides context for fraud interpretation  

---

### Geographic Risk Analysis
- Fraud Rate by State  
- Identifies high-risk regions  

---

### Verification Status Breakdown
- Compares valid, invalid, and duplicate activity over time  

---

### Product Risk Analysis
- Fraud activity by product category  
- Highlights vulnerable product segments  

---

### High Risk Batch Analysis
- Table of batches ranked by fraud rate  
- Identifies abnormal verification patterns  

---

## Data Model

The dashboard is built using a **star schema**:

- **Products** (dimension)  
- **Batches** (dimension)  
- **VerificationLog** (fact table)  
- **DateTable** (time dimension)  

### Relationships

- Products[ProductID] → Batches[ProductID]  
- Batches[BatchID] → VerificationLog[BatchID]  
- DateTable[Date] → VerificationLog[VerificationDate]  

---

## Data Preparation

Performed in Power Query:

- Data type correction  
- Text cleaning and trimming  
- Duplicate removal  
- Creation of analytical flags:

  - InvalidFlag  
  - DuplicateFlag  
  - FraudFlag  

---

## Key DAX Measures

```DAX
Total Verifications =
COUNT(VerificationLog[VerificationID])

Total Fraud =
SUM(VerificationLog[FraudFlag])

Fraud Rate =
DIVIDE([Total Fraud], [Total Verifications])
