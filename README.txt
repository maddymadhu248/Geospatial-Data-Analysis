GEOSPATIAL DATA ANALYSIS

PROJECT OVERVIEW

This project analyzes store sales across Indian states using the
supplied sales and city-coordinate datasets. It aims to identify
locations with relatively high demand and low customer presence, then
recommend areas for further business investigation.

PROJECT OBJECTIVES

-   Analyze sales, profit, customer counts, and sales growth by state.
-   Combine sales information with geographical coordinates for mapping.
-   Compare demand and presence using clearly defined measures.
-   Recommend potential expansion areas and areas to avoid for now.
-   Present findings in an interactive dashboard and project report.

DEFINITIONS USED

Presence: The number of unique customers in a state.

Demand: Total sales divided by the number of unique customers in that
state (sales per customer).

DATA FILES

-   store_sales_india.csv: Main sales dataset.
-   city_coordinates.csv: City latitude and longitude information.
-   city_sales_map_data.csv: City-level sales data prepared for mapping.
-   state_sales_summary.csv: State-level summary calculations.

PROJECT FILES

-   Geospatial_Data_Analysis.ipynb: Python analysis notebook.
-   geospatial_sales_dashboard.html: Interactive sales dashboard.
-   Geospatial_Data_Analysis_Report.docx: Written project report.
-   city_sales_map.png: Geographical sales map.
-   index.html: GitHub Pages entry page for the published dashboard.

TOOLS

-   Python and Jupyter Notebook
-   Pandas for data analysis
-   Plotly for interactive visualization
-   GitHub and GitHub Pages for publishing

LIVE DASHBOARD

https://maddymadhu248.github.io/Geospatial-Data-Analysis/

GITHUB REPOSITORY

https://github.com/maddymadhu248/Geospatial-Data-Analysis

LIMITATIONS

The supplied dataset is a practice dataset and may not represent actual
business transactions or real market conditions. Customer count is used
as a proxy for presence; it does not measure the number of physical
stores. Recommendations should therefore be treated as data-based leads
for further investigation, not as a guarantee of expansion success.

HOW TO USE

1.  Open the Jupyter notebook to review the analysis.
2.  Keep the CSV files in the same folder as the notebook when running
    it.
3.  Open geospatial_sales_dashboard.html in a web browser to view the
    dashboard.
4.  Read the Word report for the methodology, findings, recommendations,
    and limitations.
