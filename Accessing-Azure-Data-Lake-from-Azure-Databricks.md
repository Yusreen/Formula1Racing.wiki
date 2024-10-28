# Accessing Azure Data Lake
We can access Azure Data Lake from Azure Databricks through the following ways:
<img width="653" alt="image" src="https://github.com/user-attachments/assets/1add9ea2-ba52-427d-be87-ce129aa177ed">

## 1. Authenticate using Access keys
Each storage account comes with 2 keys. The key gives full access to the storage account. The keys can be rotated/regenerated.

So in summary, in order to access the data in a Data Lake, we need to set the Spark configuration,
fs.azure.account.key, with the access key of the storage account.

And then, we can use the ABFS driver to access the data as shown below.

**Spark configuration:** `spark.conf.set("fs.azure.account.key.<storage-account-name>.dfs.core.windows.net", "<account-key>")`

**ABFS driver to access the data:** `abfs[s]:// container @storage_account_name.dfs.core.windows.net/ folder_path/ file_name`

<img width="1321" alt="image" src="https://github.com/user-attachments/assets/2bb57033-101a-4063-80b2-ad5298db2649">


## 2. Access Azure Data Lake using Shared Access Signature (SAS Token)

### Why use SAS?
<img width="730" alt="image" src="https://github.com/user-attachments/assets/4ed16a64-0ede-4c5f-9247-a9ad00a7a1ef">

### Setting up the SAS Token configuration
1. **Define the authentication:** `spark.conf.set("fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net",`
`"SAS")`

2. **Define SAS Token provider:** `spark.conf.set("fs.azure.sas.token.provider.type.<storage-account>.dfs.core.windows.net",`
`"org.apache.hadoop.fs.azurebfs.sas.FixedSASTokenProvider")`

3. **Define value of SAS token:** `spark.conf.set("fs.azure.sas.fixed.token.<storage-account>.dfs.core.windows.net", "<token>")`

## 3. Access Azure Data Lake using Service Principal
The spark configuration can be set up as follows:

`spark.conf.set("fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net", "OAuth")`

`spark.conf.set("fs.azure.account.oauth.provider.type.<storage-account>.dfs.core.windows.net", "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider")`

`spark.conf.set("fs.azure.account.oauth2.client.id.<storage-account>.dfs.core.windows.net", "<application-id>")`

`spark.conf.set("fs.azure.account.oauth2.client.secret.<storage-account>.dfs.core.windows.net", service_credential)`

`spark.conf.set("fs.azure.account.oauth2.client.endpoint.<storage-account>.dfs.core.windows.net", "https://login.microsoftonline.com/<directory-id>/oauth2/token")`

<img width="1317" alt="image" src="https://github.com/user-attachments/assets/5813ba0b-885d-470b-b9d3-42f15e8c5eb3">

Replace:
* <service-credential-key> with the name of the key containing the client secret.
* <storage-account> with the name of the Azure storage account.
* <application-id> with the Application (client) ID for the Microsoft Entra ID application.
* <directory-id> with the Directory (tenant) ID for the Microsoft Entra ID application.

## 4.Cluster Scoped configuration
In order to understand that, let's recap on what we've been doing so far. In all the previous lessons,
as a user, we created the Databricks Notebooks and set the Spark configuration parameters with the
secrets such as access keys, Sas token, etc., within the Notebook.
We then executed the notebooks on a Databricks Cluster.

The Cluster used the secrets to authenticate with the Azure Data Lake storage for us and return the
results as requested.

The authentication was valid within the session established by the execution of the Notebook.
This is called Session Scoped authentication.
This is because the authentication obtained to access the data is only valid within the session.

Instead of authenticating from notebooks, we can do that at the cluster level.


At the startup, so that every notebook connecting to the cluster has access to the storage.
This is what is referred to as Cluster Scoped Authentication.
We can do that by specifying the Spark configuration parameters and the corresponding secret values in the Spark Config

## 5. AAD Credential Passthrough
![image](https://github.com/user-attachments/assets/909f0604-475d-4390-b60c-baf6e9a94a36)




