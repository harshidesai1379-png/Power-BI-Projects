# AdventureWorks Business Analysis Dashboard \| Power BI

## Project Overview

This project is an interactive **Power BI business analysis dashboard**
built using the AdventureWorks dataset. It explores business performance
across revenue, profit, orders, returns, product performance,
geographical territories, and customer information.

The report contains four main pages: - **Dashboard** -- overall
performance overview. - **Map Analysis** -- geographical analysis using
territory information. - **Product Details** -- product-level
performance and target comparisons. - **Customers Details** -- customer
metrics and customer-profile analysis.

## Repository Structure

``` text
Power-BI-AdventureWorks-Analysis/
│
├── Project/
│   └── AdventureWorks_Dashboard.pbix
│
├── Dataset/
│   ├── customers.csv
│   ├── products.csv
│   ├── sales.csv
│   └── ... (add the actual source files used by your PBIX)
│
├── Screenshots/
│   ├── Dashboard.png
│   ├── Map_Analysis.png
│   ├── Product_Details.png
│   └── Customer_Details.png
│
├── Reports/
│   ├── PowerBI_Executive_Report.pdf
│   └── PowerBI_Project_Report.pdf
│
└── README.md
```

> **Important:** The filenames shown inside `Dataset/` are examples.
> Replace them with the exact files used by your Power BI model. If your
> report uses a database connection rather than local files, document
> the source and connection requirements instead of adding placeholder
> data files.

## Report Pages

### 1. Dashboard

Provides a high-level view of business performance through measures and
visuals related to: - Total Revenue - Total Profit - Total Orders -
Total Returns - Returns Rate - Product performance and revenue/order
trends

### 2. Map Analysis

Provides a geographical view using territory information, including
country and continent fields, to explore business performance by
location.

### 3. Product Details

Focuses on product-level performance and includes analysis involving: -
Total Revenue and Total Profit - Adjusted Profit - Revenue and profit
targets - Total Orders and target orders - Product selection and price
adjustment percentage

### 4. Customers Details

Explores customer information and purchasing performance, including: -
Total Customers - Total Revenue - Total Orders - Average Revenue per
Customer - Customer analysis by occupation and income level -
Customer-level detail views

## Tools and Technologies

-   **Power BI Desktop** -- report development and interactive
    visualizations
-   **DAX** -- measures and business calculations
-   **AdventureWorks dataset** -- business data source
-   **Power Query** -- data preparation and transformation, if used in
    the project

## Key Measures

The report model includes measures such as: - Total Revenue - Total
Profit - Adjusted Profit - Total Orders - Total Returns - Returns Rate -
Average Revenue per Customer - Target Revenue - Target Profit - Target
Orders - Previous Month Revenue - Previous Month Returns

## How to Use

1.  Clone or download this repository.
2.  Open `Project/AdventureWorks_Dashboard.pbix` in Power BI Desktop.
3.  If prompted, configure the required data source or file paths.
4.  Refresh the data model.
5.  Explore the four report pages using the available filters, slicers,
    and interactive visuals.

## Dataset and Attribution

Add the original dataset source, license, and attribution here before
publishing. Upload only data that you are permitted to redistribute. If
the PBIX uses a database or another external source, explain how users
can obtain access and configure the connection.

## Project Objective

The objective of this project is to transform business data into an
interactive analytical report and explore sales, profitability, product,
territory, and customer performance using Power BI.

## Notes

-   The `.pbix` file is the main interactive project deliverable.
-   Screenshots provide a quick preview of each report page.
-   PDF reports provide executive and detailed project documentation.
-   Exact KPI results should be verified in Power BI Desktop after
    refreshing the model.
