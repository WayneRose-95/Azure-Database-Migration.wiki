# Objectives 
- To utilize SSMS' Backup functionality to take full backups of databases 

- To provision an Azure Storage Account to store database backups. 

- To create a development environment, which replicates the production environment

- To automate backups on the Development database using the SQL Server Agent. 

# Task 1: Backup the On-Premise Database 

Within the Production Azure Virtual Machine created earlier, open SQL Server Management Studio. 

Connect to the local SQL Server using Windows Authentication. 

Once connected to the local SQL Server, right click onto the AdventureWorks2022 database. 

Navigate to `tasks` > `backup` as shown below. 

![Backup Database](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/45b010a1-b92a-4d1b-9cf7-86a42bb60523)

When selecting Backup, in the next window, click OK to backup the database. 

![Backup Database Window](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/12ec1840-f77b-4b41-9659-1a496d3cad89)

### Changing the name of the .bak file. 

Should the name of the .bak file need to change, then click on the `Add` button to open a new window. 

![Select Backup Destination](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/dc8b0947-e3e4-44c7-8c21-48ef7d4d286e)

Click on the ellipses to select the File name. 

In the new window, fill in the File name with the name of the desired file name. 

Ensure that it has the file extension `.bak` in order to be read as a `.bak` file. 

An example is shown below. 

![Inputting The File Name](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/90c69c0a-9995-492a-9bbc-2367e45ece35)

Click on OK to proceed.

Remove any extra file paths, and then click on OK to backup the database. 

## Alternate T-SQL Script to Backup Database 

For a T-SQL script which can do this, please view the following below: 

```
BACKUP DATABASE [AdventureWorks2022] TO  DISK = N'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\AdventureWorks2022-prod.bak' WITH NOFORMAT, NOINIT,  NAME = N'AdventureWorks2022-Full Database Backup', SKIP, NOREWIND, NOUNLOAD,  STATS = 10
GO

```

Adjust the value of the following inside the script. 

`'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\AdventureWorks2022-prod.bak'` 

Accordingly within the T-SQL script to change the file pathway in which the .bak file will be saved to. 

If done correctly, the following output will be shown.

![Backup Database SQL Script](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/d1fec42d-98f7-4a93-8596-ca2ba39963d8)

# Task 2: Upload Backup to Blob Storage 
On the Azure Portal, search for storage accounts. 

On the next page click on the create button to create a storage account. 

![Creating a Storage Account Start](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/198b2f5f-509d-4101-8715-a0b1a4046af4)

For this project, the storage account will be deployed the the same resource group to keep resources together. 

![Storage Account Basics Tab](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e1e8b15f-eac9-4f66-ba00-791dbe1836fc)

Once completed, click on Review + Create to create the storage account. 

The deployment should take around one minute to complete. 

![Azure Storage Account Deployment](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e0867dc6-f359-4bb4-bf6d-fc5bd621f532)

Once complete, click on `Go to resource` to go to the storage account.

![Azure Storage Account Deployment Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/69982a05-e006-4002-a9eb-5adcb0018628)

In the overview tab, click on Upload to upload the `.bak` file to the storage account. 

In the Upload blob window, navigate to where the `.bak` file is stored on the computer. 

When the storage account is first created, there will be no containers. Click on `Create new` to create a new container. 

Set the name of the container to a desired name. 

![Creating a new Container](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2be1f7ac-384d-46f2-93cb-1c2aa495a4dd)

Once completed, click on the Upload button to upload the `.bak` file to the Blob storage. 

![Overview of Container](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2764b74c-5232-4c4f-97a3-2b9004c9ef71)

For the Access Tier, the Hot Tier was chosen to reduce costs. 
The backups may need to be accessed frequently in case the database is corrupted. 

# Task 3: Restore Database on Development Environment 

For this section, a development Virtual Machine will be created on a separate resource group. 

Please review the sections here for provisioning a Virtual machine, connecting to the virtual machine and installing SQL Server and SSMS. 

To separate the environments, the Virtual Machine will be deployed to a separate resource group. 

[Creating a Virtual Machine](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-1:-Setting-Up-The-Production-Environment#task-1-provisioning-a-windows-virtual-machine)

[Connecting to Virtual Machine](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-1:-Setting-Up-The-Production-Environment#task-2-connecting-to-the-windows-virtual-machine)

[Installing SQL Server and SSMS](https://github.com/WayneRose-95/Azure-Database-Migration/wiki/Milestone-1:-Setting-Up-The-Production-Environment#task-3-installing-sql-server-and-ssms)

# Task 4: Automate Backups for Development Database 

In the Object Explorer, right-click on the SQL Server Agent node and then click Start. 

You may be prompted to start the SQL Server Agent, press Yes to proceed. 

![Starting SQL Server Agent Prompt](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/b1a94356-1c88-4721-85f2-24259766b691)

Next, create a credential to be used by the SQL Server Agent. 

The following T-SQL command creates a credential to be used by the SQL Server Agent. 

```
CREATE CREDENTIAL [YourCredentialName]
WITH IDENTITY = '[Your Azure Storage Account Name]',
SECRET = 'Access Key';
```

An example is shown below. 

![T-SQL Command](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/cfd3782f-d80e-4cb7-8b92-56ad0bff0397)


To continue creating a management task in SSMS for periodic backups and configure it to store backups in Azure Blob Storage, follow these steps:

In the Object Explorer, expand the Management node, right-click on Maintenance Plans, and select Maintenance Plan Wizard.

In the first window, click next to proceed to the next window. 

![SQL Server Maintenance Plan Wizard Start](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5ad8932f-63e3-421d-8c73-4d2312fbfc82)

In the next window, select the `Change` button to change the schedule of the SQL Server Agent job. 

![Selecting Plan Properties](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/58657898-0af7-42a9-9eef-f0b9a62d4f38)

In the next window, in the drop down menu, select the maintenance task. 

For this example, select `Back Up Database (Full)` task. 

![Selection of Maintenance Task](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/cce4b472-9d7a-44b3-b692-5488472ba6a4)

In the next window, select the order of the maintenance tasks. 

In this case there is only one task, so click on Next to continue. 

![Selection of Maintenance Task order](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/0bbdd635-a5b2-412a-9d95-bdcc0459bee7)

In the next window, select the frequency of the schedule. 

![Scheduling Backups](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/45ab55ac-e386-4029-b8d2-16bc8f7bfe0d)

In the next window, in the Database(s) section, select the dropdown menu. 

![Definition of Back Up Database (Full) Task](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2ac00770-0340-4378-97ff-65bdb5af1054)


This will present the following window below. 

![Databases to Backup](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/9e900ee6-ccde-40be-902f-e0dd2c67d242)

Select the AdventureWorks2022 database. 

![Databases to Backup](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/c4865be4-2492-4a97-b8ad-5d4981659e2a)

In the next window, the following output should be shown. 

![Database to Backup Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/d46a2fdf-9def-42aa-9058-1a24bc0c3bad)

In the Destination tab, fill in the following fields accordingly. 

SQL credential: `your SQL credential` 

The other fields should autofill accordingly. 

![Definition of Back Up Database (Full) Task Definition](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/fdbae36a-a5d6-49eb-a168-330d7e2821e6)

Once completed, click on `Next >` to continue. 

In the next window, click Next to Write the report to a text file. 

Note that the report could also be emailed, to inform teams within certain departments.

Click `next` button to continue.  

![Writing the Report to a Text File or Email](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/df064602-22cb-440e-aac7-46a425f56891)


After clicking next, the following review screen will be shown. 

![Maintenance Plan Review](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/d1a4bc95-e969-4f3b-af3e-fcf465f289df)

Click `Finish` to start the Maintenance plan. 

![Full Maintenance Plan Wizard](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/3cffd99e-d36f-4ddb-bdce-40c6bc564337)

Now that the wizard has completed, within the Object Explorer, right click onto the Maintenance Plan created, then select `Execute`

![Database Backup Plan Execute](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5314127e-82a7-43d1-858f-4e96871a6614)

Upon execution, if successful, the maintenance plan should succeed. 

![Execute Maintenance Plan Success](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/73099bc1-6447-4ed9-8fcd-cd53a5c68fdf)

To validate the successful backup, check the container selected within the Azure Storage Account created earlier. 

The most recent database backup should be present as shown below. 

![AdventureWorks Backup Success](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/ab667ec3-7937-4955-bf85-574fa5cda840)


