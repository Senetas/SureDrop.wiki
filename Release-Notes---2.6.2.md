## Defects resolved

- **Import Folder**: Resolved issue with importing folder in Chrome and Firefox (v49 and above).
- **Download file**: Files with a comma `,` in the file name failed to download. This was because the file name was double encoded at the client side and has now been corrected.