In this lesson, we’re going to explore how to perform Upsert operations on a Delta table using Merge statements. If you're familiar with data warehousing concepts, this will be a valuable addition to your skillset, allowing you to handle inserts, updates, and deletes efficiently.

## Understanding the Merge Statement
The Merge statement is a powerful SQL command that allows you to:

* Insert new records.
* Update existing records.
* Delete records if needed.
This is done all in one statement, which is particularly useful when working with incoming data that may contain a mix of updates and new entries.

## Setting Up Sample Data
To demonstrate the Merge operation, we will set up some sample dataframes as if they were received over three consecutive days. We'll work with a drivers file.

### Day 1 DataFrame: This dataframe contains records for the first 10 driver IDs.

### Sample code for Day 1
`day1_data = [(1, 'John', 'Doe'), (2, 'Jane', 'Smith'), ..., (10, 'Tom', 'Brown')]`

`df_day1 = spark.createDataFrame(day1_data, ['driver_id', 'forename', 'surname'])`

### Day 2 DataFrame: This dataframe includes driver IDs 6 to 15, where IDs 6 to 10 are updates, and IDs 11 to 15 are new records.

### Sample code for Day 2
`day2_data = [(6, 'JOHN', 'DOE'), (7, 'JANE', 'SMITH'), ..., (15, 'ANN', 'LEE')]`

`df_day2 = spark.createDataFrame(day2_data, ['driver_id', 'forename', 'surname'])`

### Day 3 DataFrame: This dataframe has records for driver IDs 1 to 5 (updates) and 16 to 20 (new inserts).
### Sample code for Day 3
`day3_data = [(1, 'JOHN', 'DOE'), (2, 'JANE', 'SMITH'), ..., (20, 'FRED', 'GREEN')]`
`df_day3 = spark.createDataFrame(day3_data, ['driver_id', 'forename', 'surname'])`

### Creating the Delta Table

Before executing the Merge, you need to create the Delta table where the data will reside:

`CREATE TABLE drivers_merge (`
    `driver_id INT,`
    `dob DATE,`
    `forename STRING,`
    `surname STRING,`
    `created_date TIMESTAMP,`
    `updated_date TIMESTAMP`
`) USING DELTA`

### Performing the Merge Operation

SQL Approach: To execute the Merge in SQL, you will use the following structure:

```sql
CREATE TABLE drivers_merge (
    driver_id INT,
    dob DATE,
    forename STRING,
    surname STRING,
    created_date TIMESTAMP,
    updated_date TIMESTAMP
) USING DELTA
```

PySpark Approach: If you prefer using PySpark, you would use the Delta Table API:

```(python)
from delta.tables import *

delta_table = DeltaTable.forPath(spark, "path/to/drivers_merge")

delta_table.alias("TGT").merge(
    df_day3.alias("UPD"),`
    "TGT.driver_id = UPD.driver_id"
).whenMatchedUpdate(
    set={
        "forename": "UPD.forename",
        "surname": "UPD.surname",
        "updated_date": "current_timestamp()"
    }
).whenNotMatchedInsert(
    values={
        "driver_id": "UPD.driver_id",
        "forename": "UPD.forename",
        "surname": "UPD.surname",
        "created_date": "current_timestamp()"
    }
).execute()
```
Conclusion

By following these steps, you can effectively manage Upsert operations in Delta Lake using Merge statements. This not only simplifies your data management process but also enhances the efficiency of your data workflows.

