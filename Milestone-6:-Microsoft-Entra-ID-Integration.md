# Objectives 

- To configure Entra ID authentication for the Azure SQL DB in order to enhance database security, and configure access permissions. 

- To create a new user account with read only permissions to the Azure SQL Database. 

# Task 1: Configure Microsoft Entra ID for Azure SQL Database 

Main benefits of using Entra ID for Azure SQL Database 

- Enhanced Security 
- Simplified User Management 
- Seamless Application Integration 


# Task 2: Create DB Reader User 


Run the following SQL Script to create a db_datareader user. 

```
CREATE USER [DB_Reader@yourdomain.com] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [DB_Reader@yourdomain.com];

```

Here the `@yourdomain.com` represents the domain for the Entra ID tenant. 