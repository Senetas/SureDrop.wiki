suredrop-copy is a command line tool for bulk upload/downloading files to/from SureDrop.

suredrop-copy has the following command line options:

```
suredrop-copy 
  -a [download|archive|upload|list|create] 
  -c [company] 
  -u [username] 
  -p [password] 
  -r [full rest api] 
  -g [group name or blank for all groups] 
  -d [delete [Y]] 
  -2 [2FA token if required] 
  -a [download|archive|upload|list] 
  -dry [Do a dry run] 
  -phrase [passphrase] 
  -t [timeout in seconds]
```

### -a (action to execute)

*Mandatory*

The following actions are available:

`list`
List all of the groups in SureDrop that are visible to the username used to authenticate

This can be used to determine if there are any duplicate group names, (groups are identified by their group id)

`create`
Create any missing secure groups in SureDrop based on the top level folder names in the working directory

`download`
Download all the documents from SureDrop to the working directory. Folder locations are honoured and only those files which do not exist or are older are copied.
Download will ignore private My Documents folders.

`upload`
Upload all of the files from the working directory to SureDrop. Top level folders are matched with groups of the same name. There can be no duplicate group names visible to the authenticating user. If duplicates are found you can remove that user as a member from that group or create a new username that is not a member of any current groups. (Must be power user)

`archive`
Download from SureDrop all files into AES256 encrypted zip files. Each individual file is encrypted into it's own zip file.
Archive will download all of the private my documents folders.

All folders are tagged with their group id to keep them unique and duplicate folders are allowed.

### -c (Company)

*Mandatory*

The name of the SureDrop company 

### -u (Username)

*Mandatory*

The username used to connect to SureDrop. This user should generally be a Power User and should only be a member of those groups that the action is required to be executed on.

If you wish to execute against all groups then make this user an Administrator, for example for the `archive` action.

### -p (Password) 

*Mandatory*

The password. suredrop-copy accounts must be local accounts.

### -r (full rest api)

*Mandatory*

The full REST API location.

For example:

```
https://dev.suredrop.com
``` 

### -g (group name or blank for all groups)

*Optional*

This is a comma delimited list of group names OR group id's to restrict the action to.

### -d (delete [N|y])

*Optional*

If set to `Y` then suredrop-copy will delete any local files on the filesystem that have been deleted in SureDrop.
This is only used during the `download` action.

Defaults to `N`

### -2 (2FA token if required)

*Optional*

Pass in a 2FA OTP token if the local account has 2FA enabled or if SureDrop has 2FA enabled globally.

 