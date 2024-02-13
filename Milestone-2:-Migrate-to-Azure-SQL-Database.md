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

# Task 3: Connecting to Azure SQL Database

# Task 4: Schema Migration 

# Task 5: Data Migration 

# Task 6: Validate Migration Success 
