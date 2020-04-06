# New Install


<hr>

### Please refer to the following guide prior to following the instructions below  
[What-Version-of-SureDrop-to-Install](https://github.com/Senetas/SureDrop/wiki/What-Version-of-SureDrop-to-Install)

<hr> 


Before starting this install you will need to contact support and obtain the following:

```
a) Username
b) Password
c) Activation Key
d) The Version of SureDrop to Install
```
# Pre Requisites

1. Install  `Windows Server 2019`.

2.  Set a static IP address
    ```
    PS> sconfig
        option 8
    ```

3. Run MS update and install all recommended updates.  
    **(It's important that this step is done _before_ step 4)**
    ```
    PS> sconfig
        option 6
    ```
 
4. Install windows containers using an `admin powershell` with the following commands:
    ```
    PS> Install-WindowsFeature -Name Containers  
    PS> Restart-Computer -Force  
    ```

5. Install Hyper-V using an `admin powershell` with the following commands:
    ```
    PS> Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
    ```

6. Install docker using an `admin powershell` with the following commands:
    ```
    PS> Install-Module -Name DockerMsftProvider -Repository PSGallery -Force
    PS> Install-Package -Name docker -ProviderName DockerMsftProvider -Force 
    PS> Restart-Computer -Force  
    ```

    Nb: You may be asked `NuGet provider is required to continue`, 
    if this is the case select `[Y] Yes`

7. Enable FIPS 140-2 Compliance  
    ```
    PS> [System.Environment]::SetEnvironmentVariable("DOCKER_FIPS", "1", "Machine")  
    ```

8. Run the following command:
	```
	PS> docker swarm init --advertise-addr [HOST-IP]
	```

	Where `[HOST-IP]` is the IP address of the windows 2016 Server static ip set earlier.



9. Create two windows shares for storing the document data (can be on the same server), and create an account that has full access to them:

    ```
    \\[HOST-IP]\STORAGE01
    \\[HOST-IP]\STORAGE02
    ```

<div style="page-break-after: always;"></div>

# Installation of SureDrop

1. Run the following command:
	```
	PS>  wget "https://s3-ap-southeast-2.amazonaws.com/suredrop-downloads/compose/create-suredrop.bat" -outfile "create-suredrop.bat";./create-suredrop.bat
	```
	*** *This bat file will ask a series of questions and create the SureDrop instance. As part of this install an `answer.bat` file will be created in the same directory. Do not delete this file as it will be required to run an update if required, however please ensure the security on this file is locked down as this file contains secret information such as passwords in plain text*

2. Make sure you enter `2019` when asked for the Compose Version to use.
(Second question)

    ```
    If you wish to use a credential store for Docker, please 
    refer to the following documentation:

    https://docs.docker.com/engine/reference/commandline/login/#credentials-store
    ```


3. Browse to the following url to complete the installation after the countdown has completed:  


	```
	https://0-0-0-0.xip.suredrop.com.au
	```
	For example if the IP address of this host is `192.168.250.3`, then use the following:

	```
	https://192-168-250-3.xip.suredrop.com.au
	```
	


4. If everything is successful then the previous step should have opened the login page in your browser with 3 empty fields, company name, user name, and password. Please enter SureDrop in the first input box (for Company Name) and press tab or click on the next input box. This will take you to the create company page which allows the user to configure certain critical parameters of the system. The Create Company button is intentionally disabled at this stage.


5. Once you've filled the Activation Token from your SureDrop license certificate in the last input box of this page, then the Create Company button will be enabled and you should click on it. Once the company is created, SureDrop will automatically redirect you to the login page to create your administrator account password and then login to the system.


6. SureDrop should now be operational on your own compute infrastructure.

	For any questions or if you have any issues following this document, please email admin@suredrop.com.au.

<div style="page-break-after: always;"></div>

# Large File Support
*This only applies to `Download as Zip`, uploading and downloading of individual files of any size is already supported by the default configuration of SureDrop* 

If you intend on downloading a large number of files using the `Download as Zip` option the following will need to be taken into consideration.

1. The disk space on the docker host must be large enough to cater for 3x the size of the zip file. For example, to download a zip file of 1GB, there must be at least 3GB of available disk space on the application server.   

2. If the zip file will be greater than 10GB, then large volume support will need to be enabled withing the docker sub-system.  

3. To enable large volume support create a file called `update_docker_reg.reg` and copy and paste the following into it:
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\Docker]
"Type"=dword:00000010
"Start"=dword:00000002
"ErrorControl"=dword:00000001
"ImagePath"=hex(2):22,00,43,00,3a,00,5c,00,50,00,72,00,6f,00,67,00,72,00,61,00,\
  6d,00,20,00,46,00,69,00,6c,00,65,00,73,00,5c,00,44,00,6f,00,63,00,6b,00,65,\
  00,72,00,5c,00,64,00,6f,00,63,00,6b,00,65,00,72,00,64,00,2e,00,65,00,78,00,\
  65,00,22,00,20,00,2d,00,2d,00,72,00,75,00,6e,00,2d,00,73,00,65,00,72,00,76,\
  00,69,00,63,00,65,00,20,00,2d,00,2d,00,73,00,74,00,6f,00,72,00,61,00,67,00,\
  65,00,2d,00,6f,00,70,00,74,00,20,00,73,00,69,00,7a,00,65,00,3d,00,31,00,36,\
  00,30,00,30,00,30,00,47,00,00,00
"ObjectName"="LocalSystem"
```

4. Then double click on the file to edit the registry on the windows host.

5. Click on `Yes` in the following prompt.
![image](https://user-images.githubusercontent.com/457335/74614623-7b4ab480-516d-11ea-8f4f-990ddf7d29b7.png)

6. Click on `OK` in the following dialog.
![image](https://user-images.githubusercontent.com/457335/74614630-9f0dfa80-516d-11ea-83eb-ef23fed6aa56.png)

7. Restart the docker host

# Upgrading or diagnosing a SureDrop instance

1. Log onto the Windows 2016 Server running the SureDrop Docker Containers

2. Run an `admin powershell` and CD to the location where you placed the compose files and re-run the `create-suredrop.bat` file
	```
	PS> ./create-suredrop.bat
	```
3. Choose option 1 for upgrading SureDrop to a version of your choice.

4. Choose option 4 for running diagnostics on SureDrop. See [SureDrop Diagnostics](https://github.com/Senetas/SureDrop/wiki/SureDrop-Diagnostics) for details.

5. Choose option 5 for running a health check on SureDrop. See [SureDrop Health Check](https://github.com/Senetas/SureDrop/wiki/SureDrop-Health-Check) for details.

# Migrating the Database

Most larger installs will want to migrate the client database from the SQL Server Express version running in the `database-client` docker container on the host.

The port `14331` has been left open for this purpose. Use SQL Server Manager Studio 2016 to connect to the client instance and migrate the suredrop client database to your own instance.

Once this has been done, use SQL Server Management Studio 2016 to connect to the core database on port `14330` and update the table `CoreConfig` by setting the column `sql_connection_string` to the new connection string for the relocated client database.
