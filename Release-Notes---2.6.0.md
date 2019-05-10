# May 2019 (version 2.6.0)

## Table of contents

- [Introduction](#introduction)
- [Version information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [Azure AD](#azure-ad)
  - [LDAP AD](#ldap-ad)
  - [Custom PKI](#custom-pki)
  - [Audit log](#audit-log)
  - [Encrypt answers](#encrypt-answers)
- [Defects resolved](#defects-resolved)
  - Sanitise folder names
  - CI/CD Pipeline for Azure AD
  - Activation token
  - Duplicate files in UI
- [Upgrade](#upgrade)
- [Downgrade](#downgrade)

## Introduction

Welcome to the May 2019 release of SureDrop version 2.6.0. There are a few significant updates in this version that we hope you will like, some of the key highlights include:

- [Azure AD](#azure-ad)
- [LDAP AD](#ldap-ad)
- [Custom PKI](#custom-pki)
- [Audit log](#audit-log)

You can watch the SureDrop [overview](https://www.youtube.com/watch?v=MQYQ9lCl608) and [walk-through](https://www.youtube.com/watch?v=hq71-FLh-eg) videos in case you're not familiar with the system. Other technical know-hows about the product can be found here in [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker containers  | `2.6.0-final`|
| User Interface     | `2.6.0-final`|
| API                | `2.6.0`      |
| Database           | `2.6.0`      |

## Deliverables

- **Docker containers** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Docker volumes** - which are installed automagically as part of the installation process. We now have a volume associated with each of our containers.

- **Release notes** - which is this document itself.

## Feature requests / enhancements implemented

### Azure AD

SureDrop Azure Active Directory integration capabilities have been enhanced! Now, you can manage both users and groups in Azure AD and SureDrop automagically synchronises itself. User and group memberships are also synchronised. This allows federated login capabilities to SureDrop along with a single platform to manage users, groups and memberships. [This](https://github.com/Senetas/SureDrop/wiki/Azure-AD-Integration) is how you set it up.

### LDAP AD
While Azure AD is the preferred platform, SureDrop can also be integrated with any domain controller's active directory using LDAP. This however needs plain text credentials (IP, username, and password) in SureDrop configuration to allow the application to connect to the DC; which is an indication that users should not rely on their legacy active directories. Microsoft has simplified the process to integrate Azure AD with your Windows Server AD or another directory on your network using [Azure AD Connect](https://www.microsoft.com/en-us/download/details.aspx?id=47594).

### Custom PKI
SureDrop now supports custom public key infrastructure certificates. Users can configure their certificates during installation (or later as an upgrade). This feature enhances the security model by allowing enterprises to login to SureDrop using their own login certificates.

### Audit log
SureDrop now has the ability to send security and audit logs into different log sinks such as a rolling text file on the server, [syslog](https://en.wikipedia.org/wiki/Syslog) and [splunk](https://en.wikipedia.org/wiki/Splunk)! This allows enterprises to define their own lifetime rules of audit report maintenance. [SureDrop diagnostics](https://github.com/Senetas/SureDrop/wiki/SureDrop-Diagnostics) can be used to extract this information from the server. All logging information (error and audit, including user logon/logoff) is now available in three ways:
* Via the Diagnose option in create-suredrop, which will dump the last 30 days of logs to a file/folder.
* Via a configured Syslog server where the data may be kept indefinitely.
* Via a Splunk server, where the data may be kept indefinitely.


### Encrypt Answers
SureDrop on-prem installation script creates an `answers.bat` file which is used for upgrades and running health checks and diagnostics on the system. This file contains sensitive information such as passwords in plain-text and has therefore been encrypted. It can only be viewed by the user who installed SureDrop.

## Defects resolved

- **Sanitise folder names** - characters like `& #` etc. in folder names would break SureDrop. This bug has now been fixed by sanitising the folder name from such unsupported characters.
- **CI/CD Pipeline for Azure AD** - SureDrop's continuous integration platform has been enhanced to support Azure AD Sync docker container. These changes automate tests and facilitate continuous delivery of the product.
- **Activation token** - SureDrop activation token for on-prem installations has been moved from the installation script to the create company screen. This now allows the user to avoid inadvertent copy-paste errors in a powershell window. 
- **Duplicate files in GUI** - during internal testing it was observed that there was a refresh issue after selecting and deleting multiple files. Multiple copies of the remaining files were displayed in the UI until you click on "Refresh Documents". This has now been resolved.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). Database upgrades however is a more complicated process which most probably will need technical support from the SureDrop team. This release _**does need**_ a database upgrade from the previous version [2.5.4](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.5.4). The upgrade script can be downloaded from [here](https://s3-ap-southeast-2.amazonaws.com/suredrop-downloads/sql/update_core_2.5.0_to_2.6.0.sql). If you're using a `2.4.xx` version, then you must first upgrade it to `2.5.xx` and then to `2.6.0`. Please contact support to get all the database upgrade scripts based on your upgrade path.

## Downgrade

SureDrop is a continuously delivered system, it **does not support downgrades**. In case of any new or induced bugs we fix them and move forward in terms of versioning.
