## Version 2.9.1 - 14th Feb 2020

### Defect resolved

- **Cannot see pending users**: Some legacy systems have users without any default roles associated with them. SureDrop 2.9.0 failed to load those users and any subsequent users due to a JS exception in code. 

<hr>

## Version 2.9.2 - 18th Feb 2020

### Defect resolved

- **Multiple files drag and drop**: As part of making the cut and paste operation asynchronous (in the background) we inadvertently introduced a timing issue where sometimes dragging and dropping multiple files moved only some of the selected files. The selected files were deleted from the source location but didn't end up in the destination, which made non-administrators lose the file completely. 

<hr>

## Version 2.9.3 - 19th Feb 2020

### Defect resolved

- **Special characters in password**: SureDrop sanitises every bit of data that flows in to the APIs. As part of security changes we got a little carried away and sanitised the passwords too; which meant that users couldn't use some special characters in their passwords.  

<hr>
