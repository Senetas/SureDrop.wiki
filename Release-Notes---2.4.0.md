# February 2019 (version 2.4.0)

## Table of contents

- [Introduction](#introduction)
- [Version information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [Double-byte character set](#dbcs)
  - [Two factor authentication](#two-factor-authentication)
  - [User management](#user-management)
  - [Show or hide password](#show-or-hide-password)
  - [File sanitization](#file-sanitization)
  - [Diagnostics](#diagnostics)
  - [Health check](#health-check)
  - [CI / CD](#ci/cd)
  - [Installation script](#installation-script)
- [Defects resolved](#defects-resolved)
  - File share
  - Node JS version
  - User role discrepancy
  - Group security dialog
  - Company API
  - Email validation
  - Make phone number optional
  - API error response
- Known issues
  - [Restarting](#restarting)
  - [KeySecure TLS](#keysecure-tls)
- [Upgrade](#upgrade)
- [Downgrade](#downgrade)

## Introduction

Welcome to the February 2019 release of SureDrop version 2.4.0. There are a number of significant updates in this version that we hope you will like, some of the key highlights include:

- [double-byte character set](#dbcs)
- [two factor authentication](#two-factor-authentication)
- [file sanitization](file-sanitization)

> If you would like to read these release notes online, go to [SureDrop Wiki](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.4.0) on GitHub.

You can watch the SureDrop [overview](https://www.youtube.com/watch?v=MQYQ9lCl608) and [walk-through](https://www.youtube.com/watch?v=hq71-FLh-eg) videos in case you're not familiar with the system. Other technical know-hows about the product can be found on [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker containers  | `2.4.0-final`|
| User Interface     | `2.4.0-final`|
| API                | `2.4.0`      |
| Database           | `2.4.0`      |

## Deliverables

- **Docker containers** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Release notes** - which is this document itself which can also be found online at [SureDrop Wiki](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.4.0) on GitHub.

## Feature requests / enhancements implemented

### DBCS

This version of SureDrop supports double-byte character sets. From [Wikipedia](https://en.wikipedia.org/wiki/DBCS):
> DBCS is a character encoding in which either all characters (including control characters) are encoded in two bytes, or merely every graphic character not representable by an accompanying single-byte character set (SBCS) is encoded in two bytes. It supports national languages that contain a large number of unique characters or symbols (the maximum number of characters that can be represented with one byte is 256 characters, while two bytes can represent up to 65,536 characters). Examples of such languages include Japanese and Chinese.

### Two factor authentication

This version of SureDrop supports [2FA](https://en.wikipedia.org/wiki/Multi-factor_authentication) via [Google Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator). Individual users can enable two factor authentication from the user drop-down menu or administrators can enable 2FA for the entire company from `Company Settings -> General Settings`. Administrators will need to enable 2FA on their own account before they can enable 2FA for the entire company. Once  2FA is enabled for the entire organization, all existing activated users without 2FA will be sent an invitation email to re-create their login by first enabling 2FA and then creating their password.

### User management

In this version we have simplified the user creation process and user roles GUI. Now the administrator can choose to send invitation email while creating the user. The administrator can also choose the appropriate role while creating the user (Restricted by default). User roles have also been revamped. It is now a drop-down list as opposed to the multiple buttons in its predecessor.

### Show or hide password

In accordance to UX standards, SureDrop now has the ability to display the typed password in plain text when the user clicks on the eye icon preceding the input box. This ability has been added to all password related dialogs such as the main login page, setting up two factor authentication, changing the password, etc.

### File sanitization

SureDrop now has the ability to sanitize files by [Votiro](https://www.votiro.com). Please check [this requirement spec](https://github.com/Senetas/SureDrop/wiki/SureDrop-Votiro-Integration) for details.

### Diagnostics

The SureDrop installation script [`create-suredrop.bat`] now has the ability to run a diagnostics check and create some files to be shared with the support team. Please check [this requirement spec](https://github.com/Senetas/SureDrop/wiki/SureDrop-Diagnostics) for details.

### Health check

The SureDrop installaton script [`create-suredrop.bat`] now also has the ability to run a health check and display the system state. Please check [this requirement spec](https://github.com/Senetas/SureDrop/wiki/SureDrop-Health-Check) for details.

### CI/CD

SureDrop has a matured continuous integration platform and is continuously deployed via [Jenkins](https://jenkins.suredrop.com.au/). It currently has 174 end-to-end automated [Postman](https://www.getpostman.com/) API tests running in approximately 22 seconds. The Rest API kick start guide can be found [here](https://github.com/Senetas/SureDrop/wiki/SureDrop-REST-API-Kick-Start-Guide).

### Installation script

Other than the [health check](#health-check) and [diagnostics](#diagnostics) mentioned above, SureDrop installation script `create-suredrop.bat` has been enhanced to:

- validate SQL Server password complexity
- validate primary and secondary SMB share credentials
- ability to reuse credentials across primary and secondary SMB shares.

## Defects resolved

- **File share** - file sharing window now validates if no file is selected and doesn't send any emails if the allow upload option is not selected.
- **Node JS version** - the app broke with Node JS version 10.x due to incompatibility issues with angularJS frontend.
- **User role discrepancy** - The role shown in the user drop-down menu wasn't consistent with the one shown in the user management panel.
- **Group security dialog** - the modal dialog wasn't dismissed by pressing the Escape key.
- **Company API** - was returning confusing and incorrect error message when called with invalid `null` parameter.
- **Email validation** - the user management panel didn't validate emails while creating users.
- **Make phone number optional** - Users couldn't be created without entering a phone number (valid or otherwise).
- **API error response** - Most APIs returned `Cannot perform runtime binding on a null reference` when called without body parameter. This has now been corrected.

## Known Issues

### Restarting

SureDrop lost all information (including files and users in database) if the server in which it was hosted, is restarted. This is a deployment architecture issue which is being addressed and **will** be resolved in the next release.

### KeySecure TLS

TLS support for KeySecure is via our Key Orchestrator product and from SureDrop directly. Generally the format is `[IP ADDRESS]:[PORT]:[TLS FLAG]` and our tests indicate that adding the `TLS` flag currently breaks the KeySecure integration.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). Database upgrades however is a more complicated and tedious process which most probably will need technical support from the SureDrop team. This release needs a database upgrade from previous versions.

## Downgrade

SureDrop is a continuously delivered system, it **does not support downgrades**. In case of any new or induced bugs we fix them and move forward in terms of versioning.
