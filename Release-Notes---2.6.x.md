## Version 2.6.2 - 14th May 2019

### Defects resolved

- **Import folder**: Resolved issue with importing folder in Chrome and Firefox (v49 and above).
- **Download file**: Files with a comma `,` in the file name failed to download. This was because the file name was double encoded at the client side and has now been corrected.

<hr>

## Version 2.6.3 - 22nd May 2019

### Feature implemented

- **Client database management**: For on-prem deployments SureDrop now creates the Client database at runtime during the `Create Company` step. The database name is set to the company name. This also reduces the start-up time for the respective Docker container _significantly_. This however means that is the user runs a health check before creating the company, then the client database will show an `OFFLINE` status.

### Defects resolved

- **API test polling**: The API tests in CI now polls the rest API container for a response and waits until the container is ready. We've also increased the timeout between deploying the containers and running the tests to 7 minutes. The test suite structure has been corrected to have 3 top-level folders called `setup`, `body`, and `teardown`.
- **Spurious logs**: The log files have been sanitised for spurious lines and sensitive data. All such unwanted lines have either been removed completely or have been redacted. Some log messages have been enhanced to contain detailed information about the failure.
- **Create company**: This step now waits until the client database sets up completely and shows a spinner while its waiting. It then takes the user directly to the login page to create the administrator password.
- **Cannot view new folder or file**: This was a URL double encoding issue in the client side due to which newly created folders or uploaded files were not visible in the GUI. Folders were also not deleting successfully from the GUI due to the same issue.

<hr>

## Version 2.6.4 - 27th May 2019

### Defects resolved

- **Upload large files**: Resolved URL double encoding issue with uploading large files in Chrome and Firefox (v49 and above).
- **CI API test**: Corrected an assert statement in the ping test

<hr>

## Version 2.6.5 - 29th May 2019

### Defect resolved

- **Azure AD Sync**: Fixed a bug related Azure AD synchronisation in SureDrop due to which user information was not getting imported. Updated [documentation](https://github.com/Senetas/SureDrop/wiki/Azure-AD-Integration) to reflect Microsoft's new Azure AD GUI.

<hr>

## Version 2.6.6 - 31st May 2019

### Defect resolved
- **Azure AD Sync**: Fixed another Azure AD synchronisation issue in SureDrop. If there was no group configured as a member of the root Azure AD group, then SureDrop failed to synchronise the information. 

<hr>

## Version 2.6.7 - 5th June 2019

### Feature implemented
- **Log enhancement**: Logging around user management in SureDrop backend has been enhanced to help debug production issues. 