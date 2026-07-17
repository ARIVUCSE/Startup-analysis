# AI Startup Intelligence Dashboard

## Project Overview

This project analyzes startup data and presents investment insights
using Power BI.

## Objective

-   Analyze startup funding data.
-   Classify startup growth stages.
-   Build an interactive Power BI dashboard.
-   Help investors understand startup performance.

## Dataset

**File:** `startups.csv`

Columns: - Company - Funding - Employees - Industry - Country

## Tools Used

-   Python
-   Pandas
-   Jupyter Notebook
-   Power BI

## Data Analysis

-   Load CSV using Pandas
-   Check null values
-   Remove duplicates
-   Calculate funding statistics
-   Group data by country
-   Predict startup growth stage

## Power BI Dashboard

Dashboard includes: - Total Startups (Card) - Total Funding (Card) -
Average Employees (Card) - Funding by Company (Column Chart) - Funding
by Country (Bar Chart) - Employees Distribution (Pie Chart) - Growth
Stage Distribution (Donut Chart) - Startup Details (Table) - Country and
Industry Slicers

## Growth Stage Logic

-   Funding \> 5 Billion → Late Stage
-   Funding \> 500 Million → Growth Stage
-   Otherwise → Early Stage

## Key Insights

-   OpenAI has the highest funding.
-   USA has the highest total funding in the sample.
-   The dashboard enables filtering by country and industry.

## Future Improvements

-   Integrate live startup news.
-   Detect funding announcements automatically.
-   Detect hiring trends and partnerships.
-   Generate AI-powered investment insights.

## Author

Arivazhagan R
