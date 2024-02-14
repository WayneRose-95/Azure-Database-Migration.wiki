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

# Task 6: Validate Migration Success 
