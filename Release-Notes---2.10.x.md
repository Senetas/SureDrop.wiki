## Version 2.10.1 - 27th Feb 2020

### Defect resolved

- **Explicit file version**: We've made the file version information a first class citizen of the folder and file data table. This was a better UX design.
<hr>

## Version 2.10.2 - 4th Mar 2020

### Defect resolved

- **Separate Azure AD and LDAP configuration**: We separated the Azure AD Integration and LDAP integration in the Admin page and made them mutually exclusive. We also added a third identity provider configuration page for SafeNet Trusted Access. 

<hr>

## Version 2.10.3 - 4th Mar 2020

### Defect resolved

- **Standardised UI for Identity Providers**: In the admin page we brought the identity provider settings together in the GUI making it more intuitive and meaningful for the user.

<hr>

## Version 2.10.5 - 5th Mar 2020

### Defect resolved

- **File refresh issue**: This was a minor timing issue in refreshing the GUI. Uploaded files were not appearing in the documents grid without a manual refresh. This issue was introduced by the changes done for making the file uploads faster. 

<hr>

## Version 2.10.6 - 12th Mar 2020

### Enhancements implemented

 - **Identity Provider Settings**: The IDP settings in the Admin page has been redesigned and brought under a common parent. Thales' STA has been added to the GUI, and the backend supports a hand-shake only. The next release will fully integrate STA with SureDrop.

 - **Feature toggles**: Feature Toggles (often also referred to as Feature Flags) are a powerful technique, allowing teams to modify system behaviour without changing code. It facilitates continuous delivery and other important Agile software development practices. Read [this page](https://martinfowler.com/articles/feature-toggles.html) if you're feeling pedantic.

- **Multi-lingual SureDrop**: This enhancement laid the foundation of extending SureDrop's UI to support localisation (multiple languages). The feature is presently hidden behind a toggle for production instances.

<hr>

## Version 2.10.7 - 24th Mar 2020

### Enhancements implemented

- **STA Integration**: SureDrop now supports Thales' SafeNet Trusted Advisor as an identity provider. Please refer to our [Wiki page](https://github.com/Senetas/SureDrop/wiki/Identity-Providers) to configure this integration.

- **Manually import users in bulk**: Users can now be manually imported to SureDrop via a delimited comma-separated text (CSV) file. Manually importing user records enables you to add numerous users in a single operation. Please refer to our [Wiki page](https://github.com/Senetas/SureDrop/wiki/Manually-Import-Users) to understand the necessity for implementing this feature.

### Defects resolved:

- **Importing users from Azure AD**: We discovered that SureDrop could only import 100 users from Azure AD. This issue was due to the way SureDrop was interacting with Azure AD. It didn't support pagination. 

- **Folder sharing**: This was yet another example of how imperative user feedback is for our progress. One of our users reported that `clicking share from ellipsis menu ( "..." in Actions column) failed when doing it on a folder` and we resolved it as quickly as we possibly could.

<hr>

## Version 2.10.8 - 24th Mar 2020

### Defect resolved:

- **Login using Azure AD**: We discovered a pesky issue during logging in using Azure AD in our internal testing and resolved it. 