If you are running an on-premises version of SureDrop and are using the `*.xip.suredrop.com.au` certificate to access SureDrop you will need to update this certificate every 12 months.

Generally there will be a new certificate issued at least a week prior to the current one expiring.

To update the certificate run the following commands:

```
suredrop get
suredrop stop
del C:\ProgramData\docker\volumes\suredrop_ngix-reverse-proxy-shared\_data\*.pem
suredrop start
```