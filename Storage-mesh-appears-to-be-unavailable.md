# Issue
For our on-premises solution, if while uploading files you see the following error -

![Storage Mesh Error](https://user-images.githubusercontent.com/44823602/50941793-5e5ba080-14da-11e9-8605-a4b47f0b535e.png)

## Possible reasons
- Please check that both the primary and secondary storage servers are correctly configured and accessible. If in doubt, refer to the `answers.bat` file present in the SureDrop installation directory. 

For example, the `answers.bat` file may have lines like
```
set storage_primary_base=\\your-server\storage01
set storage_primary_username=suredrop
set storage_primary_password=$Password2
set storage_primary_type=storage-server
```
in which case please verify that `\\your-server\storage01` is accessible using `suredrop` and `$Password2`.

> Note: An easy way to verify is to use the `net use` command with the user credentials. 

- If you create these SMB shares on a different machine (within a domain) then please ensure that the user account has full access to them. To give the appropriate access rights and to add them to the ACL list please right click on the folder and choose Properties. Then on Sharing tab click Advanced Sharing -> Permissions and add the user account with Full Control permissions and click OK. Then on the Security tab click Advance button and add the user with Full Control permissions on the folder , sub folders and files and click OK and finally click Apply and Close on the Properties window. Remember to give these permissions for both the primary and backup storage folders.