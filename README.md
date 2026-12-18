# Adventure Works – Sales Performance Dashboard

## Project Overview

This project is an interactive **Sales Performance Dashboard** developed using **Microsoft Power BI**. It explores sales, orders, product performance, regional performance, and product returns through interactive reports.

This is a hands-on data analytics project completed as part of my learning in Data Analytics.

## Project Objectives

- Monitor key sales performance indicators (KPIs).
- Explore monthly sales and order trends.
- Compare sales performance across products and categories.
- Review sales performance across regions.
- Monitor product returns and return rate.
- Present business information through interactive visualisations.

## Tools and Technologies

- **Power BI Desktop** – dashboard development and data visualisation
- **Power Query** – data cleaning and transformation
- **DAX** – measures and KPI calculations
- **CSV files** – source datasets

## Dataset

The project uses 10 CSV files:

1. AdventureWorks Calendar Lookup
2. AdventureWorks Customer Lookup
3. AdventureWorks Product Categories
4. AdventureWorks Product Lookup
5. AdventureWorks Product Subcategories
6. AdventureWorks Returns Data
7. AdventureWorks Sales Data 2020
8. AdventureWorks Sales Data 2021
9. AdventureWorks Sales Data 2022
10. AdventureWorks Territory Lookup

The sales data for 2020, 2021, and 2022 was appended in Power Query, resulting in a consolidated sales table with **56,046 rows**.

The source files are available in the [`Dataset`](Dataset/) folder.

## Data Preparation

Data preparation was carried out in Power Query. The main activities included:

- Importing the CSV source files into Power BI.
- Appending the 2020, 2021, and 2022 sales data.
- Reviewing and assigning appropriate data types.
- Checking column quality and missing values.
- Preparing lookup tables for the data model.
- Creating relationships between relevant tables.

## Dashboard Features

The report includes:

- KPI cards for key sales and return metrics.
- Monthly revenue and order analysis.
- Monthly returns analysis.
- Product and category performance visuals.
- Region-wise sales analysis.
- Interactive slicers and filters.
- Bookmarks and navigation buttons.
- Drill-through for more detailed analysis.

## DAX and Measures

DAX measures were created to support the dashboard analysis, including:

- Total Sales
- Total Returns
- Net Sales
- Total Orders
- Total Products Sold
- Return Rate
- Percentage of Total Sales
- Total Revenue

Example measure used for return rate:

```DAX
Return_Rate =
DIVIDE([Total_Return], [Total_Sales], 0)
```

## Skills Demonstrated

- Data cleaning and transformation
- Data modelling
- DAX measures
- KPI development
- Data visualisation
- Interactive dashboard development
- Business analysis and reporting

## Repository Structure

```text
Power-BI-Projects/
├── Harshitha_D_AdventureWorks_Project(4).pbix
├── Dataset/
│   ├── AdventureWorks Calendar Lookup.csv
│   ├── AdventureWorks Customer Lookup.csv
│   ├── AdventureWorks Product Categories.csv
│   ├── AdventureWorks Product Lookup.csv
│   ├── AdventureWorks Product Subcategories.csv
│   ├── AdventureWorks Returns Data.csv
│   ├── AdventureWorks Sales Data 2020.csv
│   ├── AdventureWorks Sales Data 2021.csv
│   ├── AdventureWorks Sales Data 2022.csv
│   └── AdventureWorks Territory Lookup.csv
└── README.md
```

## Conclusion

This project gave me practical experience in taking raw CSV data through data preparation and modelling, creating DAX measures, and building an interactive Power BI dashboard. It helped me practise presenting business data in a clear and useful way.

---

**Project type:** Data Analytics | Business Intelligence  
**Primary tool:** Microsoft Power BI
