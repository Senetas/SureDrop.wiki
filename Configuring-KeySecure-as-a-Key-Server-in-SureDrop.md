# Configuring KeySecure as a Key Server in SureDrop

## KeySecure

First configure KeySecure as follows:

### Create a Key Server
Click on the Device tab and make sure you have configured a Key Server in `Cryptographic Key Server Settings`.

The Key Server should be NAE-XML. Make sure you click on `Use SSL` and supply a valid server certificate.

```
nb. KeySecure can be configured to not use SSL, however it is not recommended.
```

### Create a User
Click on the `Security` tab at the top of the page and select `Local Authentication`  
Add a user and a password and select password expiration to `none`  

### Create a Key
Click on `Keys` in `Managed Objects`
Click on `Create Key`
Enter the following:

`Key Name           = [any name]`   
`Owner Username     = [the name of the user created above]`   
`Algorithm          = [RSA-2048]`   
`Activation Date    = [Immediately]`   
`Process Start Date = [Immediately]`   

