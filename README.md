# Customer Service Performance - Operational Analytics Case Study

## Overview
This repository presents an analytical case study on 12-month customer service performance for a home appliance organization, structured from the perspective of operational service controlling for the Finance Director of Customer Service.

Rather than treating raw operational tables as clean ground truth, the analysis focuses on data quality checks, cost and volume drivers, separating confirmed findings from testable hypotheses, and prioritizing practical next steps within a ~5-hour analytical scope.

## Datasets & Preparation
- **Appliances & ServiceCases**: Joined service records with appliance attributes, resolution paths, cost, satisfaction, and warranty indicators, checking missing keys, duplicates, and inconsistent categories.
- **CallCenter & SpareParts**: Linked call interactions and part usage to evaluate phone resolution patterns and disproportionate cost contributors while accounting for incomplete coverage across cases.
- **Data Dictionary**: Used as a baseline reference while documenting edge cases, unmapped fields, and assumptions transparently.

## Key Analytical Angles Addressed
- **12-Month Performance & Cost Drivers**: Tracking volume and cost trends across appliance families, models, issue categories, countries, and warranty status.
- **Phone Resolvability**: Identifying common traits of cases resolved over the phone versus those requiring escalation or on-site/workshop handling.
- **Spare Parts & Repair Impact**: Spotting parts or repair types driving outsized cost relative to case volume.
- **Recurring Patterns & Hypotheses vs. Facts**: Separating verified data patterns from hypotheses around product defects, call handling, spare parts, or local service workflows that require further validation.

## Deliverables in This Repository
- `presentation/`: Management deck (5-8 slides) tailored to Customer Service Finance leadership, with charts, key takeaways, limitations, and recommended actions.
- `dashboard/`: Power BI report (`.pbix`) supporting trend exploration, driver breakdowns, and cost/resolution review.
- `images/`: Preview snapshots of key views and findings.

## Limitations & Next Steps
Because operational logs often contain partial linkage, shifting definitions, and reporting lags, conclusions are framed as actionable priorities and validation checks (such as targeted root-cause reviews with engineering, call center, and local service leads) rather than final verdicts.
