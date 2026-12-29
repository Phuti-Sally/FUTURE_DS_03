# FUTURE_DS_03

# Marketing Funnel & Conversion Performance Analysis

## Project Overview

This project analyses a simulated digital marketing funnel to understand how website visitors move through three stages:

**Visitors → Leads → Customers**

The goal is to evaluate conversion performance, identify where potential customers drop off, compare marketing channels and campaigns, and recommend ways to improve conversion rates.

This project was completed as part of the **Future Interns Data Science & Analytics Internship – Task 3 (2026).**

## Project Objectives

- Analyse the marketing funnel from website visitors to customers.
- Calculate traffic-to-lead, lead-to-customer, and visitor-to-customer conversion rates.
- Identify the stages with the highest customer drop-off.
- Compare conversion performance across marketing channels.
- Evaluate campaign performance.
- Examine monthly conversion trends.
- Provide actionable recommendations for improving marketing performance.

## Dataset Description

The project uses a simulated marketing funnel dataset containing **10,000 visitor records** covering January to June 2026.

Each row represents one website visitor.

The dataset contains the following columns:

| Column | Description |
|---|---|
| VisitorID | Unique visitor identifier |
| VisitDate | Date of the website visit |
| Channel | Marketing channel |
| Campaign | Marketing campaign |
| BecameLead | Whether the visitor became a lead |
| BecameCustomer | Whether the lead became a customer |
| Month | Month of the visit |

**Important data note:** This is a simulated dataset created for learning and analytical demonstration. It does not represent actual company or customer performance. Channel and conversion probabilities were deliberately assigned when generating the data.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Tableau Public
- GitHub

## Methodology

The analysis followed these steps:

1. **Data generation:** Created a simulated dataset containing 10,000 website visitor records.
2. **Data validation:** Checked for missing values, duplicate visitor IDs, and invalid customer records.
3. **Funnel analysis:** Calculated the number of visitors, leads, and customers.
4. **Conversion analysis:** Calculated conversion rates at each funnel stage.
5. **Drop-off analysis:** Examined how many visitors did not become leads and how many leads did not become customers.
6. **Channel analysis:** Compared conversion performance across Google, Instagram, Facebook, Email, and Organic Search.
7. **Campaign analysis:** Compared performance across five marketing campaigns.
8. **Monthly analysis:** Examined conversion trends from January to June 2026.
9. **Visualisation:** Created charts in Python and an interactive dashboard in Tableau Public.

## Key Findings

### Overall Funnel Performance

| Metric
