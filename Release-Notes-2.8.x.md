## Version 2.8.1 - 4th Dec 2019

### Defect resolved

- **Default Email Region**: The default email region has now been set to Virginia to ensure that SPF and DKIM settings are generated correctly.

<hr>

## Version 2.8.2 - 5th Dec 2019

### Defect resolved

- **Missing Sharing Buttons**: The sharing buttons were hidden for Power and Standard users when they should have been visible.

<hr>

## Version 2.8.3 - 19th Dec 2019

### Feature implemented

- **Binary file conversion in Office 365**: SureDrop with Office 365 does not support editing files in binary formats such as `doc`, `ppt`, and `xls`, directly. However, Office 365 can convert documents in those formats to modern formats like `docx`, `pptx`, and `xlsx`, so that users can then edit them in Office for the web.
> Conversion is almost always a lossless process, and there are typically very few, if any, user-visible changes to the layout and formatting of the document during conversion. However, this is not **_always_** the case, and hosts should be aware that users may wish to revert back to the previous binary version of the document after it has been converted.

This functionality is implemented as seamlessly as editing files in Office 365. The SureDrop user with appropriate rights should click on the Office 365 button beside the filename and he will be prompted with a confirmation dialog stating similar disclaimer as above. Upon clicking the submit button in the dialog (one with the green tick) a new tab will be opened which will convert and allow the user to edit the file. If such a file is converted more than once then each newly converted files will be named according to Windows standard of naming duplicate files (with a `(NUMBER)` at the end of the filename).

### Defects resolved
- **Create File button** - now considers the permissions of the currently logged-in user. Previously the button was shown and when the user didn't have proper rights, then file creation would fail silently. Now the button has been hidden for the users who are not allowed to edit files in a secure group.

- **SureDrop Read-Only groups** - now allow Word, Excel and Powerpoint files to be _viewed_ in Office 365. If the user has appropriate rights for altering the file (such as group owners, administrators etc.) then they can also edit the file within Office 365 by choosing the `Edit in browser` button.

- **Office 365 and PDF files** - PDF viewing in Office for the web is not included as part of SureDrop. There was an Office 365 button beside the filename in SureDrop which was a no-op, this button has been removed. This functionality has been deprecated by Microsoft for their own products too such as OneDrive. OneDrive no longer uses Office for the web for PDF viewing. Much has changed since Office for the web originally added PDF viewing support. In particular, most modern browsers have excellent built-in PDF support within the browser, and most mobile devices have excellent native PDF support as well. These industry advances have made the reasons support was originally added obsolete. Albeit SureDrop doesn't have sandbox PDF file viewing ability, it is only a matter of time ...

<hr>