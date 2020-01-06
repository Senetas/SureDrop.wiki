```
Yes    = Access
Member = Only has access if a member of the group
Owner  = Only has access if the user is the owner
```

|_ACTION|Feature|Restricted|Standard|Power|Admin|Forensic|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|**V_ACCESS**|Access the system| Yes | Yes | Yes | Yes | Yes |
|**V_DOCUMENTS**|View / Download documents| Member | Member | Member | Yes | Yes |
|**V_FOLDERS**|View folders| Member | Member | Member | Yes | Yes |
|**G_DOCUMENTS**|Search document groups for a file| Member | Member | Member | Yes | Yes |
|**V_USER**|Access the system as a user| No | Yes | Yes | Yes | Yes |
|**V_MEMBERS**|See the members in a group| No | Member | Member | Yes | Yes |
|**E_DOCUMENTS**|Add/Delete files| No | Member | Member | Yes | Yes |
|**E_FOLDERS**|Add/Delete folders| No | Member | Member | Yes | Yes |
|**S_DOCUMENTS**|Share a file using the URL| No | Member | Member | Yes | Yes |
|**H_DOCUMENTS**|See previous versions of a file| No | Member | Member | Yes | Yes |
|**U_DOCUMENTS**|Undelete files| No | No | Member | Yes | Yes |
|**U_FOLDERS**|Undelete folders| No | No | Member | Yes | Yes |
|**V_POWER**|Access the system as a power user| No | No | Yes | Yes | Yes |
|**E_GROUP_CREATE**|Create groups| No | No | Yes | Yes | Yes |
|**E_GROUP_DELETE**|Delete groups| No | No | Owner | Yes | Yes |
|**X_DOCUMENTS**|Purge files| No | No | Owner | Yes | Yes |
|**X_FOLDERS**|Purge folders| No | No | Owner | Yes | Yes |
|**E_GROUP_DETAILS**|Edit group security policies| No | No | Owner | Yes | Yes |
|**E_GROUP_MEMBERS**|Edit group membership| No | No | Owner | Yes | Yes |
|**E_USERS**|Add users to the system| No | No | No | Yes | Yes |
|**V_ALL_GROUPS**|See all groups in the system| No | No | No | Yes | Yes |
|**V_X_DOCUMENTS**|View purged files| No | No | No | No | Yes |
|**V_X_FOLDERS**|View purged folders| No | No | No | No | Yes |
|**U_X_DOCUMENTS**|Un-purge files| No | No | No | No | Yes |
|**U_X_FOLDERS**|Un-purge folders| No | No | No | No | Yes |

<!---
![image](https://user-images.githubusercontent.com/457335/70198833-1d105700-1764-11ea-810d-881395478786.png)
-->