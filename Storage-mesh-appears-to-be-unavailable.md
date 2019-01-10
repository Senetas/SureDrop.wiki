# Issue
For our on-premises solution, if while uploading files you see the following error -

![Storage Mesh Error](https://user-images.githubusercontent.com/44823602/50941793-5e5ba080-14da-11e9-8605-a4b47f0b535e.png)

## Possible reasons
then please check that both the primary and secondary storage servers are correctly configured and accessible. If in doubt, refer to the `answers.bat` file present in the SureDrop installation directory. 

For example, the `answers.bat` file may have lines like
```
set storage_primary_base=\\your-server\storage01
set storage_primary_username=suredrop
set storage_primary_password=$Password2
set storage_primary_type=storage-server
```
in which case please verify that `\\your-server\storage01` is accessible using `suredrop` and `$Password2`.