# Objectives 

- To be able to create and deploy a Virtual Machine (VM) on Azure 
- To familiarize oneself with the various Virtual Machine images available on Azure 
- To understand how to connect to a Virtual Machine (VM) on Azure 
- To install SQL Server and SQL Server Management Studio (SSMS) 
- To utilize SSMS' database restore functionality to create the production database used in the project. 



# Task 1: Provisioning a Windows Virtual Machine 

Within the Azure Portal under your own subscription, click on the search bar on the top of the screen, then search for Virtual Machines. 

On the Virtual Machines page, click on create to create an Azure Virtual Machine. 
![Azure Virtual Machine Create Start](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/0b151ed7-3c07-4ae4-986d-7c44100d9d49)

## Basics Tab 

On the basics tab, create a resource group if you do not have one already. 

Then select either a Windows 10 or Windows 11 virtual machine image. 

![Azure Virtual Machine Create Basics Tab](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a183afa5-ff73-4dbd-b2bb-80411620730d)

Note that a Windows VM will be used throughout this project due to its easier compatibility with SQL Server, SSMS and its Graphical User Interface (GUI). 

Conversely, Linux Virtual Machines do not have a Graphical User Interface, and there some extra dependencies to install. Hence a Windows VM is ideal for this project. 

For the username, select a username and input a password. 

For a strong password, it is heavily advised to use password vaults such as Dashlane, LastPass and 1Password for efficient security. 

Make a note of this password, as it will be needed to connect to the virtual machine. 

When provisioning the Virtual Machine, ensure that the checkbox is ticked under the **Licensing** section before continuing. 

## Disks Tab 

On the disks tab select Standard HDD (locally-redundant storage). 


![Azure Virtual Machine Disks Creation](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e4afc7d8-b5c4-4dc4-a706-700e88df6448)

### SideNote 

**Note that for an actual production environment, the ideal setting is Premium SSD (Zone-redundant-storage) as data is replicated across all three availability zones within a single Azure region, which allows the VM to be more resilient to failure.**

For the best resiliency and SLA, VMs should be deployed to at least 2 availability zones within a single Azure Region. 

However, as this is a passion project, and to save costs, a Standard HDD will be used. 

Once completed, leave the rest of the tabs as default, and then click on Review + Create. 

Ensure that the final validation passes. Once it does, click on the **Create** button to deploy the Virtual Machine. 

![Azure Virtual Machine Review and Create](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/3e8ccc9b-7fee-47a4-adeb-d37bde803905)

Upon clicking create, you will taken to a screen, which looks like this 


![Azure Virtual Machine Creation Deployment](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/758203d3-cc08-4d1a-8e9e-95bf83643a6d)


Please wait until the deployment is complete. It should take around 3-5 minutes depending on the region, which the resource is being deployed to.

Once the deployment is complete, click on **Go to resource** to be taken to the Overview Section of the newly created Azure Virtual Machine. 
 
![Azure Virtual Machine Creation Deployment Complete](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/4aca9c06-5004-4444-a1ca-d3191fe7e84e)

# Task 2: Connecting to the Windows Virtual Machine 

On the Overview Section of the Azure Virtual Machine, make a note of the Public IP address 

![image](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/22bd94d3-9116-48a5-8604-ea6733c99a3e)

This will be used to connect to the virtual machine. 

There are two ways to connect to a Virtual Machine via a Windows PC. 

## Method 1: Downloading the RDP file 

On the Overview page of the Azure Virtual Machine click on Connect. 

![Azure Virtual Machine Connect 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/3938fb3e-e775-4ce8-9f7c-d737afedb412)

On the next page, click on Download RDP file. 

![Azure Virtual Machine Connect 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/c0bee462-b37c-4174-b6bc-385e2a67672e)

Once this has been downloaded, navigate to where the file has been downloaded on your PC, and then double-click to open the file. 

Note that you may be presented with this screen, in this case, click connect to connect to the PC. 

![Azure Virtual Machine Connect 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/1e41e22f-8405-4f26-8cc1-ae383e157587)

When prompted, enter your password for the username of the virtual machine created. 

After entering the correct password, you may see the following screen. 

![Azure Virtual Machine connect warning](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/7a137829-ff54-4a79-88d3-9567fae9656e)

Click Yes to connect. 

Upon first signing in you may be prompted with these privacy settings. 

![Azure Virtual Machine Privacy Settings](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/c5e3c77b-2402-41a3-b1d5-642c51cb0dd6)

Click No to each of these then click on the Accept button 

There may also be another prompt which will ask if this computer can be discovered on this or other networks. 

![Azure Virtual Machine Networking Prompt](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a6b33abb-001d-40d2-855c-0835372a173b)

Please click on No. 

# Task 3: Installing SQL Server and SSMS 

To install SQL Server within your Azure Virtual Machine, open an internet browser, and use this link to download the Developer Edition of SQL Server. 

https://go.microsoft.com/fwlink/p/?linkid=2215158&clcid=0x809&culture=en-gb&country=gb 

Once completed, click on Open file to open the installer. 

![Downloading SQL Server Developer Edition 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5149d693-5a00-4467-9624-1c1eeb76cd54)

Upon opening the installer, there are 3 options present for the installation. 

Click on Basic 
![Installing SQL Server Developer Edition 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/4e018977-aef3-49c0-832e-46e3105c6add)

On the next page, click on Accept to accept the Microsoft SQL Server License Terms. 

![Installing SQL Server Developer Edition 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/fb9b7806-730a-4f1e-ab1b-1e96362cf05a)

On the next page, leave the Install Location as default, then click on Install 

![Installing SQL Server Developer Edition 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/0e7e9ae0-0394-4953-aad2-e54ff73900dd)

Please wait until the installation completes. It should take around 5 to 10 minutes. 

![Installing SQL Server Developer Edition 4](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/fabcdf02-84f2-4b15-9ef3-e3a1f930d4a4)

Once complete to validate the installation, click on Connect Now 

![Installing SQL Server Developer Edition Validate Installation](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/9eab48a5-5bf0-44f1-bfec-6e83785fd0b1)

The following command window, SQLCMD, will be present 

![SQLCMD Validation](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5c9dc723-eaa6-459a-895d-3f876afdab8b)

The following screenshot should be present.

Close the SQLCMD window, and keep the SQL Server 2022 Developer Edition window open. 

It will be needed to install SSMS later. 

## Installing SSMS 

Once the SQL Server 2022 Developer Edition has been installed successfully and validated properly, click on Install SSMS to install SSMS. 

Note that SSMS comes with Azure Data Studio, so Azure Data Studio does not need to be installed separately. 

![Installing SSMS 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/09c5b846-2196-4590-9693-ae124243597e)

After clicking on the Install SSMS button, the following webpage will be opened. 

On the webpage, click on the following link to install SSMS. 

![Installing SSMS 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/0823d52f-3135-4c6b-a801-3b84f133072f)

Once the file has been downloaded, click on open file to open the installer. 

![Installing SSMS 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/763746a6-7ab8-49d8-9370-ea50a685b9c6)

Once the installer is opened, leave the Location as default, then click on Install. 

![Installing SSMS 4](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/cce3673e-3bed-48b7-83b3-759aff02aa79)

The installation should take around 2-5 minutes. 

Once successful, click on the close button to close the SSMS installer window. 

![Installing SSMS 5](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/cf438d1a-fd11-4203-9c30-6dff1caf450a)

If the SQL Server 2022 Developer Edition Installer window is still open, please close it now. 

![Closing SQL Server 2022 Developer Edition](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/87c76efe-7fb9-4ef2-a7db-7ae828417e3e)

If prompted to exit the installer, click Yes to exit the installer. 

If done successfully, you should be able to open both SSMS and Azure Data Studio. 


# Task 4: Creating the Production Database Using SSMS' Database Restore Functionality

Within the Azure Virtual Machine, open SQL Server Management Studio (SSMS). 

When opening SSMS, you will be prompted to connect to a SQL Server. 

Ensure that the server name is set to default and the Authentication is via Windows Authentication. 

Once this is done, click Connect to connect to the SQL Server 

![SSMS Connection Screen](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/6b9c5b0d-d172-4906-b1d4-c168093ed566)

If successful, the following outputs will be shown on the left hand side of the screen. 

![SSMS Successful Connection](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/5b9e4a9b-ae03-4a94-b541-4f1d1007e10b)

On the Virtual Machine, open a browser window and use this link to download the `.bak` file for the AdventureWorks sample database to the Azure Virtual Machine 

https://aicore-portal-public-prod-307050600709.s3.eu-west-1.amazonaws.com/project-files/93dd5a0c-212d-48eb-ad51-df521a9b4e9c/AdventureWorks2022.bak

The download should take around 5 minutes to complete. 

Once downloaded, move the `.bak` file to the following directory on the Virtual Machine. 

```
C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup

```

This is the file pathway where backups are stored on the SQL Server. 

**Note that if the default file pathways have not been configured, this file pathway may differ** 

Once completed, the `.bak` file should be within this directory like so. 

![Moving  bak file to correct directory](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/9bf290a3-cb74-4bdc-b702-3b74b5007171)

Next, open up SSMS. 

In the Object Explorer window, right click on the Databases section, then select Restore Database. 
![SSMS Restore Database](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2f1d8050-b60e-4506-bde9-450a29556ff5)

In the next window, under the Source section, ensure that Device is checked, then click on the ellipses to find the `.bak` file. 

![SSMS Restore Database Window 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/0c578909-7cd5-42bf-bd65-540d03f2f370)

In the next window, ensure that the Backup media type is of type File then click on the Add button. 

![SSMS Restore Database Window 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/46571e7a-8667-4a0d-907c-2f137ebb9d97)

This will open a separate window in the following directory below as default. 

```
C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup

```

Select the `.bak` file which has been previously copied into the section, then click the OK button.

![SSMS Restore Database Window 3](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/035af30c-c3b7-47eb-aa1c-fc9f1a9de919)

In the Select backup devices window, ensure that the file pathway is correct, then click on OK to proceed. 

![SSMS Restore Database Window 4](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/d58bdd1e-2ca6-433a-8fbc-04921fba787d)

As a preliminary check, click on the Verify Backup Media to validate the .bak file. 

![SSMS Verify Backup Media](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/fe12f14f-61f3-4b93-984a-67452e4cbe51)

If this is successful, the following output will be shown below. 

![SSMS Verify Backup Media Success](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/28a6ccc8-1b71-4e82-8752-c61be252bbe6)

Next, click on OK to restore the database. 

![SSMS Restore Database Window 5](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/60b500b7-1dcf-4d9d-8f0a-dd7e4e6e92aa)

If done correctly, the following window will be shown 

![SSMS Restore Database Success 1](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/8a0ce14d-c073-4c64-bd64-bdc48e475e3f)

The database will also be shown in the Object Explorer window. 

![SSMS Restore Database Success 2](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/1b40182c-59cd-4b29-9732-5ad740637934)

# Alternate T-SQL Script for Task 4

After moving the .bak file to the following directory below 

```
C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup

```

Run the following SQL Script to restore the database. 

```
USE [master]
RESTORE DATABASE [AdventureWorks2022] FROM  DISK = N'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\AdventureWorks2022.bak' WITH  FILE = 1,  NOUNLOAD,  STATS = 5

GO

```

If done successfully, the following outputs will be shown. 

![T-SQL statement usage](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/ba9c283a-3228-4b67-ac4e-a83e78d21b10)


Within the Object Explorer window, click on the refresh button to refresh all of the objects. 

![SSMS Refresh Objects](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a5651359-3641-4121-b841-41eaad6fc368)

The database will now be present. 

The AdventureWorks sample database acts as the on premises database for the fictional company. 

This database will then be migrated to an Azure SQL Database. 


