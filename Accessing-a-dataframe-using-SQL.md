# Introduction
Spark gives you two options.
1. temporary_view
2. global_view

## Temporary_view
Temporary views are only available within the Spark session in the database context, that is the current notebook where you have created the view is the one notebook which has got access to that view.
So in order to access the View again, we have to recreate it.

It is created as follows:

![image](https://github.com/user-attachments/assets/50daf2bb-d427-4dd6-b1c4-2ffa070895f6)

### Read data using sql
![image](https://github.com/user-attachments/assets/d23aad5d-91b2-4bf6-ad8f-e126eb9c7571)

### Read data using python
![image](https://github.com/user-attachments/assets/4c1863b7-f2b4-457c-bbe3-be115365ed0f)
#### Read the data using a parameter
![image](https://github.com/user-attachments/assets/dd73a4b2-1a7d-4424-9f23-58d98c4d22ee)

## Global_view
The main difference between the local and the global temporary view is that, the local temporary view
is only available within the Spark session. In the context of Databricks, that is just the notebook
from where it's being created.
Whereas the global temporary view is available within the entire application. In the context of
Databricks, an application is basically all the notebooks that are attached to the Databricks cluster.
So any notebook we attach to this cluster here, will have access to the global temporary view.
![image](https://github.com/user-attachments/assets/1f1bd0b9-0af1-4e07-93ce-75f7f060032b)
![image](https://github.com/user-attachments/assets/fca2123a-5c87-4bbf-b981-215ad3920854)
![image](https://github.com/user-attachments/assets/a1a2f02e-e5b6-4890-8195-be31aa3dc0da)
