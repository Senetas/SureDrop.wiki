## Version 2.7.1 - 21st June 2019

### Defect resolved

- **Download file**: Files uploaded using previous versions of SureDrop (any version before 2.7.0) could not be downloaded after upgrading to 2.7.0. This was due to hashing the group names using SHA256 hash. It was resolved by falling back to the legacy group names without the hash in case the file could not be found in the new location.

<hr>

## Version 2.7.2 - 21st June 2019

### Defect resolved

- **Browser caching**: It was noticed that most Chromium browsers were aggressively caching SureDrop's HTML, CSS and JavaScript code. Due to this aggressive caching the system didn't work well after an upgrade, especially if the upgrade had any changes to those UI components.

<hr>

## Version 2.7.3 - 26th June 2019

### Defects resolved

- **Large file uploads** - Files larger than 10 GB are now broken into 100 MB chunks instead of the previous 10 MB chunks. This is done to reduce the performance overhead on the client browsers and make it more usable.
- **Upload progress bar** - We discovered that during an upload if the user clicked on some other group or tried to use some other module of SureDrop, then he would lose the ability to get back to the progress bar. There was no way to view the progress of say a large file upload after moving away from the current group. This has now been resolved and the progress bar is always visible to the current user until the session is valid and the upload queue is not empty.
- **Apostrophe in group description** - We resolved a minor issue with apostrophe character `'` in the group description. Earlier while creating a group this would get converted to an underscore `_` but could be changed to an apostrophe using `Edit Group` functionality. Now, group descriptions can contain apostrophe characters.

<hr>

## Version 2.7.4 - 27th June 2019

### Defects resolved

- **Health check** - now prints the running container names only, not the process status of the entire docker stack.

- **Init screen** - used to popup on SaaS installations after upgrading backend version.

<hr>

## Version 2.7.5 - 28th June 2019

### Defects resolved

- **Logging** - sensitive information such as connection strings and passwords have been redacted from server logs.

- **Tour** - used to popup every time the user logged in and there was no groups. Now it remembers the user selection and pops up only once at the first login.

- **Resizing browser** - Sometimes the window did not draw correctly the first time it was loaded, a refresh was required to properly draw the screen.

<hr>

## Version 2.7.6 - 3rd July 2019

### Defect resolved

- **Certificate errors** - sending automated emails from SureDrop was failing due to certificate validation errors from custom SMTP servers. SureDrop now trusts all x509 certificates while sending automated emails.

<hr>

## Version 2.7.7 - 9th July 2019

### Defects resolved

- **Azure federated login** - was not working because SureDrop couldn't figure out the rest API endpoint after the redirect from Microsoft. This was a timing issue which was resolved by adding the rest endpoint as a state information in the federated login request. This state information is passed back in the response and therefore SureDrop doesn't need any further lookup for it.

- **Azure/LDAP sync** - SureDrop adds users while synchronising Azure AD or local LDAP directories. If the user existed in the system it was deleting their passwords while doing so. This lead to a timing bug when the administrator enabled 2FA for the entire company, the LDAP users couldn't login any more if the background synchronisation happened before they attempted their first login with 2FA enabled. The issue has been corrected by not deleting the user password when adding them as part of synchronisation. This is a right fix because the login credentials for these imported users are managed in Azure AD or LDAP directory, not in SureDrop.

- **Validate button in welcome page** - The validate button in the welcome page for enabling 2FA was not working. This is supposed to validate the 2FA code and redirect the user to the login page if successful or show a meaningful error message to the user. This has now been fixed as per this expectation.

<hr>

## Version 2.7.8 - 12th July 2019

### Defects resolved

- **Init screen** - The init screen now refreshes correctly after the init button is pressed.

- **Update init screen** - It is now possible to update the defaults in the init screen from the admin page

<hr>

## Version 2.7.9 - 17th July 2019

### Feature implemented

- **ICAP Server** - SureDrop now supports installing and configuring an open source [ICAP](https://github.com/Senetas/SureDrop/wiki/Installing-and-Customising-an-Open-Source-ICAP-Server) server.

<hr>

## Version 2.7.10 - 25th July 2019

### Defect resolved

- **Default sorting of file table** - Between versions 1.2.18 and 2.7.9 we had lost the ability to sort the table containing files and folders correctly. This defect has now been fixed and now all folders are listed before files and they're all sorted alphabetically by default.

<hr>

## Version 2.7.11 - 26th July 2019

### Defect resolved

- **Browser Caching** - In some cased the browser cache would not allow the new version of SureDrop to be loaded in the browser. By default the Index.html page has now been set to _no-store_ via the http header which should prevent this from happening in the future.

```
		location = /index.html {
			internal;
			add_header Cache-Control 'no-store';
		}

```

<hr>

## Version 2.7.12 - 1st August 2019

### Defects resolved

- Resolved issue where sub-directories were incorrectly created one directory up when creating a new directory.
- Resolved issue where the group list on the left did not refresh correctly

<hr>

## Version 2.7.13 - 16th August 2019

### Defects resolved

- Resolved XSS scripting vulnerability.
- Resolved issue where forward and back slashes were interpreted incorrectly
- Resolved issue where some documents were shown twice in the document list
- Resolved issue where the group icons were not visible if disabled.
- Resolved issue where add/remove users was displayed incorrectly for external windows groups

<hr>

## Version 2.7.14 - 22nd August 2019

### Defects resolved

- Resolved multiple email alerts sent from sharing a folder or file
- Email alerts are now only sent when a file a shared file is downloaded, and the filename is now highlighted.
- Fixed an issue where some files did not display correctly when shared.
- Fixed an issue where email file notifications showed the group GUID instead of the group name

<hr>

## Version 2.7.15 - 26nd August 2019

### Defects resolved

- Resolved issue where certificates were not installed correctly

<hr>

## Version 2.7.16 - 29th August 2019

### Defects resolved

- Resolved issue where DNS hosts were not resolving correctly
- Added option to reboot docker stack to create-suredrop
- Added separate option to install a root ca to create-suredrop

<hr>

## Version 2.7.17 - 6th September 2019

### Defects resolved

- **Delete folder keeps folder structure** – create a new folder with the same name as a deleted folder and it used to show up all old subdirectories and files of the older one. Creating a new folder with the same name as a deleted or purged folder has now been restricted. Please ask your system administrator to recover the older folder.
- **XSS filter removed ALL `&`** - we made it impossible to add a `&lt;` (good) but also broke `R&D` (unfortunate). Thus we have added the ability to use `&` in the secure group name and folder names. We still however don't allow `&` character in the company name and file name.
- **Multiline group description** - it was impossible to add multiline descriptions for groups as pressing the `Enter` key used to close the modal window. We've corrected this and now the user can enter multiline descriptions using `Enter`. That means to close the modal window the user either needs to click on the submit buttons or press the `Esc` key.
- **Downloading deleted files from shares** - SureDrop now doesn't allow downloading files which are not available (deleted / purged / processing / unavailable) from file share links. Deleted files can still be downloaded from within SureDrop if the user has appropriate permissions.
- **Icons missing** - Few dropdown menu icons were missing from the `Bulk Actions` button in `Group Membership` section.
- **Grammar in shared page** - The page for accessing shared files had a grammatical error. It used to say `the page will expire ...` for expired pages. This has been resolved and the new heading reads `This page expired ...`
- **Failed to download shared files** - If file(s) were shared without the `Receive notifications` option selected, users couldn't download those files from the shared link. Clicking the file(s) would result in a JSON response `{"error":"Object reference not set to an instance of an object."}`. It was a coding error and has now been resolved.
- **SureDrop Tour** - The `Show Tour` user preference is now a singleton object. It cancels (/removes) and existing tours before popping up the tour start confirmation dialog.

<hr>

## Version 2.7.19 - 11th September 2019

### Defects resolved

- **Typing error** - Notification email said `The following file has been download`. This has now been changed to `The following file has been downloaded`.

- **Notification email** - Notification email recipient was incorrect. When a SureDrop user A shared a file with an external user B with the notification option turned on, then on downloading the shared file SureDrop was sending notification email to user B instead of A. This was a coding error which has been resolved.
<hr>

## Version 2.7.20 - 3rd October 2019

### Defects resolved

- **Audit notifications missing** - Some audit notifications were not being logged from shared files.
