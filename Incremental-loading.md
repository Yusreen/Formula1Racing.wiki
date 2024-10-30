This section introduces advanced data loading concepts, comparing **full load** and **incremental load** processes in data pipelines. 

In a full load approach, all data is processed and overwritten every time, which is simple but inefficient for large datasets as it requires significant processing power and increases costs. This is suited for small datasets or when complete data is received each time. 

The incremental load method, on the other hand, processes only new or changed data since the previous load, minimizing processing time and resources but adding complexity, especially for handling missing or rerun data.


The example used to illustrate these patterns is a Formula 1 data project. 

In the full load model, each day's data includes all previous days' race data, which is entirely reprocessed and overwritten in the Data Lake. In contrast, the incremental load approach appends only new race data, reducing processing time but requiring sophisticated handling of partial or missing data.


Hybrid scenarios are also explored, where a combination of full and incremental loads is used depending on data requirements. For instance, data might be received fully but processed incrementally for efficiency, or data received incrementally may still require full processing due to the transformation requirements. This approach allows for flexible data handling tailored to performance and resource needs.

## The approach for the project
This lesson is setting up a project where you'll implement a hybrid data loading scenario, mixing full and incremental loads. The complexity here reflects real-world scenarios where data comes in various types and frequencies. Here’s a breakdown of what’s going on:


### Initial Load on Day 1 (Cutover/History File):
On the first day (a race day), a comprehensive file arrives, covering all past race data (Race IDs 1-1047, from 1950 to 2020). This is called a cutover or history file and serves as a baseline.
Even though it contains extensive historical data, you will treat it as incremental rather than a full load since future files will only have recent updates.

### Subsequent Race Days (Incremental Load):
Each following race day (Day 2 onward) brings only new data (incremental). For example, Day 2 has the next race in 2021 (ID 1052, skipping 1048-1051 due to cancellations).
These subsequent files are delta files, meaning they cover only changes or new additions since the previous file.

### Other Data Sources:
Separate, smaller datasets (like circuits, constructors, and drivers) are refreshed weekly with a full file since they don’t change as frequently and aren’t specific to a single race.
Performance-critical datasets like results, pit stops, lap times, and qualifying data will only receive incremental data after each race, optimizing performance by reducing data volume.

### Data Storage Structure:
New data lands in the raw data container, segmented into subfolders for each race date, allowing easy reference by specific race dates.
This setup makes it possible to selectively process only the relevant race data, reducing processing load and ensuring efficient data handling.

### Implementation Strategy:
Instead of separate full and incremental codebases, you’ll develop a unified incremental load process for all files. This approach leverages logic that recognizes large datasets (like the initial history file) as still part of the incremental load.
The ingestion and transformation processes will be parameterized by race date to handle each race uniquely and allow for the selective processing of race IDs.
This approach mirrors industry practices in data pipelines, especially for handling mixed loads, as with customer and transaction data. 

![image](https://github.com/user-attachments/assets/53e9c8f3-298e-405b-95ac-0236b804bf61)

### Set-up

Clear and Recreate Databases:
Use DROP DATABASE ... CASCADE to delete all tables within the databases, then drop the databases themselves.
Afterward, recreate the databases to start fresh, ensuring they’re ready for new schema additions required by incremental loading.
Place the setup scripts in a Utils folder for easy access in future cleanup or reinitialization tasks. In this case, a SQL notebook under Utils can hold the necessary commands for quick re-runs.
Storage Account Cleanup:
Clear out both processed and presentation containers. Since they hold managed tables, dropping these tables will automatically empty these containers.
For the raw container, delete all existing data so the folder structure can be set up with race-date subfolders.

![image](https://github.com/user-attachments/assets/5583a0c7-b834-45d2-a344-92b12eb639f3)

Set Up Raw Data Folders:
Create race-specific subfolders within the raw container for each race date. The example dates here are:

March 21: This folder holds the cutover data, which includes all historical data (1950-2020).
March 28: Contains data for the first race of 2021, much smaller as it’s only for a single race.
April 18: Contains data for the second race, also for a single event.
This setup simulates the hybrid load pattern, where March 21 provides the history, and subsequent dates only contain new race data.


Data Upload:
Upload the extracted data into the newly created subfolders. You can use drag-and-drop in tools like Azure Storage Explorer to move each dataset into its respective folder. Once the upload completes, verify that each race date has its corresponding data in the raw container.

### Full refresh implementation/ Full load
 we set up an ingestion process to handle the "full load" scenario for the circuits, races, constructors, and drivers files. Since these files contain historical data for all drivers, constructors, races, and circuits from 1950 onwards, the ingestion strategy involves a complete overwrite of existing data, replacing it with the latest file data from each race date folder.

Here’s a breakdown of the steps:

#### Parameterize the Ingestion Notebook with file_date:

We introduced a new parameter called p_file_date, which indicates the date corresponding to each data file (such as 21st of March 2021).
This parameter allows the ingestion notebook to dynamically pull data from specific subfolders within the raw container based on the provided date.


#### Adjust Folder Path Using file_date:

The file path was modified to navigate through the folder structure up to the file_date subfolder, allowing the script to pick data from the correct date-specific folder.


#### Add file_date Column for Traceability:

To make debugging easier, we added the file_date column to the processed data. This lets us trace each row back to its original file based on the date the data was ingested.


#### Overwrite Data in Processed Table:

The data is overwritten in the f1_processed tables (like circuits, races, etc.) for each new ingestion, ensuring the latest data for each category is always available.
Using Parquet files, this setup enables efficient storage and querying of the processed data.


#### Run and Test Ingestion:
After configuring the notebook for the circuits file, we ran all cells to verify that data was ingested correctly with the specified file_date. The same process was then applied to the races, constructors, and drivers files to ensure consistency across all tables.
With this approach, each ingestion now accurately reflects the specific data file being loaded based on the file_date.

### Incremental load - Method 1
![image](https://github.com/user-attachments/assets/f46b5c28-01d6-4d50-81b2-20ead805b14e)

### Code
![image](https://github.com/user-attachments/assets/6eb05ea0-5ad2-4e97-a876-abae35650e02)

### Explanation

1. Drop Existing Partition Before Insert

Since you can't delete or merge in regular Spark with a standard Data Lake (non-Delta), dropping a partition before inserting the new data for the race ID will prevent duplicates.

Steps:

#### Identify Unique Race IDs:

Extract distinct race_ids from the incoming DataFrame, which represent partitions.

#### Drop Partitions: 

Loop over these race IDs and use spark.sql() to issue ALTER TABLE commands to drop each corresponding partition if it exists. This will ensure the latest load for each race ID replaces any previous data.

#### Insert New Data:

 After dropping the partitions, append the new data back into the table.


2. Partitioning for Improved Performance

Partitioning by race_id will allow more efficient querying and updating of data. However, note that excessive partitioning (e.g., if race_ids are numerous) could lead to slower performance due to the high number of small files.

3. Using Collect and Avoiding Memory Overload

Using .collect() on large DataFrames can lead to memory issues. By performing .distinct() and collecting only a small subset of unique race IDs, you mitigate memory overload.

### Incremental load - Method 2

In this section, we're taking a different approach to handling incremental data loads. Instead of using the append mode, we’ll focus on the overwrite mode and how we can optimize it with insertInto to avoid overwriting the entire table. This is particularly useful when working with partitioned tables in Spark.

![image](https://github.com/user-attachments/assets/797c481c-dac9-4709-ae43-8a21a47c1189)


### Code

![image](https://github.com/user-attachments/assets/c8f76161-1bc3-4b8b-acfd-15edfb2973e5)

### Explanation of the code

Using insertInto for Incremental Loads:


* The overwrite mode typically replaces the entire table. However, insertInto can add new data to specific partitions without affecting existing ones.
* Since insertInto requires the partition column (e.g., raceId) to be the last column in the DataFrame, we need to reorder our columns.

Checking if the Table Exists:

To handle incremental data, add a conditional check. If the table doesn’t exist, we create it with an initial overwrite load. For subsequent data, we use insertInto to add only new data.

Ensuring Proper Column Order:

Adjust the column order to place raceId as the last column, which is necessary for insertInto to function correctly.

Setting Partition Overwrite Mode to Dynamic:

By configuring Spark to use dynamic partition overwrite mode, only the affected partitions are updated rather than the entire table. The default mode (static) would overwrite all data, which isn’t desirable here.


## Summary
Method 1: Append Mode with Overwrite

Description:

This approach uses the append mode to add new data without modifying the existing data.
When overwrite mode is used, it overwrites the entire table if not partitioned carefully.

Steps:
1.	Check if the table exists.

2.	If not, create it using overwrite mode.

3.	For subsequent loads, use append mode to add new data without affecting existing records.

Advantages:
* Simple to Implement: This method is straightforward, especially when you don’t need to manage partitions manually.
* Safe from Data Loss (for Append): append mode ensures that existing data is not overwritten, making it less risky for adding new data.
 Disadvantages:
* Inefficient for Partitioned Data: append mode adds data to the entire table, so if you need to handle partitioned updates (e.g., updating specific partitions), it doesn’t offer direct support.
* Potential for Duplicates: If not managed carefully, using append may lead to duplicate data when reprocessing or handling updates.
* Lacks Partition Control: It doesn’t allow updating only specific partitions, which can be inefficient with larger datasets.


Method 2: InsertInto with Dynamic Partition Overwrite

Description:

This approach uses insertInto with Spark’s dynamic partition overwrite mode.
By setting spark.sql.sources.partitionOverwriteMode to dynamic, Spark only updates the affected partitions, avoiding a full overwrite of the table.
Steps:
1.	Check if the table exists.

2.	If not, create it with overwrite mode, ordering the DataFrame to place the partition column last.

3.	For subsequent runs, use insertInto mode, updating only the relevant partitions.

Advantages:
* 	Efficient for Partitioned Data: Only the updated partitions are modified, which is much faster for large tables with partitioned data.
* 	Optimized for Incremental Updates: Dynamic partition overwrite ensures that only the new data is written, preventing unnecessary overwrites.
* 	Lower Risk of Duplicate Data: Since only specific partitions are overwritten, there’s less chance of duplicate data compared to append.

Disadvantages:

* Complex Setup: Requires more steps to set up, such as configuring the partition column order and setting Spark configurations.
* Partition Column Limitations: The partition column must be the last column in the DataFrame, which can require additional column management.
