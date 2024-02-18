# Objectives 

- To configure Entra ID authentication for the Azure SQL DB in order to enhance database security, and configure access permissions. 

- To create a new user account with read only permissions to the Azure SQL Database. 

# Task 1: Configure Microsoft Entra ID for Azure SQL Database 

Main benefits of using Entra ID for Azure SQL Database 

- Enhanced Security 
- Simplified User Management 
- Seamless Application Integration 


To configure Entra ID for the Azure SQL Database, navigate to the SQL Server, which the database has been restored to. 

Under settings, select Microsoft Entra ID 

![Selecting Microsoft Entra ID](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/48089c8c-9472-4087-ab74-ea7e00a07759)

In the next window, select the `Select Admin` button. 

![Setting The Entra ID Admin](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a925252f-00bf-4698-bbc3-b0a28cc4c858)

In the next window, select the Entra ID Admin. 

Often, this will be the identity which is used to sign into the Azure Portal. 

![Selecting Entra ID Admin](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/8a06fd15-c260-433d-973d-58d486c2a5c9)

Once this is done, click on the `Save` button to save your changes. 

# Task 2: Create DB Reader User 

Creating a db_reader user which grants users read-only access to the database, but forbids the users from modifying or altering the database. 

This allows members outside of the data team such as the Business Analysts to read and query the database, but they are unable to make modifications to it. 

This is especially ideal within the European expansion as new hires within Europe should not have the permissions to alter or modify the database. 

## In Microsoft Entra ID 
Navigate to Microsoft Entra ID then select the `+ Add` button. In the dropdown, select `User` then click on `Create new user`

![Microsoft Entra ID Create New User](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/6607a3a1-9c05-4b43-b77f-ea7fec5eefe2)

Set the User Principal Name and display name. 

Input a suitable password, preferably from a password vault such as from LastPass or Dashlane. 

Upon successfully doing this, you should see the following within the `Review + Create` screenshot below. 

![Create New User Review and Create](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/11d5a558-f723-4ed3-9743-142bc92d1905)

Click on Create to create the DB_Reader user 

### Within Azure Data Studio 

Within Azure Data Studio, connect to production database using SQL Authenication.  

Run the following SQL Script to create a db_datareader user. 

```
CREATE USER [DB_Reader@yourdomain.com] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [DB_Reader@yourdomain.com];

```

Here the `@yourdomain.com` represents the domain for the Entra ID tenant. 


Next disconnect from the database, and attempt to connect to it again using Entra ID authenication. 

This can be done within the connection window by changing the authentication to Entra ID authentication and adding a new account. 

![Adding a New Account](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/54ad85a8-d754-4df6-9be8-9b86d0e9501e)

Note that a new window may open, which will prompt a sign-in attempt. 

![Signing in with the New account](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/db14b5ed-af68-4512-9c44-4f135e7dc369)

Upon signing in with an Entra ID account for the first time, the password will need to be changed. 

Again, this password can be generated via a secure password generator such as Dashlane or LastPass. 

NOTE: That there may also be a prompt to set up an authenticator when signing in with Entra ID, which allows for 2 Factor Authenication when signing into Microsoft products. This is done to enhance security. 

![Setting up Authenticator](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/a0bf4a1c-8b2b-4f16-a71f-63e267963dc5)

Upon signing in successfully, the following screenshot will be shown. 

![Account Added Successfully](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/8c563856-7cc0-4cb8-aba5-78dd7c8b9026)


After signing in successfully as the DB_Reader user, run the following SQL Script below 

```

DELETE TOP(20) FROM [HumanResources].[Department];

```

When executed, the user should recieve the following statement below. 

![DB_Reader Denied](https://github.com/WayneRose-95/Azure-Database-Migration/assets/89411656/2f8a2ec0-36ef-4782-b3d7-c9720eeba51b)

This confirms that the DB_Reader user via entra id does not have the permissions to make changes to the database. 


