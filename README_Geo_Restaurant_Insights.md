# Geo Restaurant Insights: Location, Capacity & Customer Engagement Analysis

> An interactive Excel dashboard analysing restaurant distribution, reservation patterns, chef experience, parking availability, and customer engagement across geographic locations to uncover business performance trends and opportunities.

## Overview

Understanding how geographic location influences restaurant performance is important for businesses making decisions about expansion, customer engagement, resource allocation, and competitive positioning.

The Geo Restaurant Insights Dashboard explores restaurant performance across three geographic categories: Downtown, Rural, and Suburban.

Developed using Microsoft Excel, the dashboard transforms restaurant-related data into interactive visualisations and business insights, allowing users to examine how location relates to restaurant distribution, reservation activity, parking availability, chef experience, and social media audience reach.

The dashboard also incorporates interactive slicers, enabling users to filter information by cuisine, location, rating, ambience score, and service quality.

The primary objective is to turn restaurant data into actionable business intelligence that helps stakeholders understand geographic demand patterns, customer behaviour, and potential operational opportunities.

## Features

### 1. Geographic Restaurant Distribution
- Analyses restaurant distribution across Downtown, Rural, and Suburban locations.
- Compares the number of restaurants in each geographic category.
- Identifies areas with higher restaurant concentration.
- Supports geographical market segmentation and location-based comparisons.

### 2. Reservation and Customer Demand Analysis
- Compares weekend and weekday reservation volumes.
- Identifies geographic differences in customer reservation behaviour.
- Highlights locations with higher reservation activity.
- Supports investigation of customer demand patterns throughout the week.

### 3. Parking Availability Analysis
- Evaluates restaurant parking availability.
- Compares restaurants offering parking against those without parking.
- Identifies potential operational and customer convenience considerations.
- Provides an overview of parking distribution across the dataset.

### 4. Chef Experience Analysis
- Calculates average chef experience by geographic location.
- Compares experience levels across Downtown, Rural, and Suburban restaurants.
- Investigates whether workforce experience differs significantly between locations.
- Supports exploration of human capital as a potential performance factor.

### 5. Social Media and Customer Engagement
- Analyses social media followers across geographic categories.
- Identifies locations with greater audience reach.
- Compares customer engagement potential across restaurant markets.
- Highlights opportunities for location-specific marketing strategies.

### 6. Interactive Dashboard and Filtering
Provides interactive Excel slicers for filtering the dashboard by:

- Cuisine.
- Location.
- Rating.
- Ambience Score.
- Service Quality.

These filters allow users to explore specific restaurant segments and investigate how different characteristics relate to business performance.

### 7. Business Insights and Reporting
- Consolidates key performance indicators into an accessible dashboard.
- Highlights important geographic performance differences.
- Supports evidence-based interpretation of restaurant performance.
- Helps translate raw data into understandable business insights.


## Technology Stack

- **Primary Tool:** Microsoft Excel
- **Data Analysis:** Excel formulas and analytical functions.
- **Data Visualisation:** Excel Charts and dashboard visualisations.
- **Interactive Filtering:** Excel Slicers.
- **Data Organisation:** Excel Tables and structured datasets.
- **Business Intelligence:** KPI reporting, geographic segmentation, and comparative analysis.
- **Reporting:** Interactive Excel dashboard.
- **Version Control:** Git and GitHub.

## Architecture

The project follows an Excel-based data analysis and visualisation workflow.

### Data flow

1. **Data Input:** Restaurant-related information is loaded into the Excel workbook.
2. **Data Preparation:** Data is organised into structured tables for analysis.
3. **Data Analysis:** Restaurant counts, reservation totals, parking availability, average chef experience, and social media followers are analysed.
4. **Geographic Segmentation:** Restaurants are grouped into Downtown, Rural, and Suburban categories.
5. **KPI Calculation:** Key performance indicators are calculated to support business comparisons.
6. **Visualisation:** Excel charts present restaurant distribution, reservation patterns, and customer engagement.
7. **Interactive Filtering:** Slicers allow users to explore different restaurant segments.
8. **Business Intelligence:** Analytical findings are translated into insights that can support business decisions.

## Key Insights

The dashboard identifies several interesting patterns across the three geographic categories.

### 1. Downtown dominates restaurant activity

Downtown records the highest restaurant count, with 2,821 restaurants.

It also records the highest reservation volumes:

- Weekend reservations: 111,488.
- Weekday reservations: 109,517.

This suggests that Downtown represents the largest restaurant market in terms of both restaurant distribution and reservation activity within the analysed dataset.

### 2. Parking availability is almost evenly distributed

Across the dataset:

- Restaurants with parking: 4,189.
- Restaurants without parking: 4,179.

The distribution is approximately 50/50, suggesting that parking availability is not a major differentiator at the overall dataset level.

However, parking may still influence customer preferences in individual locations.

### 3. Reservation patterns are relatively consistent

| Location | Weekend Reservations | Weekday Reservations |
|---|---:|---:|
| Downtown | 111,488 | 109,517 |
| Rural | 53,520 | 54,137 |
| Suburban | 81,779 | 80,987 |

The relatively small differences between weekday and weekend reservations suggest consistent reservation activity across the three geographic categories.

### 4. Downtown leads in social media reach

Downtown restaurants collectively have approximately 14.7 million followers, compared with:

- Rural: approximately 7.7 million.
- Suburban: approximately 7.8 million.

Downtown therefore has almost twice the combined follower reach of either of the other geographic categories.

This highlights the potential importance of geographic market concentration and visibility when evaluating restaurant social media reach.

### 5. Chef experience is consistent across locations

| Location | Average Chef Experience |
|---|---:|
| Downtown | 10.16 years |
| Rural | 10.01 years |
| Suburban | 9.99 years |

The relatively small differences suggest that average chef experience is broadly consistent across the three geographic categories.

Within this dataset, location and customer reach show more noticeable differences than average chef experience.

## Data Summary

| Metric | Downtown | Rural | Suburban |
|---|---:|---:|---:|
| Restaurants | 2,821 | 2,762 | 2,786 |
| Weekend Reservations | 111,488 | 53,520 | 81,779 |
| Weekday Reservations | 109,517 | 54,137 | 80,987 |
| Average Chef Experience | 10.16 | 10.01 | 9.99 |
| Social Media Followers | ~14.7M | ~7.7M | ~7.8M |

**Overall parking availability:**

- With parking: 4,189.
- Without parking: 4,179.

## Getting Started

### Prerequisites

- Microsoft Excel 2016 or later, preferably Microsoft Excel 365.
- A Windows or macOS computer.
- The original Excel workbook containing the dashboard and underlying data.

### Installation

Clone the repository:

```bash
git clone https://github.com/mongeziii/REPOSITORY-NAME.git
```

Navigate into the project directory:

```bash
cd REPOSITORY-NAME
```

Download or open the Excel workbook included in the repository.

## Configuration

The dashboard is designed to operate within Microsoft Excel.

No external API credentials or database connections are specified in the current project documentation.

To maintain the dashboard:

- Preserve the underlying dataset structure.
- Maintain existing column names when refreshing data.
- Ensure numerical fields contain valid values.
- Refresh PivotTables and associated charts after updating source data.
- Verify that slicers remain connected to the relevant PivotTables.

## Usage

1. Open the Excel workbook.
2. Navigate to the dashboard worksheet.
3. Review the restaurant distribution and performance KPIs.
4. Use the interactive slicers to select cuisine, location, rating, ambience score, or service quality.
5. Examine the reservation and social media comparisons.
6. Investigate differences in chef experience and parking availability.
7. Use the resulting insights to understand geographic restaurant performance.

## Project Status

**Status: Excel dashboard developed.**

The documented dashboard includes:

- Geographic restaurant distribution analysis.
- Weekend and weekday reservation comparisons.
- Parking availability analysis.
- Average chef experience calculations.
- Social media follower comparisons.
- Interactive filtering using Excel slicers.
- KPI reporting and business insights.

The dashboard provides an interactive foundation for exploring restaurant performance and geographic customer engagement.

## What I Learned

This project strengthened my practical understanding of data analytics and business intelligence using Microsoft Excel.

Key learning areas include:

- **Data Analysis:** Analysing structured datasets to identify meaningful business patterns.
- **Advanced Excel:** Using Excel's analytical and visualisation capabilities to develop interactive reporting solutions.
- **KPI Development:** Identifying and calculating indicators relevant to restaurant performance.
- **Geographic Segmentation:** Comparing business performance across different geographic markets.
- **Customer Behaviour Analysis:** Investigating weekday and weekend reservation patterns.
- **Data Visualisation:** Presenting analytical findings through charts and interactive dashboard elements.
- **Interactive Reporting:** Using Excel slicers to enable dynamic exploration of business information.
- **Business Intelligence:** Translating numerical findings into insights that can support operational and marketing decisions.
- **Data Storytelling:** Communicating complex information in a clear and understandable format.

The project strengthened my ability to use Excel not only for calculations but also as a business intelligence tool for analysing data and communicating findings.

## Future Improvements

- Introduce Power BI integration for more advanced interactive reporting.
- Develop geographic maps to visualise restaurant distribution.
- Analyse average restaurant ratings across locations.
- Investigate relationships between ambience scores, service quality, and customer ratings.
- Introduce reservation forecasting to estimate future customer demand.
- Explore relationships between social media reach and reservation volumes.
- Develop location-based restaurant expansion recommendations.
- Introduce automated data refresh functionality.
- Expand the analysis to include revenue, operating costs, and restaurant profitability where data becomes available.

## Author

**Elihle Mongezi Shezi**

Junior Data Analyst | Business Intelligence | Data Analytics

GitHub: https://github.com/mongeziii

## Licence

No licence has been selected yet. All rights reserved unless otherwise specified by the author.
