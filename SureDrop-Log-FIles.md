SureDrop has 5 different log files.

# The Audit log.  
This is contained in a table in the client database and is specific to a client. This contains an audit of all security changes to the system such as changes to security levels, as well as object creating, such as creating a group or sending an email.  
  
Audit records are also written to the infrastructure log.  
  
## Access:  
The Audit log can be accessed via the dashboard UX in the Web App or via the REST API.  

# The Document Log. 
This is also contained in a table in the database and is specific to a client. This contains all of the changes to a particular document, such as when it was created and by who.

## Access:  
The Audit log can be accessed via the dashboard UX in the Web App or via the REST API.  
  
  
# The Infrastructure Log.  
This log is shared amongst all clients within a particular hosted environment. The infrastructure log may be configured using the `create-suredrop.bat` file to either be written to a rotating log file (default) and optionally sent to either a Syslog Server or an instance of Splunk. The infrastructure log contains a copy of every audit entry written to the Audit log, with each entry prefixed with the keyword AUDIT.

## Access:  
The Infrastructure Log is configured in the `answers.bat` file.  

The log file is located at:  
`C:\ProgramData\docker\volumes\suredrop_restapi-shared\_data\log`. 
  
This log is not accessible in the SureDrop SaaS instance unless the client has dedicated app servers.  

# The HTTP Access Log.
This log records all of the HTTPS access to a particular hosted environment. This log is shared amongst all clients within a particular hosted environment. 

## Access:  
The log is located at:  
`C:\ProgramData\docker\volumes\suredrop_ngix-reverse-proxy-shared\_data`. 

This log is not accessible in the SureDrop SaaS instance unless the client has dedicated app servers.

# The HTTP Error Log.  
This log records all of the https access errors to a paticular hosted environment. This log is shared amonst all clients within a paticular hosted environment.   

## Access:  
The log is located at:  
`C:\ProgramData\docker\volumes\suredrop_ngix-reverse-proxy-shared\_data`. 
 
This log is not accessible in the SureDrop SaaS instance unless the client has dedicated app servers.