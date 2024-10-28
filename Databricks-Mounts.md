## Databricks File Systems (DBFS)
Let's cast our mind back at the Databricks Architecture that we talked through in the previous lesson.
Here is the Architecture and that has all the resources,those were created when we provisioned the Databricks workspace.
![image](https://github.com/user-attachments/assets/05b75f17-eb96-442b-9178-79ab8f9081e3)
The deployment created a default Azure Blob Storage and mounted that to DBFS. So we could run DBFS or
Databricks File System utilities to interact with the Azure Blob Storage from the Databricks workspace.
DBFS or Databricks File System
Here, is a distributed file system mounted on the Databricks workspace.
This can be accessed from any of the Databricks Clusters created in this workspace.
It's just an abstraction layer on top of the Azure Object Storage.


The key takeaway here is that, DBFS is simply a file system that provides distributed access to the data
stored in Azure storage.
It's not a storage solution in itself.
The storage here is the Azure Blob Storage, and this is the default storage that's created when the
Databricks workspace was deployed.
### DBFS Root
This DBFS mount on the default Azure Blob Storage is called DBFS Root.
<img width="1329" alt="image" src="https://github.com/user-attachments/assets/a318f191-9192-4af1-b91c-4498ba9126e6">

As we said, DBFS Root is backed by Azure Blob Storage in the databricks created Resource Group.
You can access one of the special folders within DBFS Root called File Store via the Web User Interface.
You can use this as a temporary storage, for example, to store any images to be used in notebooks
or some data to play with quickly.


Databricks also stores query results from commands such as display in DBFS Root. Similar to Hive,
Databricks also allows us to create both managed and external tables.


If you create a managed table without specifying the location for the database, that data will also
be stored in DBFS Root, i.e. the default location for managed tables is DBFS Root.
But you can change that during the database creation.


Even though DBFS Root is the default storage for Databricks, it's not the recommended location to store
customer data.
When you drop the Databricks workspace, this storage also gets dropped, which is not what you would
want for the customer data.
Instead, we can use an external Data Lake, fully controlled by the customer and we can mount that to
the workspace.

### Exploring DFBS root
![image](https://github.com/user-attachments/assets/335daa5e-549c-42d6-8d2c-1fd1f9cec57d)

## Databricks Mounts
<img width="1285" alt="image" src="https://github.com/user-attachments/assets/05fd609a-7c5f-4c50-a913-4b11829aa246">

### Mounting ADLS GEN2 
![image](https://github.com/user-attachments/assets/6720ae6d-d6db-412b-9ee4-8f5a0065fe5e)

The configuration is as follows:

`configs = {"fs.azure.account.auth.type": "OAuth",`

          `"fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",`

          `"fs.azure.account.oauth2.client.id": "<application-id>",`

          `"fs.azure.account.oauth2.client.secret": dbutils.secrets.get(scope="<scope-name>",key="<service-credential-key-name>"),`

          `"fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<directory-id>/oauth2/token"}`

Optionally, you can add <directory-name> to the source URI of your mount point.
`dbutils.fs.mount(`
  `source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/",`

  `mount_point = "/mnt/<mount-name>",`

  `extra_configs = configs)`

### Example of mounting ADLS GEN 2
![image](https://github.com/user-attachments/assets/9c8bc498-ce0a-48b4-945f-210a5362a018)
