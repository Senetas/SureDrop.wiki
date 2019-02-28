# March 2019 (version 2.4.1)

## Table of contents

- [Introduction](#introduction)
- [Version information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [Restarting](#restarting)
  - [KeySecure TLS](#keysecure-tls)
  - [Install Script Changes](#install-script-changes)
- [Defects resolved](#defects-resolved)
  - Incorrect SQL file name
  - CI build wait time
  - Docker login password
- [Upgrade](#upgrade)

## Introduction

Welcome to the March 2019 release of SureDrop version 2.4.1. There are a number of significant updates in this version that we hope you will like, some of the key highlights include:

- [Restarting](#restarting)
- [KeySecure TLS](#keysecure-tls)

You can watch the SureDrop [overview](https://www.youtube.com/watch?v=MQYQ9lCl608) and [walk-through](https://www.youtube.com/watch?v=hq71-FLh-eg) videos in case you're not familiar with the system. Other technical know-hows about the product can be found here in [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker containers  | `2.4.1-final`|
| User Interface     | `2.4.1-final`|
| API                | `2.4.0`      |
| Database           | `2.4.0`      |

## Deliverables

- **Docker containers** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Docker volumes** - which are installed automagically as part of the installation process. We now have a volume associated with each of our containers.

- **Release notes** - which is this document itself.

## Feature requests / enhancements implemented

### Restarting

SureDrop used to lose all information (including files and users in database) if the server in which it was hosted, was restarted. This was a deployment architecture issue which has been resolved using docker volumes. This however, adds an extra (last) step in uninstalling SureDrop which is described [here](https://github.com/Senetas/SureDrop/wiki/Uninstalling-SureDrop).

### KeySecure TLS

TLS support for KeySecure is via our Key Orchestrator product and from SureDrop directly. Generally the format is `[IP ADDRESS]:[PORT]:[TLS FLAG]` and our tests indicated that adding the `TLS` flag used to break the KeySecure integration. This has now been resolved and SureDrop fully supports TLS server authentication with KeySecure. Users should note that SureDrop doesn't support mutual TLS authentication with KeySecure.

### Install script changes

In this version we have simplified the installation process by updating the `create-suredrop.bat` script. As a result the last step of installation (SureDrop docker stack deployment) now takes about six minutes. Please download the latest install script before upgrading your instance.

## Defects resolved

- **Incorrect SQL file name** - 2.4.0 SQL file was incorrectly named `populate_suredrop_2.3.0.sql`. This has now been renamed correctly to `populate_suredrop_2.4.0.sql` and is available for download for database upgrades.
- **CI build wait time** - the continuous integration build process waiting time between stack deployment and running automated tests has been increased from 1 to 2 minutes. This is a direct result of resolving the [restart](#restarting) issue.
- **Docker login password** - Docker login during installation was using an insecure flag which resulted in `WARNING! Using --password via the CLI is insecure. Use --password-stdin.`. This has now been corrected by using the correct `--password-stdin` flag.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). Database upgrades however is a more complicated and tedious process which most probably will need technical support from the SureDrop team. This release *does not* need a database upgrade from the previous version 2.4.0.
