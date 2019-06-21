# June 2019 (version 2.7.0)

## Table of contents

- [Introduction](#introduction)
- [Version information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [GUI revamp](#gui-revamp)
  - [Groups](#groups)
  - [Admin page](#admin-page)
  - [Upgrades](#upgrades)
  - [Air gapped SureDrop](#air-gapped-suredrop)
  - [Windows 2019](#windows-2019)
- [Defects resolved](#defects-resolved)
  - `%` in file name
  - SMTP errors
  - Visual indicators for group policy
  - `administrators` group removed
  - Azure AD 
- [Upgrade](#upgrade)
- [Downgrade](#downgrade)

## Introduction

Welcome to the June 2019 release of SureDrop version 2.7.0. There are a few significant updates in this version that we hope you will like, some of the key highlights include:

  - [GUI revamp](#gui-revamp)
  - [Groups](#groups)
  - [Admin page](#admin-page)
  - [Upgrades](#upgrades)
  - [Air gapped SureDrop](#air-gapped-suredrop)
  - [Windows 2019](#windows-2019)

You can watch the SureDrop [overview](https://www.youtube.com/watch?v=MQYQ9lCl608) and [walk-through](https://www.youtube.com/watch?v=hq71-FLh-eg) videos in case you're not familiar with the system. Other technical know-hows about the product can be found here in [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker containers  | `2.7.0-final`|
| User Interface     | `2.7.0-final`|
| API                | `2.7.0`      |
| Database           | `2.7.0`      |

## Deliverables

- **Docker containers** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Docker volumes** - which are installed automagically as part of the installation process. We now have a volume associated with each of our containers.

- **Release notes** - which is this document itself.

## Feature requests / enhancements implemented

### GUI revamp

We have completely redesigned and streamlined our GUI to make it snazzier, user friendly and easy to use. The introduction of a collapsible sidebar for the groups and admin functions provide more real estate for smaller screens. The user management page has been decoupled from the groups and moved to where it always belonged; in the admin page. Company settings have moved to the admin page too. User management for groups is done by clicking the button with a plus sign. There's a lot more intuitive simplifications to delight the user.

### Groups
SureDrop now has the ability to rename groups and have multiple groups with the same name. Group policy edits are now more streamlined in the GUI. We've also added visual indicators for whether a group is read only or has sharing disabled. The default `administrators` group in older versions has now been removed due to security reasons. The group names have been obfuscated by using a SHA256 hash. This not only hides the group name in the storage location but also gives us the ability to have some special characters like a space in the group name. Groups imported from Azure AD or other windows directory services have a colon `:` character in their unique identifier.

### Admin page
SureDrop now has an admin page for customising company settings and managing users. This page can be opened only by a SureDrop administrator. 

### Upgrades
SureDrop now creates the client database on the fly during initialising the company. Database upgrades for on-prem installations are no longer complicated (as the previous release notes stated). The system administrator needs to login to the system after a backend upgrade, and open the company settings dialog from within the general settings menu in the admin page. This window gives the administrator the ability to upgrade his database with a single click!!


### Air gapped SureDrop
SureDrop can now operate in an air gapped on-prem network without internet connectivity. We've enhanced the GUI and backend by removing any dependency on external resources at runtime. However, it still needs internet connectivity to install the system. There are a couple of minor caveats to this deployment model
- The brand logo will need to be locally sourced from inside the air gapped network.
- The `xip.suredrop.com.au` X.509 certificate will no longer work or be valid. So the user either needs to setup custom private key infrastructure or use the IP address of the server in the browser.

### Windows 2019
SureDrop can now be installed on-prem on a Windows 2019 server! The install instructions can be found [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual-Windows-2019).
> Note: Prior versions only support windows 2016 for on-prem deployments.


## Defects resolved

- **`%` in file name** - This was an edge case wherein you could upload files with a `%` character in the file name but trying to download such files caused a `400 Bad Request` in nginx reverse proxy and the system to logout.
- **SMTP errors** - We've added some extra logging around SMTP failures which now enable us to further narrow down the failure(s) as user or system errors.
- **Visual indicators for group policy** - We've added visual indicators for whether a group is read only or has sharing disabled on the top right hand corner of the screen. 
- **`administrators` group removed** - Previous versions had a default administrators group created when the system was initialised. Problem was that group was encrypted using a default key in the database. We've now removed that group and allowed the user to create their own groups using their own encryption keys.
- **Azure AD** - Importing users from Azure AD failed if the unique ID exceeded 100 characters. This limit has now been increased to 200 characters. The unique ID is longer than usual because it is made out of the Azure application's tenant ID and the user's full name, ID and phone number.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). 

## Downgrade

SureDrop is a continuously delivered system, it **does not support downgrades**. In case of any new or induced bugs we fix them and move forward in terms of versioning.
