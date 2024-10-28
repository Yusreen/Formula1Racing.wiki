## Understanding Managed Tables:
Managed tables store both data and metadata within the SPARK system.

Dropping a managed table deletes both the table's data and metadata, unlike external tables, where only metadata is removed.

### Creating a Managed Table in Python:
Start by reading data (in this case, race_results) into a DataFrame.

_**Use DataFrame.write with saveAsTable to save the DataFrame as a managed table without specifying a path.**_

The example demonstrates saving the table in Parquet format and qualifying it with a database name (e.g., Demo.race_results_Python).

### Inspecting the Managed Table:
Access table information through the SPARK data tab or with SQL commands like SHOW TABLES.

Use DESCRIBE EXTENDED for detailed metadata, including table creator, creation time, and data storage location.

### Querying and Filtering Data:
Run SQL queries on the managed table, recommending fully qualifying table names with the database name (e.g., Demo.race_results_Python).
Filter data as needed to analyze specific subsets (e.g., filtering results for the year 2020).
## Creating a Managed Table with SQL:
Use the CREATE TABLE AS statement in SQL for managed tables, specifying a selection of data.
The example illustrates creating a filtered table (e.g., only 2020 data) using SQL commands, stored as Demo.race_results_SQL.
### Dropping a Managed Table:
Demonstrates how to drop a table with DROP TABLE, which removes both the metadata and the physical data.
After dropping, refreshing the data UI confirms that the SQL table’s data folder is deleted, whereas the Python-created managed table persists.
#### Key Takeaways:
Managed tables are self-contained within SPARK, and both data and metadata are erased upon dropping.

Managed tables vs. external tables: when managing lifecycle and data persistence, choosing between managed and external tables is essential.