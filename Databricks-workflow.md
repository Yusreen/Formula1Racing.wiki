In this project, we are going to explore the following:
![image](https://github.com/user-attachments/assets/27c5f4d4-7e4f-4efa-9d3d-16d58f5ef2c8)

## Include notebook (%run)
We use %run to reuse code.

For this project, we would like a separate notebook to hold the folder paths instead of hardcoding them. Also, since all the files have a new column that holds the ingestion_date, we can create another notebook that holds the common function/s.

### Steps involved:
1. We create a folder called includes and add the 2 notebooks:

![image](https://github.com/user-attachments/assets/ba16b87e-819b-405b-9631-a668fd4a6215)

3. Within configurations, we add the following:
![image](https://github.com/user-attachments/assets/fc7654e4-68ec-40aa-b0aa-cb1c0cc1ca6a)

4. Within common_functions, we create the method add_ingestion_date as follows:
![image](https://github.com/user-attachments/assets/04cd29ae-24c8-4a2e-b61e-2271064a1bb7)

5. The two notebooks are called as follows:
![image](https://github.com/user-attachments/assets/26f64b05-af4a-4749-b3f1-b13fc8bf4885)

6. We can call the ingestion method as follows:
![image](https://github.com/user-attachments/assets/01d14ec6-7e48-4997-8752-2280a8e28dfc)

## Defining notebook parameters
Notebook parameters help us reuse notebooks.
For example, if you processing data from two different sources with same characteristics, instead of
writing two different notebooks, you can write one notebook and send the datasource name as a parameter
and store that against the data.

In our project, let's assume that we can get the data either from the Ergast API as we discussed before,
or from the official Formula1 website directly.
We want to process both datasets using the same notebooks, but want to store the datasource name against
the data so that we can identify the origin of the data for any exploratory purposes.
In this case, you can parameterized all our notebooks with the datasource name as a parameter and
send the value at runtime.
Widgets in Databricks help us do that.
![image](https://github.com/user-attachments/assets/85c5d233-2fee-4ee1-8206-e98d95b24d2b)

The data source can then be created as follows in the dataframe:

![image](https://github.com/user-attachments/assets/589e3555-d4dd-44a1-a529-df20744848c1)


## Notebook workflow
We can schedule to run the notebooks as well. 

In this project we created a notebook that runs all the other notebooks.

The notebook can be run as follows:
![image](https://github.com/user-attachments/assets/5ac398f7-db15-43db-b0f5-f1ad65ac6fe1)

