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

# Task 4: Creating the Production Database Using SSMS' Database Restore Functionality


