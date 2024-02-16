# Objectives 

- To mimic data loss within a production environment via database corruption statements. 

- To implement a disaster recovery solution by using a point in time restore to restore the database  from a non-corrupted state. 
 
# Task 1: Mimic Data Loss in Production Environment 

Preliminary Steps 
- Connect to the production virtual machine 
- Open Azure Data Studio 
- Connect to the Azure SQL Database 

Once connected to the database, there are two actions to take to manipulate the database. 

1. Intentional Deletion 
2. Corruption of Records 


## 1. Intentional Deletion 

In order to simulate intentional deletion inside the database, run the following SQL Scripts in order

### Before Deletion 
```
-- Intentional Deletion from person.password table

-- Counting the number of rows. The table should have 19,972 rows before deletion. 

SELECT COUNT(*) 
FROM [Person].[Password];

```

### Applying Deletion Script 

```
-- Applying deletion of data from table

DELETE TOP (1000) 
FROM [Person].[Password];

```
### After Applying Deletion Script 


``` 
-- Table should have 18,972 rows 
SELECT COUNT(*) 
FROM [Person].[Password];

```

### Output 
![Deletion From Database Output](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/3651c91e-ecab-4f44-b689-5d59564a33a5)

## 2. Data Corruption 

In order to simulate data corruption, run the following SQL Scripts in order 

### Before Corruption 

```
-- Data Corruption inside the database 

-- Before Data Corruption 
SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

```
### Applying Data Corruption 

```
-- Applying Data Corruption 
UPDATE TOP(100) [Person].[EmailAddress]
SET EmailAddress = NULL; 

```
### After Data Corruption

```
-- After Data Corruption 
SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

```

### Output 

![Data Corruption Output](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/7eb566d6-4f70-42d3-84e8-7a66cc75c018)


# Task 2: Restore Database from Azure SQL Database Backup 

From the Azure Portal, navigate to the production database. 

In the Overview tab, select restore. 

![Restoring The Database](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2c04d73d-2ad3-4475-91cd-24fc3901a709)

When restoring the database, a point-in-time restore point will be used. 

This utilizes the automated backups feature of Azure SQL Database, which allows for databases to be restored from a certain point in time. 

For this example, the database will be restored `2 days` from the point of the corruption to ensure that the data has not been impacted heavily. 

In the Basics tab, set the point in time restore point to be at least 2 days before the corruption took place. 

![Restoring The Database Basics Settings](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2499d382-6fa7-4426-95f1-7813fc623cea)

Once completed, click on the `Review + Create` tab, then click `Create` to restore the database. 

NOTE: Restoration of the Database should take around 1-2 hours. 

## Deployment 
![Restoring The Database Deployment](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2c1b8491-b041-4724-a265-df6162f218c9)

## Post Deployment 

After deploying the new database, open Azure Data Studio, and connect to the restored version. 


Run the following SQL Scripts below to confirm that the data has been restored correctly.  

### Data Deletion 
```

-- Counting the number of rows. The table should have 19,972 rows before deletion. 

SELECT COUNT(*) 
FROM [Person].[Password];

```

#### Output 



### Data Corruption 

```
-- Data Corruption inside the database 

-- Before Data Corruption 
SELECT TOP(100) EmailAddress 
FROM [Person].[EmailAddress];

```

#### Output 


## Dropping Original Database Post Deployment 

Once the data has been validated within the restored database, the original database can then be dropped. 

This is done by deleting the old database within the Azure Portal. 




