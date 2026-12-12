# 📊 Customer Service Performance - Operational Analytics Case Study

> **Perspective:** Operational Service Controlling for Customer Service Finance Leadership  
> **Scope:** 12-Month Service Operations, Cost Drivers, Call Center & Spare Parts Analytics  
> **Tools:** Power BI · Power Query · Python · Executive Presentation

---

## 🎯 Overview

This repository presents an analytical case study evaluating **12-month customer service performance** for a home appliance organization, structured through an operational controlling lens for the **Finance Director of Customer Service**.

Rather than treating raw operational tables as clean ground truth, this project prioritizes **data hygiene, root-cause cost and volume drivers, clear separation between confirmed patterns and testable hypotheses**, and **practical, high-ROI recommendations** that leadership can act on immediately.

---

## 🗄️ Data Preparation & Governance

* **Appliances & Service Cases:** Consolidated service case records with appliance attributes, resolution paths, service costs, customer satisfaction (`CSAT`), and warranty context—auditing missing keys, duplicates, category inconsistencies, and blank labels (`N/A` / `Unspecified`).
* **Call Center & Spare Parts:** Connected call interactions, handling times, agent experience, and spare parts consumption (`LeadTimeDays`, quantities, and repair costs) while accounting for partial linkage and coverage gaps across cases.
* **Anonymization & Data Dictionary:** Standardized naming conventions, anonymized model identifiers (`1K` suffix), and documented edge cases, unmapped fields, and modeling assumptions transparently.

---

## 🔍 Key Analytical Angles

* **📈 12-Month Performance & Cost Drivers:** Tracking case volume, closure rates, CSAT trends, and total service spend across appliance families, models, issue categories, countries, and warranty/case status.
* **📞 Call Center & Resolution Efficiency:** Evaluating call volume, handling time, customer sentiment, and first-visit resolution patterns to separate routine support from complex or premature closures.
* **🛠️ Spare Parts & Cost Concentration:** Identifying components and repair categories driving disproportionate costs relative to case volume—highlighting labor vs. spare parts trade-offs and lead-time bottlenecks.
* **🧪 Facts vs. Testable Hypotheses:** Distinguishing verified data patterns from operational hypotheses (such as seasonal workload spikes, regional failure clusters, or part stock gaps) requiring targeted cross-functional validation.

---

## 📁 Repository Structure

* `presentation/` — Executive management deck tailored to Customer Service Finance leadership, covering KPIs, key charts, takeaways, limitations, and recommended actions.
* `dashboard/` — Interactive Power BI report (`.pbix`) for exploring trends, product/issue breakdowns, call efficiency, and cost drivers.
* `images/` — Clean preview snapshots of key dashboard views and analytical findings:
  * `01_executive_overview_kpis.png`
  * `02_driver_and_product_breakdown.png`
  * `03_cost_and_resolution_analysis.png`
  * `04_agent_efficiency_and_key_actions.png`

---

## 🖼️ Dashboard Highlights

| Executive Overview & CSAT | Driver & Product Breakdown |
| :---: | :---: |
| ![Executive overview showing 894 total cases, product family volume, and monthly cases vs. CSAT trend](Images/01_executive_overview_kpis.png) | ![Case volume by product family and status alongside incident breakdown by category and country](Images/02_driver_and_product_breakdown.png) |

| Cost & Resolution Analysis | Agent & Call Efficiency |
| :---: | :---: |
| ![Total service cost of 12.43M EUR, cost tables, and case volume vs. valid cost scatter plot](Images/03_cost_and_resolution_analysis.png) | ![Call efficiency by customer sentiment and handling time by agent experience years](Images/04_call_center_and_agent_efficiency.png) |

---

## ⚠️ Limitations & Next Steps

Operational service logs often contain **partial cross-table linkage, shifting category definitions, and reporting lags**. Accordingly, findings are framed as **prioritized hypotheses and actionable next steps**—such as targeted root-cause reviews with **Engineering, Call Center operations, and Field/Local Service leads**—rather than standalone verdicts.
