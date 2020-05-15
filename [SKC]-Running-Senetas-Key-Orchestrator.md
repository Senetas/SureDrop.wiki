# Initialize  

To run the Senetas Key Orchestrator (SKC) change directory to the location where it was downloaded and unzipped and run:  
*(In these examples we will show the windows version, however SKC also runs under Unix and MacOS)*  

```
skc.exe
```

This will bring up the interactive menu version.

If this is the first time that SKC has been run then you will be asked to initialize the database.  

![image](https://user-images.githubusercontent.com/457335/82014157-61aeff80-96bf-11ea-9553-188010a98a1e.png)

Enter the admin password [minimum of 10 characters].  

![image](https://user-images.githubusercontent.com/457335/82014290-a89cf500-96bf-11ea-8cf2-307afe21b52b.png)

Enter the database key. (A default randomly generated key is provided for you) This provides the salt for any database encryption tasks.  

![image](https://user-images.githubusercontent.com/457335/82014390-dd10b100-96bf-11ea-9f59-32494c9ac535.png)

Enter the cache size. The more memory the bigger the cache. A cache of 100000 slots will use approximately 1GM of memory.  

![image](https://user-images.githubusercontent.com/457335/82014552-2a8d1e00-96c0-11ea-823b-2c51f27e256e.png)

SKC has been initialized and is now ready to run.

On windows this will create the encrypted database in the `C:\ProgramData\Senetas` directory, in Unix and MacOS it will create the database in the `.\data` directory under the install location.  

# Configuration  

When SKC is running interactively it does not require that the service is running to add/edit/delete keys, providers or users. SKC accesses the encrypted database directly. If SKC is also running as a service then the interactive instance will ensure that the cache has been flushed on the service each time an add/edit/delete is performed on the database to ensure consistency.  

Before we can use SKC we need to configure at least one Key Management Solution (KMS) provider at a minimum.  A provider provides a Key Encryption Key (KEK) to ensure that the Data Encryption Key (DEK) is encrypted appropriately.  

As an example we will show how to configure SKC using an Amazon KMS provider.  

First follow these instructions for creating an AWS KMS key.

[https://github.com/Senetas/SureDrop/wiki/%5BSKC%5D-Configuring-an-AWS-KMS-provider](https://github.com/Senetas/SureDrop/wiki/%5BSKC%5D-Configuring-an-AWS-KMS-provider)  

You will need to remember the following pieces of information:

1. The region you created the key in
2. The AWS Key
3. The AWS Secret
4. The Key ID 

![image](https://user-images.githubusercontent.com/457335/82018257-4399cd00-96c8-11ea-9d9c-8204ec292f21.png)  

First select `3. Manage` -> `3. Providers` -> `2. Add` -> `1. Add AWS KMS`  

  





  


 


 


