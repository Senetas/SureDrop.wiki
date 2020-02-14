# February 2020 (version 2.9.0)

## Table of Contents

- [Introduction](#introduction)
- [Version Information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [Versioning](#versioning)
  - [Collaboration](#collaboration)
  - [Maintenance Mode](#maintenance-mode)
  - [Secure Ad-hoc Sharing](#secure-ad-hoc-sharing)
  - [Notifications](#notifications)
  - [UX Updates](#ux-updates)
  - [Legacy Office Document Conversion](#legacy-office-document-conversion)
- Defects resolved
  - [User Preferences](#user-preferences)
  - [IE11](#ie11)
  - [Background operations](#background-operations)
  - [Modals](#modals)
- [Upgrading](#upgrading)

## Introduction

Welcome to the February 2020 release of SureDrop version 2.9.0. There are a whole bunch of updates in this version that we hope you will like, some of the key highlights include:

  - Document versioning
  - Document collaboration
  - Secure ad-hoc sharing, UX upadtes, etc.

You can watch the SureDrop [overview](https://youtu.be/i6vp6LtNVDc) video in case you're not familiar with the system. Other technical know-hows about the product can be found here in [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker images      | `2.9.0-final`|
| User Interface     | `2.9.0-final`|
| API                | `2.9.0`      |
| Database           | `2.9.0`      |

## Deliverables

- **Docker images** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Docker volumes** - which are installed automagically as part of the installation process. We now have a volume associated with each of our containers.

- **Release notes** - which is this document itself.

## Feature requests / enhancements implemented

### Versioning

Document versioning refers to the use and management of multiple versions of a document. This is more generally known as file versioning or file version management, for general file types. The idea behind document versioning is that SureDrop should be able to handle multiple versions of a single file and provide access to users. It is now possible to recover previous versions of a file and see the version history. This feature is accessible by clicking on the “Info” button on a document. 
![Document-versioning](https://user-images.githubusercontent.com/44823602/74502525-ec0d8900-4f41-11ea-8a23-62dd8ce283fa.gif)

### Collaboration

It is now possible to add comments to document versions and to add a description to a document. This allows multiple users to collaborate and understand the purpose of document updates. To access this feature use the same "Info" button on a document shown in document [versioning](#versioning). For real time collaborations however, consider using your Office 365 account in SureDrop.

### Maintenance Mode

There is now a maintenance mode which allows the system to alert users when maintenance is about to take place. Non admin users are warned and then logged out.
![Maintenance mode](https://user-images.githubusercontent.com/44823602/74502580-06476700-4f42-11ea-8987-1c196d4c41fb.png)

### Secure Ad-hoc Sharing

It is now possible to add a password to an ad-hoc share. Document notifications are now available on both download and upload. The sharing page now times out due to inactivity.
![Sharing with password](https://user-images.githubusercontent.com/44823602/74502582-07789400-4f42-11ea-984f-109c8112d1c7.png)

### Notifications

Document notifications are now clearer and now highlight the relevant files. The username is also pre-populated for your convenience when you click on the link in the notification email.
![Notify users](https://user-images.githubusercontent.com/44823602/74502581-06dffd80-4f42-11ea-9e1c-d4788c9c9d71.png)

### UX updates

The user interface has been updated (standardised) to make it more intuitive for selecting and downloading files.
![GUI updates](https://user-images.githubusercontent.com/44823602/74502575-03e50d00-4f42-11ea-8218-074aa753480b.png)


