## 1. Table History and Versioning
To inspect the history of a Delta Lake table, you use the command:

```sql
DESCRIBE HISTORY table_name;
```

This command provides insights into the changes made to the table, including:

* Version number
* Action performed (e.g., CREATE, MERGE)
* Timestamp of the action
* Affected records


## 2. Time Travel
Delta Lake allows you to query previous versions of data either by version number or timestamp.

### By Version:

```sql

SELECT * FROM table_name VERSION AS OF version_number;
```
### By Timestamp:

``` sql
Copy code
SELECT * FROM table_name TIMESTAMP AS OF 'timestamp';
```

These commands are useful for retrieving historical data states, which can help in debugging issues or analyzing data changes over time.

## 3. Using PySpark for Time Travel
You can also access previous versions using PySpark:

```python
df = spark.read.format("delta").option("versionAsOf", version_number).load("path_to_table")
```
## Or using timestamp:

``` python
df = spark.read.format("delta").option("timestampAsOf", 'timestamp').load("path_to_table")
```
This creates a DataFrame with the data as it was at the specified version or timestamp.

## 4. Data Deletion and GDPR Compliance

To comply with GDPR, it's crucial to ensure that deleted data cannot be accessed. By default, Delta Lake retains data for 7 days, but you can remove older versions using the VACUUM command:

```sql
VACUUM table_name;
```

For immediate data deletion, you can set retention to zero hours, but this requires overriding the default checks:

```sql
SET spark.databricks.delta.retentionDurationCheck.enabled = false;
VACUUM table_name RETAIN 0 HOURS;
```
## 5. Restoring Deleted Data

In case of accidental deletions, you can restore records using the merge statement. Here’s a simple approach:

#### Delete a record:

```sql
DELETE FROM table_name WHERE driver_id = 1;
```
#### Restore it using a merge from a previous version:

```sql
MERGE INTO target_table AS tgt
USING (SELECT * FROM target_table VERSION AS OF previous_version) AS src
ON tgt.driver_id = src.driver_id
WHEN NOT MATCHED THEN INSERT *;
```
### Summary
In this session, we have learnt how to:

* Examine the history of a Delta table.
* Use time travel features to access historical data.
* Comply with legal data deletion requirements.
* Restore data from previous versions in case of accidental deletions.