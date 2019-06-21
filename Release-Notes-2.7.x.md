## Version 2.7.1 - 21st June 2019

### Defect resolved

- **Download file**: Files uploaded using previous versions of SureDrop (any version before 2.7.0) could not be downloaded after upgrading to 2.7.0. This was due to hashing the group names using SHA256 hash. It was resolved by falling back to the legacy group names without the hash in case the file could not be found in the new location.

<hr>

## Version 2.7.2 - 21st June 2019

### Defect resolved

- **Browser caching**: It was noticed that most Chromium browsers were aggressively caching SureDrop's HTML, CSS and JavaScript code. Due to this aggressive caching the system didn't work well after an upgrade, especially if the upgrade had any changes to those UI components.
