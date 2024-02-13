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

When provisioning the Virtual Machine, ensure that the checkbox is ticked under the **Licensing** section before continuing. 

## Disks Tab 

On the disks tab select Standard HDD (locally-redundant storage). 


![Azure Virtual Machine Disks Creation](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/e4afc7d8-b5c4-4dc4-a706-700e88df6448)

### SideNote 

**Note that for an actual production environment, the ideal setting is Premium SSD (Zone-redundant-storage) as data is replicated across all three availability zones within a single Azure region, which allows the VM to be more resilient to failure.**

For the best resiliency and SLA, VMs should be deployed to at least 2 availability zones within a single Azure Region. 

However, as this is a passion project, and to save costs, a Standard HDD will be used. 

Once completed, leave the rest of the tabs as default, and then click on Review + Create. 

Ensure that the final validation passes, 

# Task 2: Connecting to the Windows Virtual Machine 



# Task 3: Installing SQL Server and SSMS 

# Task 4: Creating the Production Database Using SSMS' Database Restore Functionality


