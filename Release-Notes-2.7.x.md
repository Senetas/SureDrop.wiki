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

## Version 2.7.8 - 12th July 2019

### Defects resolved

- **Init screen** - The init screen now refreshes correctly after the init button is pressed.

- **Browser Caching** - In some cased the browser cache would not allow the new version of SureDrop to be loaded in the browser. By default the Index.html page has now been set to _no-store_ via the http header which should prevent this from happening in the future.

```
		location = /index.html {
			internal;
			add_header Cache-Control 'no-store';
		}

```

- **Update init screen** - It is now possible to update the defaults in the init screen from the admin page