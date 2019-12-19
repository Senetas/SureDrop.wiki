# November 2019 (version 2.8.0)

## Table of Contents

- [Introduction](#introduction)
- [Version Information](#version-information)
- [Deliverables](#deliverables)
- Feature requests / enhancements implemented
  - [Dashboard](#dashboard)
    - [Shares](#shares)
    - [Storage](#storage)
    - [Document activity](#document-activity)
    - [Audit Information](#audit-information)
  - [Office 365 Integration](#office-365-integration)
  - [Downloading as Zip](#downloading-as-zip)
  - [File Actions](#file-actions)
  - [File search](#file-search)
  - [DRM](#digital-rights-management)
  - [ICAP](#ICAP)
- [Upgrading](#upgrading)

## Introduction

Welcome to the November 2019 release of SureDrop version 2.8.0. There are a few significant updates in this version that we hope you will like, some of the key highlights include:

  - Dashboard
  - Office 365 Integration
  - File actions, file search, etc.

You can watch the SureDrop [overview](https://www.youtube.com/watch?v=MQYQ9lCl608) and [walk-through](https://www.youtube.com/watch?v=hq71-FLh-eg) videos in case you're not familiar with the system. Other technical know-hows about the product can be found here in [GitHub](https://github.com/senetas/suredrop).

## Version Information

|   Component        |   Version    |
|:------------------:|:------------:|
| Docker images      | `2.8.0-final`|
| User Interface     | `2.8.0-final`|
| API                | `2.8.0`      |
| Database           | `2.8.0`      |

## Deliverables

- **Docker images** - which can either be downloaded from [Docker Hub](https://hub.docker.com/) with the credentials provided during installation; or through the `create-suredrop.bat` installation and upgrade script.

- **Docker volumes** - which are installed automagically as part of the installation process. We now have a volume associated with each of our containers.

- **Release notes** - which is this document itself.

## Feature requests / enhancements implemented

### Dashboard

![Dashboard](https://user-images.githubusercontent.com/457335/63982845-7c2c5300-cb07-11e9-9fca-5610f8fd1d1f.png)

SureDrop now has a user Dashboard to view personal or system wide statistics (depending on the user role) in a glance. As shown in the picture above, the dashboard shows login history, storage graph, license details, group memberships etc. It also has the ability to search for document notifications, file shares and audit logs. Some of the key features are -

#### Shares
![image](https://user-images.githubusercontent.com/44823602/69846105-18acef80-12c7-11ea-92d8-69e7b149c064.png)
Users can now **view and cancel** shared file(s) links. They can not only search shares based on date and time, but also filter the rows displayed based on text from any column. To cancel shares they need to click on the red cross at the end of each row in the table. Mouse hover on the folder column shows the file(s) shared in the tooltip text. Clicking on the file will take the users to the file location. 

#### Storage
As shown in the dashboard snapshot above, storage information can be seen either weekly, monthly or yearly in the graph. A consolidated storage usage information card is also present in the dashboard, along with group memberships, documents uploaded and number of groups owned.

#### Document activity
![image](https://user-images.githubusercontent.com/457335/63983870-01196b80-cb0c-11e9-8e77-a47a98d555b1.png)
All document notifications can be viewed in the dashboard as shown above. Users can search and filter notifications in the same dialog. Clicking on a document name takes you to the location, selects and highlights the file and sorts the file table based on the selection.

#### Audit information
![image](https://user-images.githubusercontent.com/457335/63983820-cd3e4600-cb0b-11e9-9d92-6f7b19cca8ab.png)
Personal or system-wide (depending on logged-in user's role) audit logs can be viewed from the dialog shown above. Similar to all other dialogs in the dashboard, users can search and filter audit logs too.

### Office 365 Integration
![image](https://user-images.githubusercontent.com/44823602/69848680-d8ea0600-12ce-11ea-8061-34d07c57d2cf.png)
We've partnered with Microsoft to enable SureDrop to be integrated with the user's Office 365 account. Users can create and edit Word, Excel and Powerpoint files in O365 from SureDrop. Users can also collaborate in real time using either of these file types. Office for the web supports multiple users editing a document at the same time. Co-authoring in Office for the web includes real-time content updates between all users editing the document, as well as present information and real-time cursor tracking for each user.

![image](https://user-images.githubusercontent.com/44823602/69849614-54e54d80-12d1-11ea-9b20-88e26a2ea733.png)

When Office for the web is loaded for SureDrop users, it will check that the user is signed in with an Office 365 business account. If the user is not signed in, they’ll be prompted to sign in
![image](https://wopi.readthedocs.io/en/latest/_images/business_user_flow_start.png)

Once signed in, Office for the web will verify that the user has a valid Office 365 subscription. After this is verified, Office for the web will automatically redirect the user back to SureDrop and the user can edit documents. If the user has a valid Office 365 account but their subscription does not include Office for the web, the user will see a message that their subscription is insufficient.
![image](https://wopi.readthedocs.io/en/latest/_images/business_user_flow_unlicensed.png)

> Please note that SureDrop users will need a valid Office 365 license to use this integration. SureDrop license **does not include** Office 365 licenses by default. This feature has been enabled for SureDrop's SaaS deployment instance at the moment. Enabling Office 365 integration for on-prem installations will require at least 2-3 weeks since Microsoft needs to whitelist the URLs from which users will connect to Office 365 servers.

### Downloading as Zip
![image](https://user-images.githubusercontent.com/457335/63983130-ba764200-cb08-11e9-8019-8bfb5db9e74f.png)
![image](https://user-images.githubusercontent.com/457335/63983192-f7dacf80-cb08-11e9-8678-4b56f95c0b30.png)

As shown above, SureDrop files and folders now have the ability to be downloaded as a Zip file. Since the archive can take a long time to be created (depending on the file size, etc.) the users are notified asynchronously via email when the zip is ready to be downloaded. Users can choose to password protect or use strong encryption for the zip files too.

![image](https://user-images.githubusercontent.com/457335/63983451-1f7e6780-cb0a-11e9-829b-28b63b168758.png)

### File Actions
We've revamped the GUI a little to make it more intuitive and user-friendly.
![image](https://user-images.githubusercontent.com/457335/63983015-32903800-cb08-11e9-9feb-c0eaf7b28a73.png)
![image](https://user-images.githubusercontent.com/457335/63983061-6cf9d500-cb08-11e9-908d-e2032b275a8a.png)
There's a separate select all and deselect all menu as shown above and the file action commands have been moved to a dropdown menu beside it. This GUI is changing quite rapidly according to UX design guidelines and principles. The next major version release will change the file selection mechanism and other parts of this view.

### File Search
SureDrop now has file search-ability!

![image](https://user-images.githubusercontent.com/457335/63983310-7d5e7f80-cb09-11e9-97dd-c31765389d2b.png)
![image](https://user-images.githubusercontent.com/457335/63983343-a3841f80-cb09-11e9-9f5f-483e98ef406b.png)

Based on the keyword entered in the search box, the system lists **all** files the user has access to. The tooltips show the complete file path. This is especially useful because now SureDrop supports multiple groups with the same name. But simplification is never enough, we've also added the ability to select the file when the user clicks on a row in the search result. The file is not only selected and highlighted, but also sorted based on selection as shown below.

![image](https://user-images.githubusercontent.com/457335/63983361-b4cd2c00-cb09-11e9-980c-408a07338acb.png)

### Digital Rights Management
![image](https://user-images.githubusercontent.com/457335/63983701-1f329c00-cb0b-11e9-8c33-b9020da32ea1.png)
We have implemented license activation as the first step towards its DRM capabilities. Users now need to install a valid license key for using SureDrop. The dashboard not only displays license information but also allows the administrators to edit license information for renewing licenses.

### ICAP
SureDrop secure groups now supports ICAP integration from the GUI as shown below.

![image](https://user-images.githubusercontent.com/457335/63983543-826ffe80-cb0a-11e9-8db1-7ecbe8f66e11.png)
![image](https://user-images.githubusercontent.com/44823602/69851850-d68baa00-12d6-11ea-9b11-6b2be61a8620.png)

> For the pedantic readers, Internet Content Adaptation Protocol (ICAP) is a lightweight HTTP-like protocol specified in [RFC 3507](https://tools.ietf.org/html/rfc3507) which is used to extend transparent proxy servers, thereby freeing up resources and standardizing the way in which new features are implemented. ICAP is generally used to implement virus scanning and content filters in transparent HTTP proxy caches. Content adaptation refers to performing the particular value added service (content manipulation) for the associated client request/response.
ICAP concentrates on leveraging edge-based devices (caching proxies) to help deliver value-added services. At the core of this process is a cache that will proxy all client transactions and will process them through web servers. These ICAP servers are focused on a specific function, for example, ad insertion, virus scanning, multi-AV scanning, content translation, language translation, or content filtering. Off-loading value-added services from web servers to ICAP servers allows those same web servers to be scaled according to raw HTTP throughput versus having to handle these extra tasks.

## Upgrade

SureDrop upgrade process is seamless and easy via the `create-suredrop.bat` script as described [here](https://github.com/Senetas/SureDrop/wiki/Installation-manual---Windows-2016#upgrading-or-diagnosing-a-suredrop-instance). 
