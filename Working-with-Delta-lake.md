## Step 1: Setting Up the Environment
Create a Demo Blob Container:

* In Azure Storage Explorer, create a new Blob container named demo.
* Mount this container in Databricks to facilitate data access.

## Create a Database:
Use a SQL cell to create a new database called f1_demo, specifying the mount point for storing managed tables.

## Step 2: Reading Data
We read data from a raw results file (e.g., from week 1 of 2021) into a Spark DataFrame.
For simplicity, schema inference is used, but in production scenarios, it's advisable to define schemas explicitly.

## Step 3: Writing Data to Delta Lake (Managed Table)

Write to a Managed Table:

Use the following code to write the DataFrame to a managed Delta table:
`results_df.write.format("delta").mode("overwrite").saveAsTable("f1_demo.results_managed")`

This creates the managed table results_managed in the specified database.

Query the Managed Table:

`SELECT * FROM f1_demo.results_managed;`

## Step 3: Writing Data to Delta Lake (External Table)

Write the DataFrame to an external Delta location:

`results_df.write.format("delta").mode("overwrite").save("/mnt/Formula1dl/demo/results_external")`

Create an External Table:
Create an external table that points to the Delta location:

`CREATE TABLE f1_demo.results_external`
`USING delta`
`LOCATION '/mnt/Formula1dl/demo/results_external';`

Query the External Table:
Read from the external table to verify the data:

`SELECT * FROM f1_demo.results_external;`

Step 4: Reading Data Directly from Files
Instead of using a table, you can read the data directly from the Delta files:

`df_external = spark.read.format("delta").load("/mnt/Formula1dl/demo/results_external")`
`display(df_external)`

Step 5: Writing Partitioned Data
Write Data with Partitioning:
Use the partitionBy method to create a partitioned table. For example, partition by constructorId:

`results_df.write.format("delta").mode("overwrite").partitionBy("constructorId").saveAsTable("f1_demo.results_partitioned")`

Show Partitions:
List the partitions in the partitioned table using:
`SHOW PARTITIONS f1_demo.results_partitioned;`

### Conclusion

In this lesson, we covered how to:

Set up a demo environment for Delta Lake.
Read data from raw sources into a DataFrame.
Write data to both managed and external Delta tables.
Read directly from Delta files.
Create partitioned tables for better data organization.