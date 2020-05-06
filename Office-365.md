## Contents

- [Introduction](#introduction)
- [Business User](#business-user)
- [Single Sign On](#single-sign-on)
- [Deployment](#deployment)
- [Known Issues](#known-issues)

## Introduction

We have partnered with Microsoft to enable SureDrop to be integrated with the user's Office 365 account. Users can create and edit Word, Excel and Powerpoint files in O365 from SureDrop. Users can also collaborate in real time using either of these file types. Office for the web supports multiple users editing a document at the same time. Co-authoring in Office for the web includes real-time content updates between all users editing the document, as well as present information and real-time cursor tracking for each user.

![image](https://user-images.githubusercontent.com/44823602/69848680-d8ea0600-12ce-11ea-8061-34d07c57d2cf.png)

![image](https://user-images.githubusercontent.com/44823602/69849614-54e54d80-12d1-11ea-9b20-88e26a2ea733.png)

## Business User

When Office for the web is loaded for SureDrop users, it will check that the user is signed in with an Office 365 business account, for example a [Microsoft 365 Business Basic License](https://www.microsoft.com/en-au/microsoft-365/business/microsoft-365-business-basic?activetab=pivot%3aoverviewtab). If the user is not signed in, they’ll be prompted to sign in

![image](https://wopi.readthedocs.io/en/latest/_images/business_user_flow_start.png)

Once signed in, Office for the web will verify that the user has a valid Office 365 subscription. After this is verified, Office for the web will automatically redirect the user back to SureDrop and the user can edit documents. If the user has a valid Office 365 account but their subscription does not include Office for the web, the user will see a message that their subscription is insufficient.

![image](https://wopi.readthedocs.io/en/latest/_images/business_user_flow_unlicensed.png)

> **Please note that SureDrop users will need a valid Office 365 license to use this integration. SureDrop license does not include Office 365 licenses by default.**


## Single Sign On

Office 365 uses Azure Active Directory (Azure AD) to manage user identities behind the scenes. Your Office 365 subscription includes a free subscription to Azure AD so that you can integrate Office 365 with Azure AD if you want to sync passwords or set up single sign-on with your on-premises environment. You can also buy advanced features to better manage your accounts. 

If as a SureDrop administrator you have setup [Azure AD as your identity provider](https://github.com/Senetas/SureDrop/wiki/Identity-Providers#azure-ad-integration) then you can [associate your Office 365 license in your Azure AD portal](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/license-users-groups). 

![Azure AD Licenses](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/media/license-users-groups/license-details-blade.png)

## Deployment

This feature has been enabled for SureDrop's [SaaS](https://portal.sdrop.com/#/viewLogin) deployment instances at the moment. Enabling Office 365 integration for on-prem installations will require **at least 2-3 weeks** because Microsoft needs to whitelist the URLs from which users will connect to Office 365 servers.


## Known Issues

### [Business user flow](https://github.com/microsoft/Office-Online-Test-Tools-and-Documentation/issues/139) 

Office Online does not load properly after user sign-in when third-party cookies are disabled. As part of the business user flow, users will be asked to sign in using their Office 365 credentials. After sign-in, they will be re-directed to SureDrop. However, if third-party cookies are disabled, the Office Online application will fail to load because the authentication cookie needed to verify the user has signed in successfully with O365 is not sent along with the Office Online iframe request.

Users must either **allow third-party cookies or add `*.officeapps.live.com`** to their browsers cookie allow list.

Note that in some browsers, like Safari, third-party cookies are disabled by default.

In addition, browsers like Internet Explorer have a concept of 'zones' which can change how cookies are handled (among other things). Ensure all the sites in question are in the internet zone.

### [PowerPoint Online](https://github.com/microsoft/Office-Online-Test-Tools-and-Documentation/issues/143)

Download a Copy triggers browser pop-up blocker

In PowerPoint Online only, the Download a Copy action can trigger the browser's pop-up blocker. Microsoft is
> working on a fix for this issue.

### [Special characters in file name](https://github.com/microsoft/Office-Online-Test-Tools-and-Documentation/issues/158)
Office Online will fail to load files with characters in the name that are invalid in Windows

If a user's file name contains the following characters, the file will not open properly in Office Online:

`\` `/` `:` `*` `?` `"` `<` `>` `|`

While Microsoft is evaluating fixes for this problem, SureDrop should strip these characters from file names in order to open them in Office Online. 