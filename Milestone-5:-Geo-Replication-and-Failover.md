# Objectives 

- To create a synchronized replica of the primary Azure SQL database using a Failover Group 

- To implement Geo-Replication on the Azure SQL Database to improve database resiliency.

- To run a successful test on the failover group implemented to demonstrate the cyclical nature of the failover strategy

# Task 1: Set Up Geo-Replication for Azure SQL Database 

In the Azure Portal, navigate to the restored database created. 

In the left-hand menu of the primary database blade, click on `Replicas` under `Data Management`

![Selecting Replicas](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/f64f3ee5-6424-47ee-8691-f36c95b7dafb)

In the next window click on Create Replica to create the new replica database server. 

![Create Replica Region](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/448ce626-6319-4958-9650-dd80df53a668)

In the Create SQL Database - Geo Replica page, a new server will need to be created. 

Select the `Create new` button on this page to create a new server on the secondary region. 

![Geo Replication Create New](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/7bbbcc57-22c7-4f2e-8b06-ca02f7760e6a)

In the new window, set a region which is different from the primary region selected. 

In this case, US East will be selected as it is where the AdventureWorks company is located, and it allows for a good failover region for if the servers in the European region fail. 

![Create SQL Database Server](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/512dadf6-8a3d-4ff7-a6dd-2ee581d61a2f)

Leave everything else as default then click on `Review + create` 

![Azure SQL Database Geo Replication Review + Create](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/f3f05a9e-74a1-48f8-a29b-89aa593d22ee)

Then click on the `Create` button to start the deployment. 
![Azure SQL Geo Replication Database deployment](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/633dc20e-a2d6-48a0-abeb-e5d04615ca2f)

The deployment should take around 3-5 minutes. 

Once the deployment completes, click on `Go to Resource` to navigate to the created resource. 

![Azure SQL Database Geo Replication Deployment Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/ff091d85-e771-4991-93a9-2af48499bc31)

In the new page, the Replica field should state `Geo`. 

![Validation of Geo Replicated SQL Database](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/f1a8da8a-11bd-44d0-b87a-7743f71eb535)


# Task 2: Test Failover and Failback 

In the Azure Portal, navigate to the SQL Server associated with the Restored Production Database. 

Select Failover groups under the Data management pane, and then select Add group to create a new failover group

![Selecting Failover Groups](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5967fe5d-8216-4628-aae2-a67f85e47cee)

On the Failover group page enter a name for the failover group. 

Then for the Server select your secondary server, not the server on which the primary database resides in.

Leave the rest of the settings as default and click Create.

![Failover Group Deployment](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/ace2db5c-dea6-4b7e-9be6-5ceb6c1b6a9a)

![Failover Group Deployment Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/ae49ff0a-1d91-4f1c-b9af-8b54f9289ca0)

Once completed, navigate to the SQL Server hosted within the secondary region created. In this case the US-East region. 

Under the left hand side pane, under `Data Management` , click on `Failover Groups`.

![Selecting Failover Groups Secondary Region](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/53393e1e-044c-41d6-a5a3-b6018d41c959)

On the next window, select the failover group created earlier. 

![Selecting Failover Group Secondary Region 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/65994b58-073c-4393-bab7-52f87cf76e32)

On the next window, select Failover to perform a planned Failover without losing the data within the database. 

![Intialising Failover](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/b37529be-ea5c-4ec0-a8ad-fa13df54311b)

Note that when selecting the Failover button, the following warning may be present 

![Failover Warning](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/254de99c-4aac-445b-83be-b8e1ff030cea)

Click yes to proceed with the failover.

The failover should take around 2-3 minutes. 

If done correctly the two servers should swap roles. 

![Server Swapping After Failover](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/06713ff8-fc04-45be-9e55-77a2ad17991a)

In this case, the US-East Server is now the primary server. 

Select Failover again to fail the servers back to their original roles.

The above procedures help in the disaster recovery strategy for the business. 

Specifically Geo Replication keeps the Azure SQL Database from having a higher levels of availability especially during Planned Maintenance periods. 

