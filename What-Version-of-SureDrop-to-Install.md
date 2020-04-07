# What Version of SureDrop to Install?



Good Question!

There are a couple of different versions of SureDrop, most notably the `Windows 2016` version and the `Windows 2019` version.

Both are kept up to date with the latest releases, so you will always get the latest updates no matter which version you run, however there are reasons as to why you would run the different versions.

Both versions run as a Docker `Stack`.

## *The Windows 2016 version has the following caveats:*


1. It (*WILL*) run on Windows Server 2016.
2. It (*WILL NOT*) run on Windows 2019.
3. It (*WILL*) run on Amazon AWS and Microsoft Azure.
4. You (*CANNOT*) turn on automatic windows updates.
5. You (*MAY*) need to be directed to install certain Windows Cumulative Updates for a particular version of SureDrop.
6. It (*WILL*) run with `Local` or `Remote` databases.  
_(See the section below on what the difference is between these two)_


## *The Windows 2019 version has the following caveats:*

1. It (*WILL*) run on Windows Server 2019.
2. It (*WILL NOT*) run on Windows 2016.
3. It (*WILL ONLY*) run on Amazon AWS and Microsoft Azure with the `Remote` database option enabled.
4. You (*CAN*) turn on automatic windows Updates.
5. It (*WILL ONLY*) run in `Local` database mode on a Virtual Machine if VT-x/EPT (Enable hypervisor applications in the Virtual Machine) is enabled.
6. It (*WILL*) run with `Local` or `Remote` databases on a bare metal install of Windows 2019.  

<hr>

## **Local** vs **Remote** Database modes

During the install process you will be asked the following question:

```
Connect to an existing database [y/N]
```

If you answer `N` to this question the databases will be created for you automatically as part of the install. The databases will be created internally within the Docker stack as SQL Server Express instances.  

This is appropriate for proof of concept installs and test installs, however, because the database is not backed up, is not running any type of maintenance plan and has no redundancy to protect against failure, this type of install is not appropriate for a production installation.

For a production install and also for an install where it is not possible to run in `Local` mode, a `Remote` install will be required.

In a `Remote` install, the databases will need to be created manually on a separate instance of SQL Server which is installed and running **prior** to the install of SureDrop.

When you select `Y` to the above question, you will then be asked to input the connection string for the core database:

```
Enter the connection string for the core database:
```

This will look something similar to the following:

```
Data Source=[DB SERVER];Initial Catalog=Core;User Id=[USERNAME];Password=[PASSWORD]
```

Where:  
* [DB SERVER] = the IP address of the database Core server  
* [USERNAME]  = the username that will be created in step 1 below  
* [PASSWORD]  = the password of the username that will be created in step 1 below  

***Make sure the Initial Catalog=Core***



## Instructions for Setting up a Remote SureDrop Database

Setting up an Remote database is relatively straight forward. SureDrop uses two databases in any one instance of SureDrop, a `Core` database which holds company information and the sql_connection_string to the `Client` database, and a `Client` database that holds the client data.

You are **not** required to create the `Client` database, SureDrop will create the `Client` database automatically. (The client database will have the same name as the company name, so please ensure that a database does not already exist of the same name)  

1. Create the SureDrop user.
The first step is to create a `suredrop` user in SQL Server and grant the `dbcreator` Server Role.

![image](https://user-images.githubusercontent.com/457335/78208491-3d70d800-74f0-11ea-8b23-bd1a3f673a10.png)

2. Create the empty `Core` database.

![image](https://user-images.githubusercontent.com/457335/78208592-7c069280-74f0-11ea-980a-bbdf036a436f.png)

3. Create the `CoreConfigV2` table in the `Core` database.  

```
CREATE TABLE [dbo].[CoreConfigV2](
	[company_name] [nvarchar](100) NOT NULL,
	[sql_connection_string] [nvarchar](max) NULL,
	[private_config_data] [nvarchar](max) NULL,
	[public_config_data] [nvarchar](max) NULL,
 CONSTRAINT [PK_CoreConfigV2] PRIMARY KEY CLUSTERED 
(
	[company_name] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] 
```

4. Populate the `CoreConfigV2` table.

After editing the values in [BRACKETS] in the insert statement below, run the following statement.

```
INSERT INTO CoreConfigV2
           (company_name
           ,sql_connection_string,
           ,public_config_data)	
     VALUES
           ('SureDrop'
           ,'Data Source=[DB SERVER];Initial Catalog=Master;User Id=[USERNAME];Password=[PASSWORD]'
,'{
  "scan_endpoint": "https://api.votiro.com/v3",
  "azure_options": {
    "GroupId": "**REPLACEME**"
  },
  "scan_policy": {
    "CleanOffice": true,
    "CleanPdf": true,
    "CleanImages": true,
    "CleanCad": true,
    "ExtractEmls": true,
    "BlockPasswordProtectedArchives": true,
    "BlockPasswordProtectedOffice": true,
    "BlockPasswordProtectedPdfs": true,
    "BlockAllPasswordProtected": true,
    "BlockUnsupported": true,
    "ScanVirus": true,
    "BlockUnknownFiles": true,
    "ExtractArchiveFiles": true,
    "BlockEquationOleObject": true,
    "BlockBinaryFiles": true,
    "BlockScriptFiles": true,
    "BlockFakeFiles": true,
    "ApiKey": "**REPLACE ME**"
  }
}'
)
```

Where:  
* [DB SERVER] = the IP address of the Client database server  
* [USERNAME]  = the username that was created in step 1  
* [PASSWORD]  = the password of the username that was created in step 1  

***Make sure the Initial Catalog=Master***

5. That's it. Now continue to do the normal SureDrop install and enter the Core database connection string as shown above when prompted.








 