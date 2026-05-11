# LW2-Data-Analytics--in-Power-BI

Data Cleaning – Guide Questions
1. Why is removing duplicates important in data analysis?
Removing duplicates preserves data integrity and prevents inflated metrics, ensuring that counts, sums, and averages in reports reflect reality rather than repeated entries.
2. What problems can missing values cause in reports?
Missing values can distort aggregate calculations (e.g., returning incorrect averages or sums), reduce the statistical power of your dataset, and lead to incomplete or misleading conclusions.
3. How does correct data typing affect calculations?
Correct data types prevent calculation errors (e.g., text that cannot be summed), ensure proper sorting behavior, and enable accurate filtering and conditional logic across the dataset.
4. What naming conventions improve data readability?
Using clear, consistent conventions—such as lowercase with underscores (snake_case) or PascalCase—makes column headers self-documenting and easier to reference in formulas and queries.
Merge and Append Queries – Guide Questions
1. What is the difference between Merge and Append?
Merge joins tables horizontally by matching values in a common key column, adding new columns. Append stacks tables vertically, combining rows from multiple tables that share the same column structure.
2. Why use Inner Join instead of Left Join?
Use an Inner Join when you need only the intersection of both tables—records that have matching keys in both sources—ensuring that every result row contains complete, matched data from each table.
3. What happens to unmatched records in an Inner Join?
Unmatched records from either table are excluded entirely from the output; only rows with matching keys in both sources are retained.
4. When is Append more appropriate than Merge?
Append is appropriate when you need to consolidate multiple tables with identical schemas (e.g., combining January, February, and March sales data into a single master table) rather than enriching data with new columns.
