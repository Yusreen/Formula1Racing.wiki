## 1. Creating an External Table (Python)
The main distinction when creating an external table is the need to specify the data path with an option like path, which directs where the data will be stored in your storage system (e.g., Azure Data Lake or S3 in AWS).
Example:
python
Copy code
 Create an external table and specify path in Python
`race_results_df.write.format("parquet") \`
    `.option("path", "/mnt/Formula1dl/presentation/race_results_ext_py") \`
    `.saveAsTable("race_results_ext_py")`
## 2. Verifying the External Table
Describing the table reveals it as an external type with the location set to the specified path.
You can verify the table’s presence in the storage account (e.g., using Storage Explorer for Azure) to confirm that data is stored under the specified path, typically as a .parquet file.
## 3. Creating an External Table (SQL)
SQL allows you to create an external table by specifying the schema, file format (like Parquet), and location.
Example:
sql
Copy code
`CREATE TABLE race_results_ext_sql (`
    `race_year INT,`
    `race_name STRING,`
    `race_date DATE,`
    `-- Other columns as needed`
`)`
`USING parquet`
`LOCATION '/mnt/Formula1dl/presentation/race_results_ext_sql';`
After creating the table, it initially holds only the metadata until data is explicitly inserted.
## 4. Inserting Data into the External Table
You can insert data using the INSERT INTO statement, either with individual records or by selecting data from another table.
Example:
sql
Copy code
`INSERT INTO race_results_ext_sql`
`SELECT * FROM race_results_managed WHERE race_year = 2020;`
`Once data is inserted, files are written to the specified path.`
## 5. Dropping an External Table
Dropping an external table removes only its metadata from the Hive MetaStore, not the actual data from the storage location.
This feature is beneficial because you can recreate the table using the original data path, and the data will still be accessible.
Example:
sql
Copy code
DROP TABLE race_results_ext_sql;
## 6. Managed vs. External Tables (summary)
Managed Tables: Spark maintains both metadata and data. Dropping the table removes both.


External Tables: Spark maintains only the metadata; the data remains in storage after dropping the table.
This approach gives you flexibility to manage data externally while still leveraging Spark for analytics. By understanding these differences, you can better organize and maintain control over your data and its lifecycle in storage systems.

## 7. Approach for the project

Raw Layer:

External Tables: Since the data in this layer comes from external sources (e.g., Ergast API via Azure Data Factory), it’s appropriate to use external tables. This setup gives you flexibility to independently manage the raw data without relying on Spark or Databricks to oversee data storage.

Ingested and Presentation Layers:

Managed Tables: Since Spark processes and manages data in these layers, managed tables make sense here. Spark will handle data storage and metadata, ensuring streamlined management and updates within Databricks, particularly useful for data transformations or aggregations.

![image](https://github.com/user-attachments/assets/94900e80-b9d8-46c1-9db4-add89eaa9559)
