## Introduction
SureDrop file sanitization (by Votiro) is a feature which can be enabled by the administrator (or a forensic user). Once turned on, the administrator must also configure the API endpoint and scan policy including the API key. After this any file uploaded to SureDrop will be sanitized asynchronously in the background. This feature can similarly be toggled off at any time by the administrator.

## Feature toggle
To enable or disable file sanitization, open the Sanitization Settings from within Company Settings -
![image](https://user-images.githubusercontent.com/44823602/53057346-314fd400-3503-11e9-9abe-f5ec3ff54246.png)

## Configuration
On enabling this command will open a modal window to configure the sanitization settings -
![image](https://user-images.githubusercontent.com/44823602/53057487-c18e1900-3503-11e9-82fd-ee268d134691.png)

The policy must be a valid JSON snippet as this will be sent to Votiro in the file sanitization request. Remember to replace the `**REPLACE ME**` with the actual API key within double quotes otherwise all sanitization requests will fail with Access Denied (401) error. For example-
```{"CleanOffice": true,"CleanPdf": true,"CleanImages": true,"CleanCad": true,"ExtractEmls": true,"BlockPasswordProtectedArchives": true,"BlockPasswordProtectedOffice": true,"BlockPasswordProtectedPdfs": true,"BlockAllPasswordProtected": true,"BlockUnsupported": true,"ScanVirus": true,"BlockUnknownFiles": true,"ExtractArchiveFiles": true,"BlockEquationOleObject": true,"BlockBinaryFiles": true,"BlockScriptFiles": true,"BlockFakeFiles": true, "ApiKey": "**REPLACE ME**"}```

## File upload
After enabling this feature, any file that is uploaded to SureDrop will be displayed in grey colour while it is being sanitized asynchronously in the background. Hovering your mouse on the row will display a tooltip indicating that the file is being processed.
![image](https://user-images.githubusercontent.com/44823602/53057783-d9b26800-3504-11e9-9f04-2518d5e09910.png)

Once sanitization completes the user will get a notification on the top right corner of the screen -
![image](https://user-images.githubusercontent.com/44823602/53057940-59d8cd80-3505-11e9-9c48-6220acf4a864.png)

## Sanitization result
If sanitization succeeds then after refreshing the document list the document will be available for download -
![image](https://user-images.githubusercontent.com/44823602/53058756-8e01bd80-3508-11e9-9e2c-f32672cb1337.png)

If however, the sanitization fails (or the file gets blocked) then the file will be displayed in grey colour with a strikeout on the filename and hovering your mouse on the row will display a tooltip indicating that the file is not available for download. The user can either download the sanitization report or delete/purge the document (depending on his role permissions)
![image](https://user-images.githubusercontent.com/44823602/53058227-601b7980-3506-11e9-9951-4f6947246349.png)

## Conclusion
File sanitization can (and probably will) take quite some time depending on several factors such as the file size, the sanitization policy etc. That's why the feature is designed to be asynchronously done in the background without blocking the user. It is a completely optional feature and can be turned off at any time. It is available for download from SureDrop version 2.3.0, and needs a database upgrade for older versions. Please contact SureDrop support team in case you're not sure of how to upgrade SureDrop database. We hope you enjoy using this feature as much as we enjoyed developing and delivering it!