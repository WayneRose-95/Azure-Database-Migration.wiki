# Objectives 

- Provision an Azure SQL Database on Azure to become acquainted with the Platform as a Service Model (PaaS).
- Utilizing Azure Data Studio's extensions: SQL Server Schema Compare and Azure SQL Migration to migrate an on premises database to an Azure SQL Database. 
- To understand how to validate a successful migration. 

# Task 1: Set up Azure SQL Database

In the Azure Portal, search for SQL Databases, then click on the **+ Create** button to create a new database. 
![Creating SQL Database](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/9d5dbfb6-e5fa-418a-959d-5af9a2a8237c)

In the basics tab, ensure that the correct subscription and resource group are selected. 

For this example, the SQL Database will be deployed to the same resource group and subscription as used before. 

During the creation of the database, a new server will need to be created for where the database will be hosted. 

Under the Database Details > Server section, click on **Create New** 

![SQL Database Select New Server](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/ac440b08-9a79-4adb-a618-535eb8f06915)

On the Create a Server page, fill in the mandatory fields with the name of the server, and the region in which the server should be deployed to. 

For the authentication, use SQL authentication. 

Place in an applicable username and a secure password, preferably from a password vault. 

![SQL Database Server Creation](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5926877f-a8de-40e6-a36d-bca82bc68668)

Once this has been completed, click on the OK button to continue. 

Ensure that `Want to use SQL elastic pool?` is set to No, and that the workload is set to Production. 

Next under the Compute + Storage section, click on the `Configure database` link. 

![SQL Database Configure Database](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/77e8e9f5-6b5a-4158-917f-9f2ef8389ee0)

On the configure database page, set the service tier to Basic 

![SQL Database Configure Database 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/c2dbafe2-ffa4-4cc8-8876-5a3ac8b07dbd)

The basic tier was selected to reduce costs. 

Ideally, a premium tier would be chosen for the business use case due to its greater volume of storage and easier scalability. 

After changing the tier to Basic, the following output should look like the screenshot below 

![SQL Database Configure Database 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/20039c74-ec61-4075-bc4e-53346f1e7fa1)

After configuring the database, leave all other fields as default, then click on Review + Create. 

The deployment of the SQL Database and server takes around 5-10 minutes. 

![SQL Database Deployment Page 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/08738382-d9da-40f8-ade6-17ab92357003)

Once the deployment has completed, click on `Go to Resource` 
![SQL Database Deployment Page 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/814e1377-865e-4a83-9077-3205d91866e9)

# Task 2: Preparing for Migration

To perform the data migration process, Azure Data Studio will be used. 

Azure Data Studio acts as a cross management tool for developing and managing databases. 

Specifically, its use in in its wealth of extensions, which can be used to simplify the migration of databases. 

# Task 3: Connecting to Azure SQL Database

## Azure SQL Database Connection 

Within Azure Data Studio, click on the connections tab, and select New Connection. 

In the connection Details window, fill in the Server and Database fields with the names of the server and database respectively. 

![Azure Data Studio New Connection](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/bf0c40f4-a60e-4c04-b37a-2065c742d610)

Once complete, click Connect to connect to the database. 

## Troubleshooting Connection Issues 

### Error Message 1 

Upon connection, the following error message may be present. 

![Azure Data Studio Connection Error](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/11c6c61a-b88b-4015-9fcd-e70c94d55288)

By default an Azure SQL Database restricts all network traffic. The IP Address of virtual machine has not been added to the SQL firewall. 

In the Azure Portal, navigate to the SQL Server instance deployed. In the Overview page, click on the Networking tab. 

![Azure SQL Server Overview Networking](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/d78e1475-5659-455a-aef7-f5e60bf56f20)

On the next page, click on `+ Add a Firewall Rule`

In the next window give the rule a name, and then paste the virtual machine IP address on the Start IP and End IP fields. To save the changes click the Save button at the bottom of the page. This will add the IP address of your virtual machine to the SQL server firewall, thus allowing the VM to connect to the SQL server.

![SQL Database Addition of Firewall Rule](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/b24115e9-7991-432d-99e8-5e3e27cc46cb)

The following screenshot shows a completed firewall addition. 
 
![Azure SQL Server Firewall Rule Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/8264ec2a-f2d6-4444-a111-e811ebedc234)

## Local SQL Server Connection 

This section will cover the connection to the local SQL Server hosted on the Azure Virtual Machine. 

On the connections list, click on the following icon to add a new connection. 

![Azure Data Studio Connection Local](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/147545f9-58e6-48bc-9e46-a1758b107133)

In the connection window, fill in the server name and the name of the database to connect to. In this case, it is AdeventureWorks2022. 

![Azure Data Studio Connection Local 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/b134fe4d-17a4-4438-9ef7-4f30fbc76e30)

Note that when selecting the Database Name, you may be prompted with the following error message. 

![Trust Server Certificate](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/cdcbafcf-e2fa-4756-a25e-daa0d89a45de)

Click on Trust Server Certificate to continue. 

The full connection should look like the below screenshot. 

![Azure Data Studio Connection Local 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/475d419d-a499-407f-89fc-fab38d3f33a9)

Next, click connect to connect to the local database hosted on the Azure Virtual Machine. 

# Task 4: Schema Migration 

The first step in the migration process is to migrate the schema from the local database to the Azure SQL Database. 

As these are both relational datastores, the data must follow a strict schema in order to the data to be migrated successfully. 

In order to migrate the schema, SQL Server Schema Compare Extension must be installed. 

This can be done by clicking on Extensions, search for `Schema` and look for the SQL Server Schema Compare extension.

Click on `Install` to install the SQL Server Schema Compare.
 
![Azure Data Studio SQL Server Schema Compare](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/3a84ea4b-1996-4d9f-ba87-a6c64ad0faf0)

To open Schema Compare on Azure Data Studio, right click onto a database, then in the next window select `Schema Compare`. 

![Opening Schema Compare](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/7705a717-d17f-4764-a618-6ba3b7facb09)

On the schema compare window, clicking on the ellipses will change the source and target of the databases respectively. 

![Azure Data Studio Schema Compare Select](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/617d3ad2-9236-4ff9-b36a-350d4e7da60d)

In this case, the source will be the local SQL Server database, and the target will be the Azure SQL Database. 

![Schema Compare Source and Target](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/fc56a095-d0a6-4e87-9030-6e9c3a9b1657)

Click the OK button to proceed. 

Once the source and target have been set, click on the Compare button to compare the schema. 

![Schema Compare Clicking Compare Button](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/69d294a4-9027-485e-a7de-bcb1554f320c)

The schema compare will start. This should take around 2-5 minutes. 

![Schema Compare Comparison](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/39268f7f-294c-4e5a-bc82-7c15af41c244)

When both schemas are present, click apply to apply the changes to the target database. 

![Schema Compare Clicking Apply](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/53ea3255-fad0-4450-808b-d6d4ba8dbfe1)

Note that when apply is pressed, you may get this prompt 

![Azure Data Studio Warning Prompt](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/8271db65-a8e4-4cb3-bcd1-9dc8bdba64fd)

Click yes to continue. 

If done successfully, the tables should be migrated to the target database. 

![Azure Data Studio Schema Compare Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a995d7ba-c796-46dd-9d76-f9d94b97ff88)

The tables themselves will still contain no data, as we have only migrated the schema of the database so far. 
You can check this by right-clicking on any table and pressing Select Top 1000. 
The result of this query will show you that currently none of the tables have any data inserted into them.


# Task 5: Data Migration 

In Azure Data Studio, install the Azure SQL Migration Extension below 

![Azure SQL Migration Extension](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/320ae3cb-d765-4296-9dfc-c9eb4539ddae)

Navigate to the active servers.

Right click onto the local SQL Server hosted on the Azure VM and select `Manage`

![Accessing Azure SQL Migration Extension](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/f27d47e9-8f6a-4bb2-b9a1-a0b317219708)

The following window will be present. In this window click on the `Azure SQL Migration` tab, then select the `Migrate to Azure SQL` button. 

![Starting Azure SQL Migration](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/14b3f180-0123-41ad-ae7e-9ee06b313c1f)

## Step 1: Databases For Assessment 
In this step, choose the Azure SQL Database, for which the data will be migrated to. 

![Azure SQL Migration Step 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/864d5abb-960d-4751-aab4-6e054a2f1108)

## Step 2: Assessment Summary and SKU recommendations 

In the next window, there are a couple recommendations as to which Azure SQL Database to migrate to. 

These are shown below. 

![Azure SQL Migration Step 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/00a0a221-b556-40d1-88b5-7896867253a0)

Click on the Next button to proceed to the next step. 

## Step 3: Target Platform & Assessment Results 

In this step, the target platform for migration will be selected. 

The recommended database for this instance would be an Azure SQL Database. 

![Azure SQL Migration Step 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/62e282a1-5aee-47e9-97a1-656e1d638af0)

This takes advantage of the PaaS architecture whilst reducing the necessary management overhead needed to maintain the Azure SQL Database. 

In the drop down menu, select `Azure SQL Database`.

There will be some extra details shown below. 

![Azure SQL Migration Step 3 Part 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/21415ab3-b014-4db7-a918-9a6118e7c8ab)

Note that there is a warning which states the following: 

`Database users mapped with Windows authentication (integrated security) are not supported by Azure SQL Database.` 

When the database is migrated, users will connect to it via either SQL Authentication or Entra ID Authentication.

Windows Authentication is not supported by Azure SQL DB.

## Step 4: Azure SQL Target 

### Preliminary Step: Linking The Azure Account to Azure Data Studio 

Firstly, the Azure Account which contains the necessary resource groups needs to be linked. 

In the window, select the `Link account` button. 

![Azure SQL Migration Step 4 Link Azure Account](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a8179ec4-ae3a-44ab-a064-3f9ae2252a68)

In the next window, click on `Add an account`

![Azure SQL Migration Step 4 Link Azure Account 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/242561fb-0a8e-4dec-9498-bb76cbb298cd)

A web browser window will open, please sign into your Azure Account here. 

Upon successful sign in, the following screenshot will be present. 

![Azure Account Added Successfully](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/99e777a0-b9aa-488a-a2ae-7ca639ea6ced)

Close the browser window to continue with Step 4 

#### SIDENOTE: Warning Message 

Upon linking the Azure Account, there may be prompt which looks like the following message. 

In this case, please re sign into your Azure Account 

![Azure SQL Migration Step 4 Warning Message](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/f227c799-9683-42a9-b8e2-b60d94683f80)


After linking the Azure Account to Azure Data Studio, fill in the following fields below with the following outputs 

- Subscription : Your Azure Subscription 
- Location : The Azure Region 
- Resource Group : The Resource Group which lies within the Azure Subscription 
- Azure SQL Database Server : The name of the Azure SQL Database Server 
- Target user name : The user name used to connect to the Azure SQL Database 
- Target password : The password of the user name used to connect to the Azure SQL Database

An example is shown below. Note that some of these fields may already be filled in. 

![Azure SQL Migration Step 4 Part 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/3ad8f26a-9732-4e34-b2e2-67e406f0dbb3)

Once these fields have been provided, click `connect` to connect to the Azure SQL Database. 

If the connection is successful, then the following validation message will be shown 

![Azure SQL Migration Step 4 Part 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/93019209-e7ae-43b8-86ef-30896781aa17)

Ensure that the target database name on the Azure SQL Database server is correct, then click on the `Next` button to proceed. 

## Step 5: Azure Database Migration Service 

The next step, will create an Azure Database Migration Service. 

Fill in the Resource group section with the name of the resource group. 

![Azure SQL Migration Step 5 Part 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2a379d94-f995-4948-9428-ff7be7268d85)

Secondly, if there is no Azure Database Migration Service present, it will need to be created. 

Click on `Create new` to create a new Azure Database Migration Service. 

In the next window, ensure that the resource group name is correct, and set a name for the Database Migration Service. 

![Create Azure DB Migration Service](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e41d050d-544f-48d7-a8c0-414d7b5bb1b2)

Once complete, click on `Create` to create the Database Migration Service. 

### Setting up Integration Runtime 

After creating the Database Migration Service, integration runtime must be downloaded in order for the Azure Database Migration to work. 

![Setting up Integration Runtime 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/dc48d55e-b337-43c6-b557-a99db56bf758)

Follow the steps in order to install Integration Runtime. 

First, click on the link to open the versions to download.

NOTE: You may recieve a prompt screenshot like so: 
 
![Azure Data Studio prompt](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/0fe2d745-762e-4c17-9f25-f5f45805783e)

Click on OK to proceed. 

On the webpage, click on the `Download` button. 

In the next window, select the latest version of integration runtime to download. 

![Selecting Integration Runtime Version](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/04bced00-bd8f-4952-bb0c-c9f8eb068699)

Note that, as of time of writing, the latest version is the version which is highlighted within the screenshot above. 
Click on Download to proceed. 

Once the download has completed, run the installation wizard. 

Select the desired language, then select Next 

![Integration Runtime Wizard Step 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/bd4bef06-244b-4389-a82d-7bb2ed492193)

On the next page, accept the license agreement, then select Next. 

![Integration Runtime Wizard Step 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/c1382996-7fba-4a4c-ad79-2550f2c5108a)

On the next window, click Next. 

![Integration Runtime Wizard Step 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/20b33f44-80b8-4ea8-aab2-98847a335b28)

In the final window, click Install to install the Integration Runtime. 

![Integration Runtime Wizard Step 4](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/6b44df13-55bb-4b90-b3c5-21da2540fa83)

The installation should take around 2-5 minutes depending on VM size and performance. 

![Integration Runtime Wizard Step 5](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/50809e5b-3775-4743-ba16-aa18e913f51c)

Once complete, click on Finish to exit the wizard. 

![Integration Runtime Wizard Step 6](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e28236a8-f3aa-49a1-a2fc-25dda2c7df12)

Upon closing the wizard, the integration runtime should have been started up. 

Within the Integration Runtime window, copy and paste one of the Authentication Keys provided in Step 5. 

![Integration Runtime Setup](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/8443cd72-c3d9-4444-91a2-cfbbbf12555a)

Then click on `Register` to register the runtime with the Database Migration Service. 

In the next window, click on `Finish` to set up the node. 

![Integration Runtime Setup 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/f8accc7c-7f5f-4276-8bef-b41adf03b021)

It takes around 2-3 minutes to initialize the Integration Runtime. 

Once this is completed, click on `Launch Configuration Manager` to start the Integration Runtime. 

![Integration Runtime Setup 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/566e72f5-5edd-49b4-89bd-e6c2734807df)

If this is done successfully, the following window will be present.

![Integration Runtime Success](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/acd728f4-dad2-4767-ae65-f2f018552bab)

Ensure that the integration runtime is running throughout the migration process. 

To ensure that the Database Migration Service is connected properly, head back to the `Create Azure Database Migration Service` 

Then select `Test Connection`. 

If the connection is successful, the following message will be shown. 

![Azure SQL Migration Step 5 Validate Connection](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/74b78c85-5c9a-47f4-9d4f-6a5bd6d51228)

After successful validation, click on `Done` to continue the migration process. 

On the main page of Step 5, fill in the Azure Database Migration Service field with the name given to the created Azure Database Migration Service. 

![Azure SQL Migration Step 5 Part 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/fc264dec-7122-44ec-8b6d-3b80319b9202)

Then click Next to continue. 

## Step 6: Data Source Configuration 

In the next step, enter the password for the local SQL Server database. 
This password is the same password which is used to sign into the Azure Virtual Machine. 

Once this has been done, click on `Run validation` to validate the credentials. 

![Azure SQL Migration Step 6 Part 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/356513af-78a1-4be1-9019-6c59e15e3585)

If done successfully, all validation checks should pass. 
![Azure SQL Migration Step 6 Validation](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/673be388-a77e-40ac-a2d5-139a21ae134b)


Next,click on the Edit button to  select the tables on the Source Database to migrate to the Azure SQL Database. 
![Azure SQL Migration Step 6 Select Tables](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/6cb7ed63-e70f-4ea2-88d9-bb2065bf8e80)

Ensure that 70 tables are selected for migration. Click on Update to select the 70 tables. 
![Azure SQL Migration Step 6 Edit Tables](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/28b746eb-bbba-46d6-98d6-41ed7e131d4a)

Note that one table, `dbo.ErrorLog` does not exist on the target. This is an empty table used as a way to log errors if they occur.
As such, it can be ignored for the migration.  

If done successfully, 70 out of 71 of the tables should be ready to migrate. 
![Azure SQL Migration Step 6 Part 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/1edbf5b0-e085-4f76-9016-23f3523ab77c)

Click Next to move onto the final validation step. 

## Step 7: Summary 
The last step is a summary of what will be migrated. 

Click on Start migration to start the migration process. 

![Azure SQL Migration Step 7 Summary](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e8b88ff4-1d74-47ff-8bd2-c3cc4dc93fd2)

The migration should start in the background. 

To check the status of the current migration, under the Azure SQL Migration section of the source database, select Migrations. 

Where possible, select an Azure Database Migration Service as shown below 

![Azure SQL Migration Status Check](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/499b61f3-365f-40ba-9ca7-0c39a133c625)

If this has already been chosen, then you can click on the `Refresh` button highlighted above to check the status of the migration. 

If the Database Migration Service has not been selected, please click on the database migration icon to select the service. 

A window such as this will be present. Ensure all fields are entered in correctly, then click `Apply` to apply see the status of the migration. 

![Azure SQL Migration Select Database Migration Service](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5012ac2a-c49e-4e98-b8db-b5b74e7a0a56)

Typically, the migration takes around 20-30 minutes to complete. 

# Task 6: Validate Migration Success 

To validate the success of the migration, ensure that migration status is listed as `Suceeded` as shown below 

![Azure SQL Migration Validate Success](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e4cfc332-3b4f-4cde-9837-577a447521a5)

It should also be possible to query a table within the Azure SQL Database to return rows. 

![Azure SQL Migration Validate Success 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/aab31a79-b836-44d3-acce-6feb1cc0523c)


# Closing Points 

The database has been migrated successfully from an on premises SQL Server running in an Azure VM (IaaS) to an Azure SQL Database (Paas). 

This allows for the database to take advantage of Azure SQL Databases' benefits such as: 

- Managed Service: Automation of  tasks such as patching and backups. Reducing administrative burdens on users. 
- Scalability: Easily scale resources to meet business requirements 
- High Availability and Reliability: Database instances can be replicated across Azure Regions 
- Compatibility and Flexibility: Support for multiple platforms and on premises SQL Servers. 
- Integration with Azure and Microsoft Services: Easily integrates with Azure services and Microsoft Programs





