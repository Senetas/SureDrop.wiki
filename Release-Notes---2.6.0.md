# May 2019 (version 2.6.0)

## Table of contents

- [Introduction](#introduction)
- [Version information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [Azure AD](#azure-ad)
  - [LDAP DC](#ldap-dc)
  - [Custom PKI](#custom-pki)
  - [Audit log](#audit-log)
- [Defects resolved](#defects-resolved)
  - Sanitise folder name
  - CI/CD Pipeline for Azure AD
  - Activation token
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
While Azure AD is the preferred platform, SureDrop can also be integrated with any domain controller's active directory using LDAP. This however saves plain text credentials to the DC which is an indication that users should not rely on their legacy active directories. Microsoft has simplified the process to integrate your Azure AD with your Windows Server AD or another directory on your network using [Azure AD Connect](https://www.microsoft.com/en-us/download/details.aspx?id=47594).

### Custom PKI

SureDrop now supports 



## Defects resolved

- **User authorisation** - SureDrop used to lose user authorisation information (including login credentials and activation tokens) if [KeyServer integration](https://github.com/Senetas/SureDrop/wiki/Configuring-KeySecure-as-a-Key-Server-in-SureDrop) was enabled and a new user was added to the system. That means the `activate` button failed to operate correctly on activation emails in this scenario. This has been resolved and is no longer a problem.
- **UX changes** - The initialise company page can take a little time to load depending on the underlying infrastructure. To make this explicit we've added a spinner to the init company page informing the user to wait until the backend is ready. Another usability issue was in the create login page. The user had to explicitly click on the username field and then tab off to get the create password fields. This issue has been resolved and the page comes up with the username pre-populated and with focus on the create password fields.
- **Refresh issue in groups** - This was a refresh bug in the UI for any forensic user only. When a forensic user logged in, the left panel only displayed the groups which it was a member of. Clicking on the refresh button would list the groups correctly. This bug has been solved by getting user information before getting group information from the backend.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). Database upgrades however is a more complicated and tedious process which most probably will need technical support from the SureDrop team. This release _**does need**_ a database upgrade from the previous version [2.5.4](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.5.4).

## Downgrade

SureDrop is a continuously delivered system, it **does not support downgrades**. In case of any new or induced bugs we fix them and move forward in terms of versioning.
