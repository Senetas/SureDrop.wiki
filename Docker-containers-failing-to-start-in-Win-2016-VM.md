## Problem

We've noticed that occasionally after a restart of Windows 2016 virtual machines, windows docker containers fail to start up with error messages like: `HNS failed with error...`. Some issues like [these](https://github.com/docker/for-win/issues/1384) have been formally reported and supposedly [resolved](https://github.com/moby/moby/issues/34696) via some Windows updates; whereas [others](https://stackoverflow.com/questions/38070837/windows-container-failed-to-start-with-error-failed-to-create-endpoint-on-netw) are still at large. Windows 2016 and Docker have had a history of networking problems which have been resolved in Windows 2019. Thankfully it is not a very frequent occurrence. Users might notice SureDrop not working after a restart and run diagnostics to see this error in the `diagnostics.txt` file. 

## Solution

1. Open an `admin power-shell` and browse to the SureDrop installation directory. 
2. Tear down the SureDrop stack with the command 
```
docker stack rm suredrop
```
Don't worry your data is safely stored and can be reused to spin up the stack after solving the problem.

3. Run the command 
```
docker swarm leave -f
```

4. Run the commands
```
netsh winsock reset
netsh int ip reset
```

5. Run the command   
```
wget "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/WindowsContainerNetworking-LoggingAndCleanupAide.ps1" -outfile "WindowsContainerNetworking-LoggingAndCleanupAide.ps1"; ./WindowsContainerNetworking-LoggingAndCleanupAide.ps1 -Cleanup -ForceDeleteAllSwitches
```  

6. Open `Device Manager` from `Control Panel` and expand `Network adapters`. **Uninstall all** network adapters.
7. Restart the VM. 

8. Reset the static IP address on the network adapter

9. In a powershell run the following commands:
```
PS> stop-service docker  

PS> Get-ContainerNetwork | Remove-ContainerNetwork
    (Select (Y))

PS> Get-NetNat | Remove-NetNat
```

10. Restart the VM.

11. Reinitialise the docker swarm with the command 
```
docker swarm init --advertise-addr [HOST-IP]
```
where the `[HOST-IP]` is the static IP address of your VM.

12. Run the command 
```
./create-suredrop.bat answers.bat
```
to reinitialise the docker stack using the previously saved answers and reusing the data persisted using docker volumes.
