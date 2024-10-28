## The data sources:
![image](https://github.com/user-attachments/assets/eb8255c6-d114-4464-a942-11c6de53ffa3)

## Data ingestion - circuits.csv
![image](https://github.com/user-attachments/assets/64f7eae9-6086-4acf-bc13-2f1a16e56bd8)

### Circuits Schema
<img width="808" alt="image" src="https://github.com/user-attachments/assets/4a7b3109-c05f-4891-8979-fdc5aefa305b">

## Data ingestion - races.csv
![image](https://github.com/user-attachments/assets/0d850533-6b60-4a13-bd13-dd7764ec5b49)
### Races Schema
![image](https://github.com/user-attachments/assets/0c7f638c-4d3c-4087-96ee-cc012efb2fa2)
The fields date and time are merged to create a new column called timestamp.
![image](https://github.com/user-attachments/assets/f8ea655c-f04e-4d77-b257-05357ddea677)

### Races partition
![image](https://github.com/user-attachments/assets/4d7a7be5-433d-4917-a64f-21135641e48b)

## Data ingestion - constructors.json
![image](https://github.com/user-attachments/assets/d43e79ff-3003-4404-8d59-fa2eb9504207)

### Constructors schema using DDL
![image](https://github.com/user-attachments/assets/dc819be2-06aa-48cd-93e2-149f0b454cb5)

## Data ingestion - drivers.json
![image](https://github.com/user-attachments/assets/d53952b5-f302-4379-8043-949d2ae86037)

### Drivers schema
![image](https://github.com/user-attachments/assets/ece6efbf-e566-4645-b7df-341ddec96311)

The fields were merged as follows
![image](https://github.com/user-attachments/assets/1e8aca89-a9af-4d4f-baae-db5067db47b0)

## Data ingestion - results.json
![image](https://github.com/user-attachments/assets/a4bcae9c-f5f2-4a5b-9335-37ea164d99d6)

### Results schema
![image](https://github.com/user-attachments/assets/5349e28b-1611-4ecb-b348-0ac4c57b1ee8)

## Data ingestion - pit_stops.json
![image](https://github.com/user-attachments/assets/3c968dd8-755d-4003-826c-296a15a2f3ab)

### Read pit_stops file
![image](https://github.com/user-attachments/assets/f8dc0031-8ebe-439a-8faf-ddc08a0f3481)

### pit_stops schema
![image](https://github.com/user-attachments/assets/7a8cce50-f8df-4755-aa46-98f526da1758)


## Data ingestion - lap times
![image](https://github.com/user-attachments/assets/89828451-1f93-49c4-9793-baf47fb3dc28)

### lap_times schema
![image](https://github.com/user-attachments/assets/c1909882-ade1-4555-9942-78fdc981e052)

## Data ingestion - qualifying
![image](https://github.com/user-attachments/assets/feb0d04d-b0b3-4c58-a5f4-e53d1ccbc1e7)
### qualifying schema
<img width="791" alt="Screenshot 2024-10-28 at 1 25 57 PM" src="https://github.com/user-attachments/assets/6fc3f37b-f80a-4a6a-92af-49b2a932effa">

## Writing the data
[TO edit]
## Summary
### Read multiple files format
1. Read single line csv files
<img width="778" alt="image" src="https://github.com/user-attachments/assets/d36e0906-c0c7-4ff0-abf3-5affb73305a5">

2. Read single line json files
![image](https://github.com/user-attachments/assets/92bc0543-078f-40ce-85a0-13d22b33e578)

3. Read single line Nested json file
<img width="809" alt="Screenshot 2024-10-28 at 1 33 47 PM" src="https://github.com/user-attachments/assets/1ed9fba7-b719-4116-96ff-d25ad8db4dcb">

4. Read multi line json
![image](https://github.com/user-attachments/assets/8af911e7-a1ed-4dc9-bbeb-b2228b95a643)

5. Split csv files
![image](https://github.com/user-attachments/assets/f56ab31e-4280-44ca-953e-c696975c202e)

6. Split json files
![image](https://github.com/user-attachments/assets/63c274bc-c9b4-4a4d-ab0f-2531e69b26c4)


### New column added to all files
The column Ingestion_date was added to all the files using withColumn and current_timestamp()

### Renamed columns
The columns were renamed using withColumnRenamed()

### Transformed columns
1. The file races.csv contains the following transformation, using col, lit and concat methods:
![image](https://github.com/user-attachments/assets/ce77202d-e75b-44a1-8acb-28bf17b77a35)

2. The file drivers.csv contains the following transformation:
![image](https://github.com/user-attachments/assets/ca6456ef-9d66-459f-82b8-754b6b8120f7)



