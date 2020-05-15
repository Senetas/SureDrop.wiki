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

As an example we will show how to configure an Amazon KMS provider.  

## Configuring an Amazon AWS KMS provider  

### Configure an Identity and Access Management (IAM) User  

![image](https://user-images.githubusercontent.com/457335/82016230-ea2f9f00-96c3-11ea-80d1-7c88fc2993c9.png)  

Select the IAM service and select `Users`. Click on the `Add user` button.  

![image](https://user-images.githubusercontent.com/457335/82016335-295df000-96c4-11ea-99a7-cbbf5a93a67e.png)  

Add the user name and select programmatic access only.   

![image](https://user-images.githubusercontent.com/457335/82016427-62966000-96c4-11ea-9e46-78541ac6dcc7.png)  

Do not add any permissions and select `Next`  

![image](https://user-images.githubusercontent.com/457335/82016497-88bc0000-96c4-11ea-96eb-2f0a0a03b919.png)  

Add any tags (Optional) and click `Next`.  

![image](https://user-images.githubusercontent.com/457335/82016589-b0ab6380-96c4-11ea-81e5-c195ffbf5722.png)  

Ignore the warning regarding no user permissions and click on `Create user`.  

![image](https://user-images.githubusercontent.com/457335/82016653-d9335d80-96c4-11ea-8ae6-5448c716c27c.png)  

Make sure you download your security credentials at this step!.  

### Configure a Key Management Service (KSM) key  

![image](https://user-images.githubusercontent.com/457335/82015491-34178580-96c2-11ea-887c-71626790f3e8.png)  

Log into the AWS console and select the Key Management Service (KMS)  
(In this image I already have a key created called `Dev`)  

![image](https://user-images.githubusercontent.com/457335/82015668-a9835600-96c2-11ea-81d4-d70759dcc890.png)  

Create a new key and select the options shown above, then click `Next`.  

![image](https://user-images.githubusercontent.com/457335/82015736-d6d00400-96c2-11ea-9263-731437097a13.png)  

Enter a name for the key and a description, then click `Next`.  

![image](https://user-images.githubusercontent.com/457335/82015853-126ace00-96c3-11ea-833f-b40a84c111f3.png)  

Do not select any users here unless you would like separate administrators to be able to delete this key, click on next.  

![image](https://user-images.githubusercontent.com/457335/82017023-8b6b2500-96c5-11ea-944d-ec47a2000a6d.png)  

Select the previously created user and click `Next`.  


![image](https://user-images.githubusercontent.com/457335/82017188-eac93500-96c5-11ea-9ce6-6c120ddda093.png)  

Click on `Finish`.

![image](https://user-images.githubusercontent.com/457335/82017371-57443400-96c6-11ea-8ee3-344f46233b20.png)  

You should now see your newly created key. Copy the Key ID and save it for later.  

### Configure SKC




  


 


 


