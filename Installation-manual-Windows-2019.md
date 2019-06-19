# New Install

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
