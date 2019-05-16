## Introduction

SureDrop can now be integrated with Microsoft Azure Active Directory for managing the groups and user rights in one place. This is a feature which can be turned on by the administrator (or a forensic user). Once turned on, SureDrop will constantly poll the configured Azure AD every 2 minutes.

## Setup Azure AD

If you already know how to setup Azure AD then you can skip this section. Otherwise login to your [azure portal](https://portal.azure.com) and follow the steps below:
- Click on `Azure Active Directory->App Registrations`. Then click on `+ New Application Registration`
- Give it a name, select application type of `Web app / API`, and paste your SureDrop URL into the `Sign-on URL` (for example, https://portal.sdrop.com). 
- Click on the name again to enable the `Create` button and then click on `Create`
- Click on the newly created app `SureDrop Access`
- **Copy the `Application Id`** for later use, you will need this in the following section while configuring SureDrop
- Click on `All Settings` if they are not available and select `Required permissions`. Then click on the `Windows Azure Active Directory` entry
- Select `Read directory data` from the `APPLICATION PERMISSIONS` section. (A warning will appear regarding adding permissions that require admin consent). Click on `Save` at the top of the list
- Go back to the `Settings` and select the `Keys` option. Then enter the name `Key` into the description and set the duration to `Never Expires` and click on `Save`
- **Copy the `Key`** in the value field, you will need this in the following section while configuring SureDrop
- Click all the way back on `Azure Active Directory` and select `Properties`. **Copy the `Directory ID`**, this is the tenant ID, you will also need this in the following section while configuring SureDrop
- To verify the configuration, edit the following URL and replace the TENANT_ID, APPLICATION_ID and SIGN-ON_URL then paste it into a browser: `https://login.microsoftonline.com/[TENANT_ID]/adminconsent?client_id[APPLICATION_ID]&state=12345&redirect_uri=[SIGN-ON_URL]`. You will be asked to Log In to your Azure account
- Click all the way back on `Azure Active Directory` and select `App registrations`. Then click on the button to `view all applications` and click on this newly created application, and click on `Manifest`. Edit the manifest and change `oauth2AllowImplicitFlow` to `true`. It is also possible to change the homepage of the application by editing the manifest's "homepage" value


## Setup SureDrop

Once you've setup the Azure AD application, login to your SureDrop instance as an administrator or forensic user. Navigate to `Company Settings->Azure AD Integration` option. This will open a pop-up modal dialog where you'll need to enter the `application ID`, `tenant ID` and `API key` from the previous section; and a set of SureDrop JSON options for your Azure AD instance. The options should have `{"GroupId":"**REPLACEME**"}` filled in the input box. This is the root group which will be synchronised to SureDrop. The GroupId is the `object Id` of the root group in Azure AD. So,
- all users and groups which are members to this root group will be brought into SureDrop
- the users will be added automagically to the relevant groups by default
- if any changes are done to this root group in Azure AD, they will reflect in SureDrop within a preconfigured interval (currently set to 2 minutes).

> Note: This feature is a one-way synchronisation. SureDrop pulls down information from Azure AD and updates itself, but **NEVER** alters the state of your Azure AD. 

## Windows Server Active Directory

SureDrop has the capability to connect and synchronise user and group information from windows server AD or other directory services in your domain controller using Lightweight Directory Access Protocol (LDAP). This functionality is available from [version 2.6.0](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.6.0) onwards. It is a simple configuration in SureDrop. To enable this synchronisation, 
- navigate to `Company Settings->Azure AD Integration` option. This will open a pop-up modal dialog where you'll need to tick on the `Turn on Azure AD Integration` checkbox. 
- Feel free to leave the `Application Id`, `Tenant Id` and `API Access Key` fields blank but please fill in the JSON options field with the DC server IP (v4), user name and password to connect to AD and the root group object ID from which SureDrop should synchronise. 
- So, in theory the options blob should look like `{"GroupId":"**REPLACEME**", "ServerIpV4": "x.x.x.x", "UserName": "example-user", "Password": "example-pwd", }`

The `"GroupId"` for active directory must be the `ObjectGUID` for the root group. Use the [Get-ADGroup](https://docs.microsoft.com/en-us/powershell/module/addsadministration/get-adgroup?view=win10-ps) powershell command to find the correct value. For example, `Get-ADGroup -Identity SureDrop`
```
DistinguishedName : CN=SureDrop,DC=Example,DC=com
GroupCategory     : Security
GroupScope        : DomainLocal
Name              : SureDrop
ObjectClass       : group
ObjectGUID        : 02ce3874-dd86-41ba-bddc-013f34019978
SamAccountName    : SureDrop
SID               : S-1-5-32-544
```
> The Active Directory module for Windows PowerShell is a PowerShell module that consolidates a group of cmdlets. You can use these cmdlets to manage your Active Directory domains, Active Directory Lightweight Directory Services (AD LDS) configuration sets, and Active Directory Database Mounting Tool instances in a single, self-contained package.

> If you don't have the Active Directory module installed on your machine, you need to download the correct Remote Server Administration Tools (RSAT) package for your OS. If you're running windows 7, you will also need to run the `import-module ActiveDirectory` command from an elevated PowerShell prompt.