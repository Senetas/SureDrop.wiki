suredrop-copy is a command line tool for bulk upload/downloading files to/from SureDrop.

## suredrop-copy has the following command line options:

```
suredrop-copy [download|archive|upload|list|create] 
  -c      [company] 
  -u      [username] 
  -p      [password] 
  -r      [full rest api (eg. http://example.suredrop.io)] 
  -g      [gcomma seperated list of group names or blank for all groups] 
  -d      [delete (n|Y)] 
  -fa     [2FA token if required] 
  -dry    [Do a dry run (N|y)] 
  -phrase [passphrase] 
  -t      [timeout in seconds (default 36000s or 10 hours)]
  -w      [working directory (default current directory)]
  -log    [name of the audit file (default suredrop-copy_yyyy-MM-dd_HH-mm-ss.log)]
  -f      [force overwriting of newer and existing files (N|y)]
```

***

### (action to execute)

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

***

### -c (Company)

*Mandatory*

The name of the SureDrop company 

***

### -u (Username)

*Mandatory*

The username used to connect to SureDrop. This user should generally be a Power User and should only be a member of those groups that the action is required to be executed on.

If you wish to execute against all groups then make this user an Administrator, for example for the `archive` action.

***

### -p (Password) 

*Mandatory*

The password. suredrop-copy accounts must be local accounts.

***

### -r (full rest api)

*Mandatory*

The full REST API location.

For example:

```
https://dev.suredrop.com
``` 
***

### -g (group name or blank for all groups)

*Optional*

This is a comma delimited list of group names OR group id's to restrict the action to.

***

### -d (delete [N|y])

*Optional*

If set to `Y` then suredrop-copy will delete any local files on the filesystem that have been deleted in SureDrop.
This is only used during the `download` action.

Defaults to `N`

***

### -fa (2FA token if required)

*Optional*

Pass in a 2FA OTP token if the local account has 2FA enabled or if SureDrop has 2FA enabled globally.

***

### -dry (Do a dry run)

*Optional*

Do a dry run, highly recommended doing first!

Defaults to `N`

***

### -phrase (passphrase)

*Mandatory for the `archive` action*

The passphrase used to encrypt each zip file for the `archive` action.

***

### -t (timeout in seconds)

*Optional*

The number of seconds to keep the session token for once authenticated. Allow enough time to complete the action that you have specified.

Defaults to 36400 (10 hours)

***
   
### -w (sets the working directory)

*Optional*

Defaults to the current directory if not set.

### -log (sets the audit log file name)

*Optional*

Defaults to suredrop-copy_[yyyy-MM-dd_HH-mm-ss].log.
   
### -f (force overwriting of newer and existing files [N|y])

*Optional*

If set to `Y` then suredrop-copy will copy over any files that already exist or are newer.
This is only used during the `download` and `upload` action.

The `archive` action will always download all files.

Defaults to `N`
   

# Audit log

The audit log contains a list of comma seperate actions against each file operated on.
This can be used for audit purposes.
   

# Example Usage


### Upload all of the files from a directory and all subdirectories into SureDrop.

```
suredrop-copy.exe upload -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" -w "c:\tmp\suredrop"
```

This uploads all files from `c:\tmp\suredrop` into the instance of SureDrop located at `https://example.suredrop.com`, using the user `poweruser`.

*Only groups that exist and can match the name of the top level folders will be uploaded*

*Only files that are newer will be uploaded.*

***

### Download all of the files from SureDrop into a folder.

```
suredrop-copy.exe download -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" -d "Y" -w "c:\tmp\suredrop"
```

Downloads all of the files visible to the user `poweruser` to the `c:\tmp\suredrop` folder. Only files that are newer in SureDrop will be downloaded and any files that were deleted in SureDrop will be deleted locally as the `-d Y` is set.

*Note: only groups visible to that user will be downloaded*

*Duplicate group names will be tagged with their group id to differentiate them*

***

### Download all of the files from 2 specific groups in SureDrop into a folder.

```
suredrop-copy.exe download -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" -w "c:\tmp\suredrop" -g "Board Papers,Financials"
```

Downloads all of the files visible to the user `poweruser` to the `c:\tmp\suredrop` folder. Only files that are newer in SureDrop will be downloaded. Only the groups that match the names `Board Papers` or `Financials` will be downloaded.

An alternative way of doing this would be to use a SureDrop user that was a member of only these two groups.

***

### Archive everything from SureDrop to disk

```
suredrop-copy.exe archive -c "suredrop" -u "administrator" -p "mypassword" -r "https://example.suredrop.com" -w "c:\tmp\suredrop" -phrase "an encrypt passphrase" -t "360000"
```

Downloads everything from SureDrop into AES256 encrypted zip files. Each file is in the correct folder and sub folder and has it's own individual zip. Sets the timeout on the session token to 100 hours.

*Use an `administrator` user for this action so all groups are archived.* 

***

### Get a list of all of the groups visible to that user in SureDrop

```
suredrop-copy.exe list -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" > audit.txt
```

Gets a list of all of the visible groups in SureDrop and alerts you to any duplicate group names.

***

### Creates any missing groups in SureDrop based on the names of the top level folders in the working directory.

```
suredrop-copy.exe -a "create" -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" > audit.txt
```

***

### Dry Run of Creates any missing groups in SureDrop based on the names of the top level folders in the working directory.

```
suredrop-copy.exe -a "create" -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" -dry "Y" > audit.txt
```
Does the same as the above but does not actually create the directories.

# Basic Sync

A basic sync between SureDrop and a directory can be achieved by running the `download` action with the `-d "Y"` option set, immediately followed by the `upload` action.

For example:
```
suredrop-copy.exe -a "download" -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" -d "Y" -w "c:\tmp\suredrop"  > audit.txt

suredrop-copy.exe -a "upload" -c "suredrop" -u "poweruser" -p "mypassword" -r "https://example.suredrop.com" -w "c:\tmp\suredrop" > audit.txt

```
Please note, any *delete*, *move* or *rename* of a file undertaken on the local filesystem will be ignored. In these three cases the original named file will reappear. To address this issue **please do any deletes, move's or rename's in SureDrop**, and let them trickle down to the filesystem on the next sync.

# Securely Using Command Line Arguments

It is generally consider insecure to use sensitive information in a command line argument.  
suredrop-copy will securely prompt for the password interactively if one is not passed on the command line.

However for batch jobs we recommend the following approach:

## Step 1.

Create a text file with the information you wish to keep secure in the following format:  
(For example `suredrop-copy.cred`)  

```
company=suredrop
username=administrator
password=mypassword
restAPI=https://example.suredrop.com
delete=Y
working=c:\\tmp\\suredrop-copy
phrase=hello
```

## Step 2.

Encrypt the file using the following command

```
cipher /E suredrop-copy.cred
```

## Step 3.

Create a powershell script with the following commands:  
(For example `run-suredrop-copy.ps1`)

```
$Path = ".\suredrop-copy.cred"
$values = Get-Content $Path | Out-String | ConvertFrom-StringData


./suredrop-copy.exe download -c $values.company -u $values.username -p $values.password -r $values.restAPI -d $values.delete -w $values.working -phrase $values.phrase
``` 

## Step 4.

To run the file run the following command:

```
c:\> powershell ./run-suredrop-copy.ps1 
```
