# DSA2040A_OLAP_Assignment
# OLAP-style Sales Ranking by Category

## Project title
**OLAP-style Sales Ranking by Category**

## Description
This Jupyter notebook analyzes sales data to find and rank the top sales representatives inside each product category using OLAP-style operations.  
I used pandas to perform aggregation (roll-up), ranking, slicing/dicing, and simple visualizations so the results are easy to read and share. The notebook is written in a concise, student-friendly style and shows how cube-like operations map to everyday pandas code.

---

## Schema (tables / columns)

**Main dataframe (example name: `sales_df` or `df`)**  
- `Sales` - Contains data pertaining to sales i.e sales_id, sales_person, quantity, date, product_id and revenue 
- `Dates` - Contains datetime data i.e date, month, year and quarter  
- `Products` - Contains data pertaining products description i.e product_id, category, price, stock and products

ROLAP (SQL-based aggregation)
- I wrote a few SQL aggregation queries and executed them with pandas.read_sql_query to produce rolap1, rolap2 and rolap3.  
  - One query computes average revenue grouped by product category (this gives category-level averages).  
  - Another query computes yearly sums (aggregating quantity and revenue by year).  
  - A third query lists product quantities per category sorted by volume.  
- These SQL results show classic ROLAP behavior: the database engine is used to aggregate raw transaction rows into summary tables which are then loaded as standard DataFrames for inspection and plotting.

MOLAP (pivot-table / in-memory cube)
- I created a pivot-style table named molap_cube from the merged multi_dimensional frame using a pandas pivot_table with category as the index and year as columns, aggregating revenue (the notebook uses the mean aggregation for that view). This produces a compact in-memory cube (categories × years).  
- To inspect a single year, I selected the 2024 column from molap_cube (this is analogous to slicing a MOLAP cube along the year axis).  
- I then applied a roll-up (an aggregation across the pivoted table) by grouping the molap_cube by category and summing, producing molap_cube_rollup. That demonstrates rolling up a pivoted cube back to category totals.

HOLAP (hybrid approach with SQL and pivot)
- I read a detailed SQL-derived table (sql_df or holap_cube_detailed) that already contained aggregated Total_Revenue per row, then used pandas.pivot_table to build holap_cube with Sales_Rep as rows and Category as columns and Total_Revenue as values. The pivot uses sum as the aggregation and fills missing cells with zero. This mixes SQL-sourced detail with an in-memory pivot for flexible slicing.  
- I performed a dice operation by selecting a subset of category columns from holap_cube (holap_cube_diced) to focus on a few categories for comparison.

Slice / Dice and Drill-down
- Slicing is done by selecting a single column from a pivoted view (molap_cube_2024) or by basic DataFrame boolean filtering in the SQL-derived DataFrames.  
- Dicing is implemented by selecting multiple category columns from the holap_cube to restrict the cube to a smaller subspace.  
- Drill-down is demonstrated by moving from category-level SQL aggregates (rolap1) to rep-level or transaction-level rows using SQL queries that group at different granularities and by selecting rows for a particular rep/category in the detailed SQL result set.

Presentation and visualization
- I plotted the ROLAP summary (rolap1) as a bar chart to show average revenue by category.  
- I plotted the HOLAP detailed view (holap_cube_detailed) with a grouped bar chart (sales person on the x axis, revenue on the y axis, color/hue by category) to compare reps across categories. These charts help validate that the different OLAP routes (SQL, pivot, hybrid) give coherent results.  
- Throughout the notebook I printed intermediate frames (molap_cube, molap_cube_rollup, holap_cube) so the hierarchical/pivoted structures are easy to inspect.