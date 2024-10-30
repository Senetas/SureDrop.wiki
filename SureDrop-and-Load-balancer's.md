SureDrop is generally a scale out stateless application, with the exception of real time web socket notifications.

Because web sockets need two calls back to back to the same web server, it is important to have a very limited form of sticky sessions turned on.

For SureDrop 2.13.1-certified and above please ensure the following is configured in your load balancer:

Sticky Sessions
---------------
Session duration = 1 minute   
Session Url = /hub. 

If you are running SureDrop in AWS you can just configure application sticky session cookies at the target group level with an expiry of 1 minute and a URL = /hub
