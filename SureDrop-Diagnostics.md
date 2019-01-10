In the VM / server open an admin console and browse to the SureDrop install directory, then execute the `./create-suredrop.bat` command. Choose `2` to enter into the diagnostics mode. The script will then 
```
- get a list of all docker containers
- try to get the SureDrop Rest API log file 
- get a list of docker stacks
- get a list of tasks within the SureDrop stack
- verify database containers
- gather system information
```

and generate a `diagnostics.txt` file (and an optional `log.txt`). Please zip and send these files to the SureDrop support team / portal.