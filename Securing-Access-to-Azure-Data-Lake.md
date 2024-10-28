So far, we have been keeping the access keys and secrets in clear text inside the Databricks Notebooks
or Clusters.
This is not the recommended approach for storing credentials, as it could easily end up in the wrong
hands and expose the sensitive data.
So we need a solution which helps to store and manage these secrets better.

Databricks offers a service called **Secret Scope**, and Azure offers another service called **Key Vault**
and we can combine the two to create a more secure solution in Azure Databricks.

<img width="1251" alt="image" src="https://github.com/user-attachments/assets/c10872cc-ce84-4c86-9a49-800422afce07">

## Secret Scopes in Azure Databricks
Secret Scopes in Databricks, is basically a collection of secrets identified by a name.
Secret Scopes helps store the credentials securely and reference them in notebooks, clusters, as well
as jobs when required.


### There are two types of secret scopes in Azure Databricks:
1. The first one is the Databricks backed Secret Scope.
In this case, a Secret Scope is backed by an encrypted databricks database owned and managed by Databricks.
We can create and alter the encrypted database using the Databricks CLI or the API.
It cannot be done via the Graphical User Interface.

2. The other type of secret scope is the Azure Key Vault backed Secret Scope.
In this case, the secrets are created and managed in Azure Key Vault.
This is the recommended approach when using Databricks on Azure.
This is mainly because by keeping the secrets in Azure Key Vault, the secrets can be shared amongst
other Azure services such as Azure Data Factory, Azure Synapse Analytics, etc..
And the Key Vault can be the one place where all the secrets are kept and maintained.
So we will be using the Azure Key Vault backed Secret Scope for our project.

![image](https://github.com/user-attachments/assets/a3375f93-b952-4303-9d54-687c576363d8)

So how does it work?
In order to implement an Azure Key Vault backed solution, we need to create an Azure Key Vault and
add all the secrets to the key vault.
We then need to create the Databricks Secret Scope and link it to the Azure Key Vault.
Now that the secret scope is linked to the key vault, we will be able to use notebooks, clusters or
jobs, to get the secrets using the Databricks Secrets Utility called dbutils.secrets.

![image](https://github.com/user-attachments/assets/af9838aa-d040-4deb-aab4-e79314d0a74f)

## Creating Secret Scope in Azure Databricks
Go to **https://<databricks-instance>#secrets/createScope**. Replace <databricks-instance> with the [workspace URL]

![](https://learn.microsoft.com/en-us/azure/databricks/_static/images/secrets/azure-kv-scope.png)


Enter the DNS Name (for example, https://databrickskv.vault.azure.net/) and Resource ID, for example:

Copy
/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourcegroups/databricks-rg/providers/Microsoft.KeyVault/vaults/databricksKV

**_These properties are available from the Settings > Properties tab of an Azure Key Vault in your Azure portal._**

## Databricks Secrets Utils
This section explores the Databricks secrets utils.
Command 1: `dbutils.secrets.help`

Command 2,lists secrets scopes: ` dbutils.secrets.listScopes `

Command 3, lists secret metadata for secrets within a scope: `dbutils.secrets.list`

Command 4, gets the string representation of a secret value with scope and key: dbutils.secrets.get(scope, key)

### Example of using secret scope in Azure Databricks
![image](https://github.com/user-attachments/assets/5fa74b36-17c4-4047-9813-f8380d99d58f)
