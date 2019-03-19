# March 2019 (version 2.5.3)

## Table of contents

- [Introduction](#introduction)
- [Version information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [URL length](#url-length)
  - [Logging](#logging)
  - [Diagnostics](#diagnostics)
- [Defects resolved](#defects-resolved)
  - User authorisation
  - UX changes
  - Refresh issue in groups
- [Upgrade](#upgrade)
- [Downgrade](#downgrade)

## Introduction

Welcome to the March 2019 release of SureDrop version 2.5.3. There are a few significant updates in this version that we hope you will like, some of the key highlights include:

- [URL length](#url-length)
- [Logging](#logging)
- [Diagnostics](#diagnostics)

You can watch the SureDrop [overview](https://www.youtube.com/watch?v=MQYQ9lCl608) and [walk-through](https://www.youtube.com/watch?v=hq71-FLh-eg) videos in case you're not familiar with the system. Other technical know-hows about the product can be found here in [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker containers  | `2.5.3-final`|
| User Interface     | `2.5.3-final`|
| API                | `2.5.0`      |
| Database           | `2.5.0`      |

## Deliverables

- **Docker containers** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Docker volumes** - which are installed automagically as part of the installation process. We now have a volume associated with each of our containers.

- **Release notes** - which is this document itself.

## Feature requests / enhancements implemented

### URL Length

SureDrop used to support a total path and filename of 225 characters. This restriction was mainly because of supporting [dual byte character set](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.4.0#dbcs) in SureDrop. This release removes that restriction. Albeit the file name itself can be up to 450 characters in length, the file URL length is now set to unlimited! That means directories can now be of any depth and directory names can now be of any length. This change not only enhances the usability of the system but also provides the ability to arrange your files in any way you like.

### Logging

SureDrop now supports advanced file based logging which roll either every day or until it reaches the unlikely size of 1 GB, up to the last 31 days. The log files help in diagnostics and fault detection. We've added a new [Rest API](https://github.com/Senetas/SureDrop/wiki/SureDrop-REST-API-Kick-Start-Guide) called `/log` to set the minimum log level in case the clients are interested to change it. The default is set to `Warning`, so it logs:
- **Warning** - when the service is degraded or endangered,
- **Error** - when a functionality is unavailable, invariants are broken or data is lost; and
- **Fatal** - if you have a mobile device, it goes off when one of these occur.

The other logging levels include:
- **Information** - which is the lifeblood of operational intelligence - things happen,
- **Debug** - internal system events that aren't necessarily observable from the outside, and
- **Verbose** - anything and everything you might want to know about a running block of code.

### Diagnostics

[SureDrop diagnostics](https://github.com/Senetas/SureDrop/wiki/SureDrop-Diagnostics) have now been altered to collect the log files from the required containers. It creates a `log` directory and copies all the required files into it.

## Defects resolved

- **User authorisation** - SureDrop used to lose user authorisation information (including login credentials and activation tokens) if [KeyServer integration](https://github.com/Senetas/SureDrop/wiki/Configuring-KeySecure-as-a-Key-Server-in-SureDrop) was enabled and a new user was added to the system. That means the `activate` button failed to operate correctly on activation emails in this scenario. This has been resolved and is no longer a problem.
- **UX changes** - The initialise company page can take a little time to load depending on the underlying infrastructure. To make this explicit we've added a spinner to the init company page informing the user to wait until the backend is ready. Another usability issue was in the create login page. The user had to explicitly click on the username field and then tab off to get the create password fields. This issue has been resolved and the page comes up with the username pre-populated and with focus on the create password fields.
- **Refresh issue in groups** - This was a refresh bug in the UI for any forensic user only. When a forensic user logged in, the left panel only displayed the groups which it was a member of. Clicking on the refresh button would list the groups correctly. This bug has been solved by getting user information before getting group information from the backend.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). Database upgrades however is a more complicated and tedious process which most probably will need technical support from the SureDrop team. This release _**does need**_ a database upgrade from the previous version [2.4.1](https://github.com/Senetas/SureDrop/wiki/Release-Notes---2.4.1).

## Downgrade

SureDrop is a continuously delivered system, it **does not support downgrades**. In case of any new or induced bugs we fix them and move forward in terms of versioning.
