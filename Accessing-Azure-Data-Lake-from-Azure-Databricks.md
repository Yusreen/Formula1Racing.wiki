# Accessing Azure Data Lake
We can access Azure Data Lake from Azure Databricks through the following ways:
<img width="653" alt="image" src="https://github.com/user-attachments/assets/1add9ea2-ba52-427d-be87-ce129aa177ed">

## 1. Authenticate using Access keys
Each storage account comes with 2 keys. The key gives full access to the storage account. The keys can be rotated/regenerated.

So in summary, in order to access the data in a Data Lake, we need to set the Spark configuration,
fs.azure.account.key, with the access key of the storage account.

And then, we can use the ABFS driver to access the data as shown below.

`spark.conf.set("fs.azure.account.key.<storage-account-name>.dfs.core.windows.net", "<account-key>")`

`abfs[s]:// container @storage_account_name.dfs.core.windows.net/ folder_path/ file_name`

<img width="1321" alt="image" src="https://github.com/user-attachments/assets/2bb57033-101a-4063-80b2-ad5298db2649">

