# Online Retail Analysis — Tata Forage Job Simulation

A Power BI project completed as part of Tata’s Data Visualisation: Empowering Business with Effective Insights job simulation on Forage.

## Project Overview

Analysed online retail transactions to answer four business questions from the CEO and CMO. The report explores monthly revenue, leading international markets, top customers,
and product demand.

This is a learning project completed through a job simulation, not employment or client work for Tata.

## Tools Used

- Power BI Desktop
- Power Query
- DAX

## Data Preparation

- Imported the online retail dataset into Power BI.
- Checked column data types.
- Excluded records with Quantity below 1.
- Excluded records with UnitPrice below 0.
- Retained zero-priced transactions, following the task criteria.
- Excluded missing CustomerID values from the customer analysis.
- Calculated revenue by summing Quantity × UnitPrice.
- Calculated total quantity to measure purchase volume.

## Business Questions and Report Pages

| Page | Business Question | Analysis |
|---|---|---|
| Question 1 | How did monthly revenue change during 2011? | Monthly revenue trend, filtered to 2011 |
| Question 2 | Which ten countries generated the highest revenue outside the UK? | Top countries by revenue, with quantity sold |
| Question 3 | Which ten customers generated the highest revenue? | Customer revenue ranked from highest to lowest |
| Question 4 | Which countries outside the UK had the highest product demand? | Countries compared by total quantity sold |

## Key Findings

### 1. November was the strongest revenue month in 2011
November generated approximately 1.51 million in revenue.
Revenue increased from September through November.

**Recommendation:** Prepare inventory and operational capacity
ahead of the observed peak period.

### 2. The Netherlands led international revenue
Excluding the United Kingdom, the Netherlands generated
approximately 285 thousand in revenue, followed by Ireland
and Germany.

**Recommendation:** Investigate these markets further,
considering delivery costs, competition, and profitability.

### 3. Customer 14646 generated the highest revenue
Customer 14646 contributed approximately 280 thousand,
followed by customer 18102 at approximately 260 thousand.

**Recommendation:** Prioritise service and relationship
management for high-value customers.

### 4. The Netherlands also led international purchase volume
Excluding the United Kingdom, the Netherlands purchased
the highest quantity, followed by Ireland and Germany.

**Recommendation:** Assess whether these existing demand
patterns support further international expansion.

## Important Limitations

- December 2011 contains data only through 9 December.
  Its revenue should not be compared with complete months
  without accounting for this.
- Revenue is not profit. Expansion decisions require
  additional cost and margin information.
- Quantity sold reflects observed purchases from this retailer,
  not the entire market’s demand.
- Missing customer IDs were excluded from customer rankings.
- Questions 2–4 use the available dataset period; only
  Question 1 is restricted to 2011.

## How to View the Project

1. Download the `.pbix` file.
2. Open it in Power BI Desktop on Windows.
3. Explore the four report pages.
4. Read the presentation summary for the main findings
   and recommendations.
5. If refreshing the report, update the dataset source path
   in Power Query to match your computer.

## Repository Contents

- Power BI report (`.pbix`)
- online retail dataset ('.csv')
- Project documentation (`README.md`)

## Dataset Source

Online retail dataset supplied through the Tata job simulation on Forage.

## Author

Ashvina Rangari

[LinkedIn](https://www.linkedin.com/in/ashvina-rangari-b7822818b/)

[GitHub](https://github.com/ashvinarangari)
