## [Business user flow](https://github.com/microsoft/Office-Online-Test-Tools-and-Documentation/issues/139) 

Office Online does not load properly after user sign-in when third-party cookies are disabled. As part of the business user flow, users will be asked to sign in using their Office 365 credentials. After sign-in, they will be re-directed to SureDrop. However, if third-party cookies are disabled, the Office Online application will fail to load because the authentication cookie needed to verify the user has signed in successfully with O365 is not sent along with the Office Online iframe request.

Users must either **allow third-party cookies or add `*.officeapps.live.com`** to their browsers cookie allow list.

Note that in some browsers, like Safari, third-party cookies are disabled by default.

In addition, browsers like Internet Explorer have a concept of 'zones' which can change how cookies are handled (among other things). Ensure all the sites in question are in the internet zone.

## [PowerPoint Online](https://github.com/microsoft/Office-Online-Test-Tools-and-Documentation/issues/143)

Download a Copy triggers browser pop-up blocker

In PowerPoint Online only, the Download a Copy action can trigger the browser's pop-up blocker. Microsoft is
> working on a fix for this issue.

## [Special characters in file name](https://github.com/microsoft/Office-Online-Test-Tools-and-Documentation/issues/158)
Office Online will fail to load files with characters in the name that are invalid in Windows

If a user's file name contains the following characters, the file will not open properly in Office Online:

`\` `/` `:` `*` `?` `"` `<` `>` `|`

While Microsoft is evaluating fixes for this problem, SureDrop should strip these characters from file names in order to open them in Office Online. 