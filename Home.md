# Welcome to the Formula1 Racing wiki!

In this project, we attempt to work on Formula1 data.

## About Formula1 Racing
The data source is: [Ergast](http://ergast.com/mrd/)

![image](https://github.com/user-attachments/assets/34ffebca-ca4e-4ef9-b6be-a8d3633af2e6)

## About Apache Spark
Apache Spark is a lightning-fast unified analytics engines for big data processing and machine learning.
It is:
1.  100% Open source under Apache License
2. Simple and easy to use APIs
3. In-memory processing engine
4. Distributed computing platform
5. Unified engine which supports SQL, streaming, ML and graph processing.

### Apache Spark Architecture

### Spark Core

Takes care of scheduling tasks, memory management, fault recovery, communication with storage systems.

Home to RDDS- collection of items distributed across various clusters

Spark core provides the APIs to create and manipulate these RDD collections

Earlier, it was up to the developer to optimize the code.

### Spark SQL Engine (came later…)

Spark comes with its standalone cluster manager. But you can use other like YARN, Apche Mesos and Kubernetes.

It includes the Catalyst Optimizer, which takes care of converting a computational query to a highly efficient execution plan and the Tungsten Project, which is responsible for memory management and CPU efficiency.

Also, Spark comes with its standalone resource manager, but you can choose other resource managers such as YARN, Apache Mesos and Kubernetes.
Combining all of these, Spark provides the unified platform for doing streaming, batch, machine learning and graph processing workloads using a single execution engine and a standard set of APIs.
![image](https://github.com/user-attachments/assets/3af0ad42-8131-4354-b949-dec95fdcea4f)

## Databricks
Databricks is an industry-leading, cloud-based data engineering tool used for processing and transforming massive quantities of data and exploring the data through machine learning models.
Apache Spark is at the heart of the Databricks platform and is the technology powering compute clusters and SQL warehouses. Databricks is an optimized platform for Apache Spark, providing an efficient and simple platform for running Apache Spark workloads.

![image](https://github.com/user-attachments/assets/c70e69fe-e623-4022-aaa8-18b5e2ff6654)

### Azure Databricks
<img width="1204" alt="image" src="https://github.com/user-attachments/assets/e7c2ff2f-41d8-4c02-b8d5-8be8d02c0b37">

### Azure Databricks Architecture
Azure Databricks operates out of a control plane and a compute plane.
The control plane includes the backend services that Azure Databricks manages in your Azure Databricks account. The web application is in the control plane.

The compute plane is where your data is processed. There are two types of compute planes depending on the compute that you are using.
For serverless compute, the serverless compute resources run in a serverless compute plane in your Azure Databricks account.
For classic Azure Databricks compute, the compute resources are in your Azure subscription in what is called the classic compute plane. This refers to the network in your Azure subscription and its resources.

To learn more about classic compute and serverless compute, see [Types of compute](https://learn.microsoft.com/en-us/azure/databricks/compute/#types-of-compute).
Each Azure Databricks workspace has an associated storage account known as the workspace storage account. The workspace storage account is in your Azure subscription.


![](https://learn.microsoft.com/en-us/azure/databricks/_static/images/getting-started/architecture-azure.png)

### A simpler view
<img width="1320" alt="image" src="https://github.com/user-attachments/assets/2df9c969-ca24-4afe-afa0-942597c61448">


### Databricks Workspace Components
![image](https://github.com/user-attachments/assets/dd8436f9-4a2f-4aed-b985-96467d3bb602)
