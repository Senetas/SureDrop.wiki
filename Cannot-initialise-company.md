# Issue
I've installed SureDrop and when it is complete I'm trying to login to SureDrop via the browser but I see the login page and I cannot initialise company or create administrator password. I just see a login page that looks like ![Login Screen](https://user-images.githubusercontent.com/44823602/50947432-6d4e4d00-14f2-11e9-8756-6df3cb71b09b.png)

## Possible reasons
This generally happens because the browser cannot get a valid response from the Rest endpoint, or there is a delay in getting the response. Such failures could occur due to 
* The CPU utilisation of the VM and / or the docker container(s) is very high (possibly 100%)
* The docker container(s) couldn't start successfully
* Other network related connectivity issues

## Diagnostics
The easiest way to get around this issue is to wait until the server is stable in terms of memory and CPU utilisation, and then retry connecting using the browser. If issue persists then please open an admin console and browse to the SureDrop install directory, then execute the `./create-suredrop.bat` command. Choose `2` to enter into the diagnostics mode. The script will then 
```
- get a list of all docker containers
- try to get the SureDrop Rest API log file 
- get a list of docker stacks
- get a list of tasks within the SureDrop stack
- verify database containers
- gather system information
```

and generate a `diagnostics.txt` file (and an optional `log.txt`). Please zip and send these files to the SureDrop support team / portal.