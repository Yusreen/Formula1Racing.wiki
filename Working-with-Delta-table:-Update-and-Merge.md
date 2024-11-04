## Step 1: Understanding Updates in Delta Lake
Delta Lake allows you to update records in a table, which is a significant improvement over traditional data lakes that typically do not support updates.
### Update using SQL
To update the points column in the results_managed table based on the position of drivers, we can use the following SQL statement:

```sql
UPDATE results_managed
SET points = 11 - position
WHERE position <= 10;
```

This statement sets the points for the top 10 drivers based on their position, where the first position gets 10 points, the second gets 9 points, and so on.

### Update using Python
You can also perform updates using the Delta Table API in Python. Here's how to do it:

Import the Delta Table:
``` {python}
from delta.tables import DeltaTable
#Specify the Delta table path and execute the update:

delta_table = DeltaTable.forPath(spark, "/mnt/Formula1dl/demo/results_managed")

delta_table.update(
     condition = "position <= 10",
    set = {"points": "21 - position"}
 )
```

## Step 2: Verifying the Update

After performing the update, you can verify the changes by running a select query:

`SELECT * FROM results_managed;`

This should now reflect the updated points for drivers in the top 10 positions.

## Step 3: Understanding Deletes in Delta Lake

Similar to updates, Delta Lake also supports delete operations.

### Delete using SQL
To delete records from the results_managed table where the position is greater than 10:

`DELETE FROM results_managed`
`WHERE position > 10;`

This will remove all records of drivers who finished outside the top 10.

## Delete using Python

Using the Delta Table API, the delete operation can be performed as follows:

### Specify the Delta table:

`delta_table = DeltaTable.forPath(spark, "/mnt/Formula1dl/demo/results_managed")`

### Execute the delete operation:

`delta_table.delete("position > 10")`

### Step 4: Additional Cleanup
If you find records with a point value of zero that need to be deleted, you can perform another delete operation:

`delta_table.delete("points = 0")`

### Step 5: Verifying the Delete

After executing the delete operations, you can check the remaining records:

`SELECT * FROM results_managed;`

This query should now show only the records of the drivers who finished in the top 10.

### Conclusion

In summary, we've learned how to:

* Perform updates to modify existing records in a Delta Lake table using both SQL and Python.
* Delete records based on specific conditions using SQL and the Delta Table API.
* Verify the changes to ensure the updates and deletes were successful.
* This powerful functionality of Delta Lake enables better data management compared to traditional data lakes. In the next lesson, we’ll explore additional features such as merging and handling schema changes in Delta Lake.