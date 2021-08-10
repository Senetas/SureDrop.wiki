# API session trace with explanations

```  

HTTP-Trace-Version: 1.0
Generator: Charles/4.6.2

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/company?prefix=Winter+Is+Coming
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:54.323+10:00
Request-Begin-Time: 2021-08-10T10:07:54.324+10:00
Request-Time: 2021-08-10T10:07:54.324+10:00
Response-Time: 2021-08-10T10:07:54.399+10:00
End-Time: 2021-08-10T10:07:54.400+10:00
Request-Header-Size: 27
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 1305
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226465-
:method: GET
:path: /rest/company?prefix=Winter+Is+Coming
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic Om51bGw=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226465-
Response-Header:<<--EOF-1628554226465-
:status: 200
content-type: application/json
content-length: 1305
date: Tue, 10 Aug 2021 00:07:54 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: baXFp6UXVjnTdi17q6q2KpCc16TezlYT1U9MZjykO7duSGPNpWU-tw==


--EOF-1628554226465-
Response-Body:<<--EOF-1628554226465-
{
  "init": "true",
  "company_name": "Winter Is Coming",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "version": "2.11.0",
  "app_version": "2.11.0",
  "www_portal": "https://portal.suredrop.dev",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "opt_2fa": "False",
  "rest_endpoints": "https://portal.suredrop.dev",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "opt_azure": "False",
  "maintenance": "",
  "optSta": "True",
  "opt_my_documents": "3",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\"}",
  "feature_toggles": ""
}
--EOF-1628554226465-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/company?prefix=Winter+Is+Coming
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:54.826+10:00
Request-Begin-Time: 2021-08-10T10:07:54.827+10:00
Request-Time: 2021-08-10T10:07:54.827+10:00
Response-Time: 2021-08-10T10:07:54.897+10:00
End-Time: 2021-08-10T10:07:54.898+10:00
Request-Header-Size: 27
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 1305
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226466-
:method: GET
:path: /rest/company?prefix=Winter+Is+Coming
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic Om51bGw=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226466-
Response-Header:<<--EOF-1628554226466-
:status: 200
content-type: application/json
content-length: 1305
date: Tue, 10 Aug 2021 00:07:55 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: A-g8N1KKcHkdCb7FKksQKkgypuutmtooWixM_6x8esVc-XbIqqE2hA==


--EOF-1628554226466-
Response-Body:<<--EOF-1628554226466-
{
  "init": "true",
  "company_name": "Winter Is Coming",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "version": "2.11.0",
  "app_version": "2.11.0",
  "www_portal": "https://portal.suredrop.dev",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "opt_2fa": "False",
  "rest_endpoints": "https://portal.suredrop.dev",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "opt_azure": "False",
  "maintenance": "",
  "optSta": "True",
  "opt_my_documents": "3",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\"}",
  "feature_toggles": ""
}
--EOF-1628554226466-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/company?prefix=Winter+Is+Coming
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:55.326+10:00
Request-Begin-Time: 2021-08-10T10:07:55.326+10:00
Request-Time: 2021-08-10T10:07:55.327+10:00
Response-Time: 2021-08-10T10:07:55.404+10:00
End-Time: 2021-08-10T10:07:55.405+10:00
Request-Header-Size: 27
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 1305
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226466-
:method: GET
:path: /rest/company?prefix=Winter+Is+Coming
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic Om51bGw=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226466-
Response-Header:<<--EOF-1628554226466-
:status: 200
content-type: application/json
content-length: 1305
date: Tue, 10 Aug 2021 00:07:55 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: m6iuU-0W2mfyW3T_KeI27SbQR4vGNhbyKWd9Af5at_iqweL696t4aQ==


--EOF-1628554226466-
Response-Body:<<--EOF-1628554226466-
{
  "init": "true",
  "company_name": "Winter Is Coming",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "version": "2.11.0",
  "app_version": "2.11.0",
  "www_portal": "https://portal.suredrop.dev",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "opt_2fa": "False",
  "rest_endpoints": "https://portal.suredrop.dev",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "opt_azure": "False",
  "maintenance": "",
  "optSta": "True",
  "opt_my_documents": "3",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\"}",
  "feature_toggles": ""
}
--EOF-1628554226466-

Method: POST
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/session?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.325+10:00
Request-Begin-Time: 2021-08-10T10:07:57.326+10:00
Request-Time: 2021-08-10T10:07:57.326+10:00
Response-Time: 2021-08-10T10:07:57.441+10:00
End-Time: 2021-08-10T10:07:57.442+10:00
Request-Header-Size: 144
Response-Header-Size: 715
Request-Body-Size: 51
Response-Body-Size: 55
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226467-
:method: POST
:path: /rest/session?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json, text/plain, */*
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
content-type: text/plain;charset=UTF-8
authorization: Basic Om51bGw=
content-length: 51
origin: https://portal.suredrop.dev
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226467-
Response-Header:<<--EOF-1628554226467-
:status: 200
content-type: application/json
content-length: 55
date: Tue, 10 Aug 2021 00:07:57 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-origin: https://portal.suredrop.dev
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 9OWuaLI4iPAXon-_zBS5W2WtUPMDCzPwYdwQxZflM2v93nt9ONa4_Q==


--EOF-1628554226467-
Request-Body:<<--EOF-1628554226467-
{"password":"Thegreenfrog","timeout":15,"token":""}
--EOF-1628554226467-
Response-Body:<<--EOF-1628554226467-
{"token":"UR3_ZIzoS15WVpZIBS8D7LMMS2VkSbnRgDvcPivqdZo"}
--EOF-1628554226467-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.644+10:00
Request-Begin-Time: 2021-08-10T10:07:57.644+10:00
Request-Time: 2021-08-10T10:07:57.645+10:00
Response-Time: 2021-08-10T10:07:57.721+10:00
End-Time: 2021-08-10T10:07:57.721+10:00
Request-Header-Size: 116
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 178
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226467-
:method: GET
:path: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226467-
Response-Header:<<--EOF-1628554226467-
:status: 200
content-type: application/json
content-length: 178
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: HStj8BY6WclP0xdbVkb1Xv3_smqCd2wvmr5X3Dxztj4Xsl9uG8-C-A==


--EOF-1628554226467-
Response-Body:<<--EOF-1628554226467-
{
  "navbarPinned": true,
  "username": "administrator",
  "FailedLoginAttempt": {
    "failed": 0,
    "maxRetries": 5
  },
  "shadow": "",
  "navbarCollapsed": false
}
--EOF-1628554226467-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/pinga?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.644+10:00
Request-Begin-Time: 2021-08-10T10:07:57.644+10:00
Request-Time: 2021-08-10T10:07:57.645+10:00
Response-Time: 2021-08-10T10:07:57.732+10:00
End-Time: 2021-08-10T10:07:57.733+10:00
Request-Header-Size: 113
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 17
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226467-
:method: GET
:path: /rest/pinga?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226467-
Response-Header:<<--EOF-1628554226467-
:status: 200
content-type: application/json
content-length: 17
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: hWzucPWeVbSL66u29CbTOWmXfaeA0GSDe9REMKSGmdb8ihVdR5SxNA==


--EOF-1628554226467-
Response-Body:<<--EOF-1628554226467-
{"pinga":"ponga"}
--EOF-1628554226467-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.786+10:00
Request-Begin-Time: 2021-08-10T10:07:57.787+10:00
Request-Time: 2021-08-10T10:07:57.787+10:00
Response-Time: 2021-08-10T10:07:57.903+10:00
End-Time: 2021-08-10T10:07:57.903+10:00
Request-Header-Size: 113
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 514
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226468-
:method: GET
:path: /rest/user?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226468-
Response-Header:<<--EOF-1628554226468-
:status: 200
content-type: application/json
content-length: 514
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: eCTTrLTA5q12mxJHqvjPcnCENhHDUpbKqP8s9lMUYovwQYazWYlzaA==


--EOF-1628554226468-
Response-Body:<<--EOF-1628554226468-
{
  "level": "3",
  "roles": {
    "Restricted": true,
    "Standard": true,
    "Power": true,
    "Admin": true,
    "Forensic": true
  },
  "has_password": "true",
  "two_factor": "none",
  "source": "local",
  "timestamp": "1627959777526",
  "first_name": "admin",
  "last_name": "admin",
  "email": "admin@suredrop.com.au",
  "mobile": "+",
  "plan": "",
  "paid": "",
  "group_name": "_users",
  "unique_id": "0000000000000000",
  "status": "ACTIVATED",
  "username": "administrator"
}
--EOF-1628554226468-

Method: POST
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.813+10:00
Request-Begin-Time: 2021-08-10T10:07:57.813+10:00
Request-Time: 2021-08-10T10:07:57.814+10:00
Response-Time: 2021-08-10T10:07:57.889+10:00
End-Time: 2021-08-10T10:07:57.890+10:00
Request-Header-Size: 169
Response-Header-Size: 716
Request-Body-Size: 133
Response-Body-Size: 19
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226468-
:method: POST
:path: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json, text/plain, */*
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
content-type: text/plain;charset=UTF-8
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
content-length: 133
origin: https://portal.suredrop.dev
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226468-
Response-Header:<<--EOF-1628554226468-
:status: 200
content-type: application/json
content-length: 19
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-origin: https://portal.suredrop.dev
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: Zj4wDYgZPJkfOOtLmgq2SqW1ZmGIQLP4dgnvwA3_mgn4XBEj9flJiQ==


--EOF-1628554226468-
Request-Body:<<--EOF-1628554226468-
{"navbarPinned":true,"username":"administrator","FailedLoginAttempt":{"failed":0,"maxRetries":5},"shadow":"","navbarCollapsed":false}
--EOF-1628554226468-
Response-Body:<<--EOF-1628554226468-
{"error":"noerror"}
--EOF-1628554226468-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.813+10:00
Request-Begin-Time: 2021-08-10T10:07:57.813+10:00
Request-Time: 2021-08-10T10:07:57.814+10:00
Response-Time: 2021-08-10T10:07:57.936+10:00
End-Time: 2021-08-10T10:07:57.938+10:00
Request-Header-Size: 81
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 514
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226469-
:method: GET
:path: /rest/user?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226469-
Response-Header:<<--EOF-1628554226469-
:status: 200
content-type: application/json
content-length: 514
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: ic-An9LJ58-VP5LuGbDFh3y5NFYIMKyBsAqOOANijQQCMAUSDEYvRA==


--EOF-1628554226469-
Response-Body:<<--EOF-1628554226469-
{
  "level": "3",
  "roles": {
    "Restricted": true,
    "Standard": true,
    "Power": true,
    "Admin": true,
    "Forensic": true
  },
  "has_password": "true",
  "two_factor": "none",
  "source": "local",
  "timestamp": "1627959777526",
  "first_name": "admin",
  "last_name": "admin",
  "email": "admin@suredrop.com.au",
  "mobile": "+",
  "plan": "",
  "paid": "",
  "group_name": "_users",
  "unique_id": "0000000000000000",
  "status": "ACTIVATED",
  "username": "administrator"
}
--EOF-1628554226469-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:57.813+10:00
Request-Begin-Time: 2021-08-10T10:07:57.813+10:00
Request-Time: 2021-08-10T10:07:57.814+10:00
Response-Time: 2021-08-10T10:07:57.915+10:00
End-Time: 2021-08-10T10:07:57.916+10:00
Request-Header-Size: 113
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 399
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226469-
:method: GET
:path: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226469-
Response-Header:<<--EOF-1628554226469-
:status: 200
content-type: application/json
content-length: 399
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: Tm5WW2aBKbSOcOlSZ_5vgHOdu-5G8-P-lc-LwdbCa0yhI6F2a2Ka5A==


--EOF-1628554226469-
Response-Body:<<--EOF-1628554226469-
[
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup",
    "status": "Online - Writable",
    "ip_address": "http://storage-server-backup",
    "public_ip_address": ""
  },
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary",
    "status": "Online - Writable",
    "ip_address": "http://storage-server",
    "public_ip_address": ""
  }
]
--EOF-1628554226469-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/groups?prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.228+10:00
Request-Begin-Time: 2021-08-10T10:07:58.229+10:00
Request-Time: 2021-08-10T10:07:58.229+10:00
Response-Time: 2021-08-10T10:07:58.312+10:00
End-Time: 2021-08-10T10:07:58.314+10:00
Request-Header-Size: 130
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 3412
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226469-
:method: GET
:path: /rest/groups?prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226469-
Response-Header:<<--EOF-1628554226469-
:status: 200
content-type: application/json
content-length: 3412
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: AYk_cvuZwyD15doiev2sMn1VtSEbQUgS0ygj-LxXhYQ97qXBUVHMQg==


--EOF-1628554226469-
Response-Body:<<--EOF-1628554226469-
[
  {
    "group": "57897d5a-2d5d-4638-abbb-7e08d92094e3",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Auto",
    "templates": "Office 365"
  },
  {
    "group": "ed3a4a49-7cfc-4ca0-b8ef-ff9dbd5b6fc4",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Auto Admin",
    "templates": ""
  },
  {
    "group": "36c2de3a-d4d2-4126-b788-634cbf66cba8",
    "status": "ACTIVATED",
    "admin": "auto.forensic",
    "description": "Automation test",
    "unique_id": "Auto Forensic",
    "templates": ""
  },
  {
    "group": "324093cb-3536-4f22-aa69-a7aeccb56fc9",
    "status": "ACTIVATED",
    "admin": "auto.power",
    "description": "Automation test",
    "unique_id": "Auto Power",
    "templates": ""
  },
  {
    "group": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17:4232965b-4ec9-47fe-a8b1-dde5a6745713",
    "status": "DEACTIVATED",
    "admin": "administrator",
    "description": "Testing Azure AD Sync",
    "unique_id": "Devam",
    "templates": ""
  },
  {
    "group": "d377d46f-95bc-48c6-93f3-6778f3108ab5",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Disabled Admin",
    "templates": ""
  },
  {
    "group": "94febafd-2417-48db-8d32-f86e511e3004",
    "status": "ACTIVATED",
    "admin": "auto.forensic",
    "description": "Automation test",
    "unique_id": "Disabled Forensic",
    "templates": ""
  },
  {
    "group": "46423d88-d263-435a-9700-6186cd77e6bc",
    "status": "ACTIVATED",
    "admin": "auto.power",
    "description": "Automation test",
    "unique_id": "Disabled Power",
    "templates": ""
  },
  {
    "group": "d934a242-72e4-427b-ae8f-2f63fac46a07",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "Group Pro",
    "templates": ""
  },
  {
    "group": "4194D1706ED1F408D5E02D672777019F4D5385C766A8C6CA8ACBA3167D36A7B9",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "A group where users usually store their personal documents.",
    "unique_id": "My Documents",
    "templates": "Office 365"
  },
  {
    "group": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17:886caae9-5c40-464c-b29f-6a782f359279",
    "status": "DEACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "PasswordRest",
    "templates": ""
  },
  {
    "group": "733625a6-7262-4889-a5e7-8b5d9be2fd6b",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "test",
    "templates": "Office 365"
  },
  {
    "group": "7885b2f7-b967-4793-8e5c-36bc114a0655",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "Thales Sales Engineering Share",
    "templates": ""
  },
  {
    "group": "0e817363-9197-4213-8de3-667998c9613f",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "{\"description\":\"\",\"numDaysDeleted\":0,\"numDaysExpiry\":\"10\"}",
    "unique_id": "ttttttt ttttt",
    "templates": ""
  },
  {
    "group": "6e3a464d-355e-45d5-a165-904dde579af8",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "",
    "unique_id": "Votiro",
    "templates": ""
  }
]
--EOF-1628554226469-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/group/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.319+10:00
Request-Begin-Time: 2021-08-10T10:07:58.320+10:00
Request-Time: 2021-08-10T10:07:58.320+10:00
Response-Time: 2021-08-10T10:07:58.389+10:00
End-Time: 2021-08-10T10:07:58.390+10:00
Request-Header-Size: 140
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 183
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226469-
:method: GET
:path: /rest/group/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226469-
Response-Header:<<--EOF-1628554226469-
:status: 200
content-type: application/json
content-length: 183
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: NhrK6Fho6ydl1QunmsQPFk9pFoSEt1LS29O60OFn-AdWBgDKuyAiVQ==


--EOF-1628554226469-
Response-Body:<<--EOF-1628554226469-
{
  "admin": "auto.admin",
  "copies": "2",
  "secure": "no",
  "group_status": "ACTIVATED",
  "lifetime": "NEVER",
  "unique_id": "Auto",
  "description": "Automation test"
}
--EOF-1628554226469-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/members/57897d5a-2d5d-4638-abbb-7e08d92094e3/users?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.394+10:00
Request-Begin-Time: 2021-08-10T10:07:58.395+10:00
Request-Time: 2021-08-10T10:07:58.395+10:00
Response-Time: 2021-08-10T10:07:58.487+10:00
End-Time: 2021-08-10T10:07:58.488+10:00
Request-Header-Size: 146
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 1287
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226470-
:method: GET
:path: /rest/members/57897d5a-2d5d-4638-abbb-7e08d92094e3/users?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226470-
Response-Header:<<--EOF-1628554226470-
:status: 200
content-type: application/json
content-length: 1287
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: e0v79_wMDn4wCPuAFIp0aIe1BsOjGGxN3-TXqhb6kwlYivKGYgUDEw==


--EOF-1628554226470-
Response-Body:<<--EOF-1628554226470-
[
  {
    "username": "adrian",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+"
  },
  {
    "username": "adrian.tankard@suredrop.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@suredrop.com.au",
    "mobile": "+"
  },
  {
    "username": "auto.admin",
    "first_name": "Auto",
    "last_name": "Admin",
    "initials": "AA",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.forensic",
    "first_name": "auto",
    "last_name": "forensic",
    "initials": "AF",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.power",
    "first_name": "auto",
    "last_name": "power",
    "initials": "AP",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.restricted",
    "first_name": "auto",
    "last_name": "restricted",
    "initials": "AR",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.standard",
    "first_name": "auto",
    "last_name": "standard",
    "initials": "AS",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  }
]
--EOF-1628554226470-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/folders/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.395+10:00
Request-Begin-Time: 2021-08-10T10:07:58.395+10:00
Request-Time: 2021-08-10T10:07:58.396+10:00
Response-Time: 2021-08-10T10:07:58.541+10:00
End-Time: 2021-08-10T10:07:58.542+10:00
Request-Header-Size: 141
Response-Header-Size: 677
Request-Body-Size: 0
Response-Body-Size: 1427
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226470-
:method: GET
:path: /rest/folders/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226470-
Response-Header:<<--EOF-1628554226470-
:status: 200
content-type: application/json
content-length: 1427
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 5TBUh5hXSm1CW69k_X8Kd6-Skvd__vOWLLkj8XGgECvNC9iKWVjxNQ==


--EOF-1628554226470-
Response-Body:<<--EOF-1628554226470-
[
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/Import Folder 4",
    "deleted": "no",
    "created_date": "1624919768427",
    "modified_date": "1624926475128",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/Import Folder 4/Chess",
    "deleted": "no",
    "created_date": "1624919759339",
    "modified_date": "1624919776800",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro",
    "deleted": "no",
    "created_date": "1624925196536",
    "modified_date": "1625009529541",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3",
    "deleted": "no",
    "created_date": "1622162034388",
    "modified_date": "1625014271518",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/From Votiro",
    "deleted": "no",
    "created_date": "1624920317867",
    "modified_date": "1624920342563",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Office test",
    "deleted": "no",
    "created_date": "1625014271518",
    "modified_date": "1625014271518",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/2021-06-30",
    "deleted": "no",
    "created_date": "1625009529541",
    "modified_date": "1625009529541",
    "metadata": null
  }
]
--EOF-1628554226470-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/templates/57897d5a-2d5d-4638-abbb-7e08d92094e3/1?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.396+10:00
Request-Begin-Time: 2021-08-10T10:07:58.397+10:00
Request-Time: 2021-08-10T10:07:58.397+10:00
Response-Time: 2021-08-10T10:07:58.472+10:00
End-Time: 2021-08-10T10:07:58.473+10:00
Request-Header-Size: 144
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 63
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226470-
:method: GET
:path: /rest/templates/57897d5a-2d5d-4638-abbb-7e08d92094e3/1?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226470-
Response-Header:<<--EOF-1628554226470-
:status: 200
content-type: application/json
content-length: 63
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: UK2Y0hptc0knBLsOBfzF4-DSkjMMQgi6757k0Q7CPuJVsibBHbBALA==


--EOF-1628554226470-
Response-Body:<<--EOF-1628554226470-
[
  {
    "name": "Office 365",
    "type": "POLICY"
  }
]
--EOF-1628554226470-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/storage/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.397+10:00
Request-Begin-Time: 2021-08-10T10:07:58.398+10:00
Request-Time: 2021-08-10T10:07:58.398+10:00
Response-Time: 2021-08-10T10:07:58.476+10:00
End-Time: 2021-08-10T10:07:58.477+10:00
Request-Header-Size: 244
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 172
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226471-
:method: GET
:path: /rest/storage/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226471-
Response-Header:<<--EOF-1628554226471-
:status: 200
content-type: application/json
content-length: 172
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: e6SLT-r_QuaEeE6dYPL-3jrSBfqWkHd-1s0weFyu5t5wHcO1lVgTXw==


--EOF-1628554226471-
Response-Body:<<--EOF-1628554226471-
[
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary"
  },
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup"
  }
]
--EOF-1628554226471-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.398+10:00
Request-Begin-Time: 2021-08-10T10:07:58.399+10:00
Request-Time: 2021-08-10T10:07:58.399+10:00
Response-Time: 2021-08-10T10:07:58.503+10:00
End-Time: 2021-08-10T10:07:58.505+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 399
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226471-
:method: GET
:path: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226471-
Response-Header:<<--EOF-1628554226471-
:status: 200
content-type: application/json
content-length: 399
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: BIKr2k-Uft2OdiL5Mz4l5P-E2xopQqJQTP0rNZmkpTIVGtVL5M__Fw==


--EOF-1628554226471-
Response-Body:<<--EOF-1628554226471-
[
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup",
    "status": "Online - Writable",
    "ip_address": "http://storage-server-backup",
    "public_ip_address": ""
  },
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary",
    "status": "Online - Writable",
    "ip_address": "http://storage-server",
    "public_ip_address": ""
  }
]
--EOF-1628554226471-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/templates?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.399+10:00
Request-Begin-Time: 2021-08-10T10:07:58.399+10:00
Request-Time: 2021-08-10T10:07:58.400+10:00
Response-Time: 2021-08-10T10:07:58.503+10:00
End-Time: 2021-08-10T10:07:58.504+10:00
Request-Header-Size: 126
Response-Header-Size: 676
Request-Body-Size: 0
Response-Body-Size: 1808
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226471-
:method: GET
:path: /rest/templates?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226471-
Response-Header:<<--EOF-1628554226471-
:status: 200
content-type: application/json
content-length: 1808
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: HXByl7MeNIJPOwjqDp2pY-Z8M93frHIL11TNLlD2FXP0xTsOuFxHEA==


--EOF-1628554226471-
Response-Body:<<--EOF-1628554226471-
[
  {
    "name": "Automatically Deflate Files",
    "type": "POLICY",
    "data": "DEFLATE:YES"
  },
  {
    "name": "Disable Sharing",
    "type": "POLICY",
    "data": "SHARING:NO"
  },
  {
    "name": "Expire Group",
    "type": "POLICY",
    "data": "EXPIRE:YYYY:MM:DD{:HH:MM}"
  },
  {
    "name": "ICAP Example",
    "type": "POLICY",
    "data": "{\"endpoint_address\":\"http://endpoint\",\"endpoint_port\":1234,\"service\":\"service\"}"
  },
  {
    "name": "Office 365",
    "type": "POLICY",
    "data": "O365:YES"
  },
  {
    "name": "Read Only",
    "type": "POLICY",
    "data": "READONLY_GROUP:YES"
  },
  {
    "name": "Admin User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,ADMIN:YES"
  },
  {
    "name": "Forensic User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,FORENSIC:YES"
  },
  {
    "name": "Power User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,POWER:YES"
  },
  {
    "name": "Restricted User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,RESTRICTED:YES"
  },
  {
    "name": "Standard User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,STANDARD:YES"
  }
]
--EOF-1628554226471-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/storage?format=cache&prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.400+10:00
Request-Begin-Time: 2021-08-10T10:07:58.401+10:00
Request-Time: 2021-08-10T10:07:58.401+10:00
Response-Time: 2021-08-10T10:07:59.596+10:00
End-Time: 2021-08-10T10:07:59.598+10:00
Request-Header-Size: 124
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 47
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226471-
:method: GET
:path: /rest/storage?format=cache&prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226471-
Response-Header:<<--EOF-1628554226471-
:status: 200
content-type: application/json
content-length: 47
date: Tue, 10 Aug 2021 00:07:59 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: s_B-SH_ymAxZFPBBP8kDczsMZ3ZJXd8YU1FFlq0Vm_fJY9JqCSjOoA==


--EOF-1628554226471-
Response-Body:<<--EOF-1628554226471-
{"mesh":"f6f8c71d-da57-4d0e-902e-7be4d9586461"}
--EOF-1628554226471-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/template/Office%20365?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.479+10:00
Request-Begin-Time: 2021-08-10T10:07:58.480+10:00
Request-Time: 2021-08-10T10:07:58.480+10:00
Response-Time: 2021-08-10T10:07:58.603+10:00
End-Time: 2021-08-10T10:07:58.604+10:00
Request-Header-Size: 124
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 47
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226472-
:method: GET
:path: /rest/template/Office%20365?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226472-
Response-Header:<<--EOF-1628554226472-
:status: 200
content-type: application/json
content-length: 47
date: Tue, 10 Aug 2021 00:07:58 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: pATHblt8DRyDuTCI8eAhtfvU5fHN7bOIp-SHqEONtk33xpBJBDvt2g==


--EOF-1628554226472-
Response-Body:<<--EOF-1628554226472-
{
  "type": "POLICY",
  "data": "O365:YES"
}
--EOF-1628554226472-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/users?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.496+10:00
Request-Begin-Time: 2021-08-10T10:07:58.496+10:00
Request-Time: 2021-08-10T10:07:58.496+10:00
Response-Time: 2021-08-10T10:07:58.689+10:00
End-Time: 2021-08-10T10:07:58.691+10:00
Request-Header-Size: 133
Response-Header-Size: 677
Request-Body-Size: 0
Response-Body-Size: 12022
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226472-
:method: GET
:path: /rest/users?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226472-
Response-Header:<<--EOF-1628554226472-
:status: 200
content-type: application/json
content-length: 12022
date: Tue, 10 Aug 2021 00:07:59 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: Ow--v4jxEWbAXzEi_W2Pf8sNSVr4RNydCSObJvSx4omMSpm7nYY_fg==


--EOF-1628554226472-
Response-Body:<<--EOF-1628554226472-
[
  {
    "username": "administrator",
    "first_name": "admin",
    "last_name": "admin",
    "initials": "AA",
    "email": "admin@suredrop.com.au",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "adrian",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "adrian.tankard",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "auto.admin",
    "first_name": "Auto",
    "last_name": "Admin",
    "initials": "AA",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true
    }
  },
  {
    "username": "auto.forensic",
    "first_name": "auto",
    "last_name": "forensic",
    "initials": "AF",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "auto.power",
    "first_name": "auto",
    "last_name": "power",
    "initials": "AP",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true
    }
  },
  {
    "username": "auto.restricted",
    "first_name": "auto",
    "last_name": "restricted",
    "initials": "AR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "auto.standard",
    "first_name": "auto",
    "last_name": "standard",
    "initials": "AS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "julian.fay",
    "first_name": "Julian",
    "last_name": "Fay",
    "initials": "JF",
    "email": "julian.fay@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton@mac.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@mac.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "adrian.tankard@suredrop.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@suredrop.com.au",
    "mobile": "+",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "linton.rob@gmail.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "linton.rob@gmail.com",
    "mobile": "+",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "rob.linton@senetas.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "test.restricted",
    "first_name": "test",
    "last_name": "restricted",
    "initials": "TR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "test.standard",
    "first_name": "test",
    "last_name": "Standard",
    "initials": "TS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "ajtankard@yahoo.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "ajtankard@yahoo.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "gauth",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "Chris.Green@suredrop.com.au",
    "first_name": "Chris",
    "last_name": "Green",
    "initials": "CG",
    "email": "Chris.Green@suredrop.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "devam.chakrabarty@senetas.com",
    "first_name": "Devam",
    "last_name": "Chakrabarty",
    "initials": "DC",
    "email": "devam.chakrabarty@senetas.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "Devam.Chakrabarty@suredrop.com.au",
    "first_name": "Devam",
    "last_name": "Chakrabarty",
    "initials": "DC",
    "email": "Devam.Chakrabarty@suredrop.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "password.forensic",
    "first_name": "password",
    "last_name": "forensic",
    "initials": "PF",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "password.restricted",
    "first_name": "password",
    "last_name": "restricted",
    "initials": "PR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "password.standard",
    "first_name": "password",
    "last_name": "standard",
    "initials": "PS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton@senetas.som",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.som",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "rob.linton@suredrop.onmicrosoft.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@suredrop.onmicrosoft.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob@podzy.com",
    "first_name": "r",
    "last_name": "r",
    "initials": "RR",
    "email": "rob@podzy.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "00093ee8-c9a3-4f57-a327-5bf360a65556",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "292a4c4d-ab26-4705-8d50-a8602834b0ae",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "2aa82a56-8efe-4e18-b01a-3e2701a3cc91",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Nyssa.Tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "2eebf3bf-90d4-424f-855d-10e65d63102d",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "adrian.tankard@senetas.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "40ff9366-d7bd-4dd7-92c0-6b8b66013e22",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Mark.Chan@votiro.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "4a8f8bdd-06cd-42aa-8a7a-6600619d4e48",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Leah.Tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "94446ab7-0154-4e14-aa20-bb707c963eb9",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "9dfd2fd0-7f73-402c-b694-cd1b66ccdc43",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Leah.tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "a25bab0a-9c92-43dd-8143-fbdef79768ee",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "leah.tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "ef37f62c-6c39-455c-8585-92fe534f3d26",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "ajtankard@yahoo.com.au",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  }
]
--EOF-1628554226472-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/documents/57897d5a-2d5d-4638-abbb-7e08d92094e3?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.545+10:00
Request-Begin-Time: 2021-08-10T10:07:58.546+10:00
Request-Time: 2021-08-10T10:07:58.546+10:00
Response-Time: 2021-08-10T10:07:58.695+10:00
End-Time: 2021-08-10T10:07:58.697+10:00
Request-Header-Size: 163
Response-Header-Size: 676
Request-Body-Size: 0
Response-Body-Size: 11880
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226472-
:method: GET
:path: /rest/documents/57897d5a-2d5d-4638-abbb-7e08d92094e3?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226472-
Response-Header:<<--EOF-1628554226472-
:status: 200
content-type: application/json
content-length: 11880
date: Tue, 10 Aug 2021 00:07:59 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: j6HwhZzKLDodU_UNOkUH5nMbxGoyRmh8tXbPD2y1tVXt6vdpn1bNog==


--EOF-1628554226472-
Response-Body:<<--EOF-1628554226472-
[
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_130543.jpg",
    "timestamp": "1628501256914",
    "filesize": "3661871",
    "document_id": "04d829da-34c5-43a7-98c9-0c6d5b627c94",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501256835",
    "last_modified_date": "1628501256857",
    "hash": "A76FFB54A307A11E7AD587B8B0CFC28651CFB7C7E44F74181B7EB8E1EB50283B84C021F8BBB725C169B4FE3BADDB9719",
    "name": "20210808_130543.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_130735.jpg",
    "timestamp": "1628501254698",
    "filesize": "3195990",
    "document_id": "87490d9a-050a-483b-8906-5bb241e6c21e",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501254641",
    "last_modified_date": "1628501254654",
    "hash": "9D624F0FD16E03B74AD06965BABB5E9C7D7BA93042AD67EA442AF6E59E3F61657AAA263F8B4E0F9DE3E8A19EA9370361",
    "name": "20210808_130735.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_130918.jpg",
    "timestamp": "1628501252945",
    "filesize": "4447291",
    "document_id": "a5ab9f80-8c23-4b79-a2f0-ccb3d51be1fa",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501252877",
    "last_modified_date": "1628501252890",
    "hash": "154FFA811CA4D6E7BA2E8C16EFE9916492B719EF5F4D28FC4EEE4F6421686A38DFD8F44C14CCB2DD72FB4EB740060216",
    "name": "20210808_130918.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_131712.jpg",
    "timestamp": "1628501250423",
    "filesize": "2401951",
    "document_id": "b132fa1a-7510-4b09-b72e-942c6de1fa05",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501250374",
    "last_modified_date": "1628501250383",
    "hash": "1F910118D2ABD20E3F8B6B707B201BD028F94D5FFB873746E50E01E3B599D1E5B3F49EFA40D1CA9059C66755D8D02D30",
    "name": "20210808_131712.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_131723.mp4",
    "timestamp": "1628501249234",
    "filesize": "10613410",
    "document_id": "a7b98cf6-dc0b-4783-94a3-9dd6385cf467",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501249202",
    "last_modified_date": "1628501281521",
    "hash": "",
    "name": "20210808_131723.mp4",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_132743.mp4",
    "timestamp": "1628501249238",
    "filesize": "12017894",
    "document_id": "f5b703fa-d17e-406a-bad7-1d462f3b3b39",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501249205",
    "last_modified_date": "1628501273672",
    "hash": "",
    "name": "20210808_132743.mp4",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/another word doc.docx",
    "timestamp": "1625014013486",
    "filesize": "11027",
    "document_id": "38cf1c99-cea7-412a-97ec-254b339f3425",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625013991647",
    "last_modified_date": "1625014013475",
    "hash": "4DC8113CE3D83C4E00E605A30BE042EA6A8A9A23B6218DE89CF4A44C296DB66AB65330594D52482D71662E48FB9F31DA",
    "name": "another word doc.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1627605996\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.admin",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/BigTest.txt",
    "timestamp": "1622162114894",
    "filesize": "1073741824",
    "document_id": "c10ddf8e-3200-40e7-9b1b-958919a9672a",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1622162114872",
    "last_modified_date": "1624253361077",
    "hash": "",
    "name": "BigTest.txt",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Chess (3).jpg",
    "timestamp": "1624253433247",
    "filesize": "522119",
    "document_id": "babfa12d-1a6e-4e73-ad08-e62996d7ed37",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1624253433183",
    "last_modified_date": "1624493515253",
    "hash": "67BD9F0E129535690C7519ACAE5F11B27EA10830D42FDFAEF9364C6679F048263A99044167B454FE077DDE98552E25ED",
    "name": "Chess (3).jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.admin"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Does this use Votiro.docx",
    "timestamp": "1625527927553",
    "filesize": "11030",
    "document_id": "dd7e6c21-5f55-4bea-b8ba-296c329c65c3",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625527883377",
    "last_modified_date": "1625527927548",
    "hash": "373BCE467D29492FD78454044FED4A1B37AB0CEECA064B22772919B58A7A61D076BFAAD7849F0E4D8E38EE3554DE9F5C",
    "name": "Does this use Votiro.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1628119906\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.standard",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/en_windows_storage_server_2016_updated_feb_2018_x64_dvd_11636738.iso",
    "timestamp": "1622162214112",
    "filesize": "4782241792",
    "document_id": "bb65abc0-3451-46fb-880e-9ebba36b6c23",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1622162214090",
    "last_modified_date": "1622168181862",
    "hash": "",
    "name": "en_windows_storage_server_2016_updated_feb_2018_x64_dvd_11636738.iso",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/New word doc.docx",
    "timestamp": "1625013957718",
    "filesize": "0",
    "document_id": "c8ee3033-18c5-47ba-927e-669ac03a77f0",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625013957663",
    "last_modified_date": "1625013957712",
    "hash": "99686665937A15C8F0D6C2D61A6EF31382F58E6D8A2F3806F6A01A886BD37BA423833852E354AD660220D186E455C923",
    "name": "New word doc.docx",
    "metadata": null,
    "version": 1,
    "username": "auto.admin",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/report.html",
    "timestamp": "1624409768664",
    "filesize": "99020",
    "document_id": "b410e2c5-b25b-44a6-9097-f82f7c359eab",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1624409768574",
    "last_modified_date": "1624409768600",
    "hash": "CD31381BBF671289E34B660C1526880653F89662023BEF5B0D77D87BDF34DADBD69022FFEE79D47E9382F90437CF4E3F",
    "name": "report.html",
    "metadata": null,
    "version": 1,
    "username": "auto.power"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/suredrop-windows-server-2019.ova",
    "timestamp": "1622172957679",
    "filesize": "13823229952",
    "document_id": "030d19b0-199c-458d-b0e2-3419fdc14a7d",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1622162034430",
    "last_modified_date": "1622182656533",
    "hash": "",
    "name": "suredrop-windows-server-2019.ova",
    "metadata": null,
    "version": 2,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/word 3.docx",
    "timestamp": "1628489566845",
    "filesize": "11016",
    "document_id": "ba85ded5-4f75-4ed9-95e1-bb1f8ca9cbf5",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628489529185",
    "last_modified_date": "1628489566840",
    "hash": "824A22FA4B302D2902D9A0C077F429AAC6AB8B1ABB63047CD5ED5EE7844FD57FFC08F295BE3F890DCD9DE124D0B65883",
    "name": "word 3.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1631081554\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.standard",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/word test.docx",
    "timestamp": "1625014066720",
    "filesize": "11021",
    "document_id": "efba7d20-b239-4fe5-bfb2-f4a2be44b9ea",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625014039910",
    "last_modified_date": "1625014066714",
    "hash": "95B3AA36E6473B2FC12C361FC12F73FD962249D454029186337A4978486F856BDC95BE28A1ADF13B162A42A8EE0FB195",
    "name": "word test.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1627606043\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.admin",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  }
]
--EOF-1628554226472-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/settings?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:58.561+10:00
Request-Begin-Time: 2021-08-10T10:07:58.561+10:00
Request-Time: 2021-08-10T10:07:58.561+10:00
Response-Time: 2021-08-10T10:07:58.649+10:00
End-Time: 2021-08-10T10:07:58.650+10:00
Request-Header-Size: 115
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 4682
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226472-
:method: GET
:path: /rest/settings?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226472-
Response-Header:<<--EOF-1628554226472-
:status: 200
content-type: application/json
content-length: 4682
date: Tue, 10 Aug 2021 00:07:59 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: q1FlzqoFJGKb9sLP2pL5qnhSBFqeVJhsI9zT1rn7GUcWRlWZD5bPsA==


--EOF-1628554226472-
Response-Body:<<--EOF-1628554226472-
{
  "admin_email": "admin@suredrop.com.au",
  "company_email": "admin@suredrop.com.au",
  "admin_mobile": "",
  "activation_token": "SUREDROP-U1000-S0-15apr2021-15apr2022-P-01:M4EjLL/XTybwWOjZTI5/NrQDsJMdr8DAdshzzau3BUUvlbBqoL5l9s7nKGqmP2IBoK32Ahk9/+aHIOR6j+VSh/yHFDDNNSpNZk+h653czLTbbodEixGVO9sII0tOFvsoTrXv2UWgZTQ+gLFu3cxy3HuLssXG90+ihfuE2MM61MZu2Yqj/5mr6Rlll7f3vnZWApp2c9xwrFHeRlojkpVNqN1ISKuZnH4x26u8Dljcjdds3c9gmZp6NDLKW5p1MI4sSSGYrrTLE4SxcNrNafxhcjMhNjOGngEAMPMtVCYFYMEZibCqN7Kf8ICj8Lnf1BGyDvZ1VKy7BCGUfnQUyE23MSlt5iywTAf4jxC1R+/F4UlrBli0tRu4PDu4iuM6Hddd/Vle1CiRgayhXG5pYHi2gar1rxJMnowW3DKIxzLuc1iCuz77s74J9to4zFLS5h8X5csiCdhf1x4Nr8JT+I8LvWUVIdmU8FgryVx0AsmSqZul5KsaINHsZfo1sWcxZK4glzH9I3HrwT7KKPTF4qTkNNWM4cblaQ1BV+PZhPHZ3gBVtw7FLNBO/xFmLxU1vAZ9g1ALvbHUb7D6pz8Y0cWFxhmtItVg/goGo1V7v9iusmdUwjh+3HSV6NdlL/HB2ZyfdNNGkzLYNRma7CxcDJxdif7YxZ8k/sbAOzxVdPsvubA=",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "soap_endpoints": "",
  "rest_endpoints": "https://portal.suredrop.dev",
  "version": "2.11.0",
  "opt_access_stats": "true",
  "opt_ad_integration": "true",
  "opt_auditing": "true",
  "opt_device_access": "true",
  "opt_group_access": "true",
  "opt_max_devices_per_user": "999999",
  "opt_max_storage_in_gb": "9999999",
  "opt_max_users": "9999999",
  "opt_storage_access": "true",
  "opt_template_access": "true",
  "opt_user_access": "true",
  "opt_version_history": "true",
  "opt_version_history_days": "365",
  "opt_price_per_user_in_dollars": "0",
  "opt_min_number_of_users": "0",
  "opt_on_premise_allowed": "true",
  "www_portal": "https://portal.suredrop.dev",
  "download_endpoint": "",
  "opt_2fa": "False",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "azure_access_key": "9q86ud8GSduA7UTRr76ZTG4sCGehGwNugjLjXVHOjEI=",
  "opt_azure": "False",
  "kms_type": "",
  "kms_location": "",
  "opt_kms": "",
  "kms_username": "",
  "kms_password": "",
  "kms_id": "",
  "kms_name": "",
  "opt_scan": "False",
  "scan_policy": "{\"PolicyName\":\"SureDrop Alpha\",\"Token\":\"eyJhbGciOiJSUzI1NiIsImtpZCI6IkNEQzIzMDE5QTAxMDg2RjBBMkNFMjM0NkREMTU0NDIxNjA0OTJENkEiLCJ0eXAiOiJKV1QifQ.eyJ1bmlxdWVfbmFtZSI6IlNlbmV0YXMiLCJncm91cHNpZCI6IlZvdGlyb0ludGVybmFsU2VydmljZXMiLCJyb2xlIjoiQWRtaW5pc3RyYXRvciIsImp0aSI6IjY5YTdmMzNlLWNkZTctNDViZC1hMWI1LTA5ZGZhZTk1NTcwYiIsIm5iZiI6MTYyNDU4OTgyOSwiZXhwIjoxNjI1NzYwMDAwLCJpYXQiOjE2MjQ1ODk4Mjl9.k9doapyZrS5iEnbmnKtXD_dwkYt8DAaMXNVOMcYdItebf9CLBXnMRkIB1_razGBUFwD39nLrkuai49hJPc9ey1NIY9b1LyOAQSQBJ08mnT3dU03IJAe2oszKpeLMw9g9D6dxPixopH6c6GxgDI-6PGBscC0sGCwuO26s8mfMFk_EzsfA5c2GWkEGr_UX7EL3PR4-tU5aMqrGh4sG0OaWjgQufVRXqTScmHn8CMB4P2uUrIjmOMDPYnY7FLNWJFMab494p2R4sGZqfQ_dLzR6BJuNnQIkLkMu6SuJhhqGS4yLd0j6bl1YPJbabMokdiN_H4mWTlVsjCXaYS3P7V_Hhg\"}",
  "scan_endpoint": "https://sg.prod.votiro.com/disarmer/api/disarmer/v4",
  "azure_options": "{\"GroupId\":\"69b9a65d-7dfe-468c-8d03-0e3045543a95\",\"SupportDetails\":\"**REPLACE-ME**\"}",
  "company_name": "Winter Is Coming",
  "sql_connection_string": "[hidden]",
  "maintenance": "",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "optSta": "True",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"ClientSecret\":\"b645a256-5625-49d7-b453-377e9e74a95f\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\",\"TokenEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/token\",\"UserInfoEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/userinfo\",\"ConfigEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/.well-known/openid-configuration\",\"RestApiDetails\":{\"Endpoint\":\"https://api.eu.safenetid.com/api/v1/tenants/IZ29RN7ZI9/\",\"Key\":\"7KXNswpgOwdDX3sckiQn1i2cqDDUWx5i\",\"PageSize\":10},\"SupportDetails\":\"Support Admin for SureDrop Alpha - Adrian.Tankard@senetas.com\"}",
  "optLdap": "False",
  "newPurgeDays": "0",
  "opt_my_documents": "3",
  "timestamp": "1628554051434",
  "init": "true",
  "app_version": "2.11.0"
}
--EOF-1628554226472-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/settings?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:07:59.574+10:00
Request-Begin-Time: 2021-08-10T10:07:59.575+10:00
Request-Time: 2021-08-10T10:07:59.575+10:00
Response-Time: 2021-08-10T10:07:59.666+10:00
End-Time: 2021-08-10T10:07:59.667+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 4682
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226473-
:method: GET
:path: /rest/settings?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226473-
Response-Header:<<--EOF-1628554226473-
:status: 200
content-type: application/json
content-length: 4682
date: Tue, 10 Aug 2021 00:08:00 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: bNPIH4EOP8l9YodUzBenaeNHQoGCx51KjciWaJuB_o2Gqf-SYG33kQ==


--EOF-1628554226473-
Response-Body:<<--EOF-1628554226473-
{
  "admin_email": "admin@suredrop.com.au",
  "company_email": "admin@suredrop.com.au",
  "admin_mobile": "",
  "activation_token": "SUREDROP-U1000-S0-15apr2021-15apr2022-P-01:M4EjLL/XTybwWOjZTI5/NrQDsJMdr8DAdshzzau3BUUvlbBqoL5l9s7nKGqmP2IBoK32Ahk9/+aHIOR6j+VSh/yHFDDNNSpNZk+h653czLTbbodEixGVO9sII0tOFvsoTrXv2UWgZTQ+gLFu3cxy3HuLssXG90+ihfuE2MM61MZu2Yqj/5mr6Rlll7f3vnZWApp2c9xwrFHeRlojkpVNqN1ISKuZnH4x26u8Dljcjdds3c9gmZp6NDLKW5p1MI4sSSGYrrTLE4SxcNrNafxhcjMhNjOGngEAMPMtVCYFYMEZibCqN7Kf8ICj8Lnf1BGyDvZ1VKy7BCGUfnQUyE23MSlt5iywTAf4jxC1R+/F4UlrBli0tRu4PDu4iuM6Hddd/Vle1CiRgayhXG5pYHi2gar1rxJMnowW3DKIxzLuc1iCuz77s74J9to4zFLS5h8X5csiCdhf1x4Nr8JT+I8LvWUVIdmU8FgryVx0AsmSqZul5KsaINHsZfo1sWcxZK4glzH9I3HrwT7KKPTF4qTkNNWM4cblaQ1BV+PZhPHZ3gBVtw7FLNBO/xFmLxU1vAZ9g1ALvbHUb7D6pz8Y0cWFxhmtItVg/goGo1V7v9iusmdUwjh+3HSV6NdlL/HB2ZyfdNNGkzLYNRma7CxcDJxdif7YxZ8k/sbAOzxVdPsvubA=",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "soap_endpoints": "",
  "rest_endpoints": "https://portal.suredrop.dev",
  "version": "2.11.0",
  "opt_access_stats": "true",
  "opt_ad_integration": "true",
  "opt_auditing": "true",
  "opt_device_access": "true",
  "opt_group_access": "true",
  "opt_max_devices_per_user": "999999",
  "opt_max_storage_in_gb": "9999999",
  "opt_max_users": "9999999",
  "opt_storage_access": "true",
  "opt_template_access": "true",
  "opt_user_access": "true",
  "opt_version_history": "true",
  "opt_version_history_days": "365",
  "opt_price_per_user_in_dollars": "0",
  "opt_min_number_of_users": "0",
  "opt_on_premise_allowed": "true",
  "www_portal": "https://portal.suredrop.dev",
  "download_endpoint": "",
  "opt_2fa": "False",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "azure_access_key": "9q86ud8GSduA7UTRr76ZTG4sCGehGwNugjLjXVHOjEI=",
  "opt_azure": "False",
  "kms_type": "",
  "kms_location": "",
  "opt_kms": "",
  "kms_username": "",
  "kms_password": "",
  "kms_id": "",
  "kms_name": "",
  "opt_scan": "False",
  "scan_policy": "{\"PolicyName\":\"SureDrop Alpha\",\"Token\":\"eyJhbGciOiJSUzI1NiIsImtpZCI6IkNEQzIzMDE5QTAxMDg2RjBBMkNFMjM0NkREMTU0NDIxNjA0OTJENkEiLCJ0eXAiOiJKV1QifQ.eyJ1bmlxdWVfbmFtZSI6IlNlbmV0YXMiLCJncm91cHNpZCI6IlZvdGlyb0ludGVybmFsU2VydmljZXMiLCJyb2xlIjoiQWRtaW5pc3RyYXRvciIsImp0aSI6IjY5YTdmMzNlLWNkZTctNDViZC1hMWI1LTA5ZGZhZTk1NTcwYiIsIm5iZiI6MTYyNDU4OTgyOSwiZXhwIjoxNjI1NzYwMDAwLCJpYXQiOjE2MjQ1ODk4Mjl9.k9doapyZrS5iEnbmnKtXD_dwkYt8DAaMXNVOMcYdItebf9CLBXnMRkIB1_razGBUFwD39nLrkuai49hJPc9ey1NIY9b1LyOAQSQBJ08mnT3dU03IJAe2oszKpeLMw9g9D6dxPixopH6c6GxgDI-6PGBscC0sGCwuO26s8mfMFk_EzsfA5c2GWkEGr_UX7EL3PR4-tU5aMqrGh4sG0OaWjgQufVRXqTScmHn8CMB4P2uUrIjmOMDPYnY7FLNWJFMab494p2R4sGZqfQ_dLzR6BJuNnQIkLkMu6SuJhhqGS4yLd0j6bl1YPJbabMokdiN_H4mWTlVsjCXaYS3P7V_Hhg\"}",
  "scan_endpoint": "https://sg.prod.votiro.com/disarmer/api/disarmer/v4",
  "azure_options": "{\"GroupId\":\"69b9a65d-7dfe-468c-8d03-0e3045543a95\",\"SupportDetails\":\"**REPLACE-ME**\"}",
  "company_name": "Winter Is Coming",
  "sql_connection_string": "[hidden]",
  "maintenance": "",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "optSta": "True",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"ClientSecret\":\"b645a256-5625-49d7-b453-377e9e74a95f\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\",\"TokenEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/token\",\"UserInfoEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/userinfo\",\"ConfigEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/.well-known/openid-configuration\",\"RestApiDetails\":{\"Endpoint\":\"https://api.eu.safenetid.com/api/v1/tenants/IZ29RN7ZI9/\",\"Key\":\"7KXNswpgOwdDX3sckiQn1i2cqDDUWx5i\",\"PageSize\":10},\"SupportDetails\":\"Support Admin for SureDrop Alpha - Adrian.Tankard@senetas.com\"}",
  "optLdap": "False",
  "newPurgeDays": "0",
  "opt_my_documents": "3",
  "timestamp": "1628554052440",
  "init": "true",
  "app_version": "2.11.0"
}
--EOF-1628554226473-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/settings?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:00.562+10:00
Request-Begin-Time: 2021-08-10T10:08:00.563+10:00
Request-Time: 2021-08-10T10:08:00.563+10:00
Response-Time: 2021-08-10T10:08:00.630+10:00
End-Time: 2021-08-10T10:08:00.631+10:00
Request-Header-Size: 69
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 4682
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226473-
:method: GET
:path: /rest/settings?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226473-
Response-Header:<<--EOF-1628554226473-
:status: 200
content-type: application/json
content-length: 4682
date: Tue, 10 Aug 2021 00:08:01 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 33yeLPt21eQyRVfolG5bs1TIai42c37alpIL0itxBc4enigmIsQTTw==


--EOF-1628554226473-
Response-Body:<<--EOF-1628554226473-
{
  "admin_email": "admin@suredrop.com.au",
  "company_email": "admin@suredrop.com.au",
  "admin_mobile": "",
  "activation_token": "SUREDROP-U1000-S0-15apr2021-15apr2022-P-01:M4EjLL/XTybwWOjZTI5/NrQDsJMdr8DAdshzzau3BUUvlbBqoL5l9s7nKGqmP2IBoK32Ahk9/+aHIOR6j+VSh/yHFDDNNSpNZk+h653czLTbbodEixGVO9sII0tOFvsoTrXv2UWgZTQ+gLFu3cxy3HuLssXG90+ihfuE2MM61MZu2Yqj/5mr6Rlll7f3vnZWApp2c9xwrFHeRlojkpVNqN1ISKuZnH4x26u8Dljcjdds3c9gmZp6NDLKW5p1MI4sSSGYrrTLE4SxcNrNafxhcjMhNjOGngEAMPMtVCYFYMEZibCqN7Kf8ICj8Lnf1BGyDvZ1VKy7BCGUfnQUyE23MSlt5iywTAf4jxC1R+/F4UlrBli0tRu4PDu4iuM6Hddd/Vle1CiRgayhXG5pYHi2gar1rxJMnowW3DKIxzLuc1iCuz77s74J9to4zFLS5h8X5csiCdhf1x4Nr8JT+I8LvWUVIdmU8FgryVx0AsmSqZul5KsaINHsZfo1sWcxZK4glzH9I3HrwT7KKPTF4qTkNNWM4cblaQ1BV+PZhPHZ3gBVtw7FLNBO/xFmLxU1vAZ9g1ALvbHUb7D6pz8Y0cWFxhmtItVg/goGo1V7v9iusmdUwjh+3HSV6NdlL/HB2ZyfdNNGkzLYNRma7CxcDJxdif7YxZ8k/sbAOzxVdPsvubA=",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "soap_endpoints": "",
  "rest_endpoints": "https://portal.suredrop.dev",
  "version": "2.11.0",
  "opt_access_stats": "true",
  "opt_ad_integration": "true",
  "opt_auditing": "true",
  "opt_device_access": "true",
  "opt_group_access": "true",
  "opt_max_devices_per_user": "999999",
  "opt_max_storage_in_gb": "9999999",
  "opt_max_users": "9999999",
  "opt_storage_access": "true",
  "opt_template_access": "true",
  "opt_user_access": "true",
  "opt_version_history": "true",
  "opt_version_history_days": "365",
  "opt_price_per_user_in_dollars": "0",
  "opt_min_number_of_users": "0",
  "opt_on_premise_allowed": "true",
  "www_portal": "https://portal.suredrop.dev",
  "download_endpoint": "",
  "opt_2fa": "False",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "azure_access_key": "9q86ud8GSduA7UTRr76ZTG4sCGehGwNugjLjXVHOjEI=",
  "opt_azure": "False",
  "kms_type": "",
  "kms_location": "",
  "opt_kms": "",
  "kms_username": "",
  "kms_password": "",
  "kms_id": "",
  "kms_name": "",
  "opt_scan": "False",
  "scan_policy": "{\"PolicyName\":\"SureDrop Alpha\",\"Token\":\"eyJhbGciOiJSUzI1NiIsImtpZCI6IkNEQzIzMDE5QTAxMDg2RjBBMkNFMjM0NkREMTU0NDIxNjA0OTJENkEiLCJ0eXAiOiJKV1QifQ.eyJ1bmlxdWVfbmFtZSI6IlNlbmV0YXMiLCJncm91cHNpZCI6IlZvdGlyb0ludGVybmFsU2VydmljZXMiLCJyb2xlIjoiQWRtaW5pc3RyYXRvciIsImp0aSI6IjY5YTdmMzNlLWNkZTctNDViZC1hMWI1LTA5ZGZhZTk1NTcwYiIsIm5iZiI6MTYyNDU4OTgyOSwiZXhwIjoxNjI1NzYwMDAwLCJpYXQiOjE2MjQ1ODk4Mjl9.k9doapyZrS5iEnbmnKtXD_dwkYt8DAaMXNVOMcYdItebf9CLBXnMRkIB1_razGBUFwD39nLrkuai49hJPc9ey1NIY9b1LyOAQSQBJ08mnT3dU03IJAe2oszKpeLMw9g9D6dxPixopH6c6GxgDI-6PGBscC0sGCwuO26s8mfMFk_EzsfA5c2GWkEGr_UX7EL3PR4-tU5aMqrGh4sG0OaWjgQufVRXqTScmHn8CMB4P2uUrIjmOMDPYnY7FLNWJFMab494p2R4sGZqfQ_dLzR6BJuNnQIkLkMu6SuJhhqGS4yLd0j6bl1YPJbabMokdiN_H4mWTlVsjCXaYS3P7V_Hhg\"}",
  "scan_endpoint": "https://sg.prod.votiro.com/disarmer/api/disarmer/v4",
  "azure_options": "{\"GroupId\":\"69b9a65d-7dfe-468c-8d03-0e3045543a95\",\"SupportDetails\":\"**REPLACE-ME**\"}",
  "company_name": "Winter Is Coming",
  "sql_connection_string": "[hidden]",
  "maintenance": "",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "optSta": "True",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"ClientSecret\":\"b645a256-5625-49d7-b453-377e9e74a95f\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\",\"TokenEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/token\",\"UserInfoEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/userinfo\",\"ConfigEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/.well-known/openid-configuration\",\"RestApiDetails\":{\"Endpoint\":\"https://api.eu.safenetid.com/api/v1/tenants/IZ29RN7ZI9/\",\"Key\":\"7KXNswpgOwdDX3sckiQn1i2cqDDUWx5i\",\"PageSize\":10},\"SupportDetails\":\"Support Admin for SureDrop Alpha - Adrian.Tankard@senetas.com\"}",
  "optLdap": "False",
  "newPurgeDays": "0",
  "opt_my_documents": "3",
  "timestamp": "1628554053424",
  "init": "true",
  "app_version": "2.11.0"
}
--EOF-1628554226473-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/get_summary_stats?prefix=Winter+Is+Coming&target_username=administrator&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:00.572+10:00
Request-Begin-Time: 2021-08-10T10:08:00.573+10:00
Request-Time: 2021-08-10T10:08:00.573+10:00
Response-Time: 2021-08-10T10:08:00.643+10:00
End-Time: 2021-08-10T10:08:00.644+10:00
Request-Header-Size: 142
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 619
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226473-
:method: GET
:path: /rest/get_summary_stats?prefix=Winter+Is+Coming&target_username=administrator&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226473-
Response-Header:<<--EOF-1628554226473-
:status: 200
content-type: application/json
content-length: 619
date: Tue, 10 Aug 2021 00:08:01 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: dfvHfRmB0W9FIO4hDXRX77darDI8dPCIfs_bT9hGYVdtH2FgX97Vzg==


--EOF-1628554226473-
Response-Body:<<--EOF-1628554226473-
[
  {
    "sort": "1",
    "name": "Group Memberships",
    "value": "4",
    "display": "1"
  },
  {
    "sort": "2",
    "name": "Groups Owned",
    "value": "4",
    "display": "1"
  },
  {
    "sort": "3",
    "name": "Storage Used",
    "value": "8945975415",
    "display": "1"
  },
  {
    "sort": "4",
    "name": "Documents Uploaded",
    "value": "28",
    "display": "1"
  },
  {
    "sort": "5",
    "name": "Total Filesize",
    "value": "64554179078",
    "display": "1"
  },
  {
    "sort": "6",
    "name": "Active Users",
    "value": "11",
    "display": "1"
  }
]
--EOF-1628554226473-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/activation?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:00.647+10:00
Request-Begin-Time: 2021-08-10T10:08:00.647+10:00
Request-Time: 2021-08-10T10:08:00.647+10:00
Response-Time: 2021-08-10T10:08:00.705+10:00
End-Time: 2021-08-10T10:08:00.705+10:00
Request-Header-Size: 116
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 187
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226473-
:method: GET
:path: /rest/activation?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226473-
Response-Header:<<--EOF-1628554226473-
:status: 200
content-type: application/json
content-length: 187
date: Tue, 10 Aug 2021 00:08:01 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: Cx6_FFngfKKCenb5dkg6_ixXcoWHgaeQKyr5Lqcl7aDmrQU-dJVVpw==


--EOF-1628554226473-
Response-Body:<<--EOF-1628554226473-
{
  "distributer": "SUREDROP",
  "users": "1000",
  "storage": "0",
  "start_date": "15apr2021",
  "end_date": "15apr2022",
  "type": "P",
  "num": "01",
  "signature": "Valid"
}
--EOF-1628554226473-

Method: POST
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/group?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:16.176+10:00
Request-Begin-Time: 2021-08-10T10:08:16.177+10:00
Request-Time: 2021-08-10T10:08:16.178+10:00
Response-Time: 2021-08-10T10:08:16.400+10:00
End-Time: 2021-08-10T10:08:16.400+10:00
Request-Header-Size: 145
Response-Header-Size: 715
Request-Body-Size: 78
Response-Body-Size: 80
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226473-
:method: POST
:path: /rest/group?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json, text/plain, */*
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
content-type: text/plain;charset=UTF-8
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
content-length: 78
origin: https://portal.suredrop.dev
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226473-
Response-Header:<<--EOF-1628554226474-
:status: 200
content-type: application/json
content-length: 80
date: Tue, 10 Aug 2021 00:08:16 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-origin: https://portal.suredrop.dev
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 64fvNqeBqWAJK4pnY3HCtxgN2-pm9CwQsTYNlPhqYr7_TL97wSkysw==


--EOF-1628554226474-
Request-Body:<<--EOF-1628554226474-
{"name":"This is a new group","storage":["Backup","Primary"],"description":""}
--EOF-1628554226474-
Response-Body:<<--EOF-1628554226474-
{
  "error": "noerror",
  "groupId": "3d529494-2048-4923-8f01-e5a7179f82e4"
}
--EOF-1628554226474-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/groups?prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:16.404+10:00
Request-Begin-Time: 2021-08-10T10:08:16.405+10:00
Request-Time: 2021-08-10T10:08:16.405+10:00
Response-Time: 2021-08-10T10:08:16.652+10:00
End-Time: 2021-08-10T10:08:16.653+10:00
Request-Header-Size: 81
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 3622
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226474-
:method: GET
:path: /rest/groups?prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226474-
Response-Header:<<--EOF-1628554226474-
:status: 200
content-type: application/json
content-length: 3622
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: xrlR7jHiLcE0bJ3Rxx-lotanoxW79Oe8DQ2vvMHH5-_S8ynshZLr4w==


--EOF-1628554226474-
Response-Body:<<--EOF-1628554226474-
[
  {
    "group": "57897d5a-2d5d-4638-abbb-7e08d92094e3",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Auto",
    "templates": "Office 365"
  },
  {
    "group": "ed3a4a49-7cfc-4ca0-b8ef-ff9dbd5b6fc4",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Auto Admin",
    "templates": ""
  },
  {
    "group": "36c2de3a-d4d2-4126-b788-634cbf66cba8",
    "status": "ACTIVATED",
    "admin": "auto.forensic",
    "description": "Automation test",
    "unique_id": "Auto Forensic",
    "templates": ""
  },
  {
    "group": "324093cb-3536-4f22-aa69-a7aeccb56fc9",
    "status": "ACTIVATED",
    "admin": "auto.power",
    "description": "Automation test",
    "unique_id": "Auto Power",
    "templates": ""
  },
  {
    "group": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17:4232965b-4ec9-47fe-a8b1-dde5a6745713",
    "status": "DEACTIVATED",
    "admin": "administrator",
    "description": "Testing Azure AD Sync",
    "unique_id": "Devam",
    "templates": ""
  },
  {
    "group": "d377d46f-95bc-48c6-93f3-6778f3108ab5",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Disabled Admin",
    "templates": ""
  },
  {
    "group": "94febafd-2417-48db-8d32-f86e511e3004",
    "status": "ACTIVATED",
    "admin": "auto.forensic",
    "description": "Automation test",
    "unique_id": "Disabled Forensic",
    "templates": ""
  },
  {
    "group": "46423d88-d263-435a-9700-6186cd77e6bc",
    "status": "ACTIVATED",
    "admin": "auto.power",
    "description": "Automation test",
    "unique_id": "Disabled Power",
    "templates": ""
  },
  {
    "group": "d934a242-72e4-427b-ae8f-2f63fac46a07",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "Group Pro",
    "templates": ""
  },
  {
    "group": "4194D1706ED1F408D5E02D672777019F4D5385C766A8C6CA8ACBA3167D36A7B9",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "A group where users usually store their personal documents.",
    "unique_id": "My Documents",
    "templates": "Office 365"
  },
  {
    "group": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17:886caae9-5c40-464c-b29f-6a782f359279",
    "status": "DEACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "PasswordRest",
    "templates": ""
  },
  {
    "group": "733625a6-7262-4889-a5e7-8b5d9be2fd6b",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "test",
    "templates": "Office 365"
  },
  {
    "group": "7885b2f7-b967-4793-8e5c-36bc114a0655",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "Thales Sales Engineering Share",
    "templates": ""
  },
  {
    "group": "3d529494-2048-4923-8f01-e5a7179f82e4",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "This is a new group",
    "templates": ""
  },
  {
    "group": "0e817363-9197-4213-8de3-667998c9613f",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "{\"description\":\"\",\"numDaysDeleted\":0,\"numDaysExpiry\":\"10\"}",
    "unique_id": "ttttttt ttttt",
    "templates": ""
  },
  {
    "group": "6e3a464d-355e-45d5-a165-904dde579af8",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "",
    "unique_id": "Votiro",
    "templates": ""
  }
]
--EOF-1628554226474-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:16.583+10:00
Request-Begin-Time: 2021-08-10T10:08:16.583+10:00
Request-Time: 2021-08-10T10:08:16.584+10:00
Response-Time: 2021-08-10T10:08:16.636+10:00
End-Time: 2021-08-10T10:08:16.636+10:00
Request-Header-Size: 116
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 178
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226474-
:method: GET
:path: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226474-
Response-Header:<<--EOF-1628554226474-
:status: 200
content-type: application/json
content-length: 178
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 3CyZ4_PMyBQEpL6fqexUJtlL59E5FNfLHOVqTIZIG0r6-Dxw4plNrw==


--EOF-1628554226474-
Response-Body:<<--EOF-1628554226474-
{
  "navbarPinned": true,
  "username": "administrator",
  "FailedLoginAttempt": {
    "failed": 0,
    "maxRetries": 5
  },
  "shadow": "",
  "navbarCollapsed": false
}
--EOF-1628554226474-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/pinga?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:16.583+10:00
Request-Begin-Time: 2021-08-10T10:08:16.583+10:00
Request-Time: 2021-08-10T10:08:16.584+10:00
Response-Time: 2021-08-10T10:08:16.638+10:00
End-Time: 2021-08-10T10:08:16.639+10:00
Request-Header-Size: 113
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 17
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226474-
:method: GET
:path: /rest/pinga?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226474-
Response-Header:<<--EOF-1628554226474-
:status: 200
content-type: application/json
content-length: 17
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: YiLIvCsKUF22UQvYQcSNo1FpoOFihDZcyHfYrarW38IzqKZc3CTA_w==


--EOF-1628554226474-
Response-Body:<<--EOF-1628554226474-
{"pinga":"ponga"}
--EOF-1628554226474-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/group/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.139+10:00
Request-Begin-Time: 2021-08-10T10:08:17.140+10:00
Request-Time: 2021-08-10T10:08:17.140+10:00
Response-Time: 2021-08-10T10:08:17.209+10:00
End-Time: 2021-08-10T10:08:17.210+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 183
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226475-
:method: GET
:path: /rest/group/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226475-
Response-Header:<<--EOF-1628554226475-
:status: 200
content-type: application/json
content-length: 183
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 7HK8zpeg9J3NiPiZrF-7WFtlxIEMkGnFiOJuCOfthlsk76Glvgyleg==


--EOF-1628554226475-
Response-Body:<<--EOF-1628554226475-
{
  "admin": "auto.admin",
  "copies": "2",
  "secure": "no",
  "group_status": "ACTIVATED",
  "lifetime": "NEVER",
  "unique_id": "Auto",
  "description": "Automation test"
}
--EOF-1628554226475-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.200+10:00
Request-Begin-Time: 2021-08-10T10:08:17.201+10:00
Request-Time: 2021-08-10T10:08:17.201+10:00
Response-Time: 2021-08-10T10:08:17.279+10:00
End-Time: 2021-08-10T10:08:17.280+10:00
Request-Header-Size: 113
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 514
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226475-
:method: GET
:path: /rest/user?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226475-
Response-Header:<<--EOF-1628554226475-
:status: 200
content-type: application/json
content-length: 514
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 8XltlT8VVu3Iu_f_C2gNi9oSnQ1XhVApyHQPs43bUffu_YL-ye2f9A==


--EOF-1628554226475-
Response-Body:<<--EOF-1628554226475-
{
  "level": "3",
  "roles": {
    "Restricted": true,
    "Standard": true,
    "Power": true,
    "Admin": true,
    "Forensic": true
  },
  "has_password": "true",
  "two_factor": "none",
  "source": "local",
  "timestamp": "1627959777526",
  "first_name": "admin",
  "last_name": "admin",
  "email": "admin@suredrop.com.au",
  "mobile": "+",
  "plan": "",
  "paid": "",
  "group_name": "_users",
  "unique_id": "0000000000000000",
  "status": "ACTIVATED",
  "username": "administrator"
}
--EOF-1628554226475-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.200+10:00
Request-Begin-Time: 2021-08-10T10:08:17.201+10:00
Request-Time: 2021-08-10T10:08:17.201+10:00
Response-Time: 2021-08-10T10:08:17.276+10:00
End-Time: 2021-08-10T10:08:17.276+10:00
Request-Header-Size: 113
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 399
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226475-
:method: GET
:path: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226475-
Response-Header:<<--EOF-1628554226475-
:status: 200
content-type: application/json
content-length: 399
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: xWKvtoJz8K_ZXjGGbZ8btNQNRONDMmxiE1IKW9wzMchLzdTswPJ99A==


--EOF-1628554226475-
Response-Body:<<--EOF-1628554226475-
[
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup",
    "status": "Online - Writable",
    "ip_address": "http://storage-server-backup",
    "public_ip_address": ""
  },
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary",
    "status": "Online - Writable",
    "ip_address": "http://storage-server",
    "public_ip_address": ""
  }
]
--EOF-1628554226475-

Method: POST
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.212+10:00
Request-Begin-Time: 2021-08-10T10:08:17.213+10:00
Request-Time: 2021-08-10T10:08:17.213+10:00
Response-Time: 2021-08-10T10:08:17.268+10:00
End-Time: 2021-08-10T10:08:17.269+10:00
Request-Header-Size: 122
Response-Header-Size: 714
Request-Body-Size: 133
Response-Body-Size: 19
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226475-
:method: POST
:path: /rest/user/data?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json, text/plain, */*
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
content-type: text/plain;charset=UTF-8
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
content-length: 133
origin: https://portal.suredrop.dev
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226475-
Response-Header:<<--EOF-1628554226475-
:status: 200
content-type: application/json
content-length: 19
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-origin: https://portal.suredrop.dev
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: U0ocBa-tPA1nEup7aCzdWBtJXz9Aq8dehnJPg0BsXVgHFrcgo9WGsA==


--EOF-1628554226475-
Request-Body:<<--EOF-1628554226475-
{"navbarPinned":true,"username":"administrator","FailedLoginAttempt":{"failed":0,"maxRetries":5},"shadow":"","navbarCollapsed":false}
--EOF-1628554226475-
Response-Body:<<--EOF-1628554226475-
{"error":"noerror"}
--EOF-1628554226475-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/members/57897d5a-2d5d-4638-abbb-7e08d92094e3/users?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.249+10:00
Request-Begin-Time: 2021-08-10T10:08:17.249+10:00
Request-Time: 2021-08-10T10:08:17.249+10:00
Response-Time: 2021-08-10T10:08:17.304+10:00
End-Time: 2021-08-10T10:08:17.304+10:00
Request-Header-Size: 69
Response-Header-Size: 676
Request-Body-Size: 0
Response-Body-Size: 1287
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226475-
:method: GET
:path: /rest/members/57897d5a-2d5d-4638-abbb-7e08d92094e3/users?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226475-
Response-Header:<<--EOF-1628554226475-
:status: 200
content-type: application/json
content-length: 1287
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: B6HCcadDJxkSyZuVTQqWP5Puujy2H8HdpQYY1k-2JLzp_0Jp_W__CQ==


--EOF-1628554226475-
Response-Body:<<--EOF-1628554226476-
[
  {
    "username": "adrian",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+"
  },
  {
    "username": "adrian.tankard@suredrop.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@suredrop.com.au",
    "mobile": "+"
  },
  {
    "username": "auto.admin",
    "first_name": "Auto",
    "last_name": "Admin",
    "initials": "AA",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.forensic",
    "first_name": "auto",
    "last_name": "forensic",
    "initials": "AF",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.power",
    "first_name": "auto",
    "last_name": "power",
    "initials": "AP",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.restricted",
    "first_name": "auto",
    "last_name": "restricted",
    "initials": "AR",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  },
  {
    "username": "auto.standard",
    "first_name": "auto",
    "last_name": "standard",
    "initials": "AS",
    "email": "senetasqa@gmail.com",
    "mobile": ""
  }
]
--EOF-1628554226476-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/folders/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.249+10:00
Request-Begin-Time: 2021-08-10T10:08:17.250+10:00
Request-Time: 2021-08-10T10:08:17.250+10:00
Response-Time: 2021-08-10T10:08:17.359+10:00
End-Time: 2021-08-10T10:08:17.360+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 1427
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226476-
:method: GET
:path: /rest/folders/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226476-
Response-Header:<<--EOF-1628554226476-
:status: 200
content-type: application/json
content-length: 1427
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: mFK_cL8KikJ7oL-vmVntTKFl1UHpp6FZLT4D4O1YsfRYV8Uk2kHOxA==


--EOF-1628554226476-
Response-Body:<<--EOF-1628554226476-
[
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/Import Folder 4",
    "deleted": "no",
    "created_date": "1624919768427",
    "modified_date": "1624926475128",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/Import Folder 4/Chess",
    "deleted": "no",
    "created_date": "1624919759339",
    "modified_date": "1624919776800",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro",
    "deleted": "no",
    "created_date": "1624925196536",
    "modified_date": "1625009529541",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3",
    "deleted": "no",
    "created_date": "1622162034388",
    "modified_date": "1625014271518",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/From Votiro",
    "deleted": "no",
    "created_date": "1624920317867",
    "modified_date": "1624920342563",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Office test",
    "deleted": "no",
    "created_date": "1625014271518",
    "modified_date": "1625014271518",
    "metadata": null
  },
  {
    "folder": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Votiro/2021-06-30",
    "deleted": "no",
    "created_date": "1625009529541",
    "modified_date": "1625009529541",
    "metadata": null
  }
]
--EOF-1628554226476-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/templates/57897d5a-2d5d-4638-abbb-7e08d92094e3/1?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.250+10:00
Request-Begin-Time: 2021-08-10T10:08:17.251+10:00
Request-Time: 2021-08-10T10:08:17.251+10:00
Response-Time: 2021-08-10T10:08:17.334+10:00
End-Time: 2021-08-10T10:08:17.335+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 63
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226476-
:method: GET
:path: /rest/templates/57897d5a-2d5d-4638-abbb-7e08d92094e3/1?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226476-
Response-Header:<<--EOF-1628554226476-
:status: 200
content-type: application/json
content-length: 63
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 0HZL1kZehnivE_tXShJC1cSqlhjeyB5xYVY8pC7zjANkYPUekwZfsA==


--EOF-1628554226476-
Response-Body:<<--EOF-1628554226476-
[
  {
    "name": "Office 365",
    "type": "POLICY"
  }
]
--EOF-1628554226476-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/storage/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.252+10:00
Request-Begin-Time: 2021-08-10T10:08:17.253+10:00
Request-Time: 2021-08-10T10:08:17.253+10:00
Response-Time: 2021-08-10T10:08:17.339+10:00
End-Time: 2021-08-10T10:08:17.340+10:00
Request-Header-Size: 69
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 172
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226476-
:method: GET
:path: /rest/storage/57897d5a-2d5d-4638-abbb-7e08d92094e3?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226476-
Response-Header:<<--EOF-1628554226476-
:status: 200
content-type: application/json
content-length: 172
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 2QY6meQ2oJ2dcLq54SwoDVslL4T6IN6G7OIrm6oyjsj7cUE4qmU0LQ==


--EOF-1628554226476-
Response-Body:<<--EOF-1628554226476-
[
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary"
  },
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup"
  }
]
--EOF-1628554226476-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/templates?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.252+10:00
Request-Begin-Time: 2021-08-10T10:08:17.253+10:00
Request-Time: 2021-08-10T10:08:17.253+10:00
Response-Time: 2021-08-10T10:08:17.381+10:00
End-Time: 2021-08-10T10:08:17.382+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 1808
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226476-
:method: GET
:path: /rest/templates?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226476-
Response-Header:<<--EOF-1628554226476-
:status: 200
content-type: application/json
content-length: 1808
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 61k-gyCpi4vR9Amn2XCmtfilUiLd2qVeWw1uZv-7x3Eo9nShgwHp6g==


--EOF-1628554226476-
Response-Body:<<--EOF-1628554226476-
[
  {
    "name": "Automatically Deflate Files",
    "type": "POLICY",
    "data": "DEFLATE:YES"
  },
  {
    "name": "Disable Sharing",
    "type": "POLICY",
    "data": "SHARING:NO"
  },
  {
    "name": "Expire Group",
    "type": "POLICY",
    "data": "EXPIRE:YYYY:MM:DD{:HH:MM}"
  },
  {
    "name": "ICAP Example",
    "type": "POLICY",
    "data": "{\"endpoint_address\":\"http://endpoint\",\"endpoint_port\":1234,\"service\":\"service\"}"
  },
  {
    "name": "Office 365",
    "type": "POLICY",
    "data": "O365:YES"
  },
  {
    "name": "Read Only",
    "type": "POLICY",
    "data": "READONLY_GROUP:YES"
  },
  {
    "name": "Admin User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,ADMIN:YES"
  },
  {
    "name": "Forensic User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,FORENSIC:YES"
  },
  {
    "name": "Power User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,POWER:YES"
  },
  {
    "name": "Restricted User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,RESTRICTED:YES"
  },
  {
    "name": "Standard User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,STANDARD:YES"
  }
]
--EOF-1628554226476-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/storage?format=cache&prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.253+10:00
Request-Begin-Time: 2021-08-10T10:08:17.253+10:00
Request-Time: 2021-08-10T10:08:17.253+10:00
Response-Time: 2021-08-10T10:08:17.462+10:00
End-Time: 2021-08-10T10:08:17.462+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 47
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226476-
:method: GET
:path: /rest/storage?format=cache&prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226476-
Response-Header:<<--EOF-1628554226476-
:status: 200
content-type: application/json
content-length: 47
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: mSzoQMQyPcVe02ZLkO-mkUNw_p1A2ZMH48DGg4hiF-aFrzHdXvnXkw==


--EOF-1628554226476-
Response-Body:<<--EOF-1628554226477-
{"mesh":"9c0dc742-c4d5-4387-94c1-c5cba01c3933"}
--EOF-1628554226477-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/groups?prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.288+10:00
Request-Begin-Time: 2021-08-10T10:08:17.289+10:00
Request-Time: 2021-08-10T10:08:17.289+10:00
Response-Time: 2021-08-10T10:08:17.396+10:00
End-Time: 2021-08-10T10:08:17.397+10:00
Request-Header-Size: 69
Response-Header-Size: 676
Request-Body-Size: 0
Response-Body-Size: 3622
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226477-
:method: GET
:path: /rest/groups?prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226477-
Response-Header:<<--EOF-1628554226477-
:status: 200
content-type: application/json
content-length: 3622
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: LPSChekA7fgA4t8PRjT9dNPjpBceCBqTLyBjLHIYREXQR0U9hNyKzg==


--EOF-1628554226477-
Response-Body:<<--EOF-1628554226477-
[
  {
    "group": "57897d5a-2d5d-4638-abbb-7e08d92094e3",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Auto",
    "templates": "Office 365"
  },
  {
    "group": "ed3a4a49-7cfc-4ca0-b8ef-ff9dbd5b6fc4",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Auto Admin",
    "templates": ""
  },
  {
    "group": "36c2de3a-d4d2-4126-b788-634cbf66cba8",
    "status": "ACTIVATED",
    "admin": "auto.forensic",
    "description": "Automation test",
    "unique_id": "Auto Forensic",
    "templates": ""
  },
  {
    "group": "324093cb-3536-4f22-aa69-a7aeccb56fc9",
    "status": "ACTIVATED",
    "admin": "auto.power",
    "description": "Automation test",
    "unique_id": "Auto Power",
    "templates": ""
  },
  {
    "group": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17:4232965b-4ec9-47fe-a8b1-dde5a6745713",
    "status": "DEACTIVATED",
    "admin": "administrator",
    "description": "Testing Azure AD Sync",
    "unique_id": "Devam",
    "templates": ""
  },
  {
    "group": "d377d46f-95bc-48c6-93f3-6778f3108ab5",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "Automation test",
    "unique_id": "Disabled Admin",
    "templates": ""
  },
  {
    "group": "94febafd-2417-48db-8d32-f86e511e3004",
    "status": "ACTIVATED",
    "admin": "auto.forensic",
    "description": "Automation test",
    "unique_id": "Disabled Forensic",
    "templates": ""
  },
  {
    "group": "46423d88-d263-435a-9700-6186cd77e6bc",
    "status": "ACTIVATED",
    "admin": "auto.power",
    "description": "Automation test",
    "unique_id": "Disabled Power",
    "templates": ""
  },
  {
    "group": "d934a242-72e4-427b-ae8f-2f63fac46a07",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "Group Pro",
    "templates": ""
  },
  {
    "group": "4194D1706ED1F408D5E02D672777019F4D5385C766A8C6CA8ACBA3167D36A7B9",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "A group where users usually store their personal documents.",
    "unique_id": "My Documents",
    "templates": "Office 365"
  },
  {
    "group": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17:886caae9-5c40-464c-b29f-6a782f359279",
    "status": "DEACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "PasswordRest",
    "templates": ""
  },
  {
    "group": "733625a6-7262-4889-a5e7-8b5d9be2fd6b",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "test",
    "templates": "Office 365"
  },
  {
    "group": "7885b2f7-b967-4793-8e5c-36bc114a0655",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "Thales Sales Engineering Share",
    "templates": ""
  },
  {
    "group": "3d529494-2048-4923-8f01-e5a7179f82e4",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "",
    "unique_id": "This is a new group",
    "templates": ""
  },
  {
    "group": "0e817363-9197-4213-8de3-667998c9613f",
    "status": "ACTIVATED",
    "admin": "administrator",
    "description": "{\"description\":\"\",\"numDaysDeleted\":0,\"numDaysExpiry\":\"10\"}",
    "unique_id": "ttttttt ttttt",
    "templates": ""
  },
  {
    "group": "6e3a464d-355e-45d5-a165-904dde579af8",
    "status": "ACTIVATED",
    "admin": "auto.admin",
    "description": "",
    "unique_id": "Votiro",
    "templates": ""
  }
]
--EOF-1628554226477-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/users?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.427+10:00
Request-Begin-Time: 2021-08-10T10:08:17.428+10:00
Request-Time: 2021-08-10T10:08:17.428+10:00
Response-Time: 2021-08-10T10:08:17.556+10:00
End-Time: 2021-08-10T10:08:17.560+10:00
Request-Header-Size: 69
Response-Header-Size: 677
Request-Body-Size: 0
Response-Body-Size: 12022
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226477-
:method: GET
:path: /rest/users?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226477-
Response-Header:<<--EOF-1628554226477-
:status: 200
content-type: application/json
content-length: 12022
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: _mPWYThXGpZk4kpfLpaWP4Mg2oLniXwcxnxECGGKM0vOm2HyqsHgJQ==


--EOF-1628554226477-
Response-Body:<<--EOF-1628554226477-
[
  {
    "username": "administrator",
    "first_name": "admin",
    "last_name": "admin",
    "initials": "AA",
    "email": "admin@suredrop.com.au",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "adrian",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "adrian.tankard",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "auto.admin",
    "first_name": "Auto",
    "last_name": "Admin",
    "initials": "AA",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true
    }
  },
  {
    "username": "auto.forensic",
    "first_name": "auto",
    "last_name": "forensic",
    "initials": "AF",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "auto.power",
    "first_name": "auto",
    "last_name": "power",
    "initials": "AP",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true
    }
  },
  {
    "username": "auto.restricted",
    "first_name": "auto",
    "last_name": "restricted",
    "initials": "AR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "auto.standard",
    "first_name": "auto",
    "last_name": "standard",
    "initials": "AS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "julian.fay",
    "first_name": "Julian",
    "last_name": "Fay",
    "initials": "JF",
    "email": "julian.fay@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton@mac.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@mac.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "adrian.tankard@suredrop.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@suredrop.com.au",
    "mobile": "+",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "linton.rob@gmail.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "linton.rob@gmail.com",
    "mobile": "+",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "rob.linton@senetas.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "test.restricted",
    "first_name": "test",
    "last_name": "restricted",
    "initials": "TR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "test.standard",
    "first_name": "test",
    "last_name": "Standard",
    "initials": "TS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "ajtankard@yahoo.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "ajtankard@yahoo.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "gauth",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "Chris.Green@suredrop.com.au",
    "first_name": "Chris",
    "last_name": "Green",
    "initials": "CG",
    "email": "Chris.Green@suredrop.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "devam.chakrabarty@senetas.com",
    "first_name": "Devam",
    "last_name": "Chakrabarty",
    "initials": "DC",
    "email": "devam.chakrabarty@senetas.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "Devam.Chakrabarty@suredrop.com.au",
    "first_name": "Devam",
    "last_name": "Chakrabarty",
    "initials": "DC",
    "email": "Devam.Chakrabarty@suredrop.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "password.forensic",
    "first_name": "password",
    "last_name": "forensic",
    "initials": "PF",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "password.restricted",
    "first_name": "password",
    "last_name": "restricted",
    "initials": "PR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "password.standard",
    "first_name": "password",
    "last_name": "standard",
    "initials": "PS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton@senetas.som",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.som",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "rob.linton@suredrop.onmicrosoft.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@suredrop.onmicrosoft.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob@podzy.com",
    "first_name": "r",
    "last_name": "r",
    "initials": "RR",
    "email": "rob@podzy.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "00093ee8-c9a3-4f57-a327-5bf360a65556",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "292a4c4d-ab26-4705-8d50-a8602834b0ae",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "2aa82a56-8efe-4e18-b01a-3e2701a3cc91",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Nyssa.Tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "2eebf3bf-90d4-424f-855d-10e65d63102d",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "adrian.tankard@senetas.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "40ff9366-d7bd-4dd7-92c0-6b8b66013e22",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Mark.Chan@votiro.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "4a8f8bdd-06cd-42aa-8a7a-6600619d4e48",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Leah.Tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "94446ab7-0154-4e14-aa20-bb707c963eb9",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "9dfd2fd0-7f73-402c-b694-cd1b66ccdc43",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Leah.tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "a25bab0a-9c92-43dd-8143-fbdef79768ee",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "leah.tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "ef37f62c-6c39-455c-8585-92fe534f3d26",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "ajtankard@yahoo.com.au",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  }
]
--EOF-1628554226477-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/documents/57897d5a-2d5d-4638-abbb-7e08d92094e3?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.465+10:00
Request-Begin-Time: 2021-08-10T10:08:17.466+10:00
Request-Time: 2021-08-10T10:08:17.466+10:00
Response-Time: 2021-08-10T10:08:17.599+10:00
End-Time: 2021-08-10T10:08:17.603+10:00
Request-Header-Size: 69
Response-Header-Size: 678
Request-Body-Size: 0
Response-Body-Size: 11880
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226477-
:method: GET
:path: /rest/documents/57897d5a-2d5d-4638-abbb-7e08d92094e3?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226477-
Response-Header:<<--EOF-1628554226477-
:status: 200
content-type: application/json
content-length: 11880
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: wsSDqhR8RCnBPuyQyPfrOX2FbOVx_8LrInGfGOZ2ZPSRijGymRTKuw==


--EOF-1628554226477-
Response-Body:<<--EOF-1628554226477-
[
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_130543.jpg",
    "timestamp": "1628501256914",
    "filesize": "3661871",
    "document_id": "04d829da-34c5-43a7-98c9-0c6d5b627c94",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501256835",
    "last_modified_date": "1628501256857",
    "hash": "A76FFB54A307A11E7AD587B8B0CFC28651CFB7C7E44F74181B7EB8E1EB50283B84C021F8BBB725C169B4FE3BADDB9719",
    "name": "20210808_130543.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_130735.jpg",
    "timestamp": "1628501254698",
    "filesize": "3195990",
    "document_id": "87490d9a-050a-483b-8906-5bb241e6c21e",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501254641",
    "last_modified_date": "1628501254654",
    "hash": "9D624F0FD16E03B74AD06965BABB5E9C7D7BA93042AD67EA442AF6E59E3F61657AAA263F8B4E0F9DE3E8A19EA9370361",
    "name": "20210808_130735.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_130918.jpg",
    "timestamp": "1628501252945",
    "filesize": "4447291",
    "document_id": "a5ab9f80-8c23-4b79-a2f0-ccb3d51be1fa",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501252877",
    "last_modified_date": "1628501252890",
    "hash": "154FFA811CA4D6E7BA2E8C16EFE9916492B719EF5F4D28FC4EEE4F6421686A38DFD8F44C14CCB2DD72FB4EB740060216",
    "name": "20210808_130918.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_131712.jpg",
    "timestamp": "1628501250423",
    "filesize": "2401951",
    "document_id": "b132fa1a-7510-4b09-b72e-942c6de1fa05",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501250374",
    "last_modified_date": "1628501250383",
    "hash": "1F910118D2ABD20E3F8B6B707B201BD028F94D5FFB873746E50E01E3B599D1E5B3F49EFA40D1CA9059C66755D8D02D30",
    "name": "20210808_131712.jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_131723.mp4",
    "timestamp": "1628501249234",
    "filesize": "10613410",
    "document_id": "a7b98cf6-dc0b-4783-94a3-9dd6385cf467",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501249202",
    "last_modified_date": "1628501281521",
    "hash": "",
    "name": "20210808_131723.mp4",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/20210808_132743.mp4",
    "timestamp": "1628501249238",
    "filesize": "12017894",
    "document_id": "f5b703fa-d17e-406a-bad7-1d462f3b3b39",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628501249205",
    "last_modified_date": "1628501273672",
    "hash": "",
    "name": "20210808_132743.mp4",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/another word doc.docx",
    "timestamp": "1625014013486",
    "filesize": "11027",
    "document_id": "38cf1c99-cea7-412a-97ec-254b339f3425",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625013991647",
    "last_modified_date": "1625014013475",
    "hash": "4DC8113CE3D83C4E00E605A30BE042EA6A8A9A23B6218DE89CF4A44C296DB66AB65330594D52482D71662E48FB9F31DA",
    "name": "another word doc.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1627605996\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.admin",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/BigTest.txt",
    "timestamp": "1622162114894",
    "filesize": "1073741824",
    "document_id": "c10ddf8e-3200-40e7-9b1b-958919a9672a",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1622162114872",
    "last_modified_date": "1624253361077",
    "hash": "",
    "name": "BigTest.txt",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Chess (3).jpg",
    "timestamp": "1624253433247",
    "filesize": "522119",
    "document_id": "babfa12d-1a6e-4e73-ad08-e62996d7ed37",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1624253433183",
    "last_modified_date": "1624493515253",
    "hash": "67BD9F0E129535690C7519ACAE5F11B27EA10830D42FDFAEF9364C6679F048263A99044167B454FE077DDE98552E25ED",
    "name": "Chess (3).jpg",
    "metadata": null,
    "version": 1,
    "username": "auto.admin"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/Does this use Votiro.docx",
    "timestamp": "1625527927553",
    "filesize": "11030",
    "document_id": "dd7e6c21-5f55-4bea-b8ba-296c329c65c3",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625527883377",
    "last_modified_date": "1625527927548",
    "hash": "373BCE467D29492FD78454044FED4A1B37AB0CEECA064B22772919B58A7A61D076BFAAD7849F0E4D8E38EE3554DE9F5C",
    "name": "Does this use Votiro.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1628119906\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.standard",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/en_windows_storage_server_2016_updated_feb_2018_x64_dvd_11636738.iso",
    "timestamp": "1622162214112",
    "filesize": "4782241792",
    "document_id": "bb65abc0-3451-46fb-880e-9ebba36b6c23",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1622162214090",
    "last_modified_date": "1622168181862",
    "hash": "",
    "name": "en_windows_storage_server_2016_updated_feb_2018_x64_dvd_11636738.iso",
    "metadata": null,
    "version": 1,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/New word doc.docx",
    "timestamp": "1625013957718",
    "filesize": "0",
    "document_id": "c8ee3033-18c5-47ba-927e-669ac03a77f0",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625013957663",
    "last_modified_date": "1625013957712",
    "hash": "99686665937A15C8F0D6C2D61A6EF31382F58E6D8A2F3806F6A01A886BD37BA423833852E354AD660220D186E455C923",
    "name": "New word doc.docx",
    "metadata": null,
    "version": 1,
    "username": "auto.admin",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/report.html",
    "timestamp": "1624409768664",
    "filesize": "99020",
    "document_id": "b410e2c5-b25b-44a6-9097-f82f7c359eab",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1624409768574",
    "last_modified_date": "1624409768600",
    "hash": "CD31381BBF671289E34B660C1526880653F89662023BEF5B0D77D87BDF34DADBD69022FFEE79D47E9382F90437CF4E3F",
    "name": "report.html",
    "metadata": null,
    "version": 1,
    "username": "auto.power"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/suredrop-windows-server-2019.ova",
    "timestamp": "1622172957679",
    "filesize": "13823229952",
    "document_id": "030d19b0-199c-458d-b0e2-3419fdc14a7d",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1622162034430",
    "last_modified_date": "1622182656533",
    "hash": "",
    "name": "suredrop-windows-server-2019.ova",
    "metadata": null,
    "version": 2,
    "username": "auto.standard"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/word 3.docx",
    "timestamp": "1628489566845",
    "filesize": "11016",
    "document_id": "ba85ded5-4f75-4ed9-95e1-bb1f8ca9cbf5",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1628489529185",
    "last_modified_date": "1628489566840",
    "hash": "824A22FA4B302D2902D9A0C077F429AAC6AB8B1ABB63047CD5ED5EE7844FD57FFC08F295BE3F890DCD9DE124D0B65883",
    "name": "word 3.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1631081554\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.standard",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  },
  {
    "url": "/57897d5a-2d5d-4638-abbb-7e08d92094e3/word test.docx",
    "timestamp": "1625014066720",
    "filesize": "11021",
    "document_id": "efba7d20-b239-4fe5-bfb2-f4a2be44b9ea",
    "number_of_blocks": "0",
    "number_of_blocks_uploaded": 0,
    "deleted": "no",
    "created_date": "1625014039910",
    "last_modified_date": "1625014066714",
    "hash": "95B3AA36E6473B2FC12C361FC12F73FD962249D454029186337A4978486F856BDC95BE28A1ADF13B162A42A8EE0FB195",
    "name": "word test.docx",
    "metadata": {
      "UserInfo": "{\"L\":\"1627606043\",\"T\":\"\",\"U\":\"\",\"V\":0}",
      "StorageIp": "http://storage-server",
      "FileSaveInProgress": "False"
    },
    "version": 2,
    "username": "auto.admin",
    "urlsrc": "https://FFC-word-view.officeapps.live.com/wv/wordviewerframe.aspx?<ui=UI_LLCC&><rs=DC_LLCC&><dchat=DISABLE_CHAT&><hid=HOST_SESSION_ID&><sc=SESSION_CONTEXT&><wopisrc=WOPI_SOURCE&><showpagestats=PERFSTATS&><IsLicensedUser=BUSINESS_USER&><actnavid=ACTIVITY_NAVIGATION_ID&>",
    "favIconUrl": "https://c5-word-view-15.cdn.office.net/wv/resources/1033/FavIcon_Word.ico",
    "action": "view"
  }
]
--EOF-1628554226477-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/template/Office%20365?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.477+10:00
Request-Begin-Time: 2021-08-10T10:08:17.477+10:00
Request-Time: 2021-08-10T10:08:17.478+10:00
Response-Time: 2021-08-10T10:08:17.553+10:00
End-Time: 2021-08-10T10:08:17.553+10:00
Request-Header-Size: 69
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 47
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226477-
:method: GET
:path: /rest/template/Office%20365?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226477-
Response-Header:<<--EOF-1628554226477-
:status: 200
content-type: application/json
content-length: 47
date: Tue, 10 Aug 2021 00:08:17 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: vaInLLNFPp_W4lqRD1qAwzlIOR5mr1Nmy6PlTym3mihUQH6p1mZsHQ==


--EOF-1628554226477-
Response-Body:<<--EOF-1628554226477-
{
  "type": "POLICY",
  "data": "O365:YES"
}
--EOF-1628554226477-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/group/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.551+10:00
Request-Begin-Time: 2021-08-10T10:08:17.551+10:00
Request-Time: 2021-08-10T10:08:17.551+10:00
Response-Time: 2021-08-10T10:08:17.631+10:00
End-Time: 2021-08-10T10:08:17.632+10:00
Request-Header-Size: 140
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 186
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226477-
:method: GET
:path: /rest/group/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226477-
Response-Header:<<--EOF-1628554226478-
:status: 200
content-type: application/json
content-length: 186
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 4S1GxCbGSM4vRWiiLYHTGdz2vayUBXpRcMfx_V8u_pl1JPldYhEsYw==


--EOF-1628554226478-
Response-Body:<<--EOF-1628554226478-
{
  "admin": "administrator",
  "copies": "2",
  "secure": "no",
  "group_status": "ACTIVATED",
  "lifetime": "NEVER",
  "unique_id": "This is a new group",
  "description": ""
}
--EOF-1628554226478-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/members/3d529494-2048-4923-8f01-e5a7179f82e4/users?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.816+10:00
Request-Begin-Time: 2021-08-10T10:08:17.817+10:00
Request-Time: 2021-08-10T10:08:17.817+10:00
Response-Time: 2021-08-10T10:08:17.894+10:00
End-Time: 2021-08-10T10:08:17.895+10:00
Request-Header-Size: 145
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 184
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226478-
:method: GET
:path: /rest/members/3d529494-2048-4923-8f01-e5a7179f82e4/users?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226478-
Response-Header:<<--EOF-1628554226478-
:status: 200
content-type: application/json
content-length: 184
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: YTaYLIheoPgvNvUrb3a18cwtUtRDbDggWuQosKaoN65r65VddtoBGA==


--EOF-1628554226478-
Response-Body:<<--EOF-1628554226478-
[
  {
    "username": "administrator",
    "first_name": "admin",
    "last_name": "admin",
    "initials": "AA",
    "email": "admin@suredrop.com.au",
    "mobile": "+"
  }
]
--EOF-1628554226478-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/folders/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.817+10:00
Request-Begin-Time: 2021-08-10T10:08:17.817+10:00
Request-Time: 2021-08-10T10:08:17.818+10:00
Response-Time: 2021-08-10T10:08:17.963+10:00
End-Time: 2021-08-10T10:08:17.964+10:00
Request-Header-Size: 141
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 2
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226478-
:method: GET
:path: /rest/folders/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226478-
Response-Header:<<--EOF-1628554226478-
:status: 200
content-type: application/json
content-length: 2
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: RilAk_cyf7UsRNxKjIP3Zhj34jDtoruNp74ZuSJZ2uMA5yPa9RfJ8A==


--EOF-1628554226478-
Response-Body:<<--EOF-1628554226478-
[]
--EOF-1628554226478-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/templates/3d529494-2048-4923-8f01-e5a7179f82e4/1?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.817+10:00
Request-Begin-Time: 2021-08-10T10:08:17.818+10:00
Request-Time: 2021-08-10T10:08:17.818+10:00
Response-Time: 2021-08-10T10:08:17.938+10:00
End-Time: 2021-08-10T10:08:17.939+10:00
Request-Header-Size: 144
Response-Header-Size: 671
Request-Body-Size: 0
Response-Body-Size: 2
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226478-
:method: GET
:path: /rest/templates/3d529494-2048-4923-8f01-e5a7179f82e4/1?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226478-
Response-Header:<<--EOF-1628554226478-
:status: 200
content-type: application/json
content-length: 2
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: iIMEY9CNneGn33P-mFadHutVYKCkftSDXek0yFtlpuulda_kUJio1Q==


--EOF-1628554226478-
Response-Body:<<--EOF-1628554226478-
[]
--EOF-1628554226478-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/storage/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.818+10:00
Request-Begin-Time: 2021-08-10T10:08:17.818+10:00
Request-Time: 2021-08-10T10:08:17.818+10:00
Response-Time: 2021-08-10T10:08:17.926+10:00
End-Time: 2021-08-10T10:08:17.926+10:00
Request-Header-Size: 156
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 172
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226478-
:method: GET
:path: /rest/storage/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226478-
Response-Header:<<--EOF-1628554226478-
:status: 200
content-type: application/json
content-length: 172
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: gRa6TA8u8BkDQxvYVW-YAcDB_ShOn0R-DYj4PvFN4HI7P2igCeYhdg==


--EOF-1628554226478-
Response-Body:<<--EOF-1628554226478-
[
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary"
  },
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup"
  }
]
--EOF-1628554226478-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.820+10:00
Request-Begin-Time: 2021-08-10T10:08:17.820+10:00
Request-Time: 2021-08-10T10:08:17.821+10:00
Response-Time: 2021-08-10T10:08:17.940+10:00
End-Time: 2021-08-10T10:08:17.941+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 399
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226478-
:method: GET
:path: /rest/mesh?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226478-
Response-Header:<<--EOF-1628554226479-
:status: 200
content-type: application/json
content-length: 399
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 2MEWvEARCKfuZgUwHkZAh59YYX4u39-zLK26RXwKFtcOlBxkMKGfeQ==


--EOF-1628554226479-
Response-Body:<<--EOF-1628554226479-
[
  {
    "id": "876560df-1d5d-463c-bd0f-b08040daeaec",
    "name": "Backup",
    "status": "Online - Writable",
    "ip_address": "http://storage-server-backup",
    "public_ip_address": ""
  },
  {
    "id": "32577efe-e4d2-4ee8-a821-e430938cc65b",
    "name": "Primary",
    "status": "Online - Writable",
    "ip_address": "http://storage-server",
    "public_ip_address": ""
  }
]
--EOF-1628554226479-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/templates?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.820+10:00
Request-Begin-Time: 2021-08-10T10:08:17.821+10:00
Request-Time: 2021-08-10T10:08:17.821+10:00
Response-Time: 2021-08-10T10:08:17.929+10:00
End-Time: 2021-08-10T10:08:17.930+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 1808
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226479-
:method: GET
:path: /rest/templates?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226479-
Response-Header:<<--EOF-1628554226479-
:status: 200
content-type: application/json
content-length: 1808
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: M3u5MOaJfuas4mFpKXJrS-pSJoRpTojEFT4pVqDlmj-tFcF2zx4CFQ==


--EOF-1628554226479-
Response-Body:<<--EOF-1628554226479-
[
  {
    "name": "Automatically Deflate Files",
    "type": "POLICY",
    "data": "DEFLATE:YES"
  },
  {
    "name": "Disable Sharing",
    "type": "POLICY",
    "data": "SHARING:NO"
  },
  {
    "name": "Expire Group",
    "type": "POLICY",
    "data": "EXPIRE:YYYY:MM:DD{:HH:MM}"
  },
  {
    "name": "ICAP Example",
    "type": "POLICY",
    "data": "{\"endpoint_address\":\"http://endpoint\",\"endpoint_port\":1234,\"service\":\"service\"}"
  },
  {
    "name": "Office 365",
    "type": "POLICY",
    "data": "O365:YES"
  },
  {
    "name": "Read Only",
    "type": "POLICY",
    "data": "READONLY_GROUP:YES"
  },
  {
    "name": "Admin User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,ADMIN:YES"
  },
  {
    "name": "Forensic User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,FORENSIC:YES"
  },
  {
    "name": "Power User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,POWER:YES"
  },
  {
    "name": "Restricted User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,RESTRICTED:YES"
  },
  {
    "name": "Standard User",
    "type": "SECURITY",
    "data": "USERS:R,\r\nUSERS:RW,\r\nGROUPS:R,\r\nGROUPS:RW,\r\nSTORAGE:R,\r\nSTORAGE:RW,\r\nTEMPLATES:R,\r\nTEMPLATES:RW,\r\nDEVICES:R,\r\nDEVICES:RW,STANDARD:YES"
  }
]
--EOF-1628554226479-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/storage?format=cache&prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.821+10:00
Request-Begin-Time: 2021-08-10T10:08:17.821+10:00
Request-Time: 2021-08-10T10:08:17.821+10:00
Response-Time: 2021-08-10T10:08:18.011+10:00
End-Time: 2021-08-10T10:08:18.011+10:00
Request-Header-Size: 69
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 47
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226479-
:method: GET
:path: /rest/storage?format=cache&prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226479-
Response-Header:<<--EOF-1628554226479-
:status: 200
content-type: application/json
content-length: 47
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: DSDEo4IeHDGUNN3K1xD3iq3Irgup87D1eXTlo9quHZhKTQ9QpligAA==


--EOF-1628554226479-
Response-Body:<<--EOF-1628554226479-
{"mesh":"d86d5575-92a2-4d48-adf5-96bae33b6121"}
--EOF-1628554226479-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/settings?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.906+10:00
Request-Begin-Time: 2021-08-10T10:08:17.907+10:00
Request-Time: 2021-08-10T10:08:17.907+10:00
Response-Time: 2021-08-10T10:08:17.979+10:00
End-Time: 2021-08-10T10:08:17.981+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 4682
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226479-
:method: GET
:path: /rest/settings?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226479-
Response-Header:<<--EOF-1628554226479-
:status: 200
content-type: application/json
content-length: 4682
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: PorSovsItTcR1RPCKgdBRh6drfUF3gs7wLtmVuvnvhCPxiE19V1lGA==


--EOF-1628554226479-
Response-Body:<<--EOF-1628554226479-
{
  "admin_email": "admin@suredrop.com.au",
  "company_email": "admin@suredrop.com.au",
  "admin_mobile": "",
  "activation_token": "SUREDROP-U1000-S0-15apr2021-15apr2022-P-01:M4EjLL/XTybwWOjZTI5/NrQDsJMdr8DAdshzzau3BUUvlbBqoL5l9s7nKGqmP2IBoK32Ahk9/+aHIOR6j+VSh/yHFDDNNSpNZk+h653czLTbbodEixGVO9sII0tOFvsoTrXv2UWgZTQ+gLFu3cxy3HuLssXG90+ihfuE2MM61MZu2Yqj/5mr6Rlll7f3vnZWApp2c9xwrFHeRlojkpVNqN1ISKuZnH4x26u8Dljcjdds3c9gmZp6NDLKW5p1MI4sSSGYrrTLE4SxcNrNafxhcjMhNjOGngEAMPMtVCYFYMEZibCqN7Kf8ICj8Lnf1BGyDvZ1VKy7BCGUfnQUyE23MSlt5iywTAf4jxC1R+/F4UlrBli0tRu4PDu4iuM6Hddd/Vle1CiRgayhXG5pYHi2gar1rxJMnowW3DKIxzLuc1iCuz77s74J9to4zFLS5h8X5csiCdhf1x4Nr8JT+I8LvWUVIdmU8FgryVx0AsmSqZul5KsaINHsZfo1sWcxZK4glzH9I3HrwT7KKPTF4qTkNNWM4cblaQ1BV+PZhPHZ3gBVtw7FLNBO/xFmLxU1vAZ9g1ALvbHUb7D6pz8Y0cWFxhmtItVg/goGo1V7v9iusmdUwjh+3HSV6NdlL/HB2ZyfdNNGkzLYNRma7CxcDJxdif7YxZ8k/sbAOzxVdPsvubA=",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "soap_endpoints": "",
  "rest_endpoints": "https://portal.suredrop.dev",
  "version": "2.11.0",
  "opt_access_stats": "true",
  "opt_ad_integration": "true",
  "opt_auditing": "true",
  "opt_device_access": "true",
  "opt_group_access": "true",
  "opt_max_devices_per_user": "999999",
  "opt_max_storage_in_gb": "9999999",
  "opt_max_users": "9999999",
  "opt_storage_access": "true",
  "opt_template_access": "true",
  "opt_user_access": "true",
  "opt_version_history": "true",
  "opt_version_history_days": "365",
  "opt_price_per_user_in_dollars": "0",
  "opt_min_number_of_users": "0",
  "opt_on_premise_allowed": "true",
  "www_portal": "https://portal.suredrop.dev",
  "download_endpoint": "",
  "opt_2fa": "False",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "azure_access_key": "9q86ud8GSduA7UTRr76ZTG4sCGehGwNugjLjXVHOjEI=",
  "opt_azure": "False",
  "kms_type": "",
  "kms_location": "",
  "opt_kms": "",
  "kms_username": "",
  "kms_password": "",
  "kms_id": "",
  "kms_name": "",
  "opt_scan": "False",
  "scan_policy": "{\"PolicyName\":\"SureDrop Alpha\",\"Token\":\"eyJhbGciOiJSUzI1NiIsImtpZCI6IkNEQzIzMDE5QTAxMDg2RjBBMkNFMjM0NkREMTU0NDIxNjA0OTJENkEiLCJ0eXAiOiJKV1QifQ.eyJ1bmlxdWVfbmFtZSI6IlNlbmV0YXMiLCJncm91cHNpZCI6IlZvdGlyb0ludGVybmFsU2VydmljZXMiLCJyb2xlIjoiQWRtaW5pc3RyYXRvciIsImp0aSI6IjY5YTdmMzNlLWNkZTctNDViZC1hMWI1LTA5ZGZhZTk1NTcwYiIsIm5iZiI6MTYyNDU4OTgyOSwiZXhwIjoxNjI1NzYwMDAwLCJpYXQiOjE2MjQ1ODk4Mjl9.k9doapyZrS5iEnbmnKtXD_dwkYt8DAaMXNVOMcYdItebf9CLBXnMRkIB1_razGBUFwD39nLrkuai49hJPc9ey1NIY9b1LyOAQSQBJ08mnT3dU03IJAe2oszKpeLMw9g9D6dxPixopH6c6GxgDI-6PGBscC0sGCwuO26s8mfMFk_EzsfA5c2GWkEGr_UX7EL3PR4-tU5aMqrGh4sG0OaWjgQufVRXqTScmHn8CMB4P2uUrIjmOMDPYnY7FLNWJFMab494p2R4sGZqfQ_dLzR6BJuNnQIkLkMu6SuJhhqGS4yLd0j6bl1YPJbabMokdiN_H4mWTlVsjCXaYS3P7V_Hhg\"}",
  "scan_endpoint": "https://sg.prod.votiro.com/disarmer/api/disarmer/v4",
  "azure_options": "{\"GroupId\":\"69b9a65d-7dfe-468c-8d03-0e3045543a95\",\"SupportDetails\":\"**REPLACE-ME**\"}",
  "company_name": "Winter Is Coming",
  "sql_connection_string": "[hidden]",
  "maintenance": "",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "optSta": "True",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"ClientSecret\":\"b645a256-5625-49d7-b453-377e9e74a95f\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\",\"TokenEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/token\",\"UserInfoEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/userinfo\",\"ConfigEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/.well-known/openid-configuration\",\"RestApiDetails\":{\"Endpoint\":\"https://api.eu.safenetid.com/api/v1/tenants/IZ29RN7ZI9/\",\"Key\":\"7KXNswpgOwdDX3sckiQn1i2cqDDUWx5i\",\"PageSize\":10},\"SupportDetails\":\"Support Admin for SureDrop Alpha - Adrian.Tankard@senetas.com\"}",
  "optLdap": "False",
  "newPurgeDays": "0",
  "opt_my_documents": "3",
  "timestamp": "1628554070769",
  "init": "true",
  "app_version": "2.11.0"
}
--EOF-1628554226479-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/users?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:17.941+10:00
Request-Begin-Time: 2021-08-10T10:08:17.942+10:00
Request-Time: 2021-08-10T10:08:17.943+10:00
Response-Time: 2021-08-10T10:08:18.061+10:00
End-Time: 2021-08-10T10:08:18.065+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 12022
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226479-
:method: GET
:path: /rest/users?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226479-
Response-Header:<<--EOF-1628554226479-
:status: 200
content-type: application/json
content-length: 12022
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: poodVow_cQRaiB_j-vgpaiZd85rHyfF8uv9hLwT2-1RiVmLvQ7GRSw==


--EOF-1628554226479-
Response-Body:<<--EOF-1628554226479-
[
  {
    "username": "administrator",
    "first_name": "admin",
    "last_name": "admin",
    "initials": "AA",
    "email": "admin@suredrop.com.au",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "adrian",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "adrian.tankard",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "auto.admin",
    "first_name": "Auto",
    "last_name": "Admin",
    "initials": "AA",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true
    }
  },
  {
    "username": "auto.forensic",
    "first_name": "auto",
    "last_name": "forensic",
    "initials": "AF",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "auto.power",
    "first_name": "auto",
    "last_name": "power",
    "initials": "AP",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true
    }
  },
  {
    "username": "auto.restricted",
    "first_name": "auto",
    "last_name": "restricted",
    "initials": "AR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "auto.standard",
    "first_name": "auto",
    "last_name": "standard",
    "initials": "AS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "julian.fay",
    "first_name": "Julian",
    "last_name": "Fay",
    "initials": "JF",
    "email": "julian.fay@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.com",
    "mobile": "+",
    "status": "ACTIVATED",
    "source": "STA",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton@mac.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@mac.com",
    "mobile": "",
    "status": "ACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "adrian.tankard@suredrop.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "adrian.tankard@suredrop.com.au",
    "mobile": "+",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "linton.rob@gmail.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "linton.rob@gmail.com",
    "mobile": "+",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "rob.linton@senetas.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "test.restricted",
    "first_name": "test",
    "last_name": "restricted",
    "initials": "TR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "test.standard",
    "first_name": "test",
    "last_name": "Standard",
    "initials": "TS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "ACTIVATION REQUEST PENDING",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "ajtankard@yahoo.com.au",
    "first_name": "Adrian",
    "last_name": "Tankard",
    "initials": "AT",
    "email": "ajtankard@yahoo.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "gauth",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "Chris.Green@suredrop.com.au",
    "first_name": "Chris",
    "last_name": "Green",
    "initials": "CG",
    "email": "Chris.Green@suredrop.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "devam.chakrabarty@senetas.com",
    "first_name": "Devam",
    "last_name": "Chakrabarty",
    "initials": "DC",
    "email": "devam.chakrabarty@senetas.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "Devam.Chakrabarty@suredrop.com.au",
    "first_name": "Devam",
    "last_name": "Chakrabarty",
    "initials": "DC",
    "email": "Devam.Chakrabarty@suredrop.com.au",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "password.forensic",
    "first_name": "password",
    "last_name": "forensic",
    "initials": "PF",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true,
      "Standard": true,
      "Power": true,
      "Admin": true,
      "Forensic": true
    }
  },
  {
    "username": "password.restricted",
    "first_name": "password",
    "last_name": "restricted",
    "initials": "PR",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "password.standard",
    "first_name": "password",
    "last_name": "standard",
    "initials": "PS",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob.linton@senetas.som",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@senetas.som",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "rob.linton@suredrop.onmicrosoft.com",
    "first_name": "Rob",
    "last_name": "Linton",
    "initials": "RL",
    "email": "rob.linton@suredrop.onmicrosoft.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "Azure",
    "two_factor": "none",
    "roles": {
      "Restricted": true,
      "Standard": true
    }
  },
  {
    "username": "rob@podzy.com",
    "first_name": "r",
    "last_name": "r",
    "initials": "RR",
    "email": "rob@podzy.com",
    "mobile": "+",
    "status": "DEACTIVATED",
    "source": "local",
    "two_factor": "none",
    "roles": {
      "Restricted": true
    }
  },
  {
    "username": "00093ee8-c9a3-4f57-a327-5bf360a65556",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "292a4c4d-ab26-4705-8d50-a8602834b0ae",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "2aa82a56-8efe-4e18-b01a-3e2701a3cc91",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Nyssa.Tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "2eebf3bf-90d4-424f-855d-10e65d63102d",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "adrian.tankard@senetas.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "40ff9366-d7bd-4dd7-92c0-6b8b66013e22",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Mark.Chan@votiro.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "4a8f8bdd-06cd-42aa-8a7a-6600619d4e48",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Leah.Tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "94446ab7-0154-4e14-aa20-bb707c963eb9",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "senetasqa@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "9dfd2fd0-7f73-402c-b694-cd1b66ccdc43",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "Leah.tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "a25bab0a-9c92-43dd-8143-fbdef79768ee",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "leah.tankard@gmail.com",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  },
  {
    "username": "ef37f62c-6c39-455c-8585-92fe534f3d26",
    "first_name": "",
    "last_name": "",
    "initials": "",
    "email": "ajtankard@yahoo.com.au",
    "mobile": "",
    "status": "EMAIL DESTINATION",
    "source": "SureDrop",
    "two_factor": "",
    "roles": {}
  }
]
--EOF-1628554226479-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/documents/3d529494-2048-4923-8f01-e5a7179f82e4?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:18.029+10:00
Request-Begin-Time: 2021-08-10T10:08:18.030+10:00
Request-Time: 2021-08-10T10:08:18.030+10:00
Response-Time: 2021-08-10T10:08:18.114+10:00
End-Time: 2021-08-10T10:08:18.115+10:00
Request-Header-Size: 162
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 2
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226480-
:method: GET
:path: /rest/documents/3d529494-2048-4923-8f01-e5a7179f82e4?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226480-
Response-Header:<<--EOF-1628554226480-
:status: 200
content-type: application/json
content-length: 2
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: O0DnE-a5KJuMTnqd3MhBsfwPP24q8DiIWt3q7XQLcoOuPiNgSb_7BQ==


--EOF-1628554226480-
Response-Body:<<--EOF-1628554226480-
[]
--EOF-1628554226480-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/settings?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:18.462+10:00
Request-Begin-Time: 2021-08-10T10:08:18.463+10:00
Request-Time: 2021-08-10T10:08:18.463+10:00
Response-Time: 2021-08-10T10:08:18.530+10:00
End-Time: 2021-08-10T10:08:18.531+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 4682
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226480-
:method: GET
:path: /rest/settings?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226480-
Response-Header:<<--EOF-1628554226480-
:status: 200
content-type: application/json
content-length: 4682
date: Tue, 10 Aug 2021 00:08:18 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: FMtAOUUsFrGB1x2BtVjRF4t7dMzS9LjxfcRjFoaknvDok0sPy3D9aA==


--EOF-1628554226480-
Response-Body:<<--EOF-1628554226480-
{
  "admin_email": "admin@suredrop.com.au",
  "company_email": "admin@suredrop.com.au",
  "admin_mobile": "",
  "activation_token": "SUREDROP-U1000-S0-15apr2021-15apr2022-P-01:M4EjLL/XTybwWOjZTI5/NrQDsJMdr8DAdshzzau3BUUvlbBqoL5l9s7nKGqmP2IBoK32Ahk9/+aHIOR6j+VSh/yHFDDNNSpNZk+h653czLTbbodEixGVO9sII0tOFvsoTrXv2UWgZTQ+gLFu3cxy3HuLssXG90+ihfuE2MM61MZu2Yqj/5mr6Rlll7f3vnZWApp2c9xwrFHeRlojkpVNqN1ISKuZnH4x26u8Dljcjdds3c9gmZp6NDLKW5p1MI4sSSGYrrTLE4SxcNrNafxhcjMhNjOGngEAMPMtVCYFYMEZibCqN7Kf8ICj8Lnf1BGyDvZ1VKy7BCGUfnQUyE23MSlt5iywTAf4jxC1R+/F4UlrBli0tRu4PDu4iuM6Hddd/Vle1CiRgayhXG5pYHi2gar1rxJMnowW3DKIxzLuc1iCuz77s74J9to4zFLS5h8X5csiCdhf1x4Nr8JT+I8LvWUVIdmU8FgryVx0AsmSqZul5KsaINHsZfo1sWcxZK4glzH9I3HrwT7KKPTF4qTkNNWM4cblaQ1BV+PZhPHZ3gBVtw7FLNBO/xFmLxU1vAZ9g1ALvbHUb7D6pz8Y0cWFxhmtItVg/goGo1V7v9iusmdUwjh+3HSV6NdlL/HB2ZyfdNNGkzLYNRma7CxcDJxdif7YxZ8k/sbAOzxVdPsvubA=",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "soap_endpoints": "",
  "rest_endpoints": "https://portal.suredrop.dev",
  "version": "2.11.0",
  "opt_access_stats": "true",
  "opt_ad_integration": "true",
  "opt_auditing": "true",
  "opt_device_access": "true",
  "opt_group_access": "true",
  "opt_max_devices_per_user": "999999",
  "opt_max_storage_in_gb": "9999999",
  "opt_max_users": "9999999",
  "opt_storage_access": "true",
  "opt_template_access": "true",
  "opt_user_access": "true",
  "opt_version_history": "true",
  "opt_version_history_days": "365",
  "opt_price_per_user_in_dollars": "0",
  "opt_min_number_of_users": "0",
  "opt_on_premise_allowed": "true",
  "www_portal": "https://portal.suredrop.dev",
  "download_endpoint": "",
  "opt_2fa": "False",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "azure_access_key": "9q86ud8GSduA7UTRr76ZTG4sCGehGwNugjLjXVHOjEI=",
  "opt_azure": "False",
  "kms_type": "",
  "kms_location": "",
  "opt_kms": "",
  "kms_username": "",
  "kms_password": "",
  "kms_id": "",
  "kms_name": "",
  "opt_scan": "False",
  "scan_policy": "{\"PolicyName\":\"SureDrop Alpha\",\"Token\":\"eyJhbGciOiJSUzI1NiIsImtpZCI6IkNEQzIzMDE5QTAxMDg2RjBBMkNFMjM0NkREMTU0NDIxNjA0OTJENkEiLCJ0eXAiOiJKV1QifQ.eyJ1bmlxdWVfbmFtZSI6IlNlbmV0YXMiLCJncm91cHNpZCI6IlZvdGlyb0ludGVybmFsU2VydmljZXMiLCJyb2xlIjoiQWRtaW5pc3RyYXRvciIsImp0aSI6IjY5YTdmMzNlLWNkZTctNDViZC1hMWI1LTA5ZGZhZTk1NTcwYiIsIm5iZiI6MTYyNDU4OTgyOSwiZXhwIjoxNjI1NzYwMDAwLCJpYXQiOjE2MjQ1ODk4Mjl9.k9doapyZrS5iEnbmnKtXD_dwkYt8DAaMXNVOMcYdItebf9CLBXnMRkIB1_razGBUFwD39nLrkuai49hJPc9ey1NIY9b1LyOAQSQBJ08mnT3dU03IJAe2oszKpeLMw9g9D6dxPixopH6c6GxgDI-6PGBscC0sGCwuO26s8mfMFk_EzsfA5c2GWkEGr_UX7EL3PR4-tU5aMqrGh4sG0OaWjgQufVRXqTScmHn8CMB4P2uUrIjmOMDPYnY7FLNWJFMab494p2R4sGZqfQ_dLzR6BJuNnQIkLkMu6SuJhhqGS4yLd0j6bl1YPJbabMokdiN_H4mWTlVsjCXaYS3P7V_Hhg\"}",
  "scan_endpoint": "https://sg.prod.votiro.com/disarmer/api/disarmer/v4",
  "azure_options": "{\"GroupId\":\"69b9a65d-7dfe-468c-8d03-0e3045543a95\",\"SupportDetails\":\"**REPLACE-ME**\"}",
  "company_name": "Winter Is Coming",
  "sql_connection_string": "[hidden]",
  "maintenance": "",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "optSta": "True",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"ClientSecret\":\"b645a256-5625-49d7-b453-377e9e74a95f\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\",\"TokenEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/token\",\"UserInfoEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/userinfo\",\"ConfigEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/.well-known/openid-configuration\",\"RestApiDetails\":{\"Endpoint\":\"https://api.eu.safenetid.com/api/v1/tenants/IZ29RN7ZI9/\",\"Key\":\"7KXNswpgOwdDX3sckiQn1i2cqDDUWx5i\",\"PageSize\":10},\"SupportDetails\":\"Support Admin for SureDrop Alpha - Adrian.Tankard@senetas.com\"}",
  "optLdap": "False",
  "newPurgeDays": "0",
  "opt_my_documents": "3",
  "timestamp": "1628554071322",
  "init": "true",
  "app_version": "2.11.0"
}
--EOF-1628554226480-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/settings?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:19.445+10:00
Request-Begin-Time: 2021-08-10T10:08:19.446+10:00
Request-Time: 2021-08-10T10:08:19.446+10:00
Response-Time: 2021-08-10T10:08:19.524+10:00
End-Time: 2021-08-10T10:08:19.525+10:00
Request-Header-Size: 69
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 4682
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226480-
:method: GET
:path: /rest/settings?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226480-
Response-Header:<<--EOF-1628554226480-
:status: 200
content-type: application/json
content-length: 4682
date: Tue, 10 Aug 2021 00:08:19 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: tlMpqNyovo-GHT--7q889YEUQwE0NgW-MiA-2bYo4TbT734ur-DZKg==


--EOF-1628554226480-
Response-Body:<<--EOF-1628554226480-
{
  "admin_email": "admin@suredrop.com.au",
  "company_email": "admin@suredrop.com.au",
  "admin_mobile": "",
  "activation_token": "SUREDROP-U1000-S0-15apr2021-15apr2022-P-01:M4EjLL/XTybwWOjZTI5/NrQDsJMdr8DAdshzzau3BUUvlbBqoL5l9s7nKGqmP2IBoK32Ahk9/+aHIOR6j+VSh/yHFDDNNSpNZk+h653czLTbbodEixGVO9sII0tOFvsoTrXv2UWgZTQ+gLFu3cxy3HuLssXG90+ihfuE2MM61MZu2Yqj/5mr6Rlll7f3vnZWApp2c9xwrFHeRlojkpVNqN1ISKuZnH4x26u8Dljcjdds3c9gmZp6NDLKW5p1MI4sSSGYrrTLE4SxcNrNafxhcjMhNjOGngEAMPMtVCYFYMEZibCqN7Kf8ICj8Lnf1BGyDvZ1VKy7BCGUfnQUyE23MSlt5iywTAf4jxC1R+/F4UlrBli0tRu4PDu4iuM6Hddd/Vle1CiRgayhXG5pYHi2gar1rxJMnowW3DKIxzLuc1iCuz77s74J9to4zFLS5h8X5csiCdhf1x4Nr8JT+I8LvWUVIdmU8FgryVx0AsmSqZul5KsaINHsZfo1sWcxZK4glzH9I3HrwT7KKPTF4qTkNNWM4cblaQ1BV+PZhPHZ3gBVtw7FLNBO/xFmLxU1vAZ9g1ALvbHUb7D6pz8Y0cWFxhmtItVg/goGo1V7v9iusmdUwjh+3HSV6NdlL/HB2ZyfdNNGkzLYNRma7CxcDJxdif7YxZ8k/sbAOzxVdPsvubA=",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "soap_endpoints": "",
  "rest_endpoints": "https://portal.suredrop.dev",
  "version": "2.11.0",
  "opt_access_stats": "true",
  "opt_ad_integration": "true",
  "opt_auditing": "true",
  "opt_device_access": "true",
  "opt_group_access": "true",
  "opt_max_devices_per_user": "999999",
  "opt_max_storage_in_gb": "9999999",
  "opt_max_users": "9999999",
  "opt_storage_access": "true",
  "opt_template_access": "true",
  "opt_user_access": "true",
  "opt_version_history": "true",
  "opt_version_history_days": "365",
  "opt_price_per_user_in_dollars": "0",
  "opt_min_number_of_users": "0",
  "opt_on_premise_allowed": "true",
  "www_portal": "https://portal.suredrop.dev",
  "download_endpoint": "",
  "opt_2fa": "False",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "azure_access_key": "9q86ud8GSduA7UTRr76ZTG4sCGehGwNugjLjXVHOjEI=",
  "opt_azure": "False",
  "kms_type": "",
  "kms_location": "",
  "opt_kms": "",
  "kms_username": "",
  "kms_password": "",
  "kms_id": "",
  "kms_name": "",
  "opt_scan": "False",
  "scan_policy": "{\"PolicyName\":\"SureDrop Alpha\",\"Token\":\"eyJhbGciOiJSUzI1NiIsImtpZCI6IkNEQzIzMDE5QTAxMDg2RjBBMkNFMjM0NkREMTU0NDIxNjA0OTJENkEiLCJ0eXAiOiJKV1QifQ.eyJ1bmlxdWVfbmFtZSI6IlNlbmV0YXMiLCJncm91cHNpZCI6IlZvdGlyb0ludGVybmFsU2VydmljZXMiLCJyb2xlIjoiQWRtaW5pc3RyYXRvciIsImp0aSI6IjY5YTdmMzNlLWNkZTctNDViZC1hMWI1LTA5ZGZhZTk1NTcwYiIsIm5iZiI6MTYyNDU4OTgyOSwiZXhwIjoxNjI1NzYwMDAwLCJpYXQiOjE2MjQ1ODk4Mjl9.k9doapyZrS5iEnbmnKtXD_dwkYt8DAaMXNVOMcYdItebf9CLBXnMRkIB1_razGBUFwD39nLrkuai49hJPc9ey1NIY9b1LyOAQSQBJ08mnT3dU03IJAe2oszKpeLMw9g9D6dxPixopH6c6GxgDI-6PGBscC0sGCwuO26s8mfMFk_EzsfA5c2GWkEGr_UX7EL3PR4-tU5aMqrGh4sG0OaWjgQufVRXqTScmHn8CMB4P2uUrIjmOMDPYnY7FLNWJFMab494p2R4sGZqfQ_dLzR6BJuNnQIkLkMu6SuJhhqGS4yLd0j6bl1YPJbabMokdiN_H4mWTlVsjCXaYS3P7V_Hhg\"}",
  "scan_endpoint": "https://sg.prod.votiro.com/disarmer/api/disarmer/v4",
  "azure_options": "{\"GroupId\":\"69b9a65d-7dfe-468c-8d03-0e3045543a95\",\"SupportDetails\":\"**REPLACE-ME**\"}",
  "company_name": "Winter Is Coming",
  "sql_connection_string": "[hidden]",
  "maintenance": "",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "optSta": "True",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"ClientSecret\":\"b645a256-5625-49d7-b453-377e9e74a95f\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\",\"TokenEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/token\",\"UserInfoEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/userinfo\",\"ConfigEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/.well-known/openid-configuration\",\"RestApiDetails\":{\"Endpoint\":\"https://api.eu.safenetid.com/api/v1/tenants/IZ29RN7ZI9/\",\"Key\":\"7KXNswpgOwdDX3sckiQn1i2cqDDUWx5i\",\"PageSize\":10},\"SupportDetails\":\"Support Admin for SureDrop Alpha - Adrian.Tankard@senetas.com\"}",
  "optLdap": "False",
  "newPurgeDays": "0",
  "opt_my_documents": "3",
  "timestamp": "1628554072307",
  "init": "true",
  "app_version": "2.11.0"
}
--EOF-1628554226480-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/company?prefix=Winter+Is+Coming
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:26.330+10:00
Request-Begin-Time: 2021-08-10T10:08:26.331+10:00
Request-Time: 2021-08-10T10:08:26.331+10:00
Response-Time: 2021-08-10T10:08:26.422+10:00
End-Time: 2021-08-10T10:08:26.423+10:00
Request-Header-Size: 120
Response-Header-Size: 675
Request-Body-Size: 0
Response-Body-Size: 1305
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226480-
:method: GET
:path: /rest/company?prefix=Winter+Is+Coming
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226480-
Response-Header:<<--EOF-1628554226480-
:status: 200
content-type: application/json
content-length: 1305
date: Tue, 10 Aug 2021 00:08:26 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: WxjugRBcwlJuXVmCTDUfPzXiHVhlCpNeGK87Gceb1hS0l1EES-D20Q==


--EOF-1628554226480-
Response-Body:<<--EOF-1628554226480-
{
  "init": "true",
  "company_name": "Winter Is Coming",
  "storage_tokan": "SureDrop",
  "brandedcompany": "Winter Is Coming",
  "version": "2.11.0",
  "app_version": "2.11.0",
  "www_portal": "https://portal.suredrop.dev",
  "brandedlogo": "https://suredrop-downloads.s3-ap-southeast-2.amazonaws.com/winter-is-coming.png",
  "brandedmessage": "Terms and Conditions of Use: \nBy using SureDrop you agree that data transmitted and/or stored by SureDrop are covered by governing laws and data may be required to be provided to a lawful third party. Where applicable, export-controlled information transmitted to a foreign jurisdiction may require a Data and Services Export Authorization approval. \n\nFor more information on SureDrop user terms and conditions email info@senetas.com.",
  "opt_2fa": "False",
  "rest_endpoints": "https://portal.suredrop.dev",
  "azure_application_id": "d8335fd2-fa2f-498a-be4b-3c539e386738",
  "azure_tenant_id": "09ff7a38-0498-4f9b-94e5-3d487e8cdd17",
  "opt_azure": "False",
  "maintenance": "",
  "optSta": "True",
  "opt_my_documents": "3",
  "staOptions": "{\"ClientId\":\"b9d047d9-1b3f-4e8c-b53d-03d63eb59f08\",\"AuthEndpoint\":\"https://idp.eu.safenetid.com/auth/realms/IZ29RN7ZI9-STA/protocol/openid-connect/auth\"}",
  "feature_toggles": ""
}
--EOF-1628554226480-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/pinga/interval?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:26.330+10:00
Request-Begin-Time: 2021-08-10T10:08:26.332+10:00
Request-Time: 2021-08-10T10:08:26.332+10:00
Response-Time: 2021-08-10T10:08:26.403+10:00
End-Time: 2021-08-10T10:08:26.404+10:00
Request-Header-Size: 120
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 45
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226480-
:method: GET
:path: /rest/pinga/interval?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226480-
Response-Header:<<--EOF-1628554226480-
:status: 200
content-type: application/json
content-length: 45
date: Tue, 10 Aug 2021 00:08:26 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: K0DYtuxblfeY690cY0U6-SxXzlBgnHUIoPctkC-BWKJrfCzU_Cwx6g==


--EOF-1628554226480-
Response-Body:<<--EOF-1628554226481-
{"pinga":"ponga","ttl":893086,"read_only":""}
--EOF-1628554226481-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/notifications/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&seconds=32&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:26.333+10:00
Request-Begin-Time: 2021-08-10T10:08:26.333+10:00
Request-Time: 2021-08-10T10:08:26.334+10:00
Response-Time: 2021-08-10T10:08:26.407+10:00
End-Time: 2021-08-10T10:08:26.407+10:00
Request-Header-Size: 168
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 54
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226481-
:method: GET
:path: /rest/notifications/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&seconds=32&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226481-
Response-Header:<<--EOF-1628554226481-
:status: 200
content-type: application/json
content-length: 54
date: Tue, 10 Aug 2021 00:08:26 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: nc4B29YD6KiuK62fjNsCletfCquv5obt8kH3Kiuljh-VvK1lUWYCMg==


--EOF-1628554226481-
Response-Body:<<--EOF-1628554226481-
[
  {
    "query_timestamp": "1628554079231"
  }
]
--EOF-1628554226481-

Method: POST
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/folder/3d529494-2048-4923-8f01-e5a7179f82e4/This%20is%20a%20new%20folder?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:30.541+10:00
Request-Begin-Time: 2021-08-10T10:08:30.542+10:00
Request-Time: 2021-08-10T10:08:30.542+10:00
Response-Time: 2021-08-10T10:08:30.688+10:00
End-Time: 2021-08-10T10:08:30.688+10:00
Request-Header-Size: 165
Response-Header-Size: 716
Request-Body-Size: 2
Response-Body-Size: 19
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226481-
:method: POST
:path: /rest/folder/3d529494-2048-4923-8f01-e5a7179f82e4/This%20is%20a%20new%20folder?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json, text/plain, */*
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
content-type: text/plain;charset=UTF-8
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
content-length: 2
origin: https://portal.suredrop.dev
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226481-
Response-Header:<<--EOF-1628554226481-
:status: 200
content-type: application/json
content-length: 19
date: Tue, 10 Aug 2021 00:08:31 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-origin: https://portal.suredrop.dev
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: HhbOjZWky84FLG4KKdLvs8lKA3YSnv_Q7ZhTECOnuPGsUKi7Q7CzGA==


--EOF-1628554226481-
Request-Body:<<--EOF-1628554226481-
{}
--EOF-1628554226481-
Response-Body:<<--EOF-1628554226481-
{"error":"noerror"}
--EOF-1628554226481-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/folders/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:30.692+10:00
Request-Begin-Time: 2021-08-10T10:08:30.693+10:00
Request-Time: 2021-08-10T10:08:30.693+10:00
Response-Time: 2021-08-10T10:08:30.794+10:00
End-Time: 2021-08-10T10:08:30.794+10:00
Request-Header-Size: 69
Response-Header-Size: 673
Request-Body-Size: 0
Response-Body-Size: 400
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226481-
:method: GET
:path: /rest/folders/3d529494-2048-4923-8f01-e5a7179f82e4?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226481-
Response-Header:<<--EOF-1628554226481-
:status: 200
content-type: application/json
content-length: 400
date: Tue, 10 Aug 2021 00:08:31 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: 15RaZT8ywPWId9fau165H6snbxG1uxjk57gMpi-bT54y9Mr_nI4Fkw==


--EOF-1628554226481-
Response-Body:<<--EOF-1628554226481-
[
  {
    "folder": "/3d529494-2048-4923-8f01-e5a7179f82e4/This is a new folder",
    "deleted": "no",
    "created_date": "1628554083463",
    "modified_date": "1628554083463",
    "metadata": null
  },
  {
    "folder": "/3d529494-2048-4923-8f01-e5a7179f82e4",
    "deleted": "no",
    "created_date": "1628554083463",
    "modified_date": "1628554083463",
    "metadata": null
  }
]
--EOF-1628554226481-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/documents/3d529494-2048-4923-8f01-e5a7179f82e4?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:30.798+10:00
Request-Begin-Time: 2021-08-10T10:08:30.799+10:00
Request-Time: 2021-08-10T10:08:30.799+10:00
Response-Time: 2021-08-10T10:08:30.907+10:00
End-Time: 2021-08-10T10:08:30.908+10:00
Request-Header-Size: 69
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 2
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226481-
:method: GET
:path: /rest/documents/3d529494-2048-4923-8f01-e5a7179f82e4?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226481-
Response-Header:<<--EOF-1628554226481-
:status: 200
content-type: application/json
content-length: 2
date: Tue, 10 Aug 2021 00:08:31 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: gZPB6yA1ozOdRfOKKjrACA6ol6daD9A-AkJ3lBEof8JLQPxqmHVyQA==


--EOF-1628554226481-
Response-Body:<<--EOF-1628554226481-
[]
--EOF-1628554226481-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/documents/3d529494-2048-4923-8f01-e5a7179f82e4/This%20is%20a%20new%20folder?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:32.575+10:00
Request-Begin-Time: 2021-08-10T10:08:32.575+10:00
Request-Time: 2021-08-10T10:08:32.575+10:00
Response-Time: 2021-08-10T10:08:32.694+10:00
End-Time: 2021-08-10T10:08:32.695+10:00
Request-Header-Size: 182
Response-Header-Size: 672
Request-Body-Size: 0
Response-Body-Size: 2
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226481-
:method: GET
:path: /rest/documents/3d529494-2048-4923-8f01-e5a7179f82e4/This%20is%20a%20new%20folder?deleted=false&prefix=Winter+Is+Coming&role=Forensic&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226481-
Response-Header:<<--EOF-1628554226482-
:status: 200
content-type: application/json
content-length: 2
date: Tue, 10 Aug 2021 00:08:33 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: q7ki41Nh_P6SYAl4yODkOjSz45D56of4ygFdCTVGOFfp4oBNcEP-Ew==


--EOF-1628554226482-
Response-Body:<<--EOF-1628554226482-
[]
--EOF-1628554226482-

Method: GET
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/pinga?prefix=Winter+Is+Coming&username=administrator
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:38.629+10:00
Request-Begin-Time: 2021-08-10T10:08:38.630+10:00
Request-Time: 2021-08-10T10:08:38.630+10:00
Response-Time: 2021-08-10T10:08:38.701+10:00
End-Time: 2021-08-10T10:08:38.702+10:00
Request-Header-Size: 69
Response-Header-Size: 674
Request-Body-Size: 0
Response-Body-Size: 17
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226482-
:method: GET
:path: /rest/pinga?prefix=Winter+Is+Coming&username=administrator
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: application/json
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
authorization: Basic OlVSM19aSXpvUzE1V1ZwWklCUzhEN0xNTVMyVmtTYm5SZ0R2Y1BpdnFkWm8=
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226482-
Response-Header:<<--EOF-1628554226482-
:status: 200
content-type: application/json
content-length: 17
date: Tue, 10 Aug 2021 00:08:39 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: TsNPZeib7eyyAO-QUuQhO4S_eK9p5XSZQEyBOvJlkDKNmE-0myYbwQ==


--EOF-1628554226482-
Response-Body:<<--EOF-1628554226482-
{"pinga":"ponga"}
--EOF-1628554226482-

Method: POST
Protocol-Version: HTTP/2.0
Protocol: https
Host: portal.suredrop.dev
File: /rest/document/3d529494-2048-4923-8f01-e5a7179f82e4/This%20is%20a%20new%20folder/IMG_0487.HEIC?prefix=Winter%20Is%20Coming&username=administrator&token=UR3_ZIzoS15WVpZIBS8D7LMMS2VkSbnRgDvcPivqdZo&mesh=d86d5575-92a2-4d48-adf5-96bae33b6121&raw=raw
Remote-Address: 18.67.95.13
Client-Address: 127.0.0.1
Start-Time: 2021-08-10T10:08:38.673+10:00
Request-Begin-Time: 2021-08-10T10:08:38.673+10:00
Request-Time: 2021-08-10T10:08:40.378+10:00
Response-Time: 2021-08-10T10:08:40.637+10:00
End-Time: 2021-08-10T10:08:40.638+10:00
Request-Header-Size: 339
Response-Header-Size: 717
Request-Body-Size: 2159737
Response-Body-Size: 507
Request-Body-Decoded: false
Response-Body-Decoded: false
Request-Header:<<--EOF-1628554226482-
:method: POST
:path: /rest/document/3d529494-2048-4923-8f01-e5a7179f82e4/This%20is%20a%20new%20folder/IMG_0487.HEIC?prefix=Winter%20Is%20Coming&username=administrator&token=UR3_ZIzoS15WVpZIBS8D7LMMS2VkSbnRgDvcPivqdZo&mesh=d86d5575-92a2-4d48-adf5-96bae33b6121&raw=raw
:authority: portal.suredrop.dev
:scheme: https
user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:90.0) Gecko/20100101 Firefox/90.0
accept: */*
accept-language: en-US,en;q=0.5
accept-encoding: gzip, deflate, br
content-type: application/octet-stream
content-length: 2159737
origin: https://portal.suredrop.dev
referer: https://portal.suredrop.dev/
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
te: trailers


--EOF-1628554226482-
Response-Header:<<--EOF-1628554226482-
:status: 200
content-type: application/json
content-length: 507
date: Tue, 10 Aug 2021 00:08:41 GMT
server: nginx
cache-control: no-cache
pragma: no-cache
expires: -1
access-control-allow-headers: Access-Control-Allow-Headers, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, x-ijt, authorization
access-control-allow-origin: https://portal.suredrop.dev
access-control-allow-methods: GET, POST, DELETE, PUT, OPTIONS, HEAD
access-control-allow-credentials: true
access-control-max-age: 7200
x-frame-options: DENY
x-content-type-options: nosniff
cache-control: no-store
pragma: no-cache
x-xss-protection: 1; mode=block
strict-transport-security: max-age=63072000; includeSubDomains; preload
feature-policy: camera 'none';
x-cache: Miss from cloudfront
via: 1.1 0cf8dd8ff8bb60665199a3fb2c2f8e9e.cloudfront.net (CloudFront)
x-amz-cf-pop: SYD62-P1
x-amz-cf-id: Mljh7nkrOnplAufnu55jjUORIRpYJHgj_82gHzN7TfHfjhLXFoQjrg==


--EOF-1628554226482-
Request-Body:<<--EOF-1628554226489-
���(ftypheic����mif1MiHEMiPrmiafMiHBheic��#meta�������"hdlr��������pict�����������������$dinf���dref����������url ������pitm�����1��{iinf�����5���infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe���	��hvc1����infe���
��hvc1����infe�����hvc1����infe�����hvc1����infe���
��hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe�����hvc1����infe��� ��hvc1����infe���!��hvc1����infe���"��hvc1����infe���#��hvc1����infe���$��hvc1����infe���%��hvc1����infe���&��hvc1����infe���'��hvc1����infe���(��hvc1����infe���)��hvc1����infe���*��hvc1����infe���+��hvc1����infe���,��hvc1����infe���-��hvc1����infe���.��hvc1����infe���/��hvc1����infe���0��hvc1����infe����1��grid����infe����2��hvc1����infe���3��hvc1����)infe���4��mime�application/rdf+xml����infe���5��Exif����∞iref�������ldimg�1�0���������	�
���
������������������� �!�"�#�$�%�&�'�(�)�*�+�,�-�.�/�0���thmb�2��1���auxl�3��1���cdsc�4��3���cdsc�5��1��	(iprp��Ÿipco��0colrprof��$appl���mntrRGB XYZ ·���
�� acspAPPL����APPL������������������ˆ÷�����”-appl ïÇ%M8ô’—ÍÇ�������������������������������
desc���¸���ecprt��d���#wtpt��à���rXYZ��ú���gXYZ��∞���bXYZ��ƒ���rTRC��ÿ��� chad��¯���,bTRC��ÿ��� gTRC��ÿ��� desc�������Display P3����������������������������������������������������������������������������������text����Copyright Apple Inc., 2017��XYZ ������ÛQ����ÃXYZ ������Éﬂ��=øˇˇˇªXYZ ������Jø��±7��
πXYZ ������(8����»πpara��������ff��Úß��
Y��–��
[sf32�����B��ﬁˇˇÛ&��ì��˝êˇˇ˚¢ˇˇ˝£��‹��¿n��ChvcCp���∞�����Z�¸˝¯¯��†��@ˇˇp���∞�����Zp$°�ıBp���∞�����Z†�ÄXáπÑ>(Û4@È|QÊ0h4Å“¯£Ã `–i§!ÚqXB°ìä¬u|úVÉ®C‰tc¶aB¯††EË âV 0`å«Ñ«`XaN‡§*H$ó|éåtÃ(_ΩÅë*ƒòÄX‚"L I¿úÖ@IÇ`r·ë—éôÖ‚ÇÅ†Äp2%XÄ¡Ç3DIÅaÑ	8Çê®	 êL\!ˇ^æOƒ_õ‚º%¡& ÚˇØ_'‚?ØÕÒ^‡ìy◊ØìÒ◊Ê¯Ø	pIÉ<Ñ?#£3
≈/A�‡dJ±Éf< 8àì√p'!PA ò∏CÚ:1”0°|PP"ÙD´0Fc¬càâ0,0Å'pR$	ÅÀÑ?#£3
≈/A�‡dJ±Éf< 8àì√p'!PA ò∏Cˇ^æOƒ_õ‚º%¡& Úˇ◊ØìÒ◊Ê¯Ø	pIÉ<Ñ?ıÎ‰¸Gı˘æ+¬\`¬!»Ë«L¬ÖÒA@ã–@8¨@`¡èé"$¿∞¬ú	¡HTêH&.ˇ◊ØìÒ◊Ê¯Ø	pIÉ<U7�Ä¢��	D¿ar»@S$���ispe�������������ispe������¿��–���	irot���pixi������BhvcCp���∞�����<�¸˝¯¯��†��@ˇˇp���∞�����<p$°�ÙBp���∞�����<†
!ÓE·ä<¬
ê:ByÑ
 tÑ>(Û4@È|úVÉ®C‰‚∞ÑB'Ñ Í˘ÈòPæ((z"Uà#1·�±ƒDò@ìÅ8)
Äí	¿Â¬#£3
≈/A�‡dJ±Éf< 8àì√p'!PA ò∏C‰tc¶aB¯††EË âV 0`å«Ñ«`XaN‡§*H$ó◊ØìÒ◊Ê¯Ø	pIÉ<Ñ?Î◊…¯èÎÛ|WÑ∏$¡ÑBıÎ‰¸Gı˘æ+¬\`¬!»Ë«L¬ÖÒA@ã–@8¨@`¡èé"$¿∞¬ú	¡HTêH&.¸éåtÃ(_ΩÅë*ƒòÄX‚"L I¿úÖ@IÇ`r·»Ë«L¬ÖÒA@ã–@8¨@`¡èé"$¿∞¬ú	¡HTêH&.ˇ◊ØìÒ◊Ê¯Ø	pIÉ<Ñ?ıÎ‰¸Gı˘æ+¬\`¬!˝z˘?˝~oäóò0É»CÚ:1”0°|PP"ÙD´0Fc¬càâ0,0Å'pR$	ÅÀÑ?ıÎ‰¸Gı˘æ+¬\`¬M√�AÄ ¢��	D¿ar»@S$���ispe������@������qhvcC���ø»����ñ�¸¸¯¯��†��@ˇˇ���ø»����ñ@°��#B���ø»����ñ¿¬�_àπU7�Ä¢��	D¿cÀ!Lê���ispe������‡��Ë���pixi�������4auxC����urn:com:apple:photo:2020:aux:hdrgainmap���Gipma�������3�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�	ÉÅÇ�
ÉÅÇ�ÉÅÇ�ÉÅÇ�
ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ�ÉÅÇ� ÉÅÇ�!ÉÅÇ�"ÉÅÇ�#ÉÅÇ�$ÉÅÇ�%ÉÅÇ�&ÉÅÇ�'ÉÅÇ�(ÉÅÇ�)ÉÅÇ�*ÉÅÇ�+ÉÅÇ�,ÉÅÇ�-ÉÅÇ�.ÉÅÇ�/ÉÅÇ�0ÉÅÇ�1ÅÖ�2ÅáÖ�3â
Öå���idat��¿–��`iloc���D��5��������NÍ��øÈ�������”��±ê�������¿c��æ;�������~û��Ø�������-¢��ßó�������’9��±}�������Ü∂��≥ã�������:A��ôZ�	������”õ��π¬�
������ç]��û6�������+ì��ü
������� †��¡g�
������å��Ø5�������	;<��¨x�������	Á¥��ÆW�������
ñ��íz�������(Ö��¥Ò�������›v��îj�������q‡��è$�������
��ë�������
í��±÷�������CÈ��ôÄ�������›i��∫ò�������ò��û�������6��æw�������ÙÜ��ö»�������èN��ä0�������~��ã!�������§ü��±	�������U®��Øµ�������]��≥8� ������∏ï��§¸�!������]ë��œû�"������-/��∞:�#������›i��ô≤�$������w��{_�%������Úz��í�&������Ñô��Æã�'������3$��¢|�(������’†��úe�)������r�� �*������<��≤Ä�+������Óñ��ùw�,������å
��Çπ�-������∆��y¡�.������àá��ªZ�/������C·��ù»�0������·©��ê�1������������2�������[��1‘�3������q∏�Ç¡�4�������D/��k�5�������Eö��	P���mdat����� ‚.��1–(Øàmy~û«˙ZÓX*Æ-6Z%™s∫çøÚóÑ="¥mpÏS“îëHOk/«'îk\ù/Á˚¥€,kÕ$˝™ÇS$?∞{Æ&˘≈“no|ï¥Í2ó?ÕâR2ûÖ≤yç\Jp±ﬂ∫5Í)õäƒı3õœ>0∞ÏüsÏBE!µÍŸ0ﬂò›8ø…´
UèÌ¶WLTúè‚≈‰ﬁ†¯˚ñ≈ıˆ[Sπv‚OåoBdç=8…h_€˝∂0‚¸?TpéÙRï-µ§∏…ïT@∆-qZÿ;»ÒßﬂÿPL˙ÃPÂÍﬂŸ⁄KUç$vwàÑôËÚ÷Exé 'ünÖ˚Q”∏FòH≤„π/ö∫lôpèìQ{fãı¡í°4,≠^™™s1ÿË7óq<@ª]Z“FÇ4åÄa§m⁄ño€äΩST€fM˚Ü:Vèæ›–“)ùBéblÑ+å—®}#¥H ™îRéZÿ·$£Éé|ø9ÅÔ≥ è≈§4"/qçL,BälD7ÊËp†N,Œ‘Œsk”õêeëÇÏ%Å¶Y!R>ı>¢Óú‚Üh©”‹vÀ–#≥rÿ·√ÕﬁüÒ{iCﬂ«¡iœPntg>BrX9ñJﬁQ¿y≤5ÆãGgªI‰mFÑîÛN6 œÃ‰5âs|G·)U∞ú}}¿£·9/⁄ƒú
Î/ÆTR3‚˝vFÈAß–Ø§J,Fe∞§û|Ñ˝‹CÈÃsìÔøˇ†·á€Ã‡à∑ˇ#a;ª≥Æ≥z¥mó;/≈™ùîñ
ÑdX™äº;!˜~Xô´äÁ∫1LΩˇ£ô_ûÒ˚%ÕÂ»ûÄÿÜÜ≈+ú*œ4ÿø-£X¶—≤ô
ƒx3¥z^®Z¡.úÕNèçwèH‘ÓU˚‰u®jJ+ÔÛà2°ÀbÑ—eﬂ¥†“TÇÛ–yÙQ\ë:¯ÇqUö⁄tY—≤Gπ‰◊y[Vs*&˙Åﬂh¬≤A_
�3\* ÚT’Á!∞ä‚2:@™SÏÑEDÖ)Hß2π§à√ƒ=F7783ñÖXä›ã∂¶’=}Ù)â©&†4Û∞……âdπq'˛útÔÎã0Üîlm#>ï1nª∞÷së=ÁË7ﬁ˙Öo˜∑˝0ïïœÿ∑ˇl$Üàã=
NßÌY«ﬁgyç_¥Rv¿¥¥Ñ©πŒãÚ„ªl4ú>F 1µaÚQaŸÂ{	]IÛÖò8˚ûÀËß4Ø{vÌœ•≥»è@j¡sÕïgØìi;Ô‡”<VÏæ*b:$÷Ÿº<ùl*)«zL®…≠±’√”|∞Öærö=8‡€8&ÍggT«∞6œ⁄uSã˛„79&#ié~pì
)z8¨‹¥9‰ŸŸÎéƒØõÚÖ_�4Áâbº m∫˛u ≥HÒ™˙©Ó…†,Ω˚È©Û∂{Ê¢Ÿ]1Ωp≠9È^W`�4RäèTﬂR˜ÖmÙn Õ€E–jk,µª|ë°eg
ﬁ˙Ô*g�ñGá≠‚ô˝y!„´Í‚s�1≈ƒﬁº∫4~™üÎˇ±+MÑÚKC˘ÍÑn√NŒä'ØYd.æëæœôÕL˝ÂŸwÎå;Í·É±wÀÃ-òVRo∂´K≈£ï†˘B!qå¬ô,Fq»}æW7æ*§jg¨é±√ M!*≥Ft;Èå˛wÍïé¶¡∫}©˜ˇÁ¶_Â≈^ñb≠éÇ¢uªQdÆ>”xØ7’¯b(Ö Jß∂ ÀZ¿LÄÌ´:<ßÅgƒ?;¿.ÃÂW“3sHó®ﬁ 
€‹@ô±#¢gˇS˜1ﬁ Œ{“2˝ˆRêï™≥rñÜ@æ+Ùr'vÎa,#9"UmGãsØ˚ûµeooVJå+2≤˘`'ÖkØTñ“ÚJ%µ=°”˛oâM©{ÆC=õ·ÌA…a∞”Õ�cå(˚L∫÷S≥(ø2≈“j!¯Ê°≥
î¨©Y≤O;¢&d≠
œø+®K“ål1„l}â≤hñR3eÂ˛’¸
ÙTzô%Ë%í;|_◊LLÁ:îô,˚ÌÑ�uÙèlIŒHiQò˚y ·ÆwºÌ`Õ^Êh,õ	NÕz¸π#ÁßÌVu˙°Í¶≤!…ö”ª
üÃ…õ§SDëè´¢¢∑≤ﬁ‹ß˚:.*A!ƒ[êïﬂÌ√Ç?ı~’.‰Z	bÀÌòòÄﬁ°—9t⁄ëÅG+ô¥≈‚ √ñ∏%
ÿÂ˘+3RılEˇËkÂ4&ö–Å»èÏ2oøz¨‰"ﬂŒ@”˝:‘’X°£ππÈ4[:“—Â3⁄6~’QîO�ô’'Ò∆>Y&‘*‚w!ä ™˙Võ—>›
«Q+{∂n˜Vr7›`¸åQ%ÿ∫ü]÷2Nﬂ≤	à¿ƒXˆ¿5˝˚£—qJ~·óN¬ÕD[çëowj2°ç=ZMmÎ…ÓŸ"8íoä±A‰¥©˙€¡ıOD€Ü}ÃUUcça◊»J,7`∏~HOlÙà/ÒπÌK≠î:jS ıM€-ûÿ
ÈÖôC˘\\¬reªy-8«Õ—t{ö2	ÀÚRH·√ÿÏ„úM6OöŒ—“Oí7N0˘Ä%èVcÜ´áÓFt’z\ìÂ-$ZD|o\	√äÿµ—\(G2	ç‡gÎï4y@ó¥EŸŸ(lî•„â¥:?‘W™é~…-ñK^ΩÂ‘§”ì·B9y(@B%˙(:˙`´1c£œIìh'¢Äbµ^ÍÎËf™R>1∞˙·R• á?S´ÇY2@…ªÄ»ë:
≠6qæ¥ó$ªdû√÷SE]úºÂÉ\“9‘ü¯N5pq”Îx	(¶„ÎÉÂºzn≥ÑbUÍ“Ã∞û≥†
ÕñnLùtÀË‘ƒëËXv‡Ïºôn
∂+®è¥ï£ˇÔ_LåàE»_"∫"≈1 zFX∂1úËÏÖÙº‚–~17îÇ≈ƒ<ÕﬁvÛ‰RÚñ¡I±À¿
:"˘Èvv”˛|’x˝Q
�ó#ñÄÖ6.é(CI¢‘“; ñ"‹Âl%ΩM+ùKçèY,êﬂPD”ñûs@'br#x	§�ÎÇ¸T®–CœxƒÈ¶i—UÂg∑B⁄Ìi
ÍULâtÑ	zAÙ8lB√]Ωgxì\ÿû•- +E”òÏ`CUt-Së§Ç∑Ìt£îB€O∞mËhˆ [FüÓU-7
©=ôk˜ÿ∞f%ç‰∞äÙlTv7±µùzwüú¿∂owÅÔ£´›H©ˆõ-§Í2´¶ìÒ$”3å‡Ü≤÷g¥^~&}ƒgDÌj™öÇÛ#,¬ãÊ
2ú≠`÷ÁŸ◊Pä~Wl@OX1P}‰¶⁄ƒYä=2Æ∆S2D=då?∆◊ﬁ
È(@¿ã2ˆ¯∆1Â9¶†Ç°…g‹7≠˝NN:l⁄‘ÀòXÒ>◊ıÛ√Oß”—è@4’‚·†õ¸´éœ–Ÿc3∫

Æ
69•«vG
7xgì$=õí’d¯óì∞.G“‰òKö™˚»ö;ø7&1™Ÿ™∑jx¢K¶∫
6bÏ\…–u$ﬁ£ì3êj¿¬5
≥wﬁnYiÏ–Ñ,¯”eõ≈∏˝˝ôB≠!Ó±¢@W”=X›Ôª«¿m.rå¿ºgìVññˆÈ† ’≥≤Ã÷Ú?¸w€I¸·≠Æ“J
ˇÔœ°Èd•ﬁÙ|:Fê·¶YˆèÕ”\wcñC{1;	áÃë‡D∞H=zÂ™v◊f|"·*ÓUËìZº˛]bIæ�íJ» j›Í§∂(ÕD‰¸bóœdOôÎœtÃV˝◊ó±oÿb—6wÌ÷g¢m^zNYä¬…8üç”I4fˆï˙∆`ÇÖ«„:ÖË˜Â√G∆*‡¿zéˆø˝≠?•$íXéJ≠„,∂á{pRÙ´(.ù≈[ıπ€!√⁄‚ŒÁÔ
≈W;fQ(⁄(√ﬁÑÚ†˙Ôõä1Æ›�™u@
sp»¨Ìí‡«bÙ˝›5#SÔaµZRò
©’ÇÎS˘˛6@veñVq‹

]¸¸Œ%Ωz%çÀÁw+⁄-
$-î*ØZ~ŸÇ�b÷⁄–Tâı,2
XÜ0j”¶dcïπ-‰9ÁÒ9ÖqÄ%£q7ÖF7ôIñk
ø›æãÇ∫Ey©wÊ{||3•¥kAw~uäÁ3“NÎ—√˜+k‹ãèÑ¨í5¡œÚ–é˛å˙!Hˆ~˜û©πˆ›ûÕ�∂CÛ/2ä»J±Ωı\√Ô¥lMr^˘ëî∏7VPºäBD¨ÏGÈJ)qw¶S]sº¨≠œöDﬂ(˙ŸÊ∞Én„pœ1Ÿ˝¿pj¶Ü†L ˚ı≤»/AôXgÒkÚ…P~ì¬Œ∏)_2mí—ûTWhïƒåÂπlKÉƒ]‚V¬7sÀœ›'Â”≠Ë0d^#◊<-rçh¸FWÿ√&Zój≥≥ˆ™›‡D’a;¿ŸΩ◊Bé◊\ﬂ˜Û’π‡º˝™œ±P¯Ø3wñKÌ"A>á0@}ó§ZıñL93â�^£˚>ôâo≠ÚrB-≈kBÀùÏÌJª†p/óolîÜ45©qÁWbÿÂPá’fa}îé	≠Ö!ø„úÖm˝Ñøv1€Ÿ4L-AìÇòZgDña‚Ô2]6N¯≥ªåâ¨"ìƒJ"‹Yﬂ.Dy€cÑæzpOO?∑Õk	»^’Ág[[fŸ˝ˆÅj∫!÷ê˝í
)+sOW`ñ*‹ óÑqüLAO≈¬RËÿ§÷%5	VÌ∑ ÏÿmÑÙHDΩ˛•+*÷e∫Ÿ…ﬂ¶ÕÔù
=>v0√æiù∫UŒÿNëk!J*ƒ◊¯3≠"	"—«µÂﬂcÈÆl3∏r„zJ "·˘EjCÎ î¬†ß€:Mïûò˚«r¥q®LHq[Ï^âë÷V*ÉÓÓG¥h+7*i¬Œ‹•ê‹FE·≤…iÚ6≈ºù◊/∞æ+cõœLr-“}ÛÜ'iºà«Y4Ëàqë-ºQ_Z≥?”ΩÊ
}„.4L.´•Ù?®∂ò$£3zO–¢OÕÊ÷¬√≤‹˘égß#Èû˘ıÈ%M´≤y&ùpœˆ◊\
–ª•7kˆöUò∏¢æ]Rﬁæ¿ô∫√Ûm¨ﬂ≥E#lA≠∫ÁíX8n).qiD#˜‚�æv]@ÿÔî'∆,±\ˆﬂ£8ùSaÿı¨ ˝5Ä
*)ÙËe°ˆ-ƒ9VÅg≥π‹À¥�˘ˆ$düví¶E-≤Éπ!Æ®ëÈ˙`ò:g}√éx/{dX§®§g ≤RHC◊c
öR(Â!Í€s∞Ö¨a„c«ÿe˛p«8°bGÈ5“mDÚ9≠ˇ&™â+le¡/Ì-Úî%€‰òd ®>dÔ÷Æs[cu$iôò(UÂa¯ –á>´fv
Ü¿tCú<;8Ü’ÂÇõÛD?πà7ü…(C~&µ=4…‰õ⁄çz¸ÀΩXﬂ˙Ë*Û«*ÕÇXóö±ºcãŸ3ªA∏G5/¡∏gÚÔ˜≥⁄ﬁöÍ∆ﬂ¶JÄ§Ç;K;˛†Gûƒ–Ñ∞*ñgÑùôÔí∂U4DQ�Àz«TP˜9K›ÁŸ˙j⁄‚÷@Ñıoˆ”i)„n�Fôÿs„±∂ì?üMÆ∏’yãLb`ø#/~œÖº<ezt7te –?€Ê_¬«!Œ÷Cˇ≠�∫wßªÌ~◊†ë•) ∞ÈÄO¶ﬂ&^e8ZÜñäQM
Hy«ÔÆM
¬·âHy|WQ#ﬂQiéË&¬�‹≤V)[W◊ßÎ{Í‹Ò»eÖ¢Œ=SSWŸtπ\ÆüÑ£�´�≥)ﬁ‚o£ôª¿ˆiô=bÁª;∆ZkÕ0äZ[0uqcaŒÔUV∂ùïÍ:÷≠t‘Å{ÅC	ú3AÚG¸N+PLó•ì˝CV1P;LåÛ%ÉêcÌ«%�©>FÅ˙-√w∑VtÈ+\˙˜ìÒ!†ñVià0õ_“/T ≈ÇfkÏ:…ø’«Å∆]ë∂›ö«M4∑ÿ/îO9|Â#;WÍ@RÁUâ¡àeÌHç¡\û|∆$'ÔáÙfâS
\õÎ˝Ÿ9b)e3%ÕùŸ5Â±ca-•◊π9xêØ˚‡§5˚ÄÂbˆú,CÈÖµ¶U°J§-›&Z§k	!≠êË2˚¨lìo≥oª··ß—mm+F3Îï÷’¨¸buSÃöÁ˜†"àÁ Â°}Á,>\,±¢º08¨l:‹B�Zé6,Fuìá�.˜è∫GÃ/èΩ°khÑ}m"€—æQ%•K^ßR'ÚN¶:˙ä’Øíg4	{≈ÁˇiïÜ(6Õ;ecjCcÂ<√‹©„ÌΩköıÅW±�À:lÂ5ﬂ–hä˙bORsW>°7^Am)∏SgY∞ä√Ó]ôì7úb#\ß
ÚbúŸhµ√~˜}¸î‡≈Ëå‰Á@‹t‰©Å`–)‚”ƒ·)„nwµFXLœ)˙»‚T#˘}Ót}Q’„,XΩ”rŸp«£:‰˙jó	…ÙÀ)≈√”3~*∏?Ú'`f‡Í⁄ÕÔ‰xp<ıqø¨BÄ	~â¯¢ªÊÒb–9(ygRΩ” 0†�|ë
W,n:y∂I`R8≠ÈÎâ®S•q†hˆóÂ4ì∂vq§@€*≈q	¯JEdYøÃÄbı›Ã§…œÑkÁ«C—pxÛaÀ«U'ó≠9cÎÕÅ\P9§hÿú~•ïtQO§Ì/éΩÇø/3Ñ“Ó‘AsÓ{Zì^n«âª‘jekôÅN8mGc+O‰§–#;PâÄÁ!∫≠
Gä5ÏıÚfA˝ÇÑr?ocÉ6Ö$ÛÕ˘iä%|2ﬂèy5q˘”eàJ◊"Ÿ4jæ´å¨`MFòw33$^µÁ†
À™hb∆Y‰Ì≥ezÙ0ªLçk∂ƒÇ}πıØ¬82éÅLXVÒƒúë0{ò?î‘≈lô`PV*(ò•≈XbˇO]
DÓà
ÄÕF�⁄g	iøÕm√1π+µ’8W◊Ö•7r7G…60*»0éﬁëÖπ˚î´<{~]ìëØ}w{¸=I�è£-ıû6è6œã§;7ø�ﬁJÈ¡≠¡ñØ÷∏ô@Jè4¨ ë|Üß)ÏCªáVÙU�*∂<m•∑Éè≠áV+!hÍáK˚ﬁ"†X√øZ˝Ã[}\¸TE*·tÍhÃ/ÖÂ2ŸÅ¬r
Ym@<Òip;ºæ`‘öÜûgGå	Oå4Vly(êG"Ω˚Há0¸ßÒÌ«]|“K¬„º≠4ŒÁ»ı¡ò
äøé@)Qr§Ùï]f^aq3È™Z˙œp ï8ŸRÓﬁ® ÿË!Œ[¸1t‚L≈g¸˘ú˝+1Rj8L1oqºë
~õLlå�0O®}≤¢9ƒ“zQ¡Ü˘*�ÄÕ”Çÿ4è ÙÃ¶ø4TMçÄp√±úJâú∆≥î
5çf
	ú2Ô∆{∏1}ëdp8ç˝ZbEÍ'¸m"éà¥%
Ó¢(Ç©ä†µÁ=rÏp∂:⁄·%¯2èë∆‰T∫1Ä´“)ºT'£Ö∞ªÕv`Ôﬁ
µÙÔ&◊ñ˚DOÂßÿø{¢xùÓ± ;ì{û£#‰$÷gÅai‰ähO»∏ƒÔ®∫yÕF\:•ç.aÎ/¢ÉC¸{>Âíqü›ıÓGsoØ#±'ïØ¸.@ÿhµùB?√„ ˙k‚!?ÜS,“Ôª≥crZJñe¡+˜úúxa)TÓi≤˘NjP"íÉCÍRªåê%[7M1)DïWÊsdô·◊™ªÔHle–>ó=Ïßá™ì‹¯Tß¨ùU0√®ÂÖöS5á∫∏ÕåÒ¸≈⁄√:•ÎØJê&»¸†W
=„jÕì`∫áßqEB◊J˚ü0ŸŸÑ6í/∆˚J;\énAU¢K¢ìô’≤ñÔ˜ôÃÛ‰Ç0ıÎ«ÜPZﬁwãÖ¥Ã”¬`»íÄü&…RL7(	l¢Ô∂ÿ∑uÜé˙x0û≠é•dπë◊FˆDº~≈ñh>vPÙII◊ΩTÜB3Í›ìA©û•ËÌ0“∫o F»Yóåk?(òÚÙqv°Ê®≠·óbA˙âÈd˛'¢B≠D∂ìhRIÄ¶ﬁÃ∂iÓÊ0ò3¶âØ}b-ÊbÖåπ˝dùÉ‚i«”Z¿ÔB(^ˆ∏í‹	4î≤:ˇm⁄‚©-,hÄ¯∞R«9F∞CÀ¡˙˜ª;∆\„b™&Í@1`
Xåãc3µÛ‚Öµyön÷ÖäÚ~ç±'ûñôd±≥·*üu´¸»vâÎ∞Æw∞	UN˜ﬁAIIÕjÁ)°Q≤ÿh¥_bıfÂ5!Kj∂◊1RÜ±:úJ!ßÅ(Z∏2èÅ¥3†O≈î∏¿˚SÆªÿ∑eLñl7{Y+A\,bæªˇj˘jC∫n’iµMjâøò8ÆVÄ™Èˆﬂ<π2øiËÂ‚“˙n0ä6âz≥Nˆ‰¨Ö£•“∂S‡hD)(äF˜…dákïUû´æjcwı Nd£LÇâòˆ3‚"†£¡uƒî	.k}~-~Ω¥t)_>º&rW5˝Ú@¬pø(
…T$Ñh6PÛÀÆıØ§Ù
ÀEøÑ6ı‹Ù8Qöáguò¢l®≥ø∆NÖï·ßaf°ô∆Wç–ÍQï©˙Ï2Cä"≈#ªYéu_wÃ±◊KWµÒ≈≈«Æ°±ôZ”—ak™èæ‰§Ô∏,«?Wu>ˆªwÊE<"#⁄Ú¶wHsvÓ¯¡ˇƒÖBkÈÃ£ÑœU+~ﬂÜ¢¸•¶À‚Å1òäô9Îí;5véÌt?©W~Î8‘€ê+(ø£é)Ç∂X	ïí˘"Áà˜~:p¡Ò®Dw„t;∆€\vq;±≤DÉÀ?/—≥˜hÑ¿ifä2~)®'ÑÛ¶K5ïiRCÍñíEÍ‡ó∏' ˆ¢_rj‘•bÑ√
xî´¸Œ¯Óù«¡uk21‘DÖùØˇÉù?5Ïx1>J1_åVèZfÌÎä€Ùˆ çZ†«‹`—•˜eÜ"µC-°RÓûábLN)Ê
©Ë‡Wq∆Â≥z˝‰{ÚRhí nß¬P_jåÅ ˜⁄¬â∫¥¨≠Ñ˚π-∑•√&Œ~Cá˜JÛœUAúÙ˚™X9NÔõ¬Í±rM5|6Në≤‡È˙ez#¥>•18¸Ú+:¡u˜I§\NDÌ
∑ÍoD4#f_¡øƒ"xÂ±óÆC˙·é;ö)À“æï’äª∫]?\-/e·å££í
ß•`Y–ÏèãrèF……ÄÖsØle&êdZw[|(^dü≥<ÎUì®{^ºä,˘âO4 óhK“◊Æbj¨ﬂ¬ˆïõc–≠˚ã†ƒ	∫^vÃÂq+à◊ÙÔh‘·BmÂ}∆∞°⁄#b5Æœ’‚é&$nÇà|PΩµ¬Aé1gÅ obÕ†§(ê/vyMERaˆ+‰_å;¬Úç{Àﬂ@p‡π˜©•¢≤Z„˙°ä%¶ÎãÍâá8Æ∑l◊¬
i∑ec°’g®øB…úPÔîE¥´¢IÅx…«–§Ùª[MæâòA0n@˘kÉˇÒµæ{»;1)⁄m§«…%&ß0≤ÆÑ9ÕLêI=ô®w!M≥7sAµ–á–	pOI{»,Û‡í±Ö?ïÕeŸ
`P“döÛ≠Û$”æ(|≈‚•^≠HÊ§&÷ O‚{ß˛õ¯sS®Vcê{‚˚}g±~ﬂ¬≤VSGÍˇjcûöQJê3ùDØ®ÁR¸Ù(€hñ˜¿Ÿ)ÿª�ÁUÛeπˆ”Oïˇ‘ç∞D∏•<,‚Zî¸*∑≥Ã0WIî√·Ã"x	ÒaDﬂ âû»{ S(–)ëa$ãü15B¯Á;‡TÎKë◊)[¡G`,ﬂ©œTí
úo]UÄâY?l¿Ñ`ﬂõ¢·]vcw≤‹Í-1‡„ªX`IÉ˚"n\ˆL,ª9”Å�ÃÔ:ıî‚bç¥¥êcÆÄ>d"¡ÌfiÌﬁZåno.QXÜƒx</âógDÖ˝°¶ËˆÏ6ú"≈=x†Vàò$!aIJƒÿ
cóØ}˝◊y˘æTI¢√XÕÍ‹D…,íÍÒ£ø·®Ÿ= YÜá≠q˚Â'¢+æ<Û®Ü
Ü “kË?À	¬ ∂HŒ≤!W_è™ÜñŒ?EÜK⁄ÔÚπıäP©Ú+µúÀÓ…ÿ…√tä
'î ¡∫ﬁhå‡5°Œû≠ÃÁƒ6¿òT'Ï•#]@!‘›ÿ
¶›lvÄ¯Çô∂2l>¥≤ö^‹a´ÈDDúT∂ï÷ûç6(MÎL∑√GÖ˝ÌVí.¨Ùwﬂ˜ã†^¡öN˜\∂+£Bä›€¿:˝9L»tı◊Ÿ,øìj∂ñv?Ø-õ„S≈7>ÆÁZêL%ö_á”±kcêãÍÂ?c9bÖ‚X.„Ωa	Ñ[À≠Ø\ùrÏb¡Ôÿ…›^[WS¢C°èõë.πmR+EÕ&àı¯nŒú˜#Ω∆–:¢àaπÚb~Ó6ˇóQÃK�g^–Æ˙79*ÌıfDã[_£	©é#FÏ",7îa◊{˚Sµ>ƒÂ4ªïøó]Ã¨„-_äf1◊„‘[é_J”÷ïMÜ‡≤tõ4ÙÒa‚©qÄò◊≠áÛÿ*ø;¯lA<4˜ÆrwèŸ´˜w	êN/ø~ÿ˙ëJ€ıvTü∞kM◊ß˚%Á∂7ßL–’nΩìx¡ 04.«'øi¢/™ıÚ[vçß¶eˆ¥r0‘r˜Er1cyh‚ì}ÿfZ$9õ¿∑?¸B¢))á∆ÖˆëÖÃÕ´Y¿°‹¬CÈíˆçwé|bvpIç\‹Kæ†CL§®‡¥:óäÃMıs-›ˇ+Œ∆ø•ÿ
ò7¢?óLô∂∫¸ıòÙù4∑!Å>Ÿ‡u	·Exéi&!-+ “†÷"yt4º,@˙∞Œ]>|¿[fû°<AüÃ'˚ïGj›ˇBìΩ‚Óıèûü2g§Ω$∞Âb˘GrãPbî!w¬T}¬Ü%-cî†,œk∞ÇÑû:Ë‰�. ◊ªø„∫t'º<8ê¢7õIñæÿ/Rπ°[ Âo∏8*ÙSdT#æìL‰Ä
h&Yﬁz]Ç>÷“D¶0é/ë5˙‹¨Ëëëñd≤Ë,¡#bﬁˇM™a‘åM{p‹ì¿–èÆk_F(˙\€Ÿ
¨ù–ˇ ÔA|øÌ≈t÷eÁ2pÀ·X*ãu$Õ/21*«†Qì◊+0ôqó-2Èm¡õ;ö∏Õ„/5∑iYìúcé–6•Ë÷Î§Íj7πLeC\„ÚqÄxÔkç0´÷['´êÆ”±|KñT‘C€VWÕóÕD˚%Ñ±:⁄™≠hÓ
KÊÖ§¯=§j‚[ûiPoØ]ÕAˇpÉ‚D9.!u\Ãqêé
:¯≠maÆ’5#‰""˚†®Ô?	™ºØzd(áQ¯A1Ó4û∏?…µã|p« 
Ö≠\
¬ÑZué;æèΩ5+T%E∆ºì
SK\0Ωs∆∫„v≤÷:Ó5ÅÕ‘ñ‘ïgzOÕw“ÿ/p‚‹Æ›Û¨ofTêÆ•÷π!ˆ&[≥ö+ÿ∆<3¢Ã√xÃeöÎ¸W"¨wÆgÆtW£Êæÿ«jÙ'T>.2∞ 
ÑÇ-˜ß∞’héoOh˙
\ók$"UË»%î«Q»»ˇÕYïÃ˘õgXWöu8œ&*#J @öπBé—ø-%∆nrÖ≥¯»	?oU8M÷ôN2ìÖΩ”÷òµ˜”Î,–¥ MWΩ°ı5‹8Lxú+òÓÌnæh+©NvÂö≠˙LË∂ ì ò®·%~õæZö¿ã1ÖÿBâ⁄6‰?4l
æ†?´)úr'[òåjø©€îÚÆ‡AÏ–øÙCw‘ˆ›2ÒÀ±±.“ñQd lPÅ>RŒ—“WyÆ|‚®¢–Èe›ñ¶2)«
ÁÉÔÑ$ﬁŸΩçb4ñI÷Ò8Ñ@«%dÒ8“2�6VxO¨Ó6ãX∏é5î÷ºé·ıOú~ü2¨X·!qˇAœ,9∂·˝ˆ-´1Ñº∑C«X]πíJÂWΩ∞Rr‰˝è“„oM–‘◊Ω«&€íéYÕ•:G4¬Ezçî◊◊±,M√ΩWùÅ∏≤W◊
≥∆‰éq∫jh^‰˙ÑXI»£€?‚b˚e™»–É..Á~œØ\xQéŸCﬂnhj∞@∞x™Â?≥æ$í˝(ﬂ”∫Ù¸‡çÎ Pı÷,|û»ÀùÅ·;Wë˚"”≈ÂÈ9ˇjªG^,˛¢ˆKÂ@†nIÙ«m¥˚M¢Ãº◊"Ëøâ¨hv⁄û:¶‚>§t:O4™Z&ôõLù:ÑÑSnÿÍ‚!„¶öê·ägë92ºÒ¯4®MMÃ˜ÿ`Á	Eì÷¶˘]◊à†®<t<ApâÕâó⁄‹≤|
7ÈN“gsz5ï¢é˝A≠ª:pÀµÆaP¥6_Uwbø//%¨˚÷å^ÚtY⁄&uEÙIn‡SÕ
•∫ö,/˝≠HÑŒrıƒÌ7Îÿ(¡¨≥"≥G[Ü,1sÒ6Y-Êun˝§øGÓáäøˇ'í»ñà]jÉd≥õò%x:¡_5¿∂¸˚x†z}é1‘\‚˝º�9
täØàﬂÈ˙�/$0Y≥Á¥‡∞Ä1uÌDíÿ°œ˝u°¶Xä"§ÊËø»üéÃ«õbıwJƒµbàÊåÀe
Z¨Á Ã…Ì˘§ÎüÁl[¢bPê9°˚±ûõÌi#¬»ñp
–46{%ö©bä0—›tHËä¯p˜=X\ò≥ù êïë˜Ùá›eº»ŸØÈ�P(å∏£r◊*T†Bòñº†[Ø!ü?|Ï”2Ÿw"«πeJà˙ ˚‚ÈÎ¶Af˚∫◊k‚IæÉ6∆%ÎŸìbÕ∞+&<’∞’_TºÍ
≠Œ7¿t\ú›†R{�æ8†s€*ÕW‚
ˆ¶¸zmˆÃ3•8Í>y÷|{≈Pæ|‘A{Å4u62Å¢˘qgCı*£<Y …¨k;TÀ¬àØ‹˙jˆA+ `5—ÆÂ∏AdòÃ¥-ÅË›ÁTüø#‘˜(‰XñZK–_@º)™G%±2•ºÙ—¥  XÔË±qy0&ÂEÕ@1)ﬂØÙ ƒ!°TPˆ6õ"ùI=ü[è˝˜±û]WtŒîa™!˙ïH
‡N»ìò)>ÅPç	˛Û¬Ÿj˘ãÚÛ´õ∑ÌuY7aﬁ`BÏ¯3wMÙ$yå
ÿ7|¥¬÷E¸2;@ıV]‹åj fX^0ÖÅ'ÙÏMD–Ï“$é1Ã‡†hªö·0„[ûi?-ÀQ» 
¡dÁb◊Gõd∞æì7‹/}ôì£ZR™È≈ºyı3ÈnAÂ„¥$Nçœ€cíÁâ2≠˚â∫÷Q˘Ø
3Epﬂº±·Väˆ&ÇUáÄ¢ü?TTØ∂ëö©∑Ÿ∏Mmı<6†NñÇ°∫OüFm§H&Á"N±5à'çŒZDÖﬂ≥öÆ9fÃ•Tf+ÿﬂ1K•y�2î÷5ˇ˛æÃj Bæ3 πmj∫≥⁄∏N=Açè?€&£!K¡ûÃÈ/≈]{Ûπ”{RT˝·?œy≈◊_¶GÌ'd©"Nˇ÷Ä‹ShJ|Õ/∑Å÷ç�˜[qsw°æGƒ∆ˇâ‘∑?àU3üçÿ|ı†ña‡X·s«∆ÖUÒé–‚óä˙Ó†a÷_7ZPè¸\(ˇÅ‰À›˝>ÿ3+˜&çÂ…6÷–Q[ù~6ïZ7,¢π¶b§WVP#Mß⁄ìm&œ‡»J‰≤*˛‰’o±Æõg¿“™j(˙ÚÚJ~P4ëxC≠O’Ox‹≤OhSÏ©[´¿ä	6Ën∫ouQ’r»ÂÛ±%\Ö%áy¿+'=ºBÕÌ¬'^I+ÕèhC9n|û>∏Ø⁄<Â\�Îrú|‹=n™åa>Aq∆®è ¶h/%ß± _&Ê≥¬∑èÃJ;¶Á»¢´≤Y˝G]ÑΩFÎ◊Í“cÑ%Zlhaü¥∞—ˇ}Ω]ŒäÊπ(4›¬∂Oøgk‘√«®Ò\ ]ËÄÿ≥r•76Ç§Rß¿y”»Q[¿‹k™œåŸò˜œÃ=÷Ç«Ñ]^¨–|kL˘]”©îUúær~;\Ês
ø¸eÂ°	Œa6êÑøF`”—�ìå# µ2≠¸â€Ë˝©`	[’]n‚„ô üÀ“∫ƒÃfè”Í)	Æ†œŸ6\›'ÈTÔ>uØN^OGw˜8jˆPÇ«2⁄ØW‘+˛–œIo L"„©l6≥Vxªµ·teíÀ∏Uã÷Öh…(ú]‡¡ªwQ≤˝|ﬁÕà&ÿV¬ÆµÁ¯È@ì‚6BÆ–cg€©ó˙¯oµ—xòî≥◊Ò£¡‡ƒZmÿ¶rÕi†ÑÚ>úPz�ÙqùIÀh©4
[≤Û¨◊$âSùÑFoÓSâêi¢ÇTF¸—à˙†÷‘"}Ñ‘xïüi�Xk
?‘I[.'DΩ¬‰E®lÃ63p¬3$‘Mc ﬂX˝Rﬂ®Äbægı8®ÍJ∏õ,e¥ˇz(”¯&≠ûø€Ä‡ØXjRÛhâŸ=˜HåˆPn‡c˝J#¿v`»Y£[Â‚eHÌ˘ÉÊÉÏÄ&úv¥(–Õ˚ΩØ…÷Aﬁã˚Ö∏°8¡&ø∏€\ñÃb]�Ø)y™p7∑7‹»∫ú7t˛ãT©¬ÛgÊã£mcVòL–´+ÕMÕú˛8^"˝¸ô)íÿ%HT{Ò¢=˘…rü∏ò(—˜à˛®é-à4î5U–e{ìÈ˙SÅÙ(K&ƒ⁄ΩÿNkiÍz_Üu1ıY~j¨ÖNÉ¿ºY9	OayıOÁSµ˚BÄ‘DÃ–êtMcÃ+/úç≤�Äµ3Òm€êUs&íüT�/0˙ÚÔ¯Åj¸≥jµÎÉ¢ëNXûçÛÉBŸàÚ_’÷ï±¯mÑ\
o„°:SHn]…ÍAoJå‰±?U¨ãÁﬁÙî„f{„ÊML”jóæœVp#Ÿõåu79µÂ≥MÇ,�1ßƒ˝kîMv˛oc®ëÖrÄ0®#™ø Æ74Ö≠&œÏ»»9êäa«5+–†:6Âº(ieˇòò©xTJô¿·(Ôœ
ı«Ω»ô
ûN€…‹¸\”y¢‘Ö·˚ò•$i
ÌÉ˙œ‚⁄‚åß~ÀÙ\E≠¶¨íÆN1aA{Aﬁ∫˛l0hMÅ§Û‘ÆÔÔﬂH«O«:}^π3áÿlçT9†AnkÊxl
Ø-ÖëÄ€!˛J<Òñ∏W∂E†°ÅÉ+}Ê]KŸK˚V∆‘†£ùe öJ»wÔÉ ÄãÄî√£ä·æ(]“Qz
°˙m¬Rh√¬éÌg`˚Â�#ÿ¯EˇØf€˝Úì]^v• €”¨∏ò"ß¸n=Ü�ro#±�ÔÂ
ÈZèâˆ±ÛPS`\üUÿÌQ¥˚}÷ã\Zù{AV\öÊy˛™´Ω‚Êº£ô∆güdÈ~∆¨îΩbU÷“	q∞£"Ï
ê⁄q∆Qx:!˜Ôé‰ù*∏õÇçúTa!ò‡åá<@Pa§X¨}ÀOÅ¢…∫}MR∏èÚMòï–ó9¸û1_Àù!»RGÿsX¸ì˛6ÇNgy›6ÎÔ¸•~>1éÜ°ùí:¯™Îß<[øO•ƒßò
q =�-Ià[$á
∆ÿOrà~≈AõJè'œó™ÈÜw`ƒX-[FóÈ˙-B:+È±áN˚±Änπ3Q·F≤Üˇ•ˆ"eR&(ªék ◊Nv≤ù«µ#ÖcÌÜ3–o[8…èw“lrã†ª+≈–9Åü—Sh>°rôyC,4∑§_
XT’‚ÈûîÎ‚¥?{næÔA¨¡Õæ}NŒÚ] ¥+è7<z÷‚GŒD„8q≤2≤Òërh’¯f6:Úò7\_^ÊTÑ]<G;7Uÿπ5à–P¯dzéZq≥SóY‡•cÕö˝∏^UÅ˘÷4-ÌÁj¿Tõ∞´”+-ìﬁÃ˛¨T'±
.bûPy¨S¸≈y⁄aE)ÍÒ¨i‡àxDΩ
∂úà·?‚SVJäçΩ�O$Xêã®¯”CAx ãÑÑTFƒ8Hö©B˙‹ÎÀÏ1∂#ù˛|hÒÛ˛FŒE�Ô÷‹OejgUn•Eß6êkjkV·ì⁄j7÷<ud‰»f|ªÜÃ	∑&ïud⁄�üÀ;Vò ÓrVi9ÌÎ•=Cñ≠“8>QO±Á�K9ˇ¥QÀ>◊J¥@û{‰;…¸?ÒˇW:∏‡Çû%ÉR,À°Ÿî∏ÏáZÛ·\,
Oƒöic∫nÿÇ\?�¥]<ãº
ï-çDjΩ°ÅˆëÆ#D$Üekyk∂º0WR™é±è_÷\ë¨â{˜.GM_q›≥»·ô‘óSâˆ”«b§∆tHº3è∏Ö√0çÔ√Vœƒ‚".›2Œh‹G OâÛﬁ˝[’¸d9+®X>∑©ˇê	n…ìßΩä‚gæÁÑ¥ÔrÑâ~√@iìL0í(òÎçÙÏëá∆ÙyÚîè Î…∫¶ö·‚ô¶˛ã PÃ váz¬çe‘ÿ4’ıGLÒî|8±BΩíÍô1
Fq¯<·§bÊAÜôÿXÎ‹gF?ﬂûNûèh0íJ‹ç$$®Ÿüº Æl¬1È∂≠ô8ö%åäøipC«^∏ÆøAÇ3ü7‘∑#�˝œ`o)C‡BM«aÒò\IÏÌ>r•ˇû0ÿjâ|´xù%BÖü√·„
jÜ¿Aoa?∂2Laï”%KŸ\”‘§˙;èZùÂq¬¬∂∂ÚÖ t9àcÖ‹Dr˙+¬ë¥µm◊.’“Î_áÏ√ªNÍŒQEÌîV/˘&%ﬁ î1w3Q‡Æ‡5wÄ◊Ö™∫Æ-N|ˆ‰È,]ã√π¡›Û¢9e,3„ëÉîeáwì∏ÈrKÍ,;ˆ±U˚›s—k‹^5≥@RQ(Œ‹_:˛	ÒåyÀ
ßE	B p¥¥Ç…üé[’S¿<x:xmpmeta xmlns:x="adobe:ns:meta/" x:xmptk="XMP Core 6.0.0">
   <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
      <rdf:Description rdf:about=""
            xmlns:HDRGainMap="http://ns.apple.com/HDRGainMap/1.0/">
         <HDRGainMap:HDRGainMapVersion>65536</HDRGainMap:HDRGainMapVersion>
      </rdf:Description>
   </rdf:RDF>
</x:xmpmeta>
���Exif��MM�*�����������û�������§��������������¥�������º(�������1�������ƒ2�������Ã<�������‡�������ái�������à%������r����Apple�iPhone 12 mini�����H������H���14.7.1��2021:08:07 17:20:07�iPhone 12 mini���$Çö������¶Çù������Æà"�������à'����@��ê�����0232ê������∂ê������ ê������ﬁê������Êê������Óë�����í�
�����ˆí������˛í�
�����í�
�����í�������í	�������í
������í������í|���Ù��&íë����941�íí����941�†�����0100†����ˇˇ��†������¿†������–¢�������£�������§��������§��������§�������§��������§2������§3������:§4����1��@§`�����������������!������2021:08:07 17:20:07�2021:08:07 17:20:07�+10:00��+10:00��+10:00��� ⁄��çO��8o��)ù��K5��π‘�������������Ÿﬂ†/Apple iOS��MM�$��	����������.��ƒ�����h��Ú��	��������	������‘��	������ÿ��	��������
�����Z��
�����r�
�	���������	��������	��������	��������	���BP ���	����� ��������Ç��	�������� ����%��à�!�
�����Æ�#�	�����∂�%�	�����é�&�	�������'�
�����æ�+����%��∆�-�	�����û�.�	�������/�	������8�0�
�����Ï�3�	�����0��4�	�������5�	�������6�	������Ü�7�	�������:�	�������;�	��������<�	����������bplist00O�†ñéÖ})� �s�–�))a∏†�˚�3†ùõíà2�#��i�o�3�”��•�˛�!Ø•¶õéS�D�I�T�Q�/�¥��£�¯�˛�π∞®¢ñH�V�J�X�X�R�N�ä�Ê�¿ªµ¨ûz�`�_�N�2�[�!�m�Û�»æª±•g�3�`�Z�?�c�%�e�÷�	ŒÕƒ∂ß{�1�[�\�c�]�5�@�á�3œ–»π¨û�b�[�[�u�J�J�[�q�N—”»π≤®�.�;�g�J�d�X�:�ç�ˇ�b —…ø∑≥�@�;�m�z�X�b�R�Ä�≈�`Õ‹”Àπó�U�e�É�ì�H�W�W�{�˙�7ÁÎ·“√∏�b�Ñ�ù�{�Y�d�H��≤�>ÊÓ‰Ã∆œ�{�-À�æ�L�b��“�%ÌÏ„–»Ì�d�üÏ�√�À�`�v�)�ü�àÔÎﬂ“ ⁄�[�ñÿ�>±�y�<�G�äÒÁﬁÀ«Â�\�Ñ¬�Á�†��c�i�„�����������������������������bplist00‘UflagsUvalueYtimescaleUepoch��Ê¯=;ö ��'-/8=�������������	���������������?ˇˇ˚$�Ëüˇˇ*��‰Éˇˇ»“��ë√���ô��������Äq750n�63B4163F-9CF3-4A37-B29C-EE9266D41944����˘A�'ö���>��(���*V175D5943-0F13-4E4E-8573-0317CB551A8E����������Ã≈�ˇ˚������������������Apple�iPhone 12 mini back dual wide camera 4.2mm f/1.6���
�����S���������������E����������	����������������	 �����K����
������	(�������	0�������	<�������%������0�����Ÿ���d���ë�����������
���d�cœ��n�������2021:08:07�����A�������øÂ(ØÑ[^<Â> „Â¸\ˆOc•€◊®ﬂ≈˛‡*©6îÆΩá≈‡MƒÇØ^VÉ]G˚G∂µñ˝S”#*â‹‘Ωr_˛R„ôàDøÜ$—æPN{v«∫ôîcí§o
]“kÇGÕ(ÃÎ“œT;?ç™i"‰≥!™õ‰Ñ3j};$A˚|Fu∫—¿4øç¯∑€«ÓGy¡ªV—sÙ”z—C∞m””•û)c{îàG/g^bê˝:—äÿ'≥À‚w˜5◊÷)Èû?@j÷–¶≠∆1£Z"Ãû©êä¬ô™#√ÚÁ~&onÏ≥0F˚ÿaPC�)˝9iÛdJI¨IHü©V≈∂íh–ù
ﬁ}˘ï˚m
{V∏bÊ˙Ú‘—<º:®÷%bªz¿äkﬁqπı˜«˘ﬂù'ØOørÙÓ“àÆ(#¶�≠‚CúB”SıÓéo_‡tÂRøƒjÛÒD°\ˇ6π…ó•EA~∏ÓZá√…5!b^Ú¶öÚ˘~ó›˝πbà2rÜ„™Sb≥— Î%o€|kıÜ$#4ßXã]∆ –8ëÂúÁ≈ÙÃÉS∏*D#Ú[ø`Ç^‘ ⁄Øu≈ùΩÁÍsÿWWxî<¥ùLŒA˝áÂO««|†¬]íB?∏clUm]_ÔÀe?T ck¶'öêõt;ı.ˆaàN<•U~x÷a}ø Îi≤>D√QÜá?Vn$øñD°ç§R˝˚ı†”èB‹ù�Qd2Œ"Påø≠§≤æì≥Â´˜N|Ú¨µÔ€Ôvom;^7-√HÁ
c~±é_IÓ˜X˚˙”ﬁóZ£9ÑÕ∫Õ°ûÀñRsÖ5≈∫V≈}g|y“˘b¶Æ" ΩxU·ªh¶”òñs•rZÖƒ≥©¡úc¥¶ZôÕp.G€;ƒÜΩ>B|ûåÅl]∆æ&!èΩ^¢i06: @Z≤X!
ú∞\‹>\H˛g8cƒ@´·•XP±¿•éäX!Ä)uÌàÔÍûV÷îç†Hª5·ıé°ß[,¨£AU≈≤t&¶¨Ç!’∑Q™ßÔ î-∑¬’WÅÔT}ÿ"É$GÃzAÖ.
‡x·ÆPˆ?CÎÊ≤ºﬁYÍÂôãnäÿ$œ+E¨IFù9¥wX54üƒH=∑W8è\“{¶CX‰$5‘eˆí™æ:}D0ÿ?p(≤�≠N‚\Ì‹∑‰B]>…Ùr0¢Â˚÷0p6˝˙ED§THkdvÌ°+P©Æ≠·¿C}ä=°‰Ù_.G&7˝“'6]…èî∫hn(÷9Ãx‹Ò≠Ïssıhn\©êwΩ¥œ=Q‘’n◊«◊Vÿÿ9S>~"ªÓZvÍuımKÜØAP5≤¡Uï0ë¯âÊ{WtXò“CÏgáSBÒÉ,Z°¿É∑ë)5?G¨`oªÖπ√L{5"9•œ$ˆîxã,Ñro£™xF?g‹'"O«bËøôq3Rw!lëhµ!<ß
7∂––˚TüœŒ"£ÓYÖíx+u l"ı†I?c/ı?@ò´3/‰íg$
ÿ
ãÆ,í◊@ácåŸ‡’›˜¬—híBöœì¥LßS)”!™Ù?oÛ›ˆ˙©
Wp¶3Î ][¯ºvÛû±\Ë™ì¡÷H}/∑*gøHTÁΩ^ÉÍR›∆Q!ˇ·‡~ÍÛ„d‹–Sß!òÓWŸ∏œÕVu÷àw&ø~–¶∏xîyn ¡<Yå¨ª�¸»“©òzu–9”i^ÃÑfÖ—{Ö9∂hähM"ÌÔß_£LKÜµ2âÕ∫H(u83§Ëe7¿Âµm5hÆ�Ø¶h;5ALˇ˜Í√ÿ∆¯q5%vL˝§&Bd€¡J!Htq^y◊I	X8UÓC
,∑#˙xàô’ì÷W∏< ƒni˙_dàÎœPé†UQTfZ‰n•EˇÕ∫µC‰eœrx@ﬁBY7ı8⁄{9ÂUúÄñkƒ£b&¬DoÛÅ2œƒßÀ¿ÍXˆõ≠îëkeM°‹ﬂÅmÙÛb≥ŸW€'?≥EW;≥º[áƒµ±Æﬁ◊ö≥å≤`N¯3¢ú%úµnR∫∞Ô»≠� Ñ	‰mÊ¿ïG¨h*Õƒª)ÉqPh–∂8⁄SWÉ˜i7&*qØ‡…˚ô·l
¯à#√Go’),oäJ|/≠‹Ag≥c:∫O≤Û˙xN∏p15.ÈäG¡VGì D≠CíÔ‹‹[;>Ûl¥˛°µÊ≤~≥·›í≠&‘¡Ú9áG/«ãp›4>B®Ó)|ç)gSpyÿKF$Ì¡j¶ ñÿí∏à¨®»7z>‹VX7f>…}ˇ1ıûóx`ªÊ2RÔzŸMˇl—ßˆWpÇ«—Ÿ¢Ù∫bE3^%9 5∂1 ©Î_7+∑z
HÀå ÀΩÚOÓñvÉ˛*í‡ÀQnµ$ïÀÉ√Ù®j˜#|qÈ˘JûCfı\ ˆÖÂ‚≤-÷›¨ò¿l3Ô*„ÆI–öÀ7∂™!ìô0rõ—n™„`1€û3Íto¥•r¬Ç¥O÷ã¡O<€ˇS∑o†ï≈ÍD@ÄQZõ@‰aûD!nﬁ:ˇq·EègÜTú¡!√
πz´ÙÕ›A·◊CúÍÅ#’Ë˘¿‡˙k°ÇdΩ»„∫®˚∂è∏3KÙf
tæŸ›À˜Ókì†)\EïA_7c‘><È@[ﬂGIÑN\Ãv=DS˜kvWz(†ãˇQ¨™7nÑÍó#í π˛¬ÍØåB9¬R,º)V·\¬b˛´l·â!Ö£ã˛˙®$¯µ(’g[íóx~û˜	"‚ ¯j,^8á/V~Q¬ΩΩG/“äñeâÕ–ƒœ	Ù¶)óã„HÁÊ◊3µ=kaC&¨≠â0BÖ©øﬁ/®ÙË5hÔ±prA≥F*ô*∏PÿYq‰-¢˘tQ§†©[aÖ‰ÚÊsJî,ñÿ9]4+~ÇGq¡≤»Ò3É‰-z/Ì¿—7R‰ô*5X{‰|Ü¨s∞Êè<%
ª•'s˙PQØD88ûTR%xJ˚P—¨u»fj·Dç‡fi‚Øôª!ä"◊N{ﬂåıyD—XƒRó€`™fƒÚDÈÆ'Nˇ√y°Ó2—7Hdw¨®
µ<æU®ÑˇÃ+ÎfÂMÁ"∂8ì˜OﬂØhé?wÒçÑxº"›î¥Êê⁄´SÀ
„©å˛g1‘JΩ:£≠-„ÌÀüU+_‰$6◊l.£“ZßrQªŒ%/Y+_!oä ¶‹è∆nÆ£Í¸Í˜
*O˙ ≈ñ-å¥a€Q∫L⁄Ø‰%Û:ág¨∆(°
Ÿ1Ó# %|rÄ! S‡Ùx“
ümàH=çâ]Gz(ÍﬁøÄop2Ù≈:È–⁄_Ìr/ßÕS∏;&vQ⁄vi(èß≤.ÂH'VÕåWøî_‚≠ÏE·:i¯DúF<^∑àAj±‰)’µÅr«<1¬ƒLß`®t¸¯kávïùÃﬁ: 	¯1ÇdAûgÑ‘MÓ“e‹	„£ú∫
ÒSÒÚ&~ 9;tJBº¨*˝|°	Ÿ¶v<ÖÓ€¬Qˇ∏Ekrπ	<´∑-ÿﬁ/uë¬‚ùîÚE…Œœ∑7#GÓN›c˚"vá´OÊ·+J⁄∂d≤Ö^£aÆæzy∞3⁄uœRxfﬂB ◊obÏ‰´�L•S∑ˇáo QhÖÍóút-2)Kl]‹4ˇÑdÓºî¥ÂPØ6∑–PtJoø4ªê±“∑ly©˝esqá†é„—÷≈$&…˛ÈR»–´oßÓõı±ôı[ª8∏Ú˙‰§‚çZúÍ‹©ÌΩùü1
ÇsËGiÙ‹&∞ç8”ÀÛûU±)H¸7éF≥5Í#[K'Ê3ËT¢˚5⁄≈î€›x-h»°6¶˚v.à<Fê’õ∏lu®«q~˛ïM,Ûùcn∏ﬂ}¨bÜ·ΩmÍ˘L≈Ωæ”FJ@Ëıœ4ß`TÛ_H9WvfÎô÷q-wÜ„Éıvul^ÜÆÍ∆åK]HùU®S≠ﬂ¬ydí,iû4à^¥6qì'mîH'TáZGΩ�7,	NçïnmW+⁄TpâKÔNá€,Si[á∏∫�ïòEBEóñ�4mK">˙¢	PüòZKAÚÇÉ··Ùÿá(-6/$≥œ?'"·nÇóÅ&jªcåÛ~/ET˛x∆VÚfÍ˚WÄ†qÚ‚ˇë”º©Ù•zèäÁ§�f,ïú;ïTôƒú\É¸˝€I)SB.“˚àÍß^Z√cÊôâ∆GnÊ¥	≤‡&(#ˇ¨ÒaÊÓá¡ˇ2áî:óÎ@m0ÉN?X∫n%ë∑ÖöpÁrD°éÄπMç‘Sl_(ë√¯s„≥¬ËQáÙEC@ã˘µáu€	Â@ìÓ€Æˆ›ìK  ·öáC*ÀJs·”…v&x]r˜f£W#âms◊~Êö+Á1(¶ëÆÃ‰—a
ûêO;¿êzdëã+è˝óÏ¿dˇj‡ PP:ﬁú]ú51·E©`ØS˛€∞¡6#ëëŸÂ´™sÍìê˝¨‡ŒÌ†¨-≠A„â0∆·ToYµÏk‘d•€e4�5€�“ür¸¡à^CÊ(Nö:e•pè≠å†∫’m°÷îG#Ò¶G^d¨CÉº”åù)Z+Í⁄˝}ë˛‰ï(äL1á»˘∏§y•I[¯J˜\ﬁPvu´§YÆÂ~∏Ar5 Õ@GdV’ü:tVÚıöÍbm$ˆÅ6ˇÈWƒ–¸®ƒh…î∞åÎßnOî∏π$“’¶ñ¢•Á@≤ŸQ¬°È©}9B%xG$ÛÇ¿£™pöö≤W‡óóË˚´h(∂≥+ö„
Wªî®ë8˛HØ ˙õÁÕ{dîøØ``6}∏Ò†”áS2¥®ö
m†.4$h≠à›=R=åyE†fﬁŒnüd≠Ïﬂ‡É^>È„ô√∆Ω_önwê≤KœÀgÙ˛Tr›≥¬0®X”f|êäÎÛaÃﬂÛÑZ=Ø€ÏƒÜœT∆§¸ä}èå•“bæs›Ñ≈ƒ˙q]L}_Õ\π≤ìRÏvãñÑz„çY2Ñ»l<∑Î√ƒ˘�%Èt°ÚC2h´ÿâv'&éY‚ym◊cu
8W+U:ëÚÌ@ƒ∑S˝È¡npB;f”≥%ËzV|:&∞ÛW¶�¢√*±—Er≥y
''2†ÿ ŸT˚ÈÆuìbÉ0é\/hcÂ»Î&^ª’N<®tπÅπ¸qÓ`´>ËóœërÙXŸ†»º´ç}Æ{˛÷∫”r˚}ÖÙ=Õ†ŒMv5c·©wÁëÆeíÀ›õıiüGÍÓßÚÑ4D[+˜∏l˝]—/zSNÕ�ïzØÌí‡∫£ÙŸ™*äAªˇÓËVcf˜M˜˜¯X< †äÈd_◊«ºxÔ Ë™ö ¡¢‡⁄®P…h2jJqM}±u†ãUîµï¯Ü Ût«5ÉlµÂUÌ…zÂ9vMO≈	Eñ⁄G§P;eh¡L˝b¶…åF†Ä-ﬂ†Eê1Ñâ|4”¯^ﬁ¸+),FÎÉ-:¡ë:jø<é'ô‡èÆŒ1ŒVNA∏jÓë	éj›@%çÃ∂4t.≈π√˜©«˝è⁄‚d™ßïáFü∑µó¶∂-·ı∑û±fËÛ%:Ë˘Í˜ﬂ�$ûˆ*Õé\'i	@¬Í^Íµø�êØóÇi˝ŸÃFkcño¥ü0ﬁ≠krGÃQõ+¡HGØ"ÍœáYo`µá≠Œ¸çÑF#$ãäÿ
ÌZu}„1L{∆v≥È!n¢÷‡‘Ñ∆√Ö˝çv+à2+©¢®yQë∆Ábåî1∂îöv¸gefõu˛Mí≠∫ÌKÚ¸A·Wß≈VæZp™ÃÕ4o
uøˇ§û!ﬁ^Ül?≥÷!ˇ¬ÒH/¨æ•äúñ’´ñu_⁄∏`„¥qÕÎ<ıyœ0¸,¶Úïí·éQãﬂ$yÄ‹m;Y-*'‡NÃÓ$”>+Ap…=Zπ9ÿ‘®l÷˛‰ú8ÄÌ úa5√®ÜKdÔÅM+ŒLÒT"?2ﬁJtµ‘SEvÓ>—˙p¶»$OXu´ÓÕ‹S¿z…='BOUqü Ê∆Jˆ>ñÖ«'XÖìixˇHÑt«ÎœH√ˇ§ ·§˘xŸ$ÜÆﬂlPÍ*7WIµÀ˚Ñy˜@guΩ‰ë÷n¿≈ÁenB _4ˇ∫4‡V‰A_A)·ã3≥i
ÚØ≈
ÚAq_ïÁ[≥”˜ìë√yˇ&—ÿWJŒﬁ^` ?9AﬂÑéï¢vUl ºì{{+™∏K~/µ}Óy.ÌN9ñ?\Fv£»*ì¿Æ	7#>∂åA·´µ∞H'≠-æIñ@3¥±9
�√h5Ã¢‹"qWËÊﬁ›UsJ-èïÂ€'Ì˜~⁄WÁÙfê≈Ωz6>�ÒÛß¢§\|˜\êÉÙ.Œn√«bC§èJ•0∏Ì∂Rñ‚ÙÍ•Á"™·1≥Œe 0%ﬂC$ÕÄﬁ¢t�dÇ®≤‡Êâàèë(6e‘±Y·XKõW~Îh,ÅÿÌ
øX|#ªf1Ö~¥S„Äe[≥Ru¢[M>
Àì1H%4RqÄf•ëk=ı˛ù¿ ∏@ˇ„vO¡˘}RvÓZBÏŸr
n`$Ntiªﬁ±˙%@JQ#‚ΩıΩh≥}Õﬂ©D>¨ÔSDhÔôæøóöã[Õ≈∂$˙‡D8ÚΩ72™]"8P‡•Y—≠ˆíÿè°v≥E%ù>n:ús¸®� †‚@FƒIåFÊ3œŸ⁄n[}‚‘Ö.pjêW#D∫ΩoG"‹_éTÖÏLV1[Â†(†¨9“Ò2Ø¡Ÿò‘
VW⁄‹‘ãæ›⁄˛…æ¿F}q0˙≠z0x≈EŒâ:†ÖkòñA€6{Ô*/AœØæœ™ õ⁄Äv˙è'ë ê£mÔÁ™_Fµﬂâ%≠À§˜¨∑9›¶?ú…•òÙ=%»v0-<)5tÚÒ¸øÏˆA·’”_ˇ+ﬁ‰|pás≥£%Œ96≥-˜Añme˙.[Ñ{>FR±©√ÕqUö§jÓ‰ﬂ%^dwÑw*≈¥œc–!T‹;H\)∆Œ>ª 
hçÌı=qnvqtÉ"óQ>˙D@u|ÿ3∂ôT}à,¬!z#h⁄ä¶≈‘ìN8ÄÚ‘3˚¡CÏöÉ–“P∑–"M}Ÿ&a£Ú
≠l∆´£ﬁ9
s_»†Ò
uﬂHyıgw_õ¢û^(«ÿ¥û+q<æó>‘iy=£“øj±9ºu¶
{é=Ió*ùü∫OâQq‹ûºê„)eçJW◊çcÂ∑¢%z˜ñvØ?≈¢Yé˘5±<±&î—^-Â˛Ò≥Ì≥ﬁVEvòu›‡Ω¸-∞w_nÍ~– ;"J∫π–Œ9ÕíÎêM(À"èûoVbù∏’3’~hEjºÄ∫|¯±¬:Ër-4ù˝ÎbqT!
e6‹BM%êDõ§ªïLƒï›ÿ qﬂ¬n¬÷Jõc-ìk£{	#ÒÔúÆéeA]Áo
nn£ÎÈŸÏ©ü˛kh‹í®E-e›≤:J~ÇıMÚ„ bàï≈ÁäŒ0c|∏Ä¯ÜIóWÎUŸl.{¥…qóR?π©Ú&%õzøÓøú}ñtÃ‘)ÜŸûEÕï{ﬂcä(‹Y(ìd∆#§∫¥…9Í ÿ¿= 7ÄıVÛÖaK‚òﬂéõ6û∑| 
ùRí˝ØœE‘ﬂåÒ8QSÁ_˙Ì©∑i±o kÙÚæ@∞ˆi1NÕQÿ7=ÈËo	Æ¿{ïÎHÍ±ôà}∑”≈≥54~≠Hûf¿ÉÕÜÄPQfÆ¡M0Ä>.†
ôZ»LàQOfwXÜÂ<¶ÑÏÿû{ˇ"tœ¬s`zßüü¯Î<ú*‘’Ëº-¿ô{àoÉ˘‘
<·!’Ù,FCB.H…ê]‚…)—÷¬P´Ã˛X¶Í»ﬁãÛΩ^™‚…>ø÷ÁB
ei–?#Óú°]î∫Ê˜t‰†0†ñT¥⁄çöÚáÄ<ó≥°ª.‹„*'ÌÉd__ºv§›¨p-πë£m[ˇπ«ƒˆü—„πü≈dï‚<cè9åú√&˙mUe-Ú}H√6∆≤ng·Öàc∫äãoÔz˜ıõÖC’e⁄oüÑ√+˙w;®]
©BÕ\n%Å·ÖæSBÁ3¢ã≠XmDåZË∂”/Q…~b*3˛IÔhòc»n‚˜ÿîÅsi‹s’∆ÆïI¡:´	∞úQY�D˜úï'»6D
’æzbÓ‚Í)Ù‰«˛W3l/GØTg÷÷ ï÷fVVfQ†∂*ä
FÍY$¬ä_2¡w®ë¯ñ¶7Øtæ/o2œ$‹+M|FßÔèc˜HÎ`˙¬
aÄzÒ‡Ë*©«“Ie:mqŸ€Îã™~Y7B{÷ß”`˝ñâÎ∞Œ’R∞qµ.ß+¯éo∞jÁòL˝BRjëÏ¸bã<I’∂Òı$1‡∆∏xãæ22»·∫_ÿ&}•ù≤À:Â,ûl=´Y5íeéò'Z-±Ò◊ã˙ qk´gÅﬂ”)8]ÄÔ≠€"¸JøàQ≥Æ‰æVG»±›ÿ
™⁄BÙ=�≈º3
àÉß‚Í
m¯V<Ì∂5uzˆ¿?«É√yˆÉ±ìêêç÷JQï
è´†MRŒn3.cEwòæÂ˙|X3dÈŸSÁFv‡*qÙÁ°¯«CQü'=ó∂0/�M4∏ì%Aw_-wJ±‘Î+¥Zõ`Œ£û√~=¬y5∞^Ñ‘v+}≈d$¥â¶
™∑a›sÂ+€ë÷f—•PÃÜtaîñW÷Ú*c8◊â6AºL#‰:·Xe"À~Kx?p[Åë&yÁÂY¬õ Ã^’OØ.Â·v´.î∂·¢¿:$∑9ZA±„¯ıÉv±û÷é∑¶î§ôã>5ñ√�ıyS›8:åoé5+6çbü@>^¿´TÈV–>åDÊ)$ªÖKŸå÷¸—Òá07}€—Ω2©€ÃfN¥7∂±Ä~Ùh?˝".àâE–"=„ù∂ƒm5	3h≤πy_zè°ø;9ø	¿Œ∆ª÷∂Bß;bx»ﬁ]ÊπD2Ã∞»£“ƒ≈œ}qá»@•l¬˘1*Í⁄7∏”ﬁ¢3[j4,TÔX)
˝ÛC•≠ì≥∞1¡ÿ≈2≤´&"˛Æ9éπ"æ>µÖ6ëõ<¡ÜçΩª‹z–“=äıu'æÑècê˙»^‚iÃ(÷ahÿöEõ’b7-:/t˛�9ünïR*ïZ:O1Ê)O⁄qí™ﬁÜj&õÕò)¯Tï°È≠Œ∞ítHB®L¬˜)ÃU€å{á±ßå¢ÛﬂëÓMéwπH«UÈR-YŒ´fÅ˘§'}U∏Õ’∂gR⁄õM<à^6Ñ©å1’N-g,ZB¯áâ/∂«%#˛ˆΩdDHyR3â¶MÜJ&)=øvR-yË*@K˚¬±rWØÕ.#\TˇkÒ€Ú¸Aµµ`òπ	E?Iùà?)ùdU®¿“8§z|H{õ|a^ªÛ4Y:¬cﬁ
Øc¡“Æ}—Í›ç◊#«wEz+%ÌR≤t«≤Øk˜E◊’??ÌªÍ7ÿ∂^÷∏˙%∆ù÷À^¶ï”áá*äŸ4ßŒÂåÙ∫à⁄ac778TÕÉi®ÉEŸàOü ÿML¶∆Rg§NÉ¨Üö∑±Æ•$ˆA·‹`KÍ∫BG/M·ò›I·Ù 6Qzõ?Ÿvå8ë:”rΩ˜–ÍÃ◊Á·§M*7x<⁄≥ö†≠‡ø	˝I;¿ü,G∑ÌÎ~ÎæR;ë>(·R6é\÷
ÅÍá ¡{—‰∫ıW”‰∂–‡ﬂ•~†¸È °—LÿûÍ≈'˙ÜÙ›8X§øƒ•Õüüô¸XWdÔ¢Ä«)ÆùA´¿Äò&#º
£t˚}Â
ó≤C”Oπ1≥œÏåËërò"jÇF#<÷ïÉî
Fïù	gbËsTÎp•∞|ìë>zL@ÚΩÌKyî9˝¢˜¸ÑÅ“Ωì‘∫kÑÈjZë†uπ”ÖÿiR˙[ç@4
6∂œœ–rΩ©r`ø∂2xâ´‡Ó”ˆ˜ë Å"œÑË˜≥«Îˆ∆ZäH´w.ï3ßˆ∫l¡ûUÇB
∑
W<òÆ˚-HM»«QË¬G)ep$∞K3OñÍ�K˚ÄàDŒæ?ê”Ã£¸±±Âﬂ∞¢∫\ƒ[èÕ_(»E„˘\mtíˆøïÆ“
‘iıWƒhìÎ"‰àô%ùH‡y´ûrﬁOi¨·õ˛òõiO_€ﬁ¸UõI
øËçô√√cÃw:oÏ`=O¢—œQx¥·ﬁ(O€{mzæW†#—êÉiîüÂTzoÃN@–≥˝[·¯Ô≤Xfç∞âW8◊ÿGÔ˝ÿ=∂ÉëY:T≥zaΩáç‰â¢ÃáàIÀ≈Y<√´K˝†°síÒxÅ}¨õ”B√ûNG$)]≠D5})≥ùÀÏz9◊∏bnœx7oÎ+˜Ü•xÜ0>5tTpC/J’cOûÁYÄëé∑◊D=⁄y‰j,/ÀÈŸØÍz+tD|±ª»de–3&�SêV08JT¡:4ëryß∞à¡K[‹ÈÂˇ *G9F
npP™åq<áxuÀÇ¬‹9~Dœ`„“2πh≥ÇÄ€Ø"F€îwÉ⁄!∆WdJ9j‡¥ÒMuß*:E˙*ÖÈW4…4Ö±ßı?©6⁄Ìˆòdw¯Y Ô#LÚ�ÙBÌ÷YLF=%·Œ∞(èjÇQf€÷1å …º`g1Pπ›ŒãèT˜*∆sπçΩä⁄«¯≤Ê^ÃÛ,Nâs´fÂÏãÙ4ÃçˇY∆‰å‹À.L{f/j¨watäEk§ìö‹'´=O∑‘põ˝ø€πBípÔ]ú°ÙÕ∆D¬ƒ≈SM¯õªï∂≠fóºØmÂ\›x∫Ï3p≈7whöçbE#3n^“l∫&ãnΩ¨€;‘ΩG≠/(JC¢Súâ‚ﬂˆbƒÓhCdÀ‰:ùø˛®´j‡ú¶BÓˇ@5≠é ïSIçÖ~˙ÿécÜ¡[%H—XX4bVì.Ö2Ωû˛h{TT@‹BoòÿŒ—∆	≠ª¥4íørõ/aãÒ7â‹’:Ñ•ßk>pçí√¡p<Ú:˝ÔpëÁEpÍk"ﬁë‚)N®›]¶oã,FzEäﬂE1_¨¶≈„-GÊ∞I≥ﬁhπ!ÒÇ9À˚‚jÅ÷∂ÄYÖπªBòu"T>�íÔ
›˙l∏˚Ö•ìŒO˘úJˇ±F≤.gLΩêQurın?°o`“fnÌH±ß7–‚∂3 7áa\Ñv∫ºWX>Æ[.Ã«+ø¥PfÌ›-:8d∫-Çá5÷¥c(∏ó¢G@5¿`A»óv≠„b˛WaûƒsÎ$ÿnåt~4y„È°ÏÕè˝Ä’‡ú¸;ñHzjé€Œ?3(O('|Bˆ˛ÇsC’)†~í2=πÅ√æù)∑ H‰ïâ)ƒÑ%A¿jó—˚E+¿àó˚JºJãßÔw◊îwEoßµΩµ¶Ú˘ÏN Ro*<Êop“0.ÛjÚ)ö…rÅÏnO
l…∆1J3‰3ñ∑†’Â`©+7≈ﬂ»qﬁ≠ÊPOñ˚kÏ7∆#	Í“(\£¿π‰wü¶ü€u5•ÕSÀäp]Ã™ø¢ßM$´‡5˝<™1ó
À1B32≤µ=¿’µ€n&≈}'‰ÒV⁄ˇπ1ø˙r;-p©ãæesê`«∏qîZ!€'≤ÔOYDÜ%1e
w´Û¸>N
df";öõTDy˚†œÇ8Äw™ΩÕu=◊|ì…É……ãœ%úWπ‡ãä$˝à{[MΩ‹Z5!�∂V!ˆﬂƒ„®»`\‡®¥rcôä9ô£ç˝MÅí∞J‡!NB§ÃÀFVyÛ+9'äù(◊≈«∑$[Í¯!yÒï5•{ç˚≤î2j1¥”CÚiD�˛î.5w!âT
Î’^ìÙiúIgN&>°+=Ωˆ£≈+kÌ£ÛeìnÆ0J‚omyf¶É≤CTS^ÀÜhc—π√¶lm«µÒ;=7�~¿®÷¿|}9ßb$∞Øûª3ÿ#ˆ·€◊èmAJÚïÃ|BÎrœ,°ﬁcπÑq∑∂√∞´˜†∫ë”1QÆÔÂµ®…"í‘‹gûÖúî˙(Uï√ÿ_‰	ÁIãp‹‡Sƒ3‰§H7º»ª“N‚P z·MFë~Ãk/á{rá¢z…LÔh*í7Ö@G¬˜›£ÁH-ÒÁ‚v¶\}¥∞ˇ‹èHòÍLvéA”ÄH¨BöK{ç/ö·—¢π•O8∞Éˇ¸–ˇè∏X∆÷≥ΩV%∞ãŸ«|ÄQù›ªu,ñÚ§$ˆØ±πÁ—@ÍÙ;≤º˜“HßﬁTè/∞ãvKèù∞Î¥›≠¢JòQE‡¶eCﬂŒÛzd+’vpyË€–Èˇ˚.√¨l3≠êï©ÎäO/#¯Mm¥ãn/ö=I˙ôæ|ä¨~Z®aqÂvq9Z‚~ÙnSY√B∫@Ã◊’/‘Äçy±hr`-rã#ÀÀBÖN1I;XH◊˚≠ìô'ûÎÏBﬁö)mÁÙ~;LõVNw–0ﬁ˛´[¿!ŒOîfw£è&›-íx5’â#~\Êd)üX
L°ËÎ-ÎdÀG~Ù÷¡ìTÖçs|∑Ûˆ#‹<{˚@ÿõ∫Y¬ä4»i?åƒ.ßx[–Ü◊º“é◊ÈØµ„ƒJ=∏Í¡ë’[BKb(»†√(‹9˜LûπXı$µÄ4˛‘©oÆ…9eÁrÃÚ
”*R	ÖL[˘Ú-lÄNˇ*oÎnìWÕ¬N
IHÒﬁà≥ŸY›Î∞'¡Z∫“Ji¯®§]˚&|CÛÖ|o•⁄ıuáTˆñwz+‚›…òCz–eu~1∆"ˆıΩß≠Èˆ˜ÌÕ8≠I®ﬁ
=Î—~cO%öâpWï=R¿‰˜ÔØrj$8˛ñ¯˝∂[¨=ßÑSù1ítrŸ?`”g‘ıYÿâoöﬂå¸Â“`Ïø≤jˆ2â±lÇ,£(gÔe*ˇ¬úDt^’Xı®‡�îØjû†
™ç^˜/§w/†áÂú–He˝Öõ˛ˇbjveî¿ƒ§K&^KÉ+YAn£
Y‡ŸÖö—µ©�æ¯∫Râ˘P;D0
ìô˜i%ÅÜo6Ûiæwäq<Id	Òú<=:f.É®P!}RYaMÑ$Ó‘Çùπü≈ë'Kaypæã,ä¥~HTÊa˝0≥¸‰àº4ÎÈ?œÙ£˙⁄°‰mAÍR∞àTó¡mÑ=èq¬=Õy©#‘mÿ˛˝Ÿ°µb†{C {¢‰Jûˆè∏�ÓèoX–nr‹(8ÿ›Òi…D—mMí 3¡ú1‚àù†w±∆∆idC˙N0÷âi≤
TÍPﬁMMjTü=8p´R`üÉFí∑<11©JcI>Éá[*‡<mÖÏdËõﬁ.ôo=˘p∆ºpﬂ#t—V›•úU˜˝ ∂—ˆ˚jÃö¨<¶[‚Z&º›{É‘Ôí¨Tû…à2P˚äe¸fä◊ïÕbKﬂn‹uH!Î’{äü“^˘Öfƒ)JÖ8r‚Ú8ÛŒE`“≤ÆeÃˇ“X∑HŸ;)�£iô˚x”¨÷—î-*g>ÚÂM]9Â–I∆Àﬂg»X¯˚X&Å√Ô,∂„™Xì
wììV¥ñ9¯Ñ¸π
.+‚pº2Dlt/π];Û%@éS

Y°nzwÊÔÇp≈
Í◊ï«®54bÜ‰ÃfÄ¢Ë˛∫∏§∂
¢vîÆ¢Õ´t"Ì^Ô1A'\[°¯«„NÔ)∆Äbhvt ß>4/>3_ﬁƒº´≥~}@ô1kK£˛‹é7ŒbÔb•^ën_Å.∑DïN’s$Qv“QÍÑ∆≥ *Øã€˚E‹ƒ·*∑ÎÁ‚ˆuËÀf€Ê§øﬁß?È*ÍLÆâe◊Ê∆¥Ow_£t‰ˆ”�ú’æºTˇ»IJ„BﬂÚ?`t”ªﬂM»fﬁÓÅÓ£√*Î·Ha‘µ'Ñ
ﬁ£búï∆Z∑——+E◊l.!$‡≤˚=µ'h*®cnMÆN#Ò√k]è÷ﬁJ	\˝{µ:Cƒ|∏$2¿êùêwÍ—Uåık˛Ä';ÿ≥†êÔ óïõ9†:ˇŸÏÀ∞Ü=∑ˆq�˘âEg˝«Ç.ÜÇ('˝∂@GeÊ7˘X:–zsd*fî≥ZIdoç˚ÔÌﬁÀ óãòÛƒˇÓïÀÂ|0»dDÿ=9+î£ï\Èáªh9
sÍ√∫äèö∫-dÀYÒ√e`‰f'¨jø)kÛ¯DÎÜäq?%…DÈKΩ∞$0L˙UœQíâÑ$¡„f(íÄÜIŒRº
_˜‡
œXˆ·"YvÖø·>˘∫N¿πù/83mË�É!$æhûáU£^¬s∂ÈÜ∫∑∫È=“ûÅOá|2VÒ±µDƒ#ÄŒA3Pä-1OÂ„íóÕ˝ZQ’BJüÊø·£´Gb˘Àï4|˙“vS£‰—!∑TÆ–«Ö2ù∏e›Õë¿3Ω[ÔÂ√*ßDy¯ÃC1¢^H°/Éx©æ6w»ç$ÆAeõ!6… À"ÂœqñÈ(.±¯¡^Ç˝®ã¿Tu‚;ëî”Úﬂãåkéãb„+M∏J›WG:ƒ ÎZ/9π9Ìòøà}&Ô≈ƒÌxô“∆˘N“7ùË“åeY„4ëÿ_–•*Ωºbãï-¸])Û»Á\™Çz`.&’2/o$iÍŸ˙!=,ôv*€∞´ƒî.Ò”¿pu˜ä’˘o˙è. ú-ïh9rπ•(íô$gOqKñ>S¡ç∑§Ù[t<fQQÂë⁄VP)‚¢µˆ÷]RöòÇR:W
Wπò~[Ω—ÑÌ~'ÛÀ,
qH°˝á	óc=%¡#.nI7öZJ$§¸∆Iı%∑¨îDäa™Aò €èÛ‘ú@'6J£ å±G6ìëÅ#Føc+¬∏‰ø±]ßÉ¸N@Huf›CæÑV…ÊjáÖéïÇ/∂>èËôzÁ?»–ÃÉÚÃ—˜	Ã8T/ﬂòoÜcŒKÒ&¿6Iô¬Àƒ¥z…7Ú„⁄Ïπ∂~CÑ1ìJs*eèå∫ô¬~rVÒ-™‹ú¸í#0õµ’ÏÖ¢;C2G
ëõ(è≤™-Ìï§aÉö∏=tåzˇÛ:e'¡µ]ì9ÌátãŒÏã+∑ê∑^oQ˜gjªÛJr±¢õB¢%˜H¶Á‰'ä#˙�,ÀZÓ
öä÷˜˚=ó~j[yÃ∂”ÎãŒ˝cL¶úSyy
!˙b_z¡YèbdÁ¯Úwv∏)Qti@◊ÖõhÇ™uçÛ±·Ìég‰Ä…˝kv@©úÃÍ∏ŸLπ(√gï	±Ç“
Â{fâu€ë>¬n∏Å3%dÏjÇ=4$ü—©0‚‹ÔlÏ∑Ç:°r–YO�C3
iÚJ4HL\“ÂÊ≤Z®#˛H˝xÌI√Ó»˜~µNg@çﬂ°ÓjéÄÜtD∂óH¸\#l˜ Ë}÷|!»—¬ÉÒkﬁ7ˆ0Ñû˛H`»_[:≤C•‚_¨_ 9åH˘qºõÆ2s|MÏ5ãgÜ[$ÑI=lé¯-#cŸ>Í$õ‡«RMòÄT»ò÷π≠¥ﬁE#ﬂMüËùq[ƒÃ-årÈó™_Çô®-0ﬂÀÌ?ÇÚ›l3Ì∏zô#EZª“0‚÷hZˆÖ5‰cèªñ ÚCª≠çπJØ(e''ÂˇÃebäüï#ß˘¢6k∆÷˙çv>ºŒ¸‘¿±0øÒ~™®%Ö¿˙÷;Ì[/áumŸyÊP<ÆmÖnßPB)^1[	‚i˜äíQáî/Ö®Xi	(1Yò˘≤ó?[zòÏ⁄6Ú}K5µ Ÿ`Ì√(üÏ\0fˆ–4‹ÛO∫
úˇ®EŒ”<a#¿kUh>+˛2¬˝ï††4∞‘≈Z‰˝JÂæ∞ﬂ
#ã(~ÊÎ÷näÆ7ÊME¶sá˛m≈r†§§:a»`!ÚÒ0úf”∑6^t¨ƒ…ú+ßıâÆ˝§ J©g•UâUˆà[ò4>l4≠0 Å)¯Ù©˘Íê%J~|á&£A£ª˙zß˚ZwS‘QëPñÓ”arC†O√ÖËI*èaY·@&{©∂<π≠2√¶Œ◊ˆ◊?HUC•øª’L;6‘-…˘,¿˝Á„À∫…‚vÅéÿ$>™¥ﬁ¡ñje–3!9Ë6tnm
ÎLb[Ë+ ¿kM„Ì°ÙZÍå‰+’¥ÉZ‰†\„Îf≈GYµéqrÍ∂wˆ[
%eÃ÷?q¨_Í€±[⁄7”«ÔBª‘jD;:qiÕõN£¸/ﬁ
‡˘cn≈â‰X·›_ñƒ^ˇöÂÙ õ‚‹ŸFˇ$Ïí£—tY…ví˜é-Á%áç˙ö>€´D¸pÈî˜˚P$⁄3e’1ß√Ù%
kP|ñóﬂpΩkyBfÀÉMπÜÙsåÁ≠íuÁpËcAv+fd©Á~&
$Æ»¢⁄ıÜxÒ≈L P?=o¯�xà◊åâ¬°{dò≥∆Ëøˇ•Ω�^Ùk'lªÏnTn2ïôÿ�•˚P‚"Ù
JÕ&#ëﬂëéfÑ∆∂Ó0éZ’J"ù– ˇ!X‡�0ú¥ü/©ı√˜∂÷F^.6∑Æ·`%ˆÀ§L—=≠†<õw∞âÉ
Ä=vKA{cç©x¿RèS´_èÌﬂRsƒM’+Œ˜‹ÃmC‡ÏﬁZ˜#<Ùîõ~ó‘�rØtöÃWô√<I^ÛÇG7>π‡Õîú˙÷Û£<wC$¬ò∞cV∂#ÅFœÙªËÂq≈Ô‘8Ã.Ú]2�·*#Ì~Z`Áci&À.∞bø¸É‰
˚õ„éi[:Œ9±ﬁ‘¬lö€a!ò∏W3
ÀÊbê»?v/æ]‘c …È≥U¥1øœF o#´úI°1ºY˛i?!ˇ≥‡ﬂ	J*≈Øh^˝
wi)˝‹πæx –J:ô:´jÃ6ñê©Î„/≥§‚L·0˜vë”oTjÅÍk<˝ÓßfV6Æs©üøg≥yvﬁ£À]Ñû–eêa})]†êZttüàù‚Ô´ ÊNû≈ÀÑÿ;„t˜cò§hÅúˇ�ª ¬≤¢6Ò~Ãà‰Úƒ·èg≠oòı¶,
ß_nWµéã‘ÎNUl˛^¨ßqVnÔ¬¥™NﬁıRmÎ⁄æ‘”Ü Y~I‹4ç—%÷puMa0<ŒA∏ p
‚±Ó≥™‡^C≠ÿr9[@·”pc⁄w~&TﬂR«Ë|bØöÙà√Ó@êÊbâ´©"êí ’9¢Ñó1å+‹”
ﬁJ∑¡ï·Ê˚f\,tO¬‡!i¥ú·€I¿zƒ†v ò≤È5ÌÖ5+ûÀÕ=s%Úâ� „Nä‡[yx¬(Gcæ©]àO+5’tÅ)wúç€ä∆#∑x]‰˙π¥+˘ﬂá'„vGq_æyˆ‹Î\Ω€x©‡r¬†˛[J=o“‘õ?€öCè†ÜË'sÃ¨fW|0≠‰DHÉˇ≈K¢c—ºÿÑƒ≤¡¶Ä5tj:n˜;ÿ6UäMB#2Ãf‡,©:¥ê„ı<Â"TﬂAujRπ˛Xë„ÎGØBtÀâ+1ÒŸS«‚´ÖÔ2d&ÚcèúaﬂÚ¯¢Ìß€@	€!	ßØa≤´ÍØÈnÿú1›jøtµ∫›P%ﬂª|BËÎõ¢ah*≥fÕ*¬8`ú¸m≥(œˆWdúJ•nQ–gLL'ˇ∫∑Ké≤sxm:@òºOiõÒ≈ä!ıF’®∑ü™ßpyîàÎ \sÚ£hù·Ë
éÖZ`!\vM˜"ItäTÍ¡˘∞ıy8ΩÎsjˆ⁄e�Éâßä∂ôA–9Í∏õ`˚N¬·¸ªΩ∆•2Gë≤3˛ËB"7gLÎ◊ìã“È ÷…¿õtE3f»™Ÿ–.cœ�≥uP¢?VÃkíó:áñ’Œ:”—ô2&ïû;Õ
‰„ö9‰?ËE<°Hw¬GıS√›N}M^Ù≥ê%©U3IQÁ—`Î3a/Kõf¸G?WÅ´y4ãìÏ2
U	â+Ü+¡xŸ£v¯´ÏÈ{…DG*å‡ˆhÖ“˜.,ËøæÇ>Cõ⁄X:§!Ü‡Ë(UªÏ⁄}Ó~´µˇ‚a1]ZﬁœD~ùO]Ø]Å‡È“øÚTn:˙E:6˙)xéÂÔ@â	≤e‚ùlA0h”ÇîÁ·?·5/^âd≥∑mM7¶XìIµÌ“ö˛M‘˛©ø∏Ã¬û√u©É+øG948X°æSZ˜fùG5âﬂ≈Äå≈Q·U–ÌBf<# ˘ÿ~Ï˛êPÌ3ã›Û'∂˝û!ù˘÷+›±‰‹ˇ·«s+uˆáà-‡:∆|R2¶IÔ‘≈ÇUÉ7Ë§9$ã3¿-Ωm—‰‰˙^M»â∆°zî≈∑Õ)A�âæS˚πm∏)æ©%ÈïND¢›M∫bÖ˙´b§ÍU_UhêHzÕia˙>¢x%Áu{]H∫ÕÍ0N?ˇZ$ñüïåÔÍ#Y»WË'9ˆFÜã≥4ì}Ôerp∞ˇ\o:IΩ“•ÓÎ≈*¯(oVîë≤T5YOª´¢x0dò¨∫Ÿd@œ®£Ç¬Îj°z¢Ç£˝4?’Y)(˜öe=ØzE`††O’Ã˛~È)π˚ÿX3)Û⁄–∂´“>™l"hó9ç`›{ØS‰>”Ö˙Ûrö}IÛH_/≤‡ù·Íƒ¸∫ÍèMù¿b›Ωí»Øì™⁄Ã çóÊæ¶ú[s-.PZ¬FÃ»î◊:Ωqf†SƒGJ¬B≤È¯ÂÈf°øë\~L∞‚YLY≥,TRîöÇoô˝˙ù≠ Êâ´ËÍcáø2J/xo@æø Ê`2æ|ËÊAáºa∫”ˆáañﬂDVPùÌOs/≈æ≈Û„≥|:§ä(Ëléò⁄FPë{nGoi_+0ú^ã©M∏π*≈]ÊQñˆm(Ú5?£Ê.€c
“Ø“AøpüÅfê†‚ﬂsé3≠ﬁƒ
∆ªŒ˜ºyIËÂ3mZ≥˚ÈÛïzÜÆô§¬H"9 m≈úˇº¸[±XÚMWÆŒe†“‰.·ZÍzó·ú‹mZêﬂHw|õl–nrñ‹B˛Àœèu	˙ß`èµòc{pET,eOjC∏§-wu:ˇñ;KóÆBÈæ“K•U§ÁqÓc¸8P/‘ƒ–q˚ÉYm=Ê–ÛV≤ËíÛ/ô…X7yıù±ç˜ÿ∆uùêw…Æk@¢%.∑Ä&·ıL_∂OGJ3
¯¢”‹⁄Á»œà¶‚µj2ó7[g´H¨›÷√¸�à‰™¯í.ïÔÙhæ˝ùÎ]¬AVëÀªÛ…ÊnD‡ã9b‰ä6bc*¿∫&GñìºÒöhÅ·–úÔ≈«'g·å…µì]u)û0∞∆õeeÇ÷Ä≤≠)¢¶ìfoŒΩ!0y∂‚∂®§Ï8\¥Ô(¿{¯Ω!Ÿ_∫6¸op!EçB%;£‹èÎÊ
}∂òíIµÍoø.Åˇë=Òœè¡ÂæH‰ Õ1†ïÉ[^ﬂªwYrﬂe% Ò ?9ßöÄﬁ±’h‡´GÀsW™J?óÕÿÏ◊6…x=˝,Ù?ñ}_ËO√d—S‡I>!π8ﬁFÄX¬Ì#ıC–p}H˝ï|£$&ªˆÙ∫]�ÛB@ü°√ﬂõòlø¸“°ﬂ≤HÉ7x”«˚öÔﬁ∂GÂô±‡Ò5:√wâó8>¡;Y}k#±∫çù‚ˇ∆VÀ#´°f)¿/NÈ7èJ§9⁄úY'—h«z&ØO^=˝
ïtÛ�* ÆΩ_∑
“ˇ,gRÒ‰Oµ„í®›$»
’J@±¶$Cq≥≈¨ÌÕó0ÜÏÅ¸)Ú”=b·∏ÖRŸ\_∏�ëÁÑ!LÈÍ"ñ˘
¥˘{¸lÆ¯gÜ¿Æ£ªë+á⁄»»”ÄÃÀfçÁùÕÈn
æﬁÀ⁄‡Úˇ]1s«ú≠�C÷u≥Æµï‰}ËÇ[B"{k\Uì´f√LöÁ√∫çı…≥‘ë2∫È,¯∆å8âåÜºJN5F˙,çB¶I˘∞é∂˝ÎˇÁ]O,KıπfL±#0i€ç	ÂGb√Yè	œêzÌ«≈«\[dúÚ¸—˜Aï◊UCïµÎ"›Á^eÖ˚æ5DFÚ∆ıŒê©„ëÀO§µ)™≥~I-«äû?Ê“2;—ó◊ŸÏ:∂∆÷Ô–yÍE˚”œãı	¨'´6@Qr¿0Ö“cµ◊£2ÍWÄÔå3_É…xπ‹Ï>òÇˇLq§N`+¿)Úì*ﬁsÿ´»ƒ¸/òwqÑˆ{pÖ∆äﬂy˝Mﬂ¯zõ.Nöm˙i^ﬂíh5ŸÒS¯∞¡¡sÀ‹∂]7Z˚a¯M¸ÃÓ≠co,ÉÆä
≤Ìo}P0@V¬œfË?›yíﬂ∑/ò“d9ˇ±[Á◊”±Äz›Çã¶†œe5çm≥ç?m**∞Hc._∂c]ïøWËÔã<±¬Gƒƒ·€ã|„ú‚ü~í&Ø∞—º“»1«`#}Dˆûu†Q5≤‘cÄ™d{πÕ—9ﬁƒÈRÏ∫U?cÛ¶æ∏é^SI!ˇH
1œ∏2∑ºŸäôü•ˇÑ∂çπ•)Bˇê«1®—Ë«›à
pc\≈Dk÷y‡e∆ù^O+ÄKw7ÇJS`“nY+ÿPº“˜ﬁæj†5hÉ˚∑ıQ‰7ﬁS‰»i£ìI`0œj¬¶í1u±\FΩÿˇÂ l§\€% 	±yg‡Bé≥ëÔJê+àWí‘`¯ò˜g‚Én�Ûˆb°y∆*F5›"u«Ï∂⁄™3ˇ’mSx.¨ûóU]ﬂ^ÛÃ≠™¢fHâ≤+aÌT†¡˛’eÑpz3S)üLÂKŸä<åﬁÌ1òRÎiRlùXÒñÛŒ÷Œu—…Ø)¥s⁄0Ó+	ºsM6ˇÄ9[Ñ£ÕiVÃ%û”îÎ6ıÍó6ÈcIÊÑ-Ú]éã€+N—›IâWòSbÚ<ÑıZ¬ﬂr®≠≤ÊfLQ]˜-µ]âÙ‰5¡|mà{;î¸ÎDRÕ*Ãq[O‡(°®ÈÖ`H@Wk*‘˙ò(ã"ﬁtà„–gÁπ|Nx^ÉÆõv
Z«≈û6√QjµCV%-ÎÈu`Âª§sÔΩ‹<I2˙]MÑ u÷òˆhû¬´Î∏Ÿuõ6á„RÚªxÉhJÚ7(yîAœ|WıÍÄ Ä*»≤ñqÊK»[ı7|Ëá∫ÿ°†™HªôéπƒL_zD<ƒ€`œÒ⁄:Üj¨jz*ﬁπHRâ»@}5»çµΩnëœõ&,à)ks°ôê+V∂¥{ 5yÜL
‡pÉU!`áK£Só˙Ùêõè*f9h∞¿úk§E$ùÜVj-†eÒòA≥∞')xÉ¢˚r'ﬂáqÑ}ºwD*6^´Uâ”⁄x€_æÁŒ:´ëÃ˜$IN~®ª$*ù°:‡´.Àní›R>_uarÈ±ã¡./^�ÕË¶Û†
73ö"““]=π|RœnΩwV˛v¶:GÉ∞bÌ
™¿ﬂÈÕ7B0ˇÔ>De@P∫πvLﬂœ≈¿?Ï´%Àﬂ„^^™∫ÃFŒø$k=m)î± ›x\î€kÊáÑ0=}S˚!+kX(a„≈\ƒ«Ä @˙∞Ï¨çÌﬁ6{ù†ªf)ÜÈˆπÚ_◊Ò˙Ôà`6RI3≠ÂI¶´¥-÷l∫œﬂúŒûú€pw‡°ùçhÿüGñ˜◊xÀ:Íl,Ï’ˆØe∆>∑Ûî*6ùõhÂ»c≤®ÆÕ( I.Q≈ΩPj3IZ^¥g±@Æ+çå¡Ï˛·ó>¯Æs
<ÁÓV’a+c*∏Àò9òhﬁq.π˘ZñÕ7,\Í5#`î˝’Ëê¡‚4j+ã√"√êW∫	3iX¸îê+
µ#ÿÑØ¬¡7A&. ›lK¡4ÙO`Áeò•”ûrözí`Ü*<~RïS6îÿsáXlNEè¨m¯pç—@ï¨Keıç6∑hèÀ
<D¸∏âW∫Ö‘√ô—˜†µÈq
=’.*∏GªpúÌl0RtGôÿà5	Ü÷mO£Îàc±øêŒ#£{,÷ÅòÄ|¢3'ô‡wñ?BVH∆9ÁÂ¡Çó{=Ùs˜q\=ßúèI≈Ûˆ≥‰°IÒ—Çn∆q(â>ÎP$€udµâƒ:7d√YK—dCr∆
™oôõ‹ÛáE‘˛ƒy“Ò·VJË†'ïi>§ﬂió|Æ	º/Ãï£˙ÍoöI#6π
M:Ñgi|oØK´s≈
®Ï}§Çõ†ÛﬂY∆jA°*UÇ "« <¬ò˙
)9˙¯”?ÕuM∏6ÉW#.{?
î˛ú-LÁc(çÉ™ñ„8FQÇQVf˙fAùÏîä2Fæbàe˙ˆ˛Ãƒ*A˜ıàVoÑGÜ˛RéE.~y!Í≈ùÿíó˝˚qÔã÷9ãÆsÓ7¡Z"{±26ﬁ∫]KÑ…∞≥¶=÷4E!ôÿ¯3rK’Su≠}ﬁ∂˝O¨Mö¶≠q»˜ì˙DIg"ıî?y‹F¡L'2KY?ap+à|ô�’ÚXsQõv]Ω™ô˚l¬uÄÒ&<¡m€wç/§%¢Mñπ·≥ìã∏N#j#·ÀqÛt4·ﬂ≥˜h+yåÿLÁö≤N
√-¯l4d$bÆÊÖ¨�W¿Ÿ?≥D¨ª+H0ûMçéB�´?ñ^È¸Ù23O“}¨npÍºÂ˛ÎÚZ¨zFç˛ê|”ùÈ|§M√Ÿÿ√Z√≥@£]A{z™4∑ÀœD$íÑ≠å9î]çvπ˚d)›°4µ›ê‘ú´tòtÒñWPıû∞àòX∑≤w¶AƒäîS«T§Äºà-”ú£K¿\c§ØOçÄ$â±ı*–õz±
]Nïµc7(¥ê…€¬2¿9•LÃ¡»Ï®Ω\òÌ¶äºÅøõñπ∆v[Ml‘w(·{ΩR.¶á‚JÚ±'˘˝ãRÕ∆Wñ€√íu÷e&yŸû»-√jtüÀ6a§©w
üa_…÷Ωÿ≠Üuƒ∂å/RÌ≤î„L(Cj„6⁄T¯êBlr¥%9ãΩ2Sâ‰±á]¯8ÉÇ
€ß6ˆ∞˚rcz›.3ùËuÈ¨≠IõÊD∑Ä
Iù(®µìY&·1wÀ\l¢d√7Õ+4u◊¿¯‡$^	3Ú¿(ê¬;â «…*hGÊ∏B∂S±äıNÑ£3$x=-ﬁ5∑Û_GÉ3÷_ÎÅx?co‡ﬂt¬ÎÛqÏuŒ9Q0[T@æÕLQAƒƒò}w 0KÄAœˆ`…àa ûz~…àN“]OYØÚôj˘⁄ØTra~†U˙?tÇO•
mM~∏n≤∆\®>C7iK)ÈLÍ¿π∂ˇ?ÚïFAQ<àòNJª,wΩá+ûœ “ Õ›õq6˙ÄΩÈÛ9ƒ˚íº◊yú[&rd¢º-:ÕË˚@€[Ôjtk)˙ìaÈı+—x∂9ÍS'∞ƒ9«,}`ü>ÜvTÒ(ê‘èò≈Õ∑ÍNYCA?ó“~`j™†M˚Ë©Ò‚?…]´hì•b2œt‘z((Ç ˆ^Ë-ÖêÆ/Y°–"‡"ÈÌ˜–‘#≈≠óXt˘Åúì”ªÊ≤Ysb˘C)≥}›J˘XC>Ùë±◊f“\i›-ËM]ö±åÖ⁄-aﬂQnÂ®eÈ0[ËÚK¡™±òÔù8—^'Y»p√πÇcjlj◊ÜπúÉ<d)E‡kâ)¸Jñ—8Õ¯ÙdJˇ√Ê„Œ%Ω”~m\∂≤0ç2 ¨‚Î7.F∆Gºﬂeﬂ∏Â˜â?§/xhFTóŸ·IK§Ë
ëú´7Ωn≠à q–f"÷•yE:Ê7πO±ãk†1˜M Ú∂Tm≥Ê÷‡›Ò9±@U[õöL-?;¬™KÜÍÜ∏~Û§¬œ¬Q˚gôÿ≥óÍB≠k˛ÊÓ˘◊IÄºΩ˘dG•‚¬ù˘ã<€«’q1HW"£º®›QE¬‰’,(≈º`ê
60Y@ˇ7ˆººé@àh%VÕc»3ÊÜ_Ûâ?;≠5≤y±ÉfÖ†ìuÚ9©¥sº$eø‘ïÁ◊“≠"‹˙¿‡l4K-@˝z°<†S÷Ûı'QEu¥l≠∫[ëπBn≥fËL¿roì„™˝Ïd—Å·∞%œMÖ—ùÍÓbﬁô≥‡˝M±»7'kjÏ¸¨Ÿ„±·÷eóBá)
L!É€˝{^¥˛'ÿÎÂN$7¿]¢aám⁄ƒ∏êã1õÒ¯^Epá6®ûæSı@¢∫°
7bwqaî˝F˜*˝—å¸’o…/#Üò,¬•∆wä
Òt°ΩÌ]¶Oúß[è]à\¢‚ÿ[ä‚]∂+Ì‘ycwú`,ybü1¬f5jx‰¬Ã£\F8C∆±j˘)&>ú≥â8ä"uc4Ï‡™¬…´úîdŸÁîñP.:G?0ú·—≈+ãùÂﬂ}=¬üÿ~óÒ-±‰Ru≈aºè¡ÿÛ[ÿ}QPäc©,·6 -ñáŸÔÎükv7bÁ∂€6Õ¡:1bÅ¸7@Ãst'—:5–X9[Á¡W˜R‡≈ÚÄ∫#‘à	ƒ§?\©«˘™–9±Èküh“I≤aTU¨Ø1tπÉ∞ßÁ≈¿À|ä�i—∏8`Gˆì˝ª1r∏ıå†§
ˆás≤ªDê°¯C≤¶N$™aóK°cì¨IˆŸ⁄Èä"à»‘{Œ7ö,
ûi—:¥àı2¨Â„¸6t.›A±%∞F
;L~6Äm"jz∆ÅlPÉ©ÁÑBuB√K6m	ÅˇBo{Vœ≤$≈ü•Í•bá˘±’°¡Í¡�=ìÿlN;{†Ñ|É˜Å√,qLúŒ≤b‰‚*Äg@?À-∑…í¥ÛB˚M/!Tv∫∏[∂ªõê£:.ˇÀ›gP∆›’L&
õ\Å-àµR.
õÖÒ"n¢4oÒoÖü´<UD4†h-�{}^(C�‘ÁR∆≈6 µXà8‚Ó'9Ïa˝Á-.·Äﬁ #å’F)oh∑‚^AºygZæï =m€jó¬—ÃiõeÕCT‡Èõs¨ü5åΩÊËPñQΩ'É∆U’≈P›õß|≈sıÓµ�.yóá∆˘8¥RÉd?‘¸Ûbj<Ü‹œf)h#iH4CÓ›p¯\ë©¡∫Ü,G7÷~˘?VÏm*Ú<!+⁄3C≥ôõj#
îFçF4∑HÁLÈ¥I˝% ‰vòœqtyuÔéÑÚÊm≤·¿õ`HIE€á`Ó]à4§•êÍÿ≥ÒqGcâ¯
q—˘‡7(iJá⁄ã◊ºZüıü>Üê™8©ô~ı⁄C&¶≤Ù◊ÉbméèybIn‰∆9¬È“'™Êß)L=¥âu≈tzı8Rûc,ªß∆=º,,x`⁄9‘ıfº@#ÃT”5/Ω⁄vìŒ†'Û∑ÄµŸªJÆ‰£†ëG±µë8µ@˚G…vB…È∂Ë◊bk0]}“L£∞¨'⁄C.—ïh‚L≤cBÂíU'˚_;A«ÎﬁÃà OQæ&mµõÎ˚—‰‘Ä∑˛
äƒ§ >TÖ„ä∏%OŸ ´póx∆À,4!~ûcïZ˙rÉ»åoçq}˝=
⁄∂®î›ÈÉ1Óıüaˇ›ıå˙€Íû∂C9üNÏÓU
.ŒKxË N≈@”ÙéüπÜ?tÓ&—¡Ñæå∫p °<0√2@i≤ÁlAù¯B{]SsÅmJ—x:zº˛˛UafEcg€Óo_<BåË∫W»%uºÓ¿(ëc¶íÑ€W›€èõ—¢≈Më:∆ æFåa\´è¨àfî'((/#u¢ÓB[k–œˇªáÏ-/›ÙÆ´œ–=+“)¨∂†PØÕEsi¶±Ä\ÖÌ´wì°	ïÕ?àï
jÃ∏Éx
–Ì€$£FäH©—tcÊmÔó!Áˆ⁄`m
k¸•¨^îa§÷√û⁄ÃQbÀ(âó·yä7ÂF	C?ÀX∑∂d:iÎÖ+VyA¢>g}áf©Åw‘§"®„ç·‹›˙4^aUç"r˛x»Å;‰?äƒó¨ö>CåJ˚]·\,∞∫áeóNãÜ.o†4˚ïŸ[n∫mí]Ù–ûC_x[ˇ˘ÄﬁÌ~®®·c^ñ™4tu®Œ[ÑI+îúfog]¢wMpÑ4ú–=éS^–CéBM¥ÂÊ∏≠:ÂÕÙ]5≈®_sñ¡%Øx¶⁄à∞ÉMÊå\Ü9"◊#Ë∆'D5AºãYÌÿ®ÇµEÇ—Ω¯x«{JmTçA§%Ù∏¿È–≤”KÍ≤(¥{(‘è«‹;c=Ñ≤ÓÑ«%°ô÷ÔÍgS,:jM>òù√|&f˙´hıa+&∫(⁄UT%©C"˘€#ÕÌ†O‘àƒ	7–ñ¥@xÄ¥ä…ƒ∑ÔA;è‚%Â˜!R»Ãú˙Í≈Sjx˘ïﬁ]Vgü!¶–ﬂ@Õ∏ºÖQΩ7ØO�¬zw3bË≈Kw∑3K˚º‰.LŸDπˆΩÂ+ˇªRYFæi-∑µ}]@†≤;ÜUŸ!H
˚˝©ç—Ù:ß@|±Œ<TıVüëÀ»¬à»åﬂòr2ZnÙ¥zΩ&Ù/≈8©Û¢¸�KﬂEG¶11√,]˚ª;‡bØMÛs∂∂%®£0Ã‹¥á˚,„–]\öRÑåL"')8»w‡≥êM?jn™9>MçÓ»Ÿb∆˙s«7Ü_ƒ<©≥ˇCŸ⁄›ÿµ˚‡Ùπ∆ﬂ:œ¶1J›G`^;å±”û9tâ�Á◊ÉL4Ii©∂Ùû—ø•a∫Ã*dxÚ?6í‚j-%}ÃN·Hm€m0∑”p¢+v$_†jK˝dù
ÑPHE÷5”88™Èπ¶kêÓ,´êíˆX[slu?*¨N/ìa®ß*Ûm{LB…ÀÎAŒQJÈ˝Fó•¨∂ã®cÙ5“îﬂ¥F7∂ËıyfiÃ£AÄàÌÿ(ﬁ«ÉÈıèÓdm›Ô<ÜKlEãY˜hi≠øI K∂æÓIŒ∏9ºÉ´¥¬∞∫‘ıÂı;˘|;ÍboﬁÈtÃÌˇ“bm¶©J±dkµÅ’≤˝«ÄtgQ›ÙWfM^LçUÜ∑dv»≈ñ«^ú6æz£và∞Éôæåùè5D¬SÛ°Õ∑ÃºÉ~ÕXï†7™Q*‡'iÏ¿œùZ›És˘oÌó5∑Ze∂7jî∂>«B«›^„h«ÂQ!˝æ0à_d÷˙ü◊Q}ã˜1Vm —U¿ª†`.J§<p)g;W’6ƒ¶0OR.fST§ì’-ñ˝‘‡Êp˙KÛöÂ¯…Î`'Îj∆ì¢/ìÛ§uÌXëŒ”§∫mYlÑm˙aÓm˘À	‚HOôÃùîG–r*]É‹yOò.GÂ¢,Æ[]¨
πo3ûı¶ØceKõõ™Œ˜tÆûÁ·à)§\Õ˘¨<µ~Ä™Àˆ1µjR7hˇå¥˙h}Õ‰mQ]Ì>÷zî
(…ıπ1òL–›ÀSy∂#/Z¬‰«1…¸#≤∫·3∑£Ω«’
ùÜ•.H◊T‘êB€\π∏≥M!�ëÕ?ët‚¿Ω€ã_L¥9ìC'≥;Ô<®n≈Û¶®>æ◊
1N·ïzGE‡ΩÛ•Õ<hCπ8ﬂ fl◊vS0M‘Ât≥uÀÓ≥¬ê
◊çf
÷Ü∞GÒ‘gQ_yÃßÕÙß‡}"∞aœƒS¬önç”="ÁAÚ∑·…öÊ*æôÆi›æ7!g%‰ﬁ‰°_
È-º)≠†Ω¿_•¯DêJU%S QœèmOTc«‹ÅØëG˛ÏÆ4Ñƒx©ﬂwlh‹à#≈/7_åº∂ƒlYÌÕ/Î,˜{Î@|5HtŒd,ôÍ3zÚGˇ*b∂V`¸E∂ˇ{5ekıÛI«PÉ\eèÇµ√ÀãDî¸ãÖ'j˜ª‘ÁyJ-\U,ˇò∏˙R¡cÙíÜ;ÑëJ#	s‚Ï&H0Aˆ˘¿iøfêÆºEﬁn®ü∂�Åxu˘ﬂ[Håõ`z}¿sV≤˝#ÇÓÿj"OüØ¯Clú-Ä[EJÙtˆ"{À1ŸÉ2H`)≤|CVCe'ÏU‚@’ñ˘}˛EÎ»◊Í˙øNuYb7∏Gèª/¶!æ◊q£ƒÜ÷OQﬁkÓb–®«Q™l∞Yü
Z?}£ê/kÌói≥a‹·¶CÃµﬁ^U—öó%Ÿ(f‰Áv∆ÑLúçÙX+Ûâ∂¨[È®Å1®¢g:W¸;C˙áâáÑì®3ùLåÕexç<mç-}¢z	æßAû—å∫[U…@åÎ)`ûΩä*Gs
R˛P¥›ëûòå£¬lîÀÍEòO^í;BmÙÇd&‰ØyÛ3Tö÷Üºmx‹~ø”†8…4Ïn≤"›§NX»À	|‚EõèDBõH7hb∫˙ztY∞£s[∞N˙∆“"‚≠‹oã®î
Â=‰*N_[¢ÎÑ	rD˘KSòj9F¯ëe6ü:∂ÙZ⁄ ˇc˛`|Ωó®fÑ√”GÃ^$á!Z€ÎÍ8oî ÷K!¥Êﬁ(ìåA⁄Ñ,Ù ã˝¥)^:±¬D©:‰–'≠AñÚG˘\ü∂kY15úi¬%Y¸ ÂÒÎ¨‘≈ßG-oì3E∏€Ø¬€Àö¿±Ωvôüpbˆ„Í2Õˇ|~√+)ß�t$…≈CæÆ(Úﬁ?Bæ,ß±{€AVàŸ´9óŸOuƒ(vˆêKº’ÊZÂæÁSSõ#tfŒç^à≈µ”‚¸hÎ SöÔ∏*Àêtä3�3CW¶ﬁŸko®∫öÃU-É¥ïI[V˛∫tﬁ?&éíYXﬂóπ>vã=√œ* Ä@ëÕî/¬Û≠∫µY`Ï8Ω\ˇ$©f˘{2…∆PvS®ësòN’$Ä@vàöDG&9-ujÀs_Ú∂]è7Üã›q`≤F@˚Æ∞Èf`[¢(åúé‡âêQÜÌΩGvä&!\ﬁÊôØôæ{"a«FıiE˜\{JŒ£ñ˙Ú@ÎÑÈU´<cV2·"LFº÷±.£@÷ò·)=AG@‘Äà˘S/O∂>äeã|.˙Cjz⁄—ùz©"6HπpñÀÍ⁄Ü•/Ø0XÅÄÙc⁄QaOzBÃ,W.&RÍk¯”€éoæŸ∆xÔî9–ÉAw∂#fUº}ﬂ˚‰ä:∞ImQﬁŒSõ%◊≈∏”È;ªÕ*gÄ›ì1g≠ºlæú/ç"3 ⁄–í]'◊,3tès0væO££�OÊ±Ô¨oƒÏOkîR O¶1ÛíâÈ)_´∑sã¿Ï�Á˙∫GÙ‘≤ˇx¢‹Qú
O‰n7¨Q≈*•@g¬ˇ	G
#dæËÀÇÎ$†=≤L)¿õ#„^,Ô?U<™x
eb€/A«^Ço√ÈÜ…Ñ	Ÿ6m6˙¥ıM´∑Ë.«±üù`o"√#ﬁ©ÌI'hîq^⁄/–R|˘‹gl*Ω»Bi“e¡I\≈ŒFpå9«~t0§Hƒˆaw•	$¯‰]xö˜bïù˛k⁄ü	ßôvŒÓ#5Tπ•Fâí∑tVD‘|
Ø°ºY˚/•óê-Z@˛ñ—ìÿ.Á&
_ﬁ5sÂ9"§„Ëãu�Ã≈Û_Îj=ˆ5òß|å˛˚—(=¨Nh09+gm7z±Y⁄Ux;[öòÃtì}Kò+›9ÈˇŒ`=É~F eNùã∑Y¬IU‹>ìL◊ÈÇ≈¨ª).∑¸ùŸØÊÙ[}YÜ7
}Òv˙3 ‰Q’e,¯AA∞6´‰jŒÆîQPI;EÚõr?œÿ≈Åú¥k∆˚ï"¶åF’⁄&Mñ‘èˇoUi.c∞/9ÕÈ≈vÙçÙ⁄ùX=x	Ò;lY>éZóiî6#[±∑˛Rh¬´∑≠¥JCF1˝(ÒÿŸÛP	ZöûDegïßp1˙y˛ÎëìΩe(›j˘à¿°¨ÒRÀ`‘ec±Üâæ√[u[∆πÏ©l≤¥Jı·ô—9à
‰ë.Èê“x‰ûî∆¢}#å≤‰-l˜≈
“J)ˇ‹»ëì[w∏wÀ> Ùfñ∑À¬Ì
a@ƒ‚IˇK—0ñáïøÓÃqà=� W˘dÔ≈}Ol
‚∆ÈbÄÈat˝5qËÖ·”…¿È~t3d˙™Å1#G∫Ä¡…“™Ÿã}°2¥eØG
HØÁ˛Å�ÀŒP∏±„≤íu[Kwàœ-BoúcbDüfRÍ–∏∂kB?-∫.ûüZ.ñÛ∑Y'l"‹!F…ÎøBó5Z¥(‹Û◊⁄À©'ó˛ù—Ú¶íÒ™_D÷®yêã˛	∆<-òÀzŸOôA1£<˛<ﬁ^ ›≥ˆëgâCÄû[CD“Wøx™∏y3Xê[d%Ó.œHjË›ICÖp\ùÜè°$ ‘3•˚∏ﬁ∂≠C	Æ§t—2≈Sx¢»Ñ7¬CË‹ÁÏ¸—ìhπ≈ƒ«O√�Ö∂}Û÷QYXP˝¡3ÖƒùVa4‰’ﬂ”«Å6ekÄ¸Ì(ÿuÍæ	 Å#N˘l—LÄØ¸±âŒ<ibº@ÚÎ®Ñ±©Úl«Æ√oæØ
5ßn∞ï‡˜Ga±ΩïY,æc—Xg&@£>WâiØÅ,–XRI}âH�—8ÑP¢s”¡eƒ†|_¡ı«û–ˇóﬂ≥∏^ÀÉãîµ8wâÖo€ˇ´/„î+#Ç˛w˘	√ÊÛ$Çí√ÂÒ«R!ß4B�Äﬁ≤^M…tï√/óH∑R9+:t…LÿÔÙƒπä˚ÿ≤m¢º≥<hhp	':eπS¨÷Cp∫“*•,Xµ9âÚ*3¬!Ωí¿Ò∏⁄j◊Å"…f(É∫–„‚…º[2¥uá-éàÅêPÅb	%Å˜–Ê‘Ø$âÕè¶6y5Sø¸ Y‰'*±Ùäùªb`PC¢È6#ãßÏ68¸jE»Q˘åHkÙE=E>◊äOôÙ£\êTn‘ŸM‡C*úª7ùœÖ¬gÇï+ïÊCÄ⁄^¯>lÕw‘Ñ?}AßD‰ic8/˙€†Öôæ|‹öé;ÎÛ(l}s≠tîb¯~1`m)ÅÚﬁ.V‘T≤iPHzF9iL"∏ÓÈ-;ØZ>⁄ˆU˚>ú†í˘»ÿd©âÑÌŒÚMjæ t´ÂHÃ4Æ¬Àxíª∑7‰Zñ…Ó#Xêò_lóèÄGZ?O\Jì¿€ŸØdiqÇÚÿ ©‰k“úÏLPﬂ£c˜?
w[h%ﬂó∫m5n1E!O-õ,rO�	F˛ä¸M•‹Pq¶¬	rÎ|πöùˇs‘º÷ √–êõzS≥…Ó®è5, vÛ¿fºfÆB˙™ä‰ΩÚë”ôìì© ‡åŸI√—eøV|‘°ö†¬ƒ±y±æ"*7ò∫ì§–ƒåÄ≈ÕTd¢'èD≤ûGmY∏”dD'M^ER?L¢ö=⁄_„ñÑ!⁄z¯›∏
Êœ{«z�2Z±S≈√![{úb5wóxåcX›µqi⁄pãæ‰ÉqÏ÷óÜ¿•√ì'¢õÀ"“vZRo71agXpcòòTëÒ"Ñß§√{¢hºwØù4}å”ÇúXÑI/2”è˜£¡`;—¿i&Áù∏hI˙‰≥Ú3:mÄ	4ÇÒ=ê6ıÃkØ9!6H/ÿzñeÖÌìDñqˆ qyÿ(t÷w©T¬n∏qâºÙ@∆wÁË£W„â«	eÁYx¨ÂÅÕh◊DrjZ®æ[2?∏øÌÈ.”O∞‡¶‹É≈±û…ï√-¿˙m ^k„=^ó∏ç éN‘Ë›Ã’Äç¡a"˜ßn˙∫6QÕ?˙éi
í…ûÑñQ¯¥õÖ"éÅ+ﬂxnPw9IËF‚&Ó≠eÑQ~j^®∑(∏S>”!Ûd¡
á¯≥mm‹ê¶á∂ùﬁÊ◊Û3ﬁ/!n\ÎaZ√fÑCeıv⁄ìoMFóö±ê6ÂC‘8ëÿÌú
ÁR∫ªCj7`Û˝«¨@6àÎ�∂L~›:—,‹æd
z`∏2 Ïu´	V_%C7äA–Mˆ[/˙D≠� 4ú/ÚRw πﬂ!|`ï·Ãg˜qP≤0èéé©;⁄†#ÈÊ4R}ÅtF8!qsO]MÆ∞B∑(vÙB]$ˇä	"¨óÈmxôä¸Ó∑p‹ï»˘;s+ÄÏgÿI)XpÅ≥∂ôÍ°u"Õí√]°‘±√FIãõí≠3eÀ,;É≈ØÌß+¨∏ ÅlrNG€O*a~¶“ê=Nº1ØÏ¥?L…Ãçèt˜Â˙õ”Ñb2©Iéy.ΩU«;î¯ÁLÚcD_0[πxªJ) ±µê#Âå�TÓôKŒÄ/Ï[qU®å‡O&‘o∑t5çı	!Oæ …-T–{p,º;JæI)
≥+≠¬53‚Ä\’;¨Ó'Î£5‘—´*Ü–ƒqØZ∞|‰T#A£ùˇ4…3Ú|ŒãVÊÿåRî¯RÅS˘é{ÉáÃõô{^îØË†L¨xà5I7{^ïˇπ>⁄X’¬¬ΩÎ·’`“I€8‘™Î¨A]?˜ºsÓM ¶K
nÌzÆK_ŒtŒW;Múî	™ÍiΩª"LÉ|v’Ê}vÖÄµÃÉºAFó◊B¢Ûõ.‹·ıøpÕÌíú≥ÿé
x•∑¢EÉHôA˝Û€‚†Ó_MÅÃ˘Õ8Ñ⁄™û=wuLÕoPBÜü´!√y≤ÑÛÜGtúòÈ0B˝àgYì6‚t‹‹ﬁπzz%Ô869Sı∆l\ÒÔjéAD"ªõ%Hˆ7f√#Ä*¡u2‡™—°ÀAo”±±ÄÇÂw≈ëîø†ès
¸àYœb5Z|5˝	qΩì<¡XA*ÛŒh}U8Ô“¯∞@x~˘Cö%sÀî¸/xC˙dë◊‡dQ*F?æJÎú;˙°ÒauÌ—£u∫˙¢).eÊÍ˛DÓﬂDHicb¯Æ¬,t‹®Ó∫Ωß≠>K¬jﬁBì<ßÓ˝Ô<bÉ∏Àπ„iá¶cÂLkªVGtÕ‚ÀwÇ~5==¿ÅªπI*•=…ñ¯Ô„2ó.∑ckrâÒiﬁ†[ªéˆŸπk®é˛”óPûÿõŸxæÈ.áK˛+ú¯iSáÙ/ΩÒÑè�Sıä˘‰	æie/#ÿ`÷Xœa}∆D⁄àøC/·	;t<´O“”`∑â8”¶.ÄÔopÑÊÒqmæ3[Í˘™§E¶ôr1`´'rV†"Ó¢—`ñ∆B∏`y”∏n∫	ç»≤∫R≠ÀÑd‡—∑KBÈptÕÑ˝ìQYó¬«\Ì%/ùÚê≥Öt2Q(«rŒ4ïØø´óN„!5õC/và∂<nïÿn§c›ƒÃp•√EÛå‹ ]ˇ1ì _π√"?bo	a≥Gˆ∂˙p∞Ü=ß‡=&±≤E…I3·èÀ¡(£…§ÙmÀ~òY6ÿÆŒ+jº'czgÆA"∫Æ$�•˝≤öÒ÷f˝Ω÷ËCØ7‡∆Dü-Ü£M˙Z5K±^¯l»U∑≠%£
ÃDn~ÿ˜˛∞ ⁄jW«∞º
5—pìQ…´Øn'›⁄—OÍå)I_ı,≈IC›%á√¥êœ´‘«˝bzƒ[}ØÆ≤»j(π„zŒ-⁄àı⁄€Ehî.8xÏoΩ~+&éåÖ÷}Ë>Pá˚W}K&ê&È√T^>√t165|ßR‹PÃÿ	Póœü\+È˛æ%k+“0Ö)ªEQäöA„∫jÔ`RºZ˚âN-ÀÒn◊¶¶—]‚S∫øjÑı
P
•ëfAœ≤ÔËñ»´ΩóE’≤oÿHêÖk©Ø˜±©¥é¸rÚÂ]_’Æ∞•^T6r…Û˜+fgÌ≥MÆˇYqÉí‚'ïﬁ‡™N–-`_;†~jSÁB«;5€dÖH[Q^‡e’EÚä	1Bå¯¶€(ü�j†‡æ¯±±ü‘ÅN–"Ã&såá∑$tNq.ÖÈÎÉ‡–sÇFŒ~ÕΩ[†}õù/∫”5∫ûÍR_/æñ ≥ä"t©ºWÃ6äG�~ó
ã"‚ˆ¸ãwPÒÍ∂:«@BJœ�√‘W'˘≠-Y1JoÈIB∂ {oXû»Å;=¯ııüØiÆ'k$QË?ÙﬂE)¯ËÅÂZ°“?{ø}FNüÏ‡ãÇﬁB/¯ä´Ω$_óT@:◊ç”µﬁﬁ∏s'”K∑¡ÌûsÚÎÏòP]ucÄonΩ›¡B¶¯[§ˆ∑?îH1©h´¯˜äW¡oz˝ÄΩ—I¨ã»Ö(∆2Ilß¬Á˘∂£ÙÖ[>„"ÑW‹„:πèëºäó≥ºƒ |H¢‡Xi≤¬9&Ö÷Ωô’sEcâMÊÇBüßÆ∫≥–≈vO°P^Ø›_Î–ç™Nc)§ùîDiÇ…£—H‰Ô∏(øµô˜¶[üC6‡ıÆgÔü@Åó‘ÁÌAƒü/2∏´„F˚’†=kâ€ÊØ¢¸¸·&≥í®ñ4GNëçˆêS’«ﬂR
+qD†8$KSö∫^¥≥D<Àı†‡Õh
˘Î8§íõrÊÔÔC¢RÖ=?⁄dyì‘úUƒ~îµó2’Q@lÀÖDw’Nò÷¥÷ûeÔ˜}ÿ’∑RLı.ø&Ci7ÕÊÖCÌeR≠+∏¢r∆æ∑√jóe9˜‘z®√ó¨ÙÄ•h≈≠ßÇÌéÆî˚_ƒÕZÛîjß,aÈ∏ß‡ƒ˘UM.?Js¸%«çm⁄<Xü«w8ÀpëJR\ô‚=8‰,ö·ÛâzÑ˚˝™|=ÄÖî2˙áÜCTÃv®˝∆ÖÌx},
ÄÌâ'˙™’1«u-¡∞Î|e”c»∏ØKÛ}cñ˚·Lñ©ÉìÛ-˙ìÙÌO‚ﬁ"ögÓTÉâé€â´√ÑzπªÈˆ+√{ÀàÈ‹\:®ÀÁ
àWÄÄn//Æ¢&z¡˚≈AÉÇÏ$j⁄rM',˛l∏^Ëâ‹ËãßºΩc;¢∂Ë|%*€!9B/¬aÒië˚Ω1ÄﬂªN¬¬Zk(5	uyÛ§lï=^Öz©aE´‹¨jÙã, Çué∫tRªÜ/œN\.<cæ„ßØƒ¶õÊìu0¥≤fsƒAò®:¶Ø∫¸î/?∑çé˙rÔxÿ/Ÿ®k¨B ã∫I¥AØéeƒ.Ö6√äÉ’Ã©,w=€˙G√hYË0˛©ßXüub«˘u6é¸≤£˜P4ç;êr»J ã|Æw4ÖÓ‚ò8ê≤û2·ˆª∂qìqÖäÁæ^âGQ U#Er.ö®˚‡»î¡˘Åßâ_∆©S0Q·;‘3c“ïÌ5ò∆/
œÏa˙±ìï8yŒ+¢RGÖ"FÜé„`/A|∫dî©º¸‹ﬁËêÿÌÕ”A6≈*pF.Ö}/âgÃ®∆mπGØ6M˛k‹ƒb˛í5œ±˜∂Ôπ‹V≈¨Õ€É©F»›hTV·+Ïà`¶[à
ÿ≠éÅq[Æ»S˙8ÓFÊ]$…·ó˙$(&7\†ï4Sä@øX√4&mgKêæ¬B‡íÄÚ1˙A-;! '¶}*véÀä„Ÿèï≈∆Ó°hËÏF{<]Õ∑{”7∏Ò™dÌÇ}Kû*5∆≤ëal˙A.|ﬁ^Èp∆N≥®ﬁEÖ}aÌCµ≈æ:™HH•¨ˆŸ}è⁄Èµ
ÀÒ∏Ø2ó‹vz†µ
®:◊Xÿƒ™ÅÊy•^€èU¸Î‘OŒ÷:∏Ø•»˚’¶Ì~íküg«ÿˆ)Ç@‡˛öb`Ô.Ÿ?5
lÈE·7,ÂF˙D�úm4°p`‘∫è•JÒ•“˚/ïÚ∆Pn¸~}—;qíRÏ˛¿πú™˜cR	'1Ã± Ú’‘]∞•» £Å°Ö´Gå∂¨Ù∂€ãßÖg-n°!˘Õ$Û>ÇMUêiˆänáõ˚DŸóYÀ.·¢ê-Ü≠„¯Ω{€	Œ?Û∏F≈\$´w'WHjáC≈ìsË]“Ún∫^EÔ-¿~\äú≤
i˘?°ñ
ï˜^®kkÜ7°OFmË3≥Ë∂"≥äÿ±NÂ…6‰ò‚Ö\©ƒááﬁ¢ŒÜCÅõF.m*%K@>≠Õ©Ùf(ı¿∞E¥4ùµ;zß¶N’9l™s<O
V¨NZ∏±êªZ©mÓ—∏s?û-0á˙ﬁ¨6˜ÌâPﬂäÎ¡PØÂkgπä©i3búGwàzìÊ‚`ª‡Í&Ç≠4¡4„◊˚8ÓwTE‡¯•ûÑ,™[�`BOûÀVu5#@†¬ﬂXÕwNBæ¿TøèÄÒoΩñ
ƒÕ!°◊gc)Ã©¿êú:∆€ﬂnt¸≤6‚Ä.§Ü
o0Ò¯%∞ßÖ˚kg°˘mí'Ï\ÊäïÒb9L"âdÚFBΩ„çÀ}.ÔÕ
Áz√_[¡ñ|¡OŸÿ§¢"´[g¡H¿ Œ¯Z»$›H±2ô∂å~„TÁ6Œ�‹ßa”÷ªêPv”vç7å€ÌåWx ø&x¯ïÚXŸ:æA»»q˝±nLm’`R9h%-;0˘@»FoÙÂïà-ı{tT‡QâDÙPNïÇP+>MØ∑¢>ŸÚÓ¯∏&î|=dÖ™–≤>u±”6Qüdäp^+{ﬁáN˛¸n}…
˘åÅ-Ù>Ù√2€b≈d‡
ëÊÚ˛bX„¸|•EˇÀ≤dŸÌ
•`vR>\ﬁÌ∞€N\H}Æ‚»|⁄¶√ÿW[í…M–òÁ�ˇÇ¡◊Ö9∂˙À¢º¬õ˘S}—h~ØÃ+√Õ"£¯4Uî[qZÅA¸FqUætΩ«M[
]ç±mØ™πH∆cõ%2‰˘?µh‚ïÕ±‡)îeq]=LC/t∏FÒ~JƒL%Gx’IÃ?Õ‘≠ëC‘ØiûT∑’o+[QuYôrØí`—⁄¢”ê˙ö™ﬁÊ(]Ups/Î™øò˘§bAÓU‹xa jÎ˚Ωs˙Qa¯"1ï‡¯ô$t[¥uxûÔM}2I5∞œ@TbñùÜJÙ’£*{_∫¡Îv4©ly`	s=Ù…»ùΩN.Ê)5.*Å€i1ªBZÅ]∆ﬂß"ïäµB´M¬[ŒÑ£µ%îg;b¸àØ≠d:∫FË”RI‚Fb¢YŒ
jÕ’¥A~s˙±ê Rw£íÆÑq∫ëŒBEU!f¢õ∂3∆Ê]]H◊∆$ÕK‰ÉÜ>ÃøÈ˚co¨Î¢ìä–·$�∆˘®˚'Å/Œ≠ fÆ}R_yùN»ˇ^büÿêfß™'0‹_»ÁAKá*ùõÁã≤,wh⁄7Œ8fˇïàu;∫IÎfèÏ ”‰ÙÓã
SôÚR_t@Ù⁄?™Ú÷5˘çc	∏Cw˙r}5'AÀ`"‰¬-+
!≤ÈÑÕÓıÖî}?ü»F0lv‡N¿Ωﬂ«xQv?!
wá�|OE8‰®U	ÔòÛMÊıÿ*(Äù¡pÚ⁄bD¶}¯O,cÓ¶Aπá”Hsk9ÂDbﬁΩåÄ≤N»‹™`—.˚•L1ßí	”h°î∆ùüÇ3DS–ü?∑c™eΩÓÊo≥˘ãì64"r ‘l/v„•*Äú9
DÄ†øHÒ5†±≈⁄DÙï´,<ÎO∆ã€o≠†€hfUp[øÇñí´”—¸¥—;>KäÚ¢Êπ¡ÕiK√ùÂ√y‹[’ßo(dWáË£9aΩ=-TÓ,BÕÔÑ,E≥àV≈@c”u‚’å{ı÷≠ù>ˆƒU∂9ËR§∂˚°ö"=v«YQj◊pù÷XdÁ)âhûµ7ÆV‡È*€\õ"´
_ŸÔ¸¯¥FÁïÍ=∞—iyz§∞‡ΩïM»ÍˇÁ]é≠6Àf◊ÄõkÜ‡◊gDÅıoa·/<Õ,)≥B®(ÃEalÉpØæôùÙê“/xè≥ª—˜8ë«…ø`ø—ÛﬂÊ<Lß˙Ÿeˇ,…:Rf™Ã{^W;D:Ef∞¿Ωñé=„$„
ò1n£0∞˙∆∑ V[d¥j à6PDÓÓv˝ÄèœóV∑Õü Älm™1á3Z�9™úÇØ˜êf¶¬°Ó"≠o_.E∞~ı∏∂ 0™9ü‘h‘7$%s=MìÈÜØêß≤FÛy…b
√üK{4p˘s«Ètﬁÿñ62(Î£A≈ÍBÍad VnΩu
áƒÁÀ„rà∆O%,Z_%ómäoÙK)=®ìfû[ˇﬂ©ﬂ«nñ@ÈA”Hô{•∆ÀùBé	{µ¨él:‚Ë—„ˇ”é[,>à≥äıÀ}”€(H ﬁLvU2®Kgå˜R˘ù
Aú≠_1èKQWÉ≥˙RòŸ
0
Ô£7»Jó†8Uïo’¥÷.AOfΩë^^?K%Ã®m€àáLbæõ¥ó0•EÚÓ‡`]Ôœ¸æDèä§÷vØ“π(Jz_ÖœÛ‘/$√€õ_l(ë7Û/ﬁ2Õ‚-∞]Ø©1ÿ1uî¶†4∫Â˘l1–
2¢Gu*≤Ÿ`äjÄ7œúi—á®@¸=ÿ4E¥[ �z‹§¢s®ÒO•·¯Ã∫ë{©)gºënú°≤ê»íÛ÷≤˘{^“ÓÙp\oi>È˘ë	+€i˘Ù≤L¶õÆÆ<zxòˆ<ìg,J∆-TBŒø°2«-∞—†ﬂ¢EL±Õ§óÿ©ï$.F®#y•q¬™ñå˛ˇ{>Q®é£v+ƒlñ±1Hp>
{,5I∆⁄vÙW\$)≠PÅêl„a∑≥µ<)ó/ÛN˚
‹≈∂WÓáΩ5•Ì-
qT…r¯°oÀ˘
Ì`r`ñ‡œI†lnV∫òÉvG‡C¡®-Ëª®ançÈ≥"¶”ûeåæìo[ÒﬂœyûR`˛ÈÏµ^�zú÷hÙı>ï¬E1@Ô™(·C[ŒÈÊØË )√}I’∆ﬂ®üe†ÌÛ%la@g|Ωu^ΩcıöxkıöŒYdI∆EkŸW<DJ±^3Co˙p÷ÒU¡;i®ÙqOﬁ‹–ºz›'(•¶ÀY~¨*π‚’‹›∑¶&∆NÑàØâ∏6ä¿ºÃßôú¨` wÄû!Z‹c´÷¸µ|Ô
qgÜ¨∆»P‘µ≥y◊≤ZÚVôˇﬁÍa([vÜ‰◊˜V~fôÔ–ÁåÊ5bû¬)œ„íò]∂¥Kìø_[˚}"µuº{W±#£Ä{qRŒ«!L7·fL™xÂs¶1ÖÚÉ ˚á#ñ[4ù∂â≠>ê°l∂ÿ;¥e∏πnÉŸt¸ÔO∑N[ﬂ®6Ã qÕoRêÍœîΩ&Àªy˝g´+üf•’≥∆Í�§◊[◊4^ã¶⁄Ù/∑óÖ•VÒPù˝°So˙. ≠qõÚ›p˜ó"Ï<D¥Ã%ÓÔ∂má‚i™¨pOMk*G˜Çp÷>¿&h¬V€≥=¨ç@^MvƒˇÚ70ÔÑåÙ´¶3ñÍº∞vÏÔTÀQ≤Ù(ÁZº◊∏"X8¬xı§hé)®[‰<Yqg›p¸¨c≈?Ñ3f/aö@™Âjv!h36¿NÔ‹±J)‹ﬁgçFsx¿>™Á˘úÉ>£oMÀıÂAc|4≈◊W; •∑	�ñoohÒœé*´ìÀG∫2◊‹ßF˜~wı∫~Ω≈L•˛y…˘.<®«L~§
†;π£"H≥È´µÊ≈∆SœòÁˆ∫£ªÇÊΩ3âRäp–%%∆qû˝ûtúÂéRaLkUÆ˝?Nõ`∑I+ÛÇ¥·Ñ˛ø-~.”ä«J·∆∂SB‡ﬁ	]&k
!¨¶«Å”À[ƒòPÍW†ŒQàêX^Á§≠•ó[*]∑π2pQb¶q∫∆'ıã?]M.ÃΩ¬;5+∑*Zb‘ﬁN£/É·0≤ñEGlÛ€F%	€òmïı&N√"uı÷b[fp Z˜ÂG˘≠ò-˜ﬂ8¢àâ ΩG,æA‹÷«Ë%†‡hcÕ&.‹]oË)àã
Ω-∞† q0ŒgÀà˝
òg^ˆòY†c©M≈πüé	f‰`x∑¥Ùã_ú(å‹Ê1éís¯ÿó&∆LOŒõ·˛ˇ*ÈÔÌâÖúµí§](XÎ"i»}ªy{S¶‘◊ëeso4BÊƒíòŒ‹òÂC¥�w"iÂ√Iå&eJÏ©∞ßòŸX∏ær≠≥õÒç%‹ñ–…≤¢SY¶�µË›WdÑ†-Á?)LU±£ªü—òÜàÇlä	éÅ1Wˇ˜qMö_hœ∑¯y¿7£ﬂ˛¯}Rëå#ÿ!W
+NπN˙»ÒîpJ≤ï©Ï–ßé≈jüà4gï|®º≥(ñ	®œ›&ºëß…#0¬OÉ= É¶éqÜº!ﬁ´S@W’2¢ÇÅˆö‡◊ÿÀ+¬¢ÎüöTä¢–¢j∑´Ráô'Õ	6ﬁÇää=KJ˚ßÑÆYnéW•∆†”EŒé‡sèë?∞{ÄDâ*¿˘êÄõ≥Ÿq±∑
Êú≠L¥˛B¿Çæ®û'í~É4˙e≤YP‡{ØÅN≥‰≠{Ò∫≤	ë»’⁄ëÙÅhïπqØ¿†H∫¨@sñN¡ÄªÈéˇÉ÷JC+y\OÌ$ü¶ÔÙÃ@/ˆb‚Åê"œ÷6∫	®†√—qT∑ƒ�±ÑA>´ZÛ(äÄ¬ßª£ÖuFæ"CôÚ≥ﬁ±ÜúD=û˜ﬂ·Ûíâ#…áûeß~!`h":FP˝ÎÛl»jM c.g~H>ÎºÖ_⁄≠m@g“ï˜W5Ez‚‘åˇÄù…≠û\òcï9< 2o2i‹õWï[ˇÿ≠µ≤Ë›∫S˝…¸åçä&”∂RÜ1£G=ô(uÁû-˚n›ﬁ‡œœK†{´YÖ<£m⁄ –Ÿ·7™á;ﬂ$¯ìˇeÁXä]bÃ≥¨bëE&€*h~A‘0É:»1ïÑEÈbƒ∫ÄU3Ä5<è° ‹ò¬04áOLz/Ú≤Å(<ÉûßÖöØ(∏¨ƒKòyQ∂∏ü"ˇ”S{ÂBõ˚ôh/#C:?îÇ`‘0Ïc∞≥CÀaYÈ÷íg‡ü „~NÜ$À[Ú´˝S®K◊5‚%ñÌ›ÌÉü˙t¢€‡'ñ@G6(éº\∫®r∞É˝±Hïº :ˇ,Á:K£=ÁôNˆÅ˚V∞+‚
C'%¿ıZò…iÉŸ5´&Ò~[�∏/hPÙûúNI≈ππ&€∞núΩT˝yµ)ØÙß¥¶`[t-©ù≠«b±> ≤3ΩÎØX0ìPn∆A;ÛÜ”L9*b?z©∏˘F|âºOdœÉÀImÄG—f¸|<‰u:£(ÒâÊ◊u∆—ÿ∏zØMø<xô•~ Ü—GTjˆÑÙxVˆê˜·¡ÃBØZ~X}ÙÅ∏Û`ÇÅqÇCœ	™uîH9æï»6W›tG}}$$H°∞K^W˜¬sé≥¬◊öZ ´†{•  éŒ0π@ﬂıÄ&C	„œ8/R‹ÔOà˙∑i8<h£≠⁄¡∫Ê´»,P"_/â—ï∫.i|‰®zHıA¿Ç`È]òjçz≠¬hÇ˙v˙í∞•2Ùááƒ:ıKB∏Ñvº„ØK¶¶∆+?v„+O®°˚¶êô8F/
≈·@jM∏¥j’?ﬂEÜ˘©~	˝∑¡Eòd_å“YÈ30{ÉJ≈HuC]ÃeôQ?Q§¯Ï™„ï'äøäπ’
¿E.û≤	k¯ueámïJ¯I!øÜ#o÷Ã6=µøÿﬂ—‡	W}∑⁄›∞ë";‡e:GhØ"gåß+ÊRˇKâm˚Á≤˛ﬁd[o{ë»ZÂx\o›_\aÔ¿¯©N≤⁄"I˚>Ÿ“ÎóÌÌ–qTÂﬁπZ"9±∫\´·ß“ºË=äÓ>Âì$π_VÀ"WÑÂøΩ~˙[ñ
¡≥GÜ˛|R‰ÁÏâÉÙ�N(zNõ∂øÖSrh…:Jπœ-&ña(Idcπ®…ª|>ﬁkgÎ_35rìg∏húœ]3E%®»ìê∂¬Æı÷Ûﬂ¥YmûÉ	,÷≤ÿa¯.˜˙<>]$e»Ùzë˚	ˆ?xñ4≥É~,€†ò3ÿˆW§Œi˝'Ì·√√~8£Ÿ◊?◊rg®√0êà3í˛ñc°º¯VàD¶•Á ‚Åw5ûg}ÜpΩ#Ü-1Zcj£Õ¯òè$Lìká4èƒw+Ø€%√H>∑ô,¡˝ç√ *2…Ì≤ù¿1!óÊFgM„È}dòûxÃlë4˙~º“Ö
o÷à.Õïıy\g’©vH‚«tÙt∫’ΩôZpπﬂ$gÂ˘ÕdD
(´»?¸éHˇH_RIœqÔÉlíWr@v#ò™;…d™0_ñ€∂≈Ò“©Dc•ÚÌß@È´9Ås∫iûÆ"ÊΩÀ+~3O2∆ÀN  Ï„X~q]±Ô≥∆‹"èO≠=>ΩùãŸ<„ºÆÇt1…˛0jìF2å‹ÍZã.∂¨`…bÒ§ |ZﬁÃcˇ<ƒ◊˘çÏc™TLw¿ÂäÕ™ZvkÈ?’-,>Q†UFîcNk{BÕéÛÆA˝èèÍ]*Ù>`,.æ\≠õû≠ÎYÇ&ãÖ-Ù'†≥ãrél†®3ÈâYáªÊùè>l~äåú™¸¢ÿˇAmÒ∑Ëœ∏œbHö∫óê8»¶&\!'ÚhèÒ>`‹ÅL8â˙ª—ÂïÁü|vJx∑ÄÔ]˛ÙA˚ÌÀiÃ*ÆU~*yxp|Pî§%Œy≈\M˜ñÑ¡¥|÷ Ä+üñZº^s7}—
Ùπ˚√Æ[·∞ıô-˜sß±˜k∫∏(Ñ[¶ƒö„D7w|tXû’W≥,©{ÌPÂ«q·?+5èëï˛·êÆ÷F≈`∑|ª„ælH°iì"i’*“*¬∞,zQ!î‚Ÿë:Yo#πäÿúhóh¨Ì H‘•—�¥ÿ_‹ �…ë8ÿU5ï]~ú)´◊sááªø{grë`�´Ï˝˚•’ôèc&w¿ø$A(¶ÒÄi÷!tíKÿ®‰±PÜM–tÀ¢∆`8*0ÊGﬁ∂êí√•+4BêÓg=†�É|TÓ>£ Ω”XÉx˘<SaTú%rÕﬂyÉolí˝îEùsÄ	ÖUñÍÈæº°â≤U’e
’K˜£°v”‡ZWpÕÛsh2»™-Œæ°µ˘fá 9&OV¿§Dé_÷
 Ω•5g±ıÆùûKîÒÉ"hG[·gÁ‚9áDbÒß 'dÏõ7z˚5kèà5]„ç EX�˛4 À*›‹Rºaºd*boYˇ;\#ôŒÙ®≠¬¬Ø∆À+π∂,sÈE˚£Ω◊vqßeÎßª
Ë(VI˙Ó÷¥/4õÁF· ∏wÂﬁ®›‚2⁄œ™)@˚ß.%Å6πwànoÚR°CN 4È^ˇ˚+XÙo�^Ô˝–‰_#/J>Hj>
G¿ÁéCoïßÈÑ•Oc∑ÊXjêHY∆Rı5rµL.a‚˛k«‡v
j≤Ü£©~≥y‹E¯ßh´4’Y˘n?±ûQΩ|Lè¡ΩÁK»⁄“Zàck,X¢4…†ë5-=T8∑Ø˜–êÚΩÈˆyoï&»≤Ù.ñääµ0Ôæ“õêƒ|†O\ÃôÕº`ï2$ƒØŸ?9“«BYr]≠I¿,˘éÜ…˚öË"h'#ºÖ°∂‡DósiùbPAÇ≠äö˘·o\b˛;äûéàåcP®Ö]∏—∆≈DM¶UØä" l]ä‘∏A¿)ãııx›FˇyÜóØ∆£ô’OIãy:HÇ((5,bã•<“±6	qûuFfÛ~◊“C]UãSgö>T&<æ˚áﬁôVdAàwî®Kﬁ∏ÁWn` ˘AJºßmc5!Ep≠∆à˘Í∆a·“∫m≈¯xŒcl©)^)\'8Å·TWÛÆ∫{K2¶Söf◊BL´êay6ÓAFæ@è‚¢œUÙ€gJ–œÜ}(}sª‹ÖÃx¯˘÷´’ê€†Ωä˜e—µËo‹éVä =–1´/ÿÓÜn
éÅjÄÁà¡Î®ˇˇçàth7“©ÒsïÚeˆuø4ÇÁvG·ê§îêh¡k·x–Õ~VùÌ>/∑Ï¬®J7∏( u9éE<ˆ õ€„⁄(!£ü+∂g05›Ì¢ﬁj›≠≤∂ˆ3n¶–¢G'∂$å»Td(ÿ
I©	‚í€ÑΩµ-™∏ÖKk™æqWl{¢-)Åˇ6%ZªÓk°ÍPÒÚö≈ÅÍÔ
{»/èî‚:s‘]¡‡›∏◊"»â®úáXÿ5ßw"?ÆFh¢F,¸*/˚y«Sb•sﬁñóıÑnú®:pKÍƒS‘Tv&mCµRAMÙøF^»XﬁéG$µ⁄πSt|‡û9K‡√∞ƒ≤*Ù–àÀÔ ÂàD’D≈=—bd∫qª}√»pcs>3-¶V…:õ=EÒz Úã7)V„ÖÂ5)5[RpCå5±ËmÅ…>x§≤Y-z�&ﬁ§AF¥z˝¥lv®›Âb¥#Û–0LÛ�v‰ø≥÷ÛJU,ë·£ê–ú∫»
mt”'4‰óíç^I8OîÍ˘º¢◊–[;ˇBEöy;d	«·iÅ…’Zg2% BΩ≥≈ÛÒ∆h\X£
¢øÙ+Z}ı¯©7gÂò~CÀ§ıcrI˙á|–≥eä3¶*»rÑüı(-ßåÖ/√tÊ-Lﬂ” í4…$Éw∂£Uæ‚©~Ñ—'…2ç˙JoâM`á etÓ<4g*ˇk¯≈BióHrB˝ª∞ﬂ“3#ˆTäëzbfV∑Æ-H¶!]˚‰°KR™œ¯NÇè©‘§µ}‰IûÇ⁄©8¨s∞>ŒüÉs?¸U$~ÿ5ﬁÎΩ”Ø-u6Z¡™∆AKZqZoÀ
›�XâöO45)…d¶.¥&S\ß m¡·/µ„”YÅ‰œ8cΩìÿ˝ú∆‘ÔÀ%îZ∏ÌÓ¯é|ÎÀ�),{<X¨‰ ÌÇ~øÓ{Y„WOJ£⁄
0–~´Vèí¬w˘û|ÁCkˆ˚yı~l`∆¬p´∞˝	wÚ+´ù9‰œAh∏˙±]ﬂÇ›≈÷ÛY ;à€2“CŒÆàÇÍ≤≈Gî£
ﬂ˚6z8≥™ä˙É¨K%”€›è#z4ÌËçãCπn*nh(Ó•Ê ‚k‘C.≥L<Oaö,oEÏ(Rˆ'Ô”È¸óÄúxÊTvªPã∑‚˙ñßMÜe0˙AO P3yˇ‰tUÍîóùÏ†‰Qp^ÉQõÎS†l&œ‘{%É+ËA±–ﬂu—v+xáõgíÄØîhŸë{‰ú~~È–tç◊»∆aéÿ
U–ÔjR√Ÿ_¥#<≈N!
ﬁñ⁄=>ˆB¯ÄA·ÏoG=÷ôãÈÏ)6„≥˜@X⁄R°_∫ıÇÆd£¡≠ƒÆ6’c∂‚4s
ÂÜ
’vÍ
{Nçåè3Xòx#=x∂|ú”≈∆ÛüVY?
gm®í07aûj]”÷$pËAÌ84Z¡◊Ú¢út–òO∏IŸ¢Ø>â=Â�müé>+
’"ˆ],Ú#F	R5ä˜V=Ó‚õÃIc†6ä≤®ºEê#°æ÷{ºÁ¢CGneWÁ7XZ¸≈óB r=–$P%ÚSÆOæú˛J“yê‰dÉ)PàRœ§§·Xê;K/¯G‚—cÙ∫9
∏⁄≥(P`áä˘-Æ1
∑Å¡à3º2…˜tcù;	˝ßù·HÄÛ^ÆÜ(Ï?ˆo¡Í∫‡}†§.¶á]ﬁ⁄1‘ËÉ≤;S=ºh∆Xrì˚Û¢§ôÂT
Ü∂u•Ãºu˛¬ﬂWã¨ø),äÑ[◊≠Qœ~XÉ√∂ Ê(öBYı? û+ô˘„oÃÃ{6S°Ü9Ãù®9+üMt
VÖ≤˝KG¯úFöG:§U≠—v¬òÚF^ÖNh•)ù5ëŒÎaªœâ»,Ej¸éªÜ{rï¬O Éµ õù†≤@ú∞'Ÿ7c.tÏ«®‰$ÖıL{Ò˜EFL~éOê—Xú6Ù!cnÖúÇ∏)h ‰éZåûπz¿ë#@{i∆∑=yA¯†÷±¡¨±^ÑCó)È.%NLÂxzÁB±[πC†ÕGΩ—Ä˝ÛÈˆSeDûLD≠=É"€ŒÎ˝vå’É≈⁄§5ë<_Ósa˝õt¿ˆÅ0DL^¿U e!A¡,¨G¥4Óaüyø¡—Ø≈EÀtr@h*5)¯ÀÉÄ~3ﬂ¶!É†(¥ˆu9<ú˙yR{V0£•gå?-∑ÉüÁ¬√—°\\V∂ïK8ÓTë8ﬁå<∞jŸÊµÿÀáW‰ò-jÀ§EùÏF≥ß‘å§_Å#∏ﬁûü«º`®d16X‰›8,$^¶àû÷˚—QÖ!«˝wÈã{\q$ò?9<˝Bî,≈;ı˜˝Ù2˜‚ùÿÉ^$ø@#VØâA)Ãîﬁ‘n¡çÊT·â\U°-§ëWLÉ≤≤±N˙ÏÂ«køâf&∆1"AkÈ£b˝u Ö7ÙV]ùÁyù`W·˚2nZ(3Íá_úï¨w:'≤?ÈKm=úÇpP¨}¢'…ƒki ;ÑÃ≠∏h|ÆüÉ/XW@˛/≠Lmâ¯Ó›.„ﬂœ	´¸ßV‰u≥∂Æ¢K⁄è¡Ì•©{O#„XÕû‰Ü+|8Òl¡Áãî˛¯GP…92È”‘Oã>âœü1ozOWù�¿�1$Ÿ>‡ 0¡Ù<IÜöƒrB◊.÷*nÒÆıπ6g-≤yènœò.ıp3f#ˆ–£üÙ%ÂPœ'.—»ı1$b®6,»[ñ}¯óÊ#√x I,°”ëuY
¡Eu8¸äH¿—¬˚ä)@®¢Å≈˜©ü◊ÿMÀú9Ç“ﬂèøÙAEu∂ÍVÅ¨Ä”…nOT‹€SÔRi5í0‹JQ·xåﬂÓ≥!Û']4ü°ÿ¡WÁªÆ≈v|ÒF’£⁄Ed’»œï^œz∑Pb(˛÷Íu7ı(Yp≈Ïu±lÜ–*Ö¶¿õkUãõ±4ôc˙ÒI¿Ì1‹e3Á”@ºu?Ú%ão=ê ‹æ3ä3hËÍ$!¶§ê{'	◊ç…0Ê±∫…ıGı·©≥Sç©4’˛Àó∫UøÅfåìg¿8 ˆ◊àÃèdˆ¸f¨
˝(O+™âıõ°õ≥€î™èuaê2q*«nıyØlﬁÜ~n‹+ÅÛ√¿:@ZﬂG3§≠·(3;3V≠\LFúrÔ$b€ñ¡9„ËZku@Ê˛÷3YÆ7.ô	N-æ:@¢Œÿ˛"6˙=,∞µ≤mù∏√çôM˛îÀN	n–*ΩΩ'ïπÁJÅoØSº¨–ﬂØzG—≥ƒµÒäv¥/Kä™b≤¡-”ï;Ñ˛†ñŒ8π~f0|]ºâ\h%o“h6¨€N≈ºHkßR•’¸8:Ä]≠æÀn˜-Ä1èA4FRt(j√≈∆ÃöÊ. Ö¡{≥gn˘≥OCb´˚≤◊ªYñ©G/9PH¢”¸Ù°…hÈ≤>\ÜÒ™B∆Ñ ⁄¸€ú(å∞èØEç‘ÇIVT4oœ‘™Në≥MJR
•Ï∞ù•`Me	ía/_sÙÔÔf{�§[x˙oÙËqO<‡ü:-û^<4´Ñ¸?1∆Bâ”l+¢D‚GaÀEJ¥∏�tØπ⁄Ôn¿S—‘∏zv[/Ñ_≠T¶xÉ∆g∑"ß‘[Ù&u0mﬁÖ}Úí’ÙÍ1 Õ*.8/Óâ"˛€˝!Ñ£ˆÕ+ûÿ“∫£\Æq7«∞#òi#–
H®UYÿÍú‚C“-¶>©BÖF#
V—’_áÎpÜ-•ÇDP√â{„EôùûØ6±∑3#¸* 
vä>úÉ!˛¿ö..Èî≠iX©õ‹¸¨êƒ@ñΩKÔ	‹°í˘}Õè[øAîùH{DuKÜ‘ﬁÅã’ºû.elæƒ�Oú	ôE2 †FÒ^[È±¿M–Ö,ØN∫⁄Â⁄Ë¶Îz7Ãå±˛Õ
ó™ûVÕ<æé∫Ó√hÈ“]5%bVˆç™Ëﬁu∂Ñ∑±vÄeØSqX¸∂eOè^˚ÇÃœ∂Ôóhæv[ÖTXfr_Ìm¿#?’∑QyDäÑ‘‘êtı~å2Vá!ﬂ{pbdéÀ‚<¢˚µá≤bM´QëÌn ^Íezß“A®Ø¶~„9`«c~’dUt’∆G5k≥€fm££øÊ$ ixŒÜßΩ&µ•ƒÀŒ ∏Ôπõ-õ±ØP+∂2‹±&{H¬NÀ_´xúÙQPµK∏Åvjﬂ<„}ab;Ø‚�ïıö≤Û·b,f…ΩÕ‡≥ÍÁzÑnfgK•{gÚÖ•—P’Cùp6Ì§HGMf∆Â“=’öâø.F˙$ISü‹\W^R˚
â¸˛!¥êUVBzA~]&óÌO•˝<ªÄî9Óæ˜Ëó∏é√ÿ¯'¥®≥ªÂw≠tê
\�ka?∫V∏c£4:=j6GF	†Õ˝ƒ÷o7Ô�º‹,%≥SÙºôUxòÙ∫™KP¬õ≠iDXUÄPß$bıcOÆ‹RÈ©vï¡ıˆ0S(¨ë7Õ„øÄXÏ#396˝’¨—Öí€¯Ê“dΩò–wÊ‰9¶,y∆‚˙
!Ÿ¥+ù√Ä€3_‡|CO…˚»-≤ê´Òô˚IC$Œ›S∂4[°[é]©#èÓ{˘í9˙ p¯Õ∏›^Å∂⁄ñ0ÑÄlˆaM©Û…ÁåyM;Z€_∂X¿x∑h˚ëÌ/[Wbx}∆¨ˆΩ”÷≈cGáˇGáuAp=∞@8ﬁ˛¸u9v—öC‘•ßü _0É6ºNËu∏y.+˜<«ÏåU˚´◊]H$≥(=såP«˘,—£ªÿ–rì‡ølj¸§îÉHÉh—b£U2Ø[‚æë3ë›JΩ¿}�NUÃrxv)ı
ì|_|öü˙¥Ä–ÿfUagE9è¸…>üWjSÄø◊ÂY4á⁄Ë+M9"œ†%=æâÄ)≈I—6·8;Fu§˜pno‰eÀüe°wüû≠-§∞]¯≈√7êõMI:e˛^<[ês∂k‡∏ùÑ=}›≤ÕÛ∂ÒâlÚmﬁ3Ÿ·òà◊w7ÌÆ˛
≤"ƒ«ˆ>ò∆J£“
Åù@*yˇú]·√≤«É˘QVﬂÈ±„Í<l"◊&ã_|l£
eû{‘6(1⁄’5w®ç#øÔ-e•ú"ïÔËìù#IçÌ—Ù¬'5mpa*zÀó£|åë…Õ@¯KH«™Vòñ∏UNØ'“`ØÄKnx˛”˜ò8ë·àq™j`ñÅº¶n¥ìlá∂ª’Ÿ�≥Á¿P‘kéR“Ál?à.˛hc∞†Ô∑ˇéukOxä:∆”¶ú'mŸ∑á%IÛl,ªîÈ{L€G≈˘â-ˇ¨yÒÑEU»ö`∫òˆ[.Ω•ÅfIÄÌ–z}´ÁÃSÃtæ[Q4ë¨úÍƒùOåﬁ`I±$*ç◊ j©Ò‹≥.nÁ<⁄Ô‰`�ƒƒe|/ä∫∞ÔÂ7∫Ae‚ƒdåñõ¨HÒ~%∏≥Óhœ?Û©¶m'ÓÑoÅÏ{)hßGG∏ßh∆&ÑSÔΩ¨«‡
ç$;_e¬÷PÇ†´∆˚;®~_&:˝O£¨N¬m>q!«ÎHq TYFw.¯äûT7Ë…Å0(}xΩñv…V—È}´VÓß]t6£É9ßtFõ´{`qk0–ì£a E>˝º{�Àƒ≥ÿ÷òÌ˛ÅQΩ
û•"≠ÿ)-Úô4Ωøq¨oGÂçEc´hfö˙-ö1
gU`Cˆ}j°b9wWI> 5æ±<i˘ü≈ Í'ü±í€∫E
W∏Rü"d%'»…ÊZZƒ-À≤Ó. =Q^äÆÃCﬂm2�C˜£†2Eèåd◊�Sä+Süì”¥X§ä®NÕ¥UÌµ˚Ëß—`≥ZR’≠ﬂ·¢Íƒ'Cì‚AzÕçΩu-!sù5ÿÇ⁄º_ÿπèÇ%\àAÄ©xˆ·ªûYR:G˜#ßßå®åπôﬁˇW¢*7õ-OŒ
Ñøƒ€|ÍÄØ’O¯¯]∑ÚÑV ü*,$©ØÕa)*E‡g’aµ<Áf∫P(lïm∫∆`“ä}´≥ÆùÉe≠0»∫äM3â~∆Æóa˛SnÙ)á@ê“f¿{qX4æF^”6ÛyM™ñZ"ÿàåpÀ1F∞◊œ˝wè8˜ík]˝_0]áæå‡»âø∏vâ5°=’≥ZÂXqún$jvù˜Œ¸Lÿ±©Iı*YfÆb∆7ntew
kgZÜF4LQb8<U“‹q!N;yÌÕî4˛pl\’êcÒÂ	K8¸z´Y∆„Ò-}ë_–RÃ&˚ﬁ™ÙL¥aµ#úîßΩ,‹
ûÔ_ﬂÄ>FèsEŸ+fŸ§kwv—∫›¿˝0ÍQ–º+‡ºû˝¢ÜˇT‘Da€vâJñËNNÛ¨æZ€'-RÌ“”–⁄ÿ˘ê›ì«Ôp˝I6I“)üøŸ“˚C≥>÷éﬁ—c9%µﬁ”Î¸÷£]Tl'Ej≠˚/‘ìπ;‘˜B_àX{BXÜY˛F\U‡¬Ç>;º•F∑∑bƒsÕÚÛå¸¶KáUQµvÛ?°ùﬂÕiABâÀΩÚ¸9ñà//˜\Bù%",l,ìØı˜∆ ∂',´{°$∞è
vçé5äI≥,?B∫QΩqˇ•á—¿⁄û˝G5!™Õ]#∑ô¯»Eœ˛^ÖuÇóË•wÅr\d´¨ÅDJP[|PE#3eâj@«≠Ç@
f©Çn¯"
´Â”°ﬂïz1ÕªéuÄ∆á�≠πOó%àkÒ°?™#/©˝ÜÎ÷u	ñ„¬øøérãéÑˆqı≈∫◊IÉ]|µ@á"
Aπlﬁq›Jã± ,ËP:%XÖ∞œ	;ó*g`6áÜ]_∞P‘π6 ≈!^_˛É€©à4|ÕÌ„˜Îxá_PB·Ùüó¿—≤ªë(XL¨Ì–≈°X‚!Wö≈àÊFbÖ‡Òp‰ Ï2ˇk»’	oŸg≈<;4›y4oGxJ‰˚¯öúZy&N∂Á6"FF∆ﬁwØï'J@◊z”ı•äÑπÅª˜:ãIË!¥-ùOô≈.ùSB‹&[>úN<á∂åÅ‚⁄aº¬fW9}¶ÓM*Ìô)Qjn§≠¨é•Õ˜≤}ÆÇt0V™ÖˇnM∑©gXGñ‹;ö�ÕŸ≥∞‰ª≈q01<·y6kéàÏ∏)UO;
>ug}õÌr‚!Yù‘
õ
“@#2>+@Lï
€ÿfŸc≈C©íÂqå9ò¿
È”EÕk-~Qn´ó:æS÷Î)˚îÖ§é˙”çãë·ØÜh´˜1ÙœñÇƒ∞‡ë§ú,8§¯|M„é/‰Ω( •¨0Ω/∂ôÇÇ @s$u˜Ü‚ãßHxIK‚≥æ@™;ÆÒﬂ ˚Ü∏ôﬂ÷,·Ÿ*L¢Ú ¥Zú≤vd%dÁˇI_óÄŸ-89Z±Ä}Ω∏Xº∏T]ÛÔ¸kh"±¨»s˘Ñ«§†a˝„≠∂{Fc)} Ñ˙ü˙Jê7Z∫∞Œ"ö@üy!´Ñë6µÂtâÜ“tlá§Ó‚ÙGÂìÄ"
Ï‚äY«U Ú–‘:õp√z«ÁSbds™GÜ“V˛˛8Êﬁ>.3çIÙ–§Ö±NO´ñYá‘^d¡Ei≠ôı¨ã>L}ûú/ñ%zä*ÿ”$qÂ>àá…	/∂:Í#‹{«P”mèW'E∫^oAôöÛ◊ªÀ§fÏñ†ôÚ¢º›‘œßCéƒÙŒ›hÓò#/6,õ±†y´vìA
†ı_#-3J	±±⁄3_cÓIç⁄‘ñ “fÎﬂ«ôˇ|Ô±èF;gπ“ ÷æ£Àµêuˇ∆;±ı°°Ñët«õ—"Öü}&¶™Î5KsFí*yÜîjI1>Yø0+ƒK»`ÖVBˇûÇ◊Ëk¿O÷≤˜$\“ªªSÇç“üä´5Skvmòú6	ãT1±f¯n∫ÛzÆ÷Ö 9<LG–xóQ#ºÎV¸∞u/¯ó^YÕJÚ>Z‹çó∏g˚E|É¶0ÒgD¶≥b÷PÚ≤9±yrÎ·jÌåÙ¯†Í[#K5Q-5∑∫6üP#àŸ	Y¨£ı$n˝\.U<2{á;n%©wû.ÌüΩßå⁄/◊·UGVœÉ˝Ø·ôÿ”?m|ìAvË…-∏Ëh/´Ä’omx”®A¨Öá˙öÔ Ï$2rM•¨¥y
xÿåb…Èdª¬›‘…økT“˝Æ∑-N†¶îÚW5õ>4Ó◊Ïq˜’Öé§C˝5—å“â5BöïÙ#Â¡ò7†/Ë+â±r”ñÔ◊ª◊wŸZãíˇ'àõÈ£≤üH≤Q\;¬≤°"ÅëSìBN˘§7¸°/¸©s’ßx†]Ã3.ÑãoÛZı∑@ Ö;ﬂ£˝–ﬂz˝;˙’±˝É≤DåÚ⁄Ow≤èÒ¨Ch°K≈å·8'JzÌè~á˜—¸¨üwBQÇf≠îƒ≠¶∏íB»{{ÔT{Á`o6ﬁ:AÀ√S∂®kÚaEWw	ÿFr«Í∂óxªÊ˙d—ê∏∂ﬂøD÷◊Ê‹È
¡Lo<SÓŒímíod4&ì._ä≥vì-»â1Ü2-	µËq⁄yºÿØ”ˇÌÉ{G"Ù}(ÉR§ ŒõßÂJ´¸qd›è}
b∫Ô‘ó ú
ätas˙é√¬t[¡°""e°πT¸ñKÆo‡∆≈√,=s?§=ôÍ{äxMpé‘–¢Ü∞^ƒ„’_±äÛ
ºé≠ßægô†dà›Oe.¸¸k5E"µû˜›»eÍ›H∑º31
Õ∂‰Tá©ïÜ-d‡SéábÏÈx{ckóËÈ√¿8ºsq�ã.—ÖÆnãs¡X#fv|¥ø
_NetıÍÃ"ÿ˘˘8ñêâÚ"ZR†ìè\¬§ÈorÅs2¶Õ≥Ki’˜∞!H¯zB@!®Zt;sñéæ�Î- ˝…º(¿N◊z#õUà˘¯ˇ⁄˜Á]ÒyaiËÊﬁ˘+%Çõ\e•Î±◊Wõ)OCî–Óàµ¥€?øâ¥∞]™YSb∞‚e.|Ì„eIP©∆ÄÁﬁ6Ú¯'�÷ñç,blÊ\àÉ¸l†√“~GÎCÖÃ,/•’∞'∆©<jßVI
ætnﬁigl„Ÿ≈wAAô{“¯¯Ãar(i
Ñª”(Ã_ËÀ«@ú_gÚxó[´ûy!Uè?z≤"4P<1¿„8Qhñ“Ÿ°óê°¡∞Ûí”!<≈ΩïZ»µÈÅÖºéÕ“Í>◊Ü(Q:(•§.òËa–[<Ã∂ìY=?ö◊¡#ö 7*πQëvÉ˙?ÕFÏˇCß∑˙Å±_v/,où:f2)sx'ﬁ◊E`ÍÀÁõ’…¡D∏S∞SÄﬂ{Ëi’&qÅ$HmGﬁ⁄ÿ’”è0ùã´
™~
7¨Kk	Mı∂~Z◊aŸi˙¢[.‡Î6ó≠\íÓß∏°Ñ« ≥»Uå—Ç£x+»
vÎ[e”ƒÂ3e]∂Ü#ùä≠C´gJû$CC¸ä$
ôë0≈MÀq•=*∑Ã èB¶õ«*≈‹`ypvÛ≈MÑˆªº–úÒ9?DÕfÍWi≠4Yå.1“ÔYˇ?ﬂ,Ô|HË˙∞;ÂÅLΩ]ã≈0è∆1uWX˝YGUÍ}vÄ7É¸às \~∞M.Á�Ï¨⁄ÑZN©XLh ôq◊˝ì˘gª˙§l«Ç0«“ÛàÈn9$ëπà	}5›Y´Õ^vEË‹èÅΩäˆûká√®§üŒ)åÌ<¡vü£íbmR@ΩNË˜.GºŸ£∞Ÿ∫æƒ9”Qõ°x∑ç”@£Ö)‡]@4ò+3 +I022dA…¨E#ú
R]»kâäÊ	lúîæ›Ç9•ûåx#ç◊s B†ØﬁíùW&√)œﬁ˘„…]∆≥Ë•
}£T®°tæ°uìé¥Ã›Ø¬eo*øÓ÷.£˛.[ÕöªKÂ]Ãè$≤ÁÊ_ªÒ¨`ìÊ˜√a¢˝+˛¿Õ#2Ωm÷¨L,ÿLî•Í_ﬁ&û7v.˚∆ÄQ+Âß*Ã7ÀÑI”Ü≤õ}#H,Õkâ\gí;˜,z“Ëúeù/ù∂È≈ÙEÔØè%P#∆eÍÓ˘gßí‡†ﬂ®ÑíeœŒûs˜∞ÔP¨é!™=&ºNR(ÂÀ®Ê±G F\81kS¿p1éD‰¯û∫±ÉMûJ∞¬¯Ç-Ó;Œ2Â|æ‘üJf{…W„¬í?≤A√BZ⁄#9ÀYFú_ºˇF∫^∂>µÊôd"¸Y†Ú°ßf3˙åM`q“©—ÌŸ©πNkïﬂô1À'à∑™IG∂ØFÀ:&|eG¯˙‡IöKﬂ®Vû¢|jöq∑√ºµá=R:®[√"X€ÏÅ6≠»#ZZœ¿ÖÀŸyw‰AÆ¿£yëúétx“{ÏTbÇv¶fÚ˝ı]&E&†›Tâá9_µ?rÆ5"äC1Ú›W÷Ç1c#ãíBg+)ÏÓÑO¯˛Rk¸˜C~kU<∏K&2Ó™ëˇ÷äÊáe≠"#Òxu$p|˚W¨ •ÛmBpBnF(ol⁄:Í�l‰VN)@m˘Y–©4∫|sØ≥œ:]X\SH$ÊÔ≠Õ…?JûÈ7'èï˝ß)Ù°_0?\[Õ“y›åÃ§#}lI[d˛òv4GÇßÑIC|Ö3°f∫ã€!f„qô˝2·)≥f{Ï˝ó≤öü^v8]∂Î¢‡õWöj^â-∂rOpú )É≥5•!õÅ¸Fb<WñkK ÓO\©ÎRTﬂîa◊ár/®}Qj”ÜSÂ‡
Hœ?£Œn†˝™ënÊUc~n¬+HÁ�ﬂ“c	û.2∆`^Å˜öÍiOiΩ·Ã⁄n?à∑õ›	ßùù-Î4‘=•7mÄ`P3¸eÓ‡ËQPhrgPπh3µ∏€<Ó5@ëÂ">Nfﬂ¸Qµï¥÷c⁄IÖ‹.¥Q¸Ω Z @∑ÆïJûe»›S+ËL|H€ßØâ�J˛ß˝≠˝¢z
—,X*pƒFpNà=ﬂÿ°s!öûü§EÃà∫SîÏUû√i¡ÏÊßÙ·≤N˙yïl˙‹àˆ£Üàvõπr–“¬‰tÀnIt≠∆Ò†8b‹*s	“∞&}π∂úWhÿé˛“J”ÌπÌÒ¡ì6;VnÈÏﬂUÄ~§�!`"‘:¢9ÏÆ;;G7ﬂC∞ﬁÛıhœ°≈ïÛb®$	PÖÓÖUÅRÉ/oî†í1˝°Ì⁄”¢L
’—XX“u„™¶˚&c¬≈7=ü´˜<ºég[∫}äÜR2ø¿]wãáÄÈr>e˛}¯™˝»2e�Oîz$”¡åÕ‹—ekã†¢å7Úúh(¥‹5iÏR au˘\
å¨ö’ƒlWﬂgf
˝˜˚ùaj¿u+˘‡¡â7ri"Œ}¨mçåå[∫≥Î∑Fˇ∑KqTπH§WŸ”?“ÜåR
ü¨/Hoﬁà`^≠á|à7‘Óˆ ¥ÜQ@.2t„è
≤Z˝>ÿ˙†ïº)˝Ωn4…}HN⁄wX¢G‡{úEŒü…2øl—}Öjk’$ù•*æ≠Ù? Ë$Ès¶1⁄±aûI5fÜ†ì]¬†‚5Ø$q‹ŒÁ˚ﬂ˘Ü^Ó…ü∑Ô◊∑‘≠õBÒ¿πÉJ#Q“ﬁ™û¯ò‚t£„+PQ÷óT°Bö≠ˆédf'}�Ù˚t_ãk¥ôLË†rxWÓÚ=© !?ªŸ˘ÑÏSH}$2Æ≥:ﬁ);M‚ºPÙDª˘É]$€•DB†U÷∆ÒvUt_e-]ıSŒN'ÅËÅYêŸÏŸ±aÔ)≈ûÄÀß@ˆüµÀÑ"¬Ò�ÅË¿£@ﬁ.‡˛ôœ|Z√#Ú9aÓΩÌø}JlÆ?≤]ıêªƒ]ñs◊ŸÁß≤ˆs¡ò7–ã∆	êõVÇﬁw—Ø˜] aÊöjøLlbﬁ≠¿,
hB’»— <˝”'uP∫öß£ı)Ωﬁ±(≥üÄ–)]πﬂ-TüD¡>=üD%ˆ®˘’≈t\är˘™ã|]ˆYw±g≠¢3 +çJ_ÅWæ–¨°ö∞Ú∫Q∞T9Â!ˆRWRñìÑ˙dMMzW˛K⁄Úóúë6ïß‡f˛ìb ÅØYhrÓ	ƒq∞Èp|[ÄíOºßﬁÛgÙ21o
>V 1‹÷⁄ÄÕu∆êCë√
@˘n†¸ÿHò…°)ﬁêï;Z]¥"µnÍ	›Ñ®_Cp5R-™ÜP‡∏Ã:‰|/èMªÕ&ıÀ†+Ω√Sö8πëåÒﬁÀ¯SßÒÌÓnŒìkO&FÜv¶z«‰î4òà°—ÂÌò|2Âæ0◊5“˝†Ú^‘∑wôŸË©~ZÅ1?jAV?í	P·	ep´2©⁄EtkWi˘(<‰’s*b†«Ó»ÒÈíw^èNYD	?BN*cëPÄq¥◊^1ñ¨˚jŸãZ5[íÙ¶”.	USE€Ë\?†Pá˚ØS5}Æf£€rΩw4Ë#±åVöñÆ`c◊)$∏ø`H√Û§ª7EW«˝yrøóê8ÿê›H6‚+å^bË¨L1Eå%’x}FªÏ”ªÿz&)¥.IF—ï£mBı4˜á˘Q›b◊™~ÁŒ"û	pπ«X≈—o|ú≥ÃÏY0Q¸˜¢˛ãW#˚Ÿ—õ,Ûos–Ü≠‡oöÕàÏ¿⁄§…A€Sﬂ¨Üê[zI¡¶ü|Âﬁ¸¨gÙN’CbÎPãWbn%Nzqüe≠∞¯¢ê˜ßaC“¢OŒÒL~Ãÿã~æ˙{é∆Zˆm˜ó˝Sﬁ©·‹\qıßŒ7d�úgÉ^òˆÙåèÃÉm:·eÏ$8ì®ù∫¨Í|"yqÙZ˜HÖÊ‰–˝ØojodÇÏQí≤´RÓ_.ù·ˆ‚úöoˇ√√¶Í’ê;î–TıÚ`ËH≤pY„‡¢õìV¸6πÚ¶›ŸV„yi7å◊È˘ûˇ˝
ËX˘�)çU
¡∞–ïlÏ«îO§üN æëR®ˇÉKÀıŒCïëMWWÓF‘´€ )	Å`}Nµpv WR0{e‡.„ÚÔjFâºfﬁ¬]Â}WV‚‹Ø|jû˝£Ei‘iˆ•+˙úÑNNTjBìx≥Øõñ˛7tPéﬁ-7V%Ö˛àìÖåKT0Môg)¶%£˙PwVi˜ø#•MúÂÁ®~Äk«)ñDâˇ‚c¥µkÈiÒ&$BÒE™u(¯Çë§Î<ù´ÿfç‰ÜF÷5◊}∞äÅ#2ı€»’6â;Î>≤‚Ïá_£ÈÏ�#}$0c-®ê˛sGàM˘k∆"EXFèøùöpKãâï<slDñr®¬HÙ "Ò“fí7™”(ãe¯+ÜÓkŸÛøtãø˛*À‚)y
X¸V‡öôã.n
…¸˙É™a›ÉÄ¥≤—∑,m QK‹kÈé@_ó˚OÈBØó4s·
7÷´uW™c3Å«+2¯≠áùˇΩ§¬ôyÜi5"≤}¯xLg/:CJ…C∑jjC7ŸAÍµ¡©é‘íáÛ!lV>u�Ωúv¥x71XÁ€¨%ŸΩ˜é˝⁄lÏ0º˘âÄSHïp=ÈY%B†ßØ≠Ù¡4»; Ô˚Ò0á˜h'˛µ:1»Uı1IûûUì§‹p¸§Œ�˙“Î˚'kå˛õ"«√åf›ÒS}¢8cY{¡,b—`S˝YáÅl¬JªÔ{=}É¶Dõıø©·ƒ
6B±‚ú§…„Ñ¢õc§íÊµÅ\MΩ4òt uËœ`]!¡{v“î¶rÏ&@qz>©»#Î√å8(w\∏óZ†á≥å.Ñ1≤õ^)ñ7êL‹Ö'BÈ…—®D†—ıº˝Â=„Ê±‚9%ùÒ…ndˇÌµgvı√æ‘qîF˝+‡Òúa�
h¥s-‡¥e\Iºº;5Ê‘9≤ã¯ œ ¿dE⁄^≤ÔÚÂ˛⁄_W¸Lü´Æá]„ç-a&≤#“ˇ2É∆¨t”3˘¿†vU’∞…£wˆ1Õê€AŒS„Ç¬=æ.{É⁄∆ùd∏D¶Ω!Iq}ápâû¨§qnêÁÁÇin≠≥˛Ñ2‰›^ùì `]≤‚±˜k∑%ø–öY@ë\ÁNıπÜ®ﬁóK¯Â)√≤ø ˙Æ†¿U/�Ns•LÍn¸≤,‘ïä‘˛ÈïÁ‹_Àk8ìö≥AavßB!ıHOCK·30Â”øn‚Ü4“Îè“B‚¸P°ù-s@N∫Ù©iˇ¬yı©w¬vG°.®‘÷æ|R1–8™xhò))Í<—ÙÔåÊaÁÒÊæù√ì¶‹e3©‚*ÎbêHNúV 6§Ï#
k∞s}Zç…≤≠ê®n˘›µ¬T¢ÚçQp«•b†øgíﬁ™>"Ô≤+ΩZÍ£Û áüÇó
>ı8ΩíØU*Î#Knπ>:≠;@√¡…≥8@V”D«bE´M·Âü,◊ˇáÍP!LÍÈ]∞æ(«˘‰Ú˚…∆ùÏã[M-õµ)ëÍı6-0v¶�,÷>cΩ∂¥◊ >ÕÏåƒ
(æ∏ä∂ÑÈó2º†Épÿâf¡˚È‰z!7∑Cr¥°x¯¥¨·FÍM±ª‡{˜uP$pNŒuv√ÀÃ;!‘9¿kÏ$n)3ùËÏ(g©Û”ÖﬂpÚÎI%´‹›ƒ]jRX,Alià—aP„‡zÏ®ãdj,ˇF–f\G»∂Óª“;&{Û™CÅMsíJ5?¿Nïwè5jÉÏË¯◊¡Ùñ{.g\›‹ÛaŒÉ2Î≈7âÓÊˆ»¢Ùø¶˝•Ñ?—√ÿ¶y…ÍyÉq‘íäQöÑ«√∑À·Œ«*¢Ö…∞’¡»î†oñ¥3–“gçq˙ÖAËK≈OÆÜ-?π˛Cùd:Ë.ÖW„ø_T/øFlPîRôÒ!ƒâˆπu}AäµM~b^L+•æ~ªËÅÄ›πa‹ât`Wwˇ8ŸY /›ƒ©∫UZò@•ÄS∞xÚ/ËlŸπˇk«Kv„uô¨	ëÙ{«3g)	ø-—D?áå∏2Ùv4òb5Õ>∫p$Ø[ruoË…KYV∆˝≥À;yøÎÎ(º<´ÎwÒawŒ»EÓ›)ˆƒπ}LjÏ+!ˆAΩ˚Tä’!Î§ÒÀ‡ wÑ√¿È/_Œ%˝Œ ®°uvCÔä¶m[ˇJÑä˚sÀziÉpl‹w∆ÅjãÚ‹d≠æ§Ù7Cñó≤%Ô4.ïü"PàèAÛ'hWO–µÇ´5(·ueˆ˛‰òÈóñ¢ö1J§ƒj¿!Ë‹Ì_VÇ≈O	ÿ„B
pÙsa\`•<ÕR/�Î˚IR#OìtyîŸ∑ºsGÆïíj∏Ö|Åª0_T	¨VÌOì:urWQŒ‚Ï1∫]IŸÌbZl÷ó≈w~$M›G ≈ÕåÄÔ=„ƒâ‰£ÙfMçÙ~÷ıMû;ƒ ∂S—Ãeú#Î¯Ã8D_∏æìÿÀ`á,¿A∏4ÉnÜ¬U≥°h	<ÉñÆT\ìî¿ú[‹ <U·{r$3˛_Ï»¡ÂAÆ#¥Th∑MÏ÷•ØFì…•›=w%˜òr K^v˛[
VÂö"fô™É∑0¯˝E≠π·BG]ñ\öÑ´Ú*¬'∑π~O˙2–`77í•ZøPçÂ¶äP⁄’€@¨ÉY$W˘2ÂbÅÔ0¬¶	åç˙W¬y9Ë®†ı}3�Ab◊^]m
-¬Où´'¶4ﬂ|ø"¨ì=ª™g˝ü/�Ã
¶Æ	M‹'øz∑JØÄÆ~T}ˆúT,5¿9äg≥∂ÏúL—kqF‰¿HΩ˜ô©Hfüâ'
Tã%\˝Ùôü‡≈ñX9Û�LuÿLóK£.‚¯8�±¢îµË©=Éh!ùz÷6Ü∏cÈ¡à—ûI`x≤—ÈK*•——Aobhº¸@™K-˙^◊Ò+˝põv◊ıÂt√0¨^C{m3Tû˜3§ÌõïËIhúÃ@ÀñÕÄfyŸFh¸ˇæ¿o◊ÅUãRπVÁg©E&ëg≤Ê˘(:5‹◊Ç £¨hÍîÎwHJ!k: nxdMw5Æß´IpèˆöQΩ-n]óÀµáπ“ˇoA˝.&˙à®¨¡DOΩl%eÖîW^ã•¯+p
ËÆ<c"`nêGA˚≠Èˆ*∂»û¯i∞ÕY¸öùWêg7V';cQ∆\P¡˘Z“Wkl ˙a+JüWdX{êe÷ ¨}Èü){—Ω'∞&M0CCM¶√§¥HﬁeDg7êyL¥êL∆tC˚¬ùÍvùzÚ3|ˆ˚©0wHqmø¿Ûõœ≤¨≠;Cº˘Ç˙?˘ùx≈ÂÓ≥»∆ª1ß˜~›yzÒykJ∞kß®°å&ìy7„Œˆ#õS1{cz›9(U‰ÜPîÂù!R^{~ó-ØŒ�H≈Ìﬁ$°!UFT‚p◊ˇ(aö=⁄_58~YKº_(}1Ó§ˇ/i‰Hr?9I”®>WÔGíT~ñË^<˙E’"ÂáÇµ	èd
¿=Æ‡¨èô∞∆˛Iﬁñ‘“ÅÃ˘E§∆CY¸éË€±X<}ı◊èªwu˜€%g
ΩªJ&b≈›Ö¬ø∏á*R¯√‡4µÒ§¨9";Ü»ú›>,÷7Ú›Ú‹>4T/vc¸�Ãè
![-;M∂a÷Ôé‰ÕÄ3ÏÁb∆‚gfGiËÎ*(=◊Âó:Ωøîv±ñÛ+eÆÿe∞≈zlˆ0«NƒzNKŒˆﬂ[]ººí‰É≈¡=gøc^≠eE "H(ÿÓìËÍ!40çØÜá∫wôˇ«≠PçwÃY1Ò+ÕÎ≈ad$Q∞∫æjã›∑KÈ¨÷È≤Ö´8nÑ�∏Ó©ÍÌkén){wjtb•Ì*?
Ã2|√vsB@’¿íFµ∫öß⁄#~?ƒ"ºòâµNvFÀVMÿı{g¶O≠ÍoàZ€À•Ÿé;Ôñn›c≥k9K®∆ÆlöØ®ù˙Íâ”´∞[C>ISTp$ã—sSêl6^ŒÜ]J	AvÂÒo–+ür‘ë¿d"Z1CÂ‘o¯Nà¸;zhÅÏ`˛@�§)ÏÓ˘òœM‰9Ï)M4¿ôﬂ3a ﬁˇ≥¨(fM†´-‡É‡a›õã˝A.x ¨Øv]´'rôÔ4\æ‚iÒ◊¶RY≈ΩÚ∫e=éÏí∞≈¨´lÚÌª’Ü·—‰8L-Wo3”£`!Ñ¢4∆¨œÕ˝iZ")ê%´V
∏q˝ÁaÌÓp…)Ç≈>∫7=ÖqÙA¬ Ç÷ı”ç®â–ﬂq?á,å©ÂíÄá≠–íÜ§¿4•Osõ¯∫NÆ∂À€whJ`z•Ö§Ã/ÆÌ
q=@<G!4ÅÑ))i^GGBá9	~)&v@’˝¸†UÏ@¥&§NS—©ÆPÙÑ∑Yﬁ=ª¸ﬁŒ£‘‡àÿ‰€7vˇPg›õ¸;¶·–≥	Í∞HØ G˘¸ƒk‡Z?6‚Ô·ïKhmèÌõx§líÌú·Ãq†läªÑÛ†Ñ
!KäèkëOM≥`	ôòˇ‘f·‘çqÍ3˘FúÎocö\}
%ƒ}©∏ms≤ùq©ÆuPhp®-VË üü«3Å~¥’^Œç-˛x≥§)ªÖ≤ÕEúö(]'IÙ iø2a˘Ìráh~4¸pÖezÉ≤Âû≈FS6ﬂˆ¿pè€&–-Åÿ—Ô…Gœ˙m‘âàÉ3°9x∏Üì•ZDm[è9A¡*ºY–\V”ów~≤€q{Œ7#œûÿNtéñQ]π„∫f"~KxR¸ÍzÅ‹@§˜åìgÜ˜,ı1 DõrMâü´=»Fé)èÚ`ä›|nâxaáÃ_;ÇmÛÖÔïˇHV¶â•„Ê…u|’ZËTJU|ìü°Kdˆ_v®"Ñé(;·Ã„µÛp(NÙ=)ñW˚XªøS?�önÍ([¬k∂aÏ9ê`Ç/QbÀ)ibÌ
+îÔµµÇEÃræ"ºü*B¡„¨(ºsµ1Ä[l∫b�
xÁÔï∏OÍs•´3◊åáˆnpS^q>9/éÀ”ã/ù8ú¡¨È≥Ñsÿ?8lD<†ÕCﬁ∞‡ücÌõSπX§¡„ÕËö)…ƒ©¡»‰Ÿp≠SÀ€%w®`ûÀ¡J*!Ωæe˚+"PãÜ«Ö«¢<yÎø!ˆö⁄o”ıN•Åâ¥‹@:!Ω^ÜpˆÅ˜îﬁ@wÉ‚é9Ó°9Q´J>ˆ°xÌ®˝‘˛%Lt_⁄	kÕd√ekw!'xÈà◊⁄®§¡{ˆ�´∂q‰´Ç)ÓÉÙ;∂«ãq‡ø–Îø)Î(˚Qö≠»¿ﬂÔ~^PVãœc¸kNO*o•t&u»}·<m
3P»ô≈in–P1@¿˝=G»eIíæ1ï:qÁ˘Ú|Ÿil≥ØT!8@±¨˛∫™4s“–El¬…!*ƒ‚vLÜ!uÔ8»	◊œÚp*q,›Ω*,{€�RÛ©∏*Wtbt!†Ω∂øãóWü|‡ÒâjàÖ«˜{|ı6õ”Ä\ˆS%√>“òX˛_µí-ì6∫âObe± ª+˛¶@»Ç¶Zô$X¸√ÈT‘†¯§FÒÁWø(ÜúØ ÷Î(g$4éòﬁxßN|‚q'˙ùèÖq§∏˚\˘c˙â/≈{±%`t“ÿõ´ªäÌ‹–7]ïc5m’ ò÷Ex]Mv€›±;î
óÃ“ﬁœËt‹∏LËÙèMüT%¥?·ú¶Ô Ìù·5ìLTG	8ÒhO$7ﬁ2%$ÁŸ2Ë†ëéªÕ¿{ÿ€∏òAf§FöÇ&ë?‰ÇO≤≠[ÌÄ€Ù⁄˜≈ú3†˛‰ºıÆƒÊyw`ƒ‚ﬁì%éΩ⁄A?˙nh‡P˚«ıq|Èû¡Ñ”&‘	˚/¥⁄ÍëÅ-jLE†Î¢‡¬síMJƒÓwW≠p¶HÏ®Ël≈„Û1{,Úª2oG¨í/oà)‘\ ¨o6#"πÛuO-S¶õÖM“!n ºñ‘⁄∑XXYq
∫˝z«æ‰à‚./O˘ôœDì‘£}?≈d‰rU‹;
iÕq¬’2vüë d‹ê)QOüf≠>í†6HÒ∑)AŸt˘`MI£”á!û&ˆ%!π¢_Àâw+!õ>êıJÁzçp´tz\Ä†|{g`ç]38ÌP6$FwÔ‡ÈJ‰Œ1øu∫—’JZVÜûAA)†ät^ñ´N/Q„ñC^äe˜w¡7"µ+ı HπÃÀ^D≠TØ˚†ˆU¨À;«ú…§Ã√È>T® «‘8E«…àJQ∑¯5ZOÅ2Á3‡çÃÙe(æ>‚¿^≈Ö“¶éJ\ΩÚ
Dêå∞OÅ‹	4zŸ_∏kD(g˘S<ÙÙLqnüŸo|d‰bæ
ú!C<ÙÕG8gŸ_◊Z≈(„†€#ê´’4œüIÙg~*€Î>éÌHÛ›°-∞—„[¸Ôßá…WK6Êj~~2^DçáÄ‹(Ï√Èå?@âÎx)˛4kèÄ$©w—Á_û\◊@¶I}BñãÑAå7ÃoNƒ~àím:^>oÿí¶yÿ0f„≈NNßo¢Júù≈Â¯õuj4ÂÖKÑÆº  t‡W-làû<ü+!´DSq£Üb:+‰	é∞z=≠XÈ√RÉüXOˆÒì√l5®âX7¨;)ÉvÍ‹¬~ÎÀ°â´˜≠–x¬ïµ‹6Å$Ó~@…∞a!|á4‚üuÜZ”ø∆¡oIŒj9=Ñ‰∞Iç∞*•ﬂ=?≠º„£apX›∆~ùÅÄ∏ôG˘‘ò‘˝:Ûá�Ö§™'cN‰=Pî€!⁄´DgŒ*§ÔÉZ(I%Ï˝™¥È Oâ%;F!x<A&_£Ù‰∆/ìsEt¶∆=�∆¬´È(ÕÄÖ˝eKB$ÁRÕµÆ9ÀP-{ÙJàˇCéá	|Û¸~à2îG]∞—»wÌqH‡⁄™›4•∆BÅíèﬁUû†:x˙◊€ÎXÜòs0¶ˇà3øâéê[!«ä≠
x?ô(—ﬂQVà√ÊD/Ó£¸Î¸πo>
º2S†§XdÎ%Ág¿«·∆MÑ,wi}∂õ-ˆê�d~°ØlÙúØ∏±jï™s±ìÙ‡D(æ@˚S⁄ÆÕÕJÕYÔp8…ﬂıïıÓbÔ¶◊,ü
@G˘§˚€”ÿÖIüÜï+$Ã5WÜìw61ÑÑhÂÛáøè√êÅ/∂ªI·˚fõ™Ã	¶ˇ©¿Ω™	¯Iÿ”aa*W∑ÀP–"àâA—·•ïíÒ<\Ò˜*%&(vQ˜¨æ\“ÙµhÚXÜôgå"Ë”=�™z:±~€d¬&cÄıºl—Á◊C¸⁄ÛÀ(,ª3=ÛöXˇ
ú�{O<9}üª´–M#”]}&Û*tù<î˜ û8|oæÔkg∆∂<Ÿ•[Æ'B6ƒ]<í+¥7ìOP≠'"À‚l
m¶‘ƒ§êeA9â9⁄Å–[<¸ÜI=πléó”&R•eQ9ádòSSs„¯B⁄DÑÏÏ’i–∑⁄.'V—¨*«Aòçÿ#/±K`6'‹çYôèxÔ¯õCˇ6Âr
PqjÛ;<£çiÿ-Â7ëãiﬂ[9„‚z)-‡wv∫¢*
["ÎxFt
Í($Ï¶Xπ°34E-©¿Ó+ª∫àÇbÜ
;s{Ôs&ÉsërÒ~9A∫p©Ô¢sÇ≈x—è6ˆ{rÎT›p]e∫åéö`/v¨„ZÊKÆr¨.‚Z≥2œ$±ﬂ¬î8Ú(¶
›DÔ≥Ü�3V%;$dÖÅí∞Ãe'4¶êH[1N•på»*˛+∂˙àhó™a:Ω†ÆÑWñ’¶ÁÌ†U¬á÷¸∆º T∂
ßÓ™ŒK¨swlY
ìi±5´=Ì‰?ÚÖ…˝“ãõ*äû∂¨m∆ÜíK'bı≥ ò2±¬í®ár†?+˝4gC8nÍc9 ÇùÚUÓ‚µçÓÁZÛä@¿?$√ΩjFœ*5¯©[ôúUmqﬂõ†Wœﬁ2ìZ{c^∫∫ıæª≥§Ü'*Ó bÃwO™⁄⁄#˛™4ÛÜJæW€Ñ¡Û∑±•éÿáftgpz©≤êä”�2U*“ï∞
´_⁄`Tª|Ñ@ª8 q©Ü«‚VD˛f:`è≥%ov™&‡˝ŒZ¬3t∏�Ü?&Às¢^Ÿ˙†u;GÂô⁄ß‚d≥MNÚ/ó÷}BCæ·ı©^FjÁ6nÛ¬¢ÏT2,úÄ1¬ß~jV√°¸Ø|â˜ﬁéC∆∫
QΩÎ'%«·“M0(çµEÓñµ¨ä˚πÓjíˆ
∏§U˚Nu≈∑YN‚.VÛ#yü_áso “Ã⁄<öæØr<0i…∫~.��±å(ØÑbe›€µãbı‡V%!S5@[UÖŸ-0’W	°®¸±_UÉOVâ4*5Ã”˘ÕÔ¨/ÊŸlﬁû!èe≠k˚;Ï·±ásŒ'’ø,PñX’öÓ˙õÎÁ)	˜&”·1ÃË‡6Ó·.å›„bM˜éq]ÉπZÑ+Â¯‡ø®)€]Ã'Ëì˘�@È{¸H‘’'•
x†ŒùS/i‘Ÿ8_ˇå‰WitÅêzÿj}ÀGeªi€ªöPè‚øÔÙ≥ñ+NÃÚ&èº!Ly2ﬁ ⁄+�ÏÈ?—˙po&”êπ,≈´Ó¿=ÓIÒøÅ_y;™óÍt[Fàì∏§Œ†Gs˜œåâ;f‘Ç‰ü
ÿsnp¥ÜBÏ1*]6K´Î-!Å?VıË"Ñ&T(Ôˇ¬IªÂ4X9÷Èx$€F9k≥¥,,µ¸îgÃxlÓlnª‘$ëwq|—ë˙
h¥∑ë~7î|~ï√»˙9NFdlª�vnWlß0,T2{æHeG˝óY4ù%µ<eè� 9—íy€∫‘\pOYsòÕmÓ%Ìp^¡^ö*πQ�¿†Õøìö^"q%Ãö‡wú©ÓÌÚ∏—˜u≠~ÃàHy˙˛∫®¯`¥ı·´Ï»¯.kïî«ä*
ì◊‚WPiXy<Oèe¬[ﬂLÑÁˆ)≠S]»úÌ 0?P“$Iåaå}ñ2[,˝B√
ñÅ$≠ı≠Ùñ]ﬂnXDæ^¸ÎE
H1u¥>î6D„[≥˝7üà4…ï–tå◊W±Ü~∂”Ng&»)dÛ˙ÌââæÆÎ{(ÙöíQπºÿ?ˇOD<%¨πkè˝�dôŒãA3ìbîG¥']∂¢ÔSo?wPﬂ¢Ùè± öMûªÿ¥mÿ√Ö)mƒT¬¢G5~Óù#◊T'©Á¢/X)ÙÅ±Kºò0›…—2¥—¬yt:P=7ÇEabó”≥í◊∑«Xõœ∆…ó´"ÑÄ˜û8°cÊZE‡q…»Ïsûo¶{0w‚êF.ÍaÂêX!dñÚƒ“nBœÖU.≤7w?âBŒê˛^¬˘Ê`»BW•vè%Îë∏"ﬁÚ!Ã–◊ªùq{�ªg˝Ñ9ôåÔB6âﬂo-(8æëvT>˙âøw›¡Ë–°&±ıhdb—01√$âªÇép§∆-$9xøS òUM~#˘Ìª?K‡poåMJ
Ó3®wˆ_
*îg§oŸ£Çˇ⁄ÏasHœáˇóáëñˆ;És¶NàûC7ö·„Qà»Õ2é39⁄IYD„}æêWP€ÁD∏§N\C_ôÂzHK«hud_ﬂÇïWi-‹ÂosóD^•é}±ö,®pÑ≥êPáΩøw!u4«¿¨¬ê©∏	Ó3'⁄@Ö)Ñìõ]°!Ü∑H
y∂5√g«upûZ~»Í•A‘güréÛ—
DQjö∞WiÜJ)•e÷O	[ıëHDˆƒéÛ∂ã#ú∂t‡SÔıøë˚]+∑˝PØK`≠Úú–ø≥áÛ‚ÃŒ�ØîÏƒºõ∞•´ª€ø;˙Ã6Ö¥{¸È}û|Æpñz±o˜à‹2∏ÏÜ	am¢˚ Á‘∆váÊ4pAed≠æ*"R°ù‡«òÀ•XóQqjÉ7V≥Âôæú∂m•˘¡aëÀ2c*	_çe~o8¡∫yñ®Ï˜vúv1·ìπ)¶®p–ˇ':∆cè'ÙîÒ	J(=KÅÿø¢uNo•’J»nø±ˇÁ
Íñ+œòJ$ã¡CIÈ4–Ü�óç
7XiÔË~‡K<!…®Aî\√
4Ú—∆µ�òˇÇ·®Ì<¸ΩúæCD“ûî`påÆΩyﬁ∫ó)‘˛ò"{6DÚ($C9À ûÜ©ç<�¯åÃ∫9Z*&Â†ºDxô—[—◊ä≤\Ù©€∫ãâ˘§ò»qçq™ò{	
p‚ö≥êK¬‰6ã†_∆UzÄÖ`˜’_´&◊,`™dWgl©oÈ√Q¶˙˘Êp‡Ç√ZÜ≠±ûPÚlUÆ∞{∂¿Ç´∑¬l◊u$áWqS“ã©Ûô
E∞¶ZıÌŸπ¢1 ∞Ír}sxæD’≥¯Ã
~ :©™»®∏#9À7ó$n4‹‘!Ñ-9}Kãñ`V‡º
ƒ™ë7™^4a"8˙˘4Ãá%∑buÈÌ<ÿ1<ÄÛM"⁄Xë|uYçNœ›˘(ëÍäóñ,\~V®nÓÌsâK®O€‰’æƒ
Í˜∑~J¸2ìjΩøF
wê
ÑëGŸGüaµœ-êÈƒÒ`∞3Ω]‡,ÓuœÖdÕ
ÉX=Í”£$€≠:±ØVhyîÑM-√ñâúÃ0‘bî’|ö–a4∫hBº$üÅXH¸‰«”|t-}ÜıÆ&Ôå�ëﬁ5·dîÌÇ\Ö€Õóπ¶®H•/«π[ì¸2–WâÌ¸©eÁcZ965˛áu	IÏo_:ÛMâk⁄Ñåë;±Ä˛ﬁˆΩ+å9*˜÷Z%xnE∞˙ùe #÷Ïv⁄Åv£
Õ\ÛÓ	8F'ÖÅEáUµ©i˝¥ÈkÈ[îæÑeÌW#Uº•n<=‚Ó	ßeêˆÁi@êJ¯ô˙œ~oÛ0u3‘IHf:≠‡1Av<(6J:Q5JÜñ◊∏á›∂GcS=˝Ö‡Ò!Ø]˛>1_∫›∏Äƒ^r`‹√gæéÌTR:2“à^iØÉÈÃgQ9§s†¯_èˆΩ∆4ø'u∫SœÁQ˝ä?£ÇºœÑ{µŸ{S,π€TGe'L4=ú+˛Ÿø0∏ñ~-õ™3ì4æ≠¿Ø≈Ìg`U”¥
ˇGE%⁄¥è,MI¨sÕxX†ﬁûV˚&NËÅTó"P≈ÀpòòÈœx‰∞K±X†�ß≤†nÏÎ;{√ï'É‰«>E
Qó≠£í©6GfZã0Q’1°≈:Xéˆ»A≥>2ZyePÿ“/⁄Û©`˚~^àÓ¯~πc¥ê4‘Æ	î5v}Qâù<Ë¨ñ
mü⁄˘´í•å˝a:™K…ê9FE
§p^9vkak—%Õô0ÅN¥Z∂k/)�≈ZTcﬂ}U∏e'∂èÁ“KÂ‡—+J˛sˇ
Ü∏D,ü†Ï‚ê&9ÀoìÏ!Pï ‘9Bë¯g^©4≥î≤1;ˆ�%ß¢a’%)©<Ÿû5è$ƒöß;Gùé#≠}R∑r$≠JtBG((Öù∑†Ág8∏Ï“≥!vîºÍº/*∞S¬¨~·›ëNpT'äªıÀ¸KÆ√EÍ¯Øú¢ç˙^I…≤@U:#ÙØÖ±¥Ó≤ôî≈≥óXU‹V¡E9>•7HæÊ	›=Ê«˚L∆úœ•%ÁJö∆¶>=S0ë°Q¢º≤uõ\∑K!iÄWDÒé^ø@·`¶î4b€kajK}z%!,Z7ª˝
5ªnyø≤˜HŸC0?ÆÔøXı’xº`ÒcÎ a˝ˆE]õÙÍÌ||#û†≥p$?G!í'™ÊiÜK8¯s–§∏±Rêÿoø˘Iﬁ`˘˘eRøBá˜Â´›Å.0Æ z«R‘·âg–€hê—X-≠Is‹$zƒªÌCöÃ5$u√'âPÆœgî]ø]ßﬁ‚ùUqµÇΩ3ßá¸ñÓ~ë}ø±[
1©´4¯˜‰π¶∏uΩ˙Ô7”√´.¶·ônS\;ıtl·+=J @^˝qºº‹!zjÙ±¶>J“ªfOÆMÂ≠
◊·t£≥ÇtÛ÷S@ﬂ¿(˘Ã{ó•fÂeñˆIü4Ê£G†àªkl€'0oÿDÛ±|tOˆ&!)lbün?‰'ˆ6DÚeªfeøÌáâu`ÀΩ®ø„ó£ƒŒqè$î2Oú:y˝ò>-,ìpÒ<5–Ê¡|ä`¯1¢6¨Ù˜v3¸ûÃv‰’?Â`§≥ßõ’pKe>u§8˙˚ü6;º¨Z°ªó�âÀä¿H^»+)-ÜdU˜ñ4TIBñq6.+W8◊ñ≠ºPõæï≥WÑM≠!,∑éYDπiê’W{®$C§-∫óÓæMFŒKöL†∆=NΩπˇπ%u9!c)Ç,Ê2Ì®=Ñ6zı√U∑˜ñïíÆëÑÑıçÖÙõ$ˆÆπÃ„¢ˇíÔjß◊xÂÛç^˜Ÿl˙P&ﬂùòJ:„bÀ„qÚ£{
◊P4–˙#]F2œ2ˇˆ®…†◊f<[b>kp®…ﬁH8˚}⁄ca|n˚Ò‹“Cv-ï§e#Ì–öOwÚôæÚà≠“ú�S$ëÅ–Êb˘œs2≥j∞5â«Oàp.(Ö8ñ√fZÚt6óss*ÿT\Ö»œà0±ﬁπîE?≤GÙ–J«»™?°8>‚ÜSô ¿≤e)IÌ.æZòK“ä»§i˜bõøcvÉ/Uœ›bŸîué~Öø ¢@ºõâåï|÷ˇ6ñ∑*õ√†Düo§m∫=V˚'Iò≤Ò¬˚ƒÂXê«-G˙0pŸ~†~¨¸RH–¢É®‚MuÄ,Gtm˘ê"Z:≠jπ•îØÛ*¬ÒŒu9ô˜+]≤∑�£xÎ>;JÙXHgo3ä5É‘:{(9ÉGºC{˙Â
º(»sL§ƒ&s.¸÷ˆh∫º=é)Î§%Q≠…Kœƒ»˚ ~¡^Êúá†∫i‰3/;±éOˆ:üœKâ=q#£
q˘ö∫`≠p´·’p—e‹e(x
˝¬] &%b¿˜oB˛Wå#—¿Cò-Á›aº<◊ﬂiÍlÑÁFøGˇä°S…ÆbÁA±@Ëñƒ˚®À1œdüØ´ìÖGq,ÿ:è/:∂X]•Mƒïá≤˘6Oc”j˛46â3<»˛i¥õ9/‘„Œõø(Ñ=∫<ø$Z‡K√ÏT€≠I©ÿe{ËÛπ%léö_∆Ã˙~œr.m·ï=2ch⁄ÏQz»�Â√ƒ
ú±É«crß¨øêÕ¿q%n7#Ãö3ô˝2ƒ¶WÆ
çÂÿP«·îº˜√◊¶®—R˝Î}!ù÷Eãÿtµ›ÅC/yºr¨…lßE+πkƒÃk~à@&Ã‰"÷ÖÈÜ9£XRÓâÒ aMTÙ
ÔΩ·≠5¸«CMï–ß∂b…î◊ô)|�IWÙCÅ%Œ<’.‹+Eî◊ Ê‘∫€â¥xèC≠5!‘≥1L/†∞Ï®ß»;WÈìÀÈäû.Ì‡Ì…√]„Á‚≈bﬁ¨*ÖoH<0˚ˇ¢qê§V˘ÒM#“à2÷XeﬂØıòΩ∆[xÙ|ÄÔT„J˜;Äh!#iıZTr‹úâjLì∆‚ˇÀ£´»û,F{ò∂∂≠X!}‘˜éY»[¿ﬁÜ¥¸,FJ
+Î©¯ãôX8Åîç?√ª ‘óYF[_¥�º*•ü‹(ﬁvJnï…|Æºp∂±^*WÑa VÚ°Sç�™§uT:O©j[•Xs)^VÇQ“£-ò}{!üÅg∆æG^ÎX7T«ˆ?}*%Y™;±2úŸFÃ'9⁄I∫]ﬁ\á∫‚“Ò7ñe◊k°qÄ°ÒﬂbÊ—”n;ÓW˝ó6póp›¿Ô1°„©ÚèïΩ√ùƒÅ¸µ˘ÑÁ≥&*)∞«5)÷óÅ8:_F∆zZÔïªQ+Ed«˛Fµ-˜¡âXŒ:\¡¸*Û~º\ÖÕ”iáÊ+∏Ê^‰%ˆß0h£¿¡ó˘Tˇé1"ÆÃ¶W‡ıÉX\Bo
f•HΩŒ≤˚cP	Ëó÷¡/≈“®ö_$∑BXp—
ñ…ˇü∫rE≈≠Ñ®Rb'©�™kè‹qKÿÜ≈$„˙lü;ŸâÍ	b±Òä`8D6Åzà0í¡lÉO∑€–UM|	Ê¿H’ØòÁç~¶åÊY¸ÙöÂÓj÷O ±=õıÊkäª.ò°QÌ¯«ì≤§çR«ÇU‘BåO˜>¶‡¶∞BÑs¿ƒ{
ÁË≠!u‚L˜˘∞¶üu–^M5ô|’C≠iˇﬁ^]/≤Úk-;ÓH`QP–iuı§è®îƒ&çŒ	ÈA�$«é,DYƒ—L[©πî◊
ËnÍ":ÇSy™Ü«Z…êíP‡¿@\ÂüœÒöY/=H03rhﬂµ_6•Åö∆¬E√°ÊJù´˜¨ÿ´'ﬁ–¯L;ãKã;¨^<±÷!£¸¡Ë3XJp…’ÍØ?⁄d)éZ·°ãŸ¢áá”ò∏Ù6Zù çP`f˜núG0¬ "∆¢A∞±¿≠˘pÍ>¢z˜G{´\∏ã™¯£®π—√Ås3˚Ad¥±Cñ Y3ú®é⁄P˘ïNjk{¥V )˙›8ƒú∑ÌÊï®;GõÈ◊$mE„-uq/d◊3" INÂñCŒèÄÊüîìﬂ�çœ§‰Ö™%-´9ÇD]ÿ¡≥ÿˇ¶>i©˚:ùm$m>“…ô≥Å∑Q∏ô—AI5@]&≤$í>fkÎôj>?©˛≠µÄBç4ŸÄ©=ˆ‰xmí`Á∂»Ω_iòﬁÖ≈Ò“_ﬁL/Õ<Zøò?…Í√’èÆÌ:è◊æ˚Ò‰ﬂ©óáø”R;ó�)ôÇ	ùs£FI¸òŒ∂SÆ”ÃßS3˛N‡6
Q&™%ﬁ∂√◊TP—≠b^Ÿ3_g!êﬁ8ÿN!_Ëìg´≤≥=†ç5,-C˙"{]ñﬁÍaq¨◊Í‘:#qÕÉ¡q¡Ò Ê@â˝:°â±◊ú€‡!6ﬂ∏H“B∞gÊFP
∫0CPÕÕ–t√bÂì˘lnãÅÿJÖ>Dô˛s2}lºwÍvÒX[Ω~ ]pvzEÆàjD"‚'‰–=_n·Ø-ØÍŒºæÀÚö≤∂Ü>ﬂ¿â»Îä!O§6ô�D@4y?eÓáCÑö•Å˚õC®’≈u≈èÃEy˛Æµ$‚¥uÄwpæuÊJèõ∫Ä>j“´1-á&COÃoÂF∞·*~ÚG˘∆‰	.+Í∑…
yµ∞˚2?ä?éev§∞§Ï[M<Â∏Ë+jøä{ˇ{Ÿ[W\∂ä
;´ˆõ@1Œ≤QâJìÿ1‹ñ»V§K¬ƒ=[ÏäbNÄ¿3	ë˚î8ÎZÖ5xgvkÜ]êp©
†◊©åÂ¨Ë «˝.≠EÑ†´˝&∏ ë√gÀëÚ–æÊsäˆé4ΩÊDG3\I¯rOz]Ë÷R îÎhëZKPÈ	bÁZWèè!¬ÀüeÀVU”¬Ô~ÈkıπW5µËøÌm<ü+FWA¢Dë¬%ÖbŸŸìì∑Ç∫ã%iYÊ+ ÆŒß ®>:U�™&ñ:JR¿àX˛‡Î≥√ƒZ{“
õ§=ã≤)ûÃ˝[3·ñ6&˚µ6\àÖC[‘∏|SÏ1›Ê≠
†\Œo˚Ë˜bâ.NÊ‡∏⁄ø‰ö–6
DÇD€IôÏKŒ——ñÎ—>9ä*ù>E£à’≤ãU√v√∫e¿≥^Øõı˜•˘!úÜ3=òHøÜOw!O»iÔ‚:˜ŸGyjZ{UÙ»qEÚr\∑dzJ7≠ÌO±rÈXùCAÙßB+ä‚lç«∫
˛&ü‰W`‘≤Õê˝
¨r’—›±iÓÍ÷JL6˘úÕ´dè∂Ñ†BW]÷»0Ωıo
¿l™Ön ÓUªîV	Ûóêﬂ0GìÙ<û≠+›*.
·åc^ZáÊá±◊k¡Ã»≈÷h |ı	¶TVZß}?{:{{Ö‡lIÎ≤—˚Æ
T]ﬂ⁄|P∏4Â‹!á±8ø{ƒ9d#≠]π›à√˘Ë˜ ÀDÊÔåµQÅê˛	¶F/_È’ïØ.V(=GqícÑ]èûà’–ö2 ¸ﬁ›e©[ó´á0än‘F_™‰}Â0gÄî˚Â≥©’F7|I¶_Èo[ß…MÔ¥ê≈Á5t§ûàÄ®ÕFÜ«ôj∆˛*dÖf;ÇÎgQÏ§7∫˙‘lMP#ı??ïZmßn/˘z|·hH.�Ñ—\æ«≈§;Êú®$√+kU5∞≥rs(IØﬂÕúØ6q≥9º≈À˘ƒÒ#*+˙i£.¿'¨(¡Ÿ“W)3\`1‰˛ÉÒ˛KŒZA
îUNëá‡·ág1Ë¥ö4gÑ+î/'í·çáœ?€öSY%—∏π–¡gU&⁄G ∏_Ö¯å`–Ùt™{R£Q—ı∏'Ω;ã†“p!aÀS+›_a%ÂÂø.A=¡,RVÿ⁄%Ê∞hÀÌûù±,ÜOØ'[O†¯ü1ﬂ÷Í0
5æAó∑Â1¡Ωå6q vÈµeO‘¬Î?@8M¥x
=aíf˛A^Ê'éL	¬)X˚Cgüà*0ß…ìyMΩº¨–À∫k¡°Ø_»ÄcÕª•
µ⁄ÿœ(Ç˙‹0zDﬁ˚D:hì∏*ãiÃ°¥fÙ *6#˜ãO»˝V∞•–æw5%ä—PG€Û´´
Á6xœÈÍƒ~›{äè≤xJπFBP®ÒÿöRú0ïÏ$¨/RocoK∏,∞Hì˚ÒTl‡¨Ôa
	Fa8ËdÛÄ†Õπ'V§u†cf¶v»viã∞ˆ¢XùªUàmˆUN—3¸¶∏/†i9Å
’w´È<+a‰"ÚBFÌ◊
*D~êxÓÅ[øu´áçl¬„å&fY”|˘ÿt<aÓ˜ª(U◊Ôóå¬§∂yü<∂sù;éA.Lıæ˛ö'öÌl›AΩÂßÎ!ƒ¯≥$(,Yav Yh$¿<û†¥6πªnyOÃCv|ÑTÅ\¸d{YìÄ
´å�âz¡ùæhRŸNëêØW^Æë:⁄øÄ≠}T—K8Xõπÿ›_≤øß…U=@ñlú∞`Mç‡Èt∆i	)ø•ß"(¥£b ó¿‡,%î€e…3?Ów§\DUDÇˆﬁá˙ÊL	bçø6”Aíß®€-
ƒ‚
gioˇ@µ(MFN?ôÖd∫K†$Ó1È0LaˆCSwx,≤O¬Ç@œñî—7å¸mÈg)/lúJjô~Í—ù¡ä!¢˚I(œ%eH‘(B/˙—»“
®s?ÎeìüΩ`lÀ…[mX6à©ß*¯ÊM∫£y–DÏ’¡ë26jæîn«uXÚˆ¯CµªX´ÍÉÇ∂ú[éôø∂Œ{}≠Jµ∂Ç+Qø∫bˇﬁ*i‹]π_íˇ-w7˙:ÔP)•Ω∞/·ãL«
–¯TQT¯TF6dZ¶$;˚√9f≥m�|R sl≤·LÕÂy«∂[Ö#πòoN™Í√ø
⁄
ÚmA„Bì0áï˛‘"OÎ=ø˜
FKâòì”:º?“À
±òï0∫\qMß†»HâÚ+ù√—[¢Ì√‹ÅË¥?ï[√"¶°·1¢M`ò,JÆ\tqÉë,Ç2êL*SÍ•>ÀØº8Ô®©Y<^�À4G01ªÅ{ÑoxnL.ó√˛Ä◊U”8≥yπ|RôßfÖ˛ÒnÇv;<ò√Ø5WD‹Mû≥‹hêœBÔ»è·Ô7“Ë6sÁ:{ÿo–7≠Ñ
V$œNXüÀöDŒ«8Cã4πd:Ä¥€å8¥”¨ñ°ãÌVeπéaÁ‘é÷h1»ë0îD–·`(˙◊w¢-\2|î-î¨uΩ6∏@—çÓg∫≤MA</b˚Q›i‹P'$qTZÿ≤Õïc~C√A•Â©»ìF%«áÛ#–é∂˝º∂m[~SK:¶Nû1˛ZS‘+�¶uDÍ<·¬pÆ&g¡Ó”àæhb!âúgáöÎƒﬁÔm¬R«i"√Qüj}`´EôëÁ!®ûILoﬂ ™’∂D
…ä«2qqﬂº)Â@;);À>˛uËB•ë€Ä´
√`m0ÛE«Ë≥BÑ˙V÷¶øf?@‡îW¨√XU†´ßÂF|˛Ÿı‰‰≠#˘5Ãö∂©W\$“∫Êd∏xóˇ	ìT)†òHΩ?∞æC6@‰_ºïU§-a5Ô¨Èb2‹¥M`≥˝ëˆJX9x°”hÌYubˇŸåÙOˇ„ÄÔUbM+ÙMÅrÔrËÑ≠Ó¸ËÙ£œã ¿Ucë¥l#˚Ì¥É˘"ƒjh.\0Ø±M“Ü÷/∑P˘Ê›ÍΩí§∆Îˆ]jx“ub©Ê…ˆ™�ØÓ˛"ú√ÔeÁZ4Qü
`_YKˇÏµ`)ÈÒæ∏;›¯∆°ˆzﬁ≤°~|Tõ¬Õsèº÷¡|â∏-˘∏>¶ﬁ*ª»˛È.”…¥‚Ü.zí>ÎB¸´ú˚çM8p◊˙µ01Í•õÀs›û„¬≠Æ
F\Ø˘iü˛.	çπfeuÓW≠⁄à‘‰3¬ÆÂÀ´"Zc±˘”ã£ç#cÌ|⁄U{oò¶Â)&ªA|nÄaÒk1#S"P±Ùû\‚ÿË‡ù˜(e√®f!Ú˜á˜’wù˛jDòuÁ%ìÕñcñxŸ‰�EÒÃÖ(óÛ\µÃiñe_à1ßöO]¸ä`ÆT∂<S—2;5E˘}iÿ”˚ÖZÕ0»Ø�Zß‰ßyUÚ1§éÎ’ø"åÍCxÀÖVî5üRl'⁄˛LﬂMÇ#íUgPLô¨%†f5�I≥i¡∫öäçïÄ»ºß[G|ﬂ\˛ö.°.ˇÏ≤.◊á¬çr>ê<°Â#\ﬂ<ÓR;8Â,¸˝ŸOeÚˆ?1°•-∏¢ı”¢´Æ§3À÷ˇ#ÜÅp-(‚gZ§3–é˝:t®-≠È≥ZÍ\·xŒî¡7YpTó2πL≥Æ†mR®0ã¡Ä∑Z®WfØIÑ”º,^è/àâNUòaóÙOg¡ñÙ\áé≈ÜüE‡ñèr∆mπ
LD"Í∆Ú&≈ÍÃ!™⁄d«Ï˛™§uQ´äªø<≠tJ≠©“öz¬1¥ ≈cΩ	nxêıÒÒó.ÿ≤( wˆV9± aõ 	†≈\.%¶˘SºîV8ô¬EW¶ˇ•Ä!ª_$ìdS¡‰–øò«|JœvEΩπ¥lHÌŸ‘D°Â]R‚Z√¸SÊ>j{∂¥Qr>_ŒD+˚`“Á;HS!+ﬂàco†_k˝l˚‘Ï*w¬«‘™¥á({TÜq{<ëm[∑6Ê�rÔˆ˘Li ˆﬁ]€Y]/ÑÅ†úﬂÕV•y.ŸuyÒClºJ≤ÍÍQfG#MŸ”àˆG"4øjx°ò–[hì�*mY5$[e§ÅW˙GﬂîWìflˆ≠á—m…U©	ù-Aûﬂ“ÕÚÜ¡Ç 7B]PXrw˘êï¡ïdÁˇG◊Òß<◊çô-F”àˇº¨G<Ù‡‚:ÚÉï≤π∞ä){¥√LrO-‰Ü{„|¥À;È'ÚãÑÄzg√�Ì†€;�-MtZÎ+MA¶»pîv<+˙*ØÉ‹—É&≈Ñ£
Â—Ù˚\µò‹Úóõ{M∑ˇ°ZÜ˛¡ÇüÄ+…`1+°G«ä–åŸ~¿˙·dg•}ó7Fqug∂¥gõ6H5µπ#ÖwTe∆9YlbÕﬂÖ√“&µ‚3÷WüŸ∆\LÀ4ò(¿
≠g#zÈ÷Ã∫æ¿\4EU–Q�´òá<ÿövr_‘ä^Åÿ˙)[pP
r7ÖΩûêﬁÚGÏw5 ˘oçG·ë£«wÔoóüyZ2ªŸ1‡M
˚øÅö|FjWF
ËﬁSNåì‡I§`¸§»X–Ñ» £[ @¿H¡°ç‘k¯∆•*èyi>\s4#·:à†V<ë�> o}I|@ƒáëÙŒÕØHæ
~âÎK£≥Juˇ
7…éâ™ﬂ^!©Le√‰≤¡NíQlNä†ií»iÆ≈(˝=	rÍµ∞÷˘Ωãz'C.LÌY?Tòb“Ó¯x“psÂ@úu¯SÕM ]á––*ÈÆ∑µÔ7≥cPÖBÈ°"&1•◊Æ≤Dº#y˚Y–eÏöïsª]]ÃB∫›í±Ô∑ü!⁄¸—$ÇHp	Ö∂{m‰g˘jâiÏÒtAü¿û‰~”;Cˆ_:ò„t.]íÖ%çÒ¡L≤Ò≤ü¶C√y
Nûìƒﬁä‚lVpØ˘≠oÓ¬¢WrjKD∆göÆñÓüÔ˙‚f~}ˆ∏h†Ï+Òõ™u™˜ÚD⁄;˘$∆”RQ˝¨Q0z·í#i}d¡U™hc¡!ÃúJ©…~Ø»EisWÁNYY√*œ“¿≤àÌ“¸«∂Êõ5V|»;≥kµ¸Ò€7¯±§Ω\∂g`Î!HF¿œQcÈñ]ô†
:fo≥ñ˚'ø…Î(Jæk\”€ÛÕ1Àü-¨é «…r¿ v>q|Âuz“Ë<}‚Ó{qyÏ°0Ó8ÖóíGp)≤∏ŒS‡ÿ[¸N}{›kzA"jT/Wôd	Üª>»d‡ÑˆÌ∆%∂Ã±Öœe∑ÚB]≈Äu3+Í≠ZÙ∞´uzËözH›{µ9¥¨h}∫µªæVÅô·›˚9˛êà	∏]“çó)~<éStéˆRÆˆÆ˘u|¬? ⁄ŒC¸âëº´]Û—úG—VµêRéÿÓÜq‘+uÄ≤ü≈EÇÙª«Î≥�F}—Z	‹[c�)´˝÷î≥„ﬂ@˜ÀVøÍƒ}ôÆn◊}æÚ«∆Ë°„P∫.⁄<¥¡w«BÁ"ïÁnì§íÏyW˚Ï#Óµf…˜RüTê5í÷7!¬rÿ.“Ó+ve`íòI∑.\j∑»/C(pÔÎîΩFdn∂j\≥€°∏:Ω◊#ƒá”Nf´SRÚ0÷õ÷ÈT†ÈíA]5lØTt,˚±(≥Ë≤ô¬„”í≤óÃD›Æ/‡Õ:Ò˚>€ÇÏÇ%ÛEÔbZÍZ	59ÙÈlæzi∑X∆Î∆—&’ê“ÈôÔ£ED∏Ké=/4ˆÖÑmtm8ûß◊quêøCRYÎî˝◊Û®^,&∆qBú#Òü€˚«ÁF<öÙÉGO~ú¨h·!
#«ÚÜ™|»˛!·ΩhWÜº-€ºñˇ±ÖΩ4øéMhØ2Á%	'ö>YoÆ»“—?[£dqz†«mBV	@5.∏+#I6/ª‰6wI˚2…áÌ”´2!‡◊És2¥©˜ÊmnmUÂ+YG:É¥·˘D√—±¢ñQ]◊∫˜∞Êˆòì_u›JﬁÛÚˇmä"p‡äﬁLÈß®©ü10Ö≤–ó!æ1^”!L1ÚÆ˘»(q‹ßïìh ™Ùo¡Ÿª∑í˘£íÏ‹B∂ùïÔå™Æ“1ËÍø…']3~∏ â¶•F\◊˛oÎ√Ê‘u˝Qq1“…ñ˜¶Sˆ”aÃœØa2a.TÖ‚¢¥mJÙa	s=‹f|•ëÄÈf*=EdrN=¨‰#OÊ;ó@¢ûÖµGmÍÛ	’0=ÆqñX“q(#ç˘⁄!´û˚g�M *UÅ_À@«‹MQßq¨QQ�#Êÿ
 æ°∞!pÏ?¿Ï≠røNm˜øêíπ+QxXâ2"nE´È@˝ZOì˝ˇ	fœZâŸ%t‚mƒﬂú‰M©‘úπÑ¿¡wÊºeÉ®ÁÜ!ò |å
ı&T|¬ˇ„…–ÊÆú
ÉjÙv§Ø®√pí‹˙7|ØY*i`ùµ€A5∆Ó!qr∏ÌC∞ÄP˘#]å}wxd{˙YÍqƒ∂˜ìw{H∫6…v/ﬂ*ë€äEè„?Exp≠]YœiﬁV—j©Ûˆ�ÿTyÍ†rúù(√ÆOJc 	3g≥Ø+î¿§ÙIbˆ“‰bíAMé4¸àh¶
*
t∆ã$
7ﬂ¶ˇéi/poB)‘<TDê∑úô8# ’(µD˛‰≈¸”ïj'RI-QÚ|”◊±F‹˜Ë¨ªˇ:
âM»5˜·˙ﬂü®
&"¯∆FwY&
Eãl¨ÆÉ5ø°Ø˚(èuS«⁄mw¬k&r2ÃU˜3•!.°®cﬁ∆LòB∫ÿT√j•∞Ù`ì%°ﬂq!Ÿ”âY†Z2æOWk∑ò∂≠Ö—(>E69H§òWzŸ·ÒãêN∫J(—`≤Må·¿çF!bÉï?÷|·è≤+∫⁄'ØkÑü	˜√M7ﬁV∞ÖßÑ◊◊ﬁ0⁄ﬂûâh}\˙Î/Á6`∑?mf–√˝~ªé‚u¬ß6©åd◊`L~>d°?hFŸos/ısyˇ˘~¶F#øØîÇê=3)ö≥ˆT<9P˚Á≤~ÿu «K8|¸l‹—2± uWp◊]hÈÓ∏y)Uã≤*]Y+¥ÄwöÁhº«Pó<ß⁄ca¥=ˇ«ÑéqˆWπˇıõÏveWE≥Æ¨6u¸…ØMë‡QˇS⁄ù<bˆˆiN†&gáÑv\£f¯©kn@?q7¶
�¡êø3oõ”^ß4∞î‡/ô;UB∂§ÀsZ[s<Â)ÂŒ[ç•
eo…Fº˜Ω+B¯)Ùî?õ%Qßå'ÓÜŸÿ4êÏlÇf+7(10ËG!M¨˛j6-Ö≤úü|÷$!’Ï�∞ÃrÌ¥FÑØNxßƒƒÑÊO1e)Y˚GÎPGzz‚�JK◊Zª…Ô+YU—k∫»>>9‡iî »8üÔÃbGK‹Ÿ]ﬁÙR±[>™Ä&Ou¡£iD¶aú∞Úˆä‡º}Í√ΩP4c®÷=bn∫˘tŸÒbøÀLóä∆ÍFYYı»bZ¨»î.g(B‚ÊÜ~ƒMƒæsL»àfŸrË§ÃäµH“⁄+¢Û–_	ªX`Çp.‘´ˇúT—óÿ’9wöóÕ+VjÃg9µäˇ—.(ªﬁÊ!µœÚ±£—M¯[Zâä4“t¯Á˝àcÜ·†Çıß0∞tﬂQUwƒ≤˜0«u*D√On∑	˙ÄÚ*s4‘f\cÑuÅÆC”2‘ô…éﬂ‘ﬂœ¡�T5Å6˙≈Kr»=&Ä•√˙Ò&ŸY«/÷J1ÌÏ?†∂.e–ZÜ>Ô™ºŒ2.¯n•ÁÏÑsﬁÁÔ;¯<≈qÿ.⁄£È¯[†lÚ!àFi3dÛVÚTƒ·‹¸öM≤=8©I¡‚†6√J
S°èi|ZÿíÃ†ﬂ,nSq†mÎ’mΩvå4‹Ÿ›Ë.Ÿµú»ßΩK„3Ä‡<⁄P;:çvdåfÿ≥�Fi4D}ã+ÌﬂBßµ´íU„ÓÓ√0kQMËªï†Ú(|·’ñtÛ¬v∑¥˙èÑË2ßBrúÎÿnNí∞¿Øœ∏Sh§+&àÈ7¯û\]|àwÕU^$)ë◊€ë1rV–&-∑/&n∞ä»S-ãÎâŸ%——‘ñﬁ»d—˙|…˛¡Ò9ﬁ†ãHK≈X˙m⁄Å-[∞í0}jpÑl¯üˇWØ√jÕ‘¶ÎJyÛ$›[˜Y8£ µLÀπ>Òdï•uã≤»û∏ãÔ+µ0ÊïìOﬂÇ�»O‹KÔL}UœÄ}≠h≈Lv7`7˜∂~gr_›πzCE©Å†Z¸¸V&/˘Ω	mÊ‚”GöD-ä 
heßƒø¢”ÔÚÖ,8∆$55OÒ’)
Ò$gm=œ¯çQÆ9È&ùaL⁄t˜•¿äÅ÷wÇ>D\πãååØ*OÑÇämë¸s …r‰*ÒÎ/8ƒÕqAºM¶Ø’u
G¿ò…Êz˙Ω'‹é#ƒ^aÖ0Ë
±v|6Õ±›zÑ{Ôı±O˘ÖΩ±ü©aº®tõ†h¢8‚¥π[Å!⁄æ´H5KµMŸìöÏ∂gi‡tˇ∞ÎSûQ
†‰ïW‡ÖS
ï∏¶Ω*¬7"VßrÀ∏±øﬁ'÷7¯A›UŒπºp_{ïßp—f€,¨◊⁄‰4®™
î'±÷±Ï·tö{+d«ê´@
£óN_öëVÅ‹ŸÇ5“OTV6S?Î‹ûg£(˛(LOÛã”qüæ≤tÄ@Z∞òjõÆ‡∆∑Æv¸ÈÈËñYNÛmm›”£ŸBºZR›á÷5ıã|ö¡‰t`±�ì?·„äê®6•NŸ7Q≤Ã‹às£7±—◊OØ¶û≠uê`∏Â;Ss≥�$Ë±s65˜‹œ©mm…Îß<ÚÆïÀ_wî÷÷£lcŸÃã˝y›F”…`d¯ﬂ$)WGqÁ„›†ÆlüÒzqTÃñ~eZÏŒS∆Å”)ÌŒ~£A?+´≥·ÙeMäÑ-øuƒ√˛bùd@«ü®áÜ…˝Â ¥	ÛÉà∏kÂàπˆ∏”}îª*b˝Ñ∫8€˛ÉE"úBoE≈;aÉ8Dqm:qˇÅæWÛe˜GO áÛ√˙e‰ˇ<≤˚P°k°•¬¬ƒ†K´+êóõp”’Æ.-¨—&ùUZ˛
$xàCF;¯≤ôˆÙEÕæl≥ó§’0∏°;B¶√8}IH8Oøºé]√›C»tcèô‡¯È˛ˆ?}çØ¶=ø{C√“"Óãn,^ös(À0≥¨∆Gâ¯µ˝å‡ªßˆ‹G‰-⁄õ%÷ux⁄∆‹9p=ÅJ¿ø˙ä˚3¶`/ËPz≈*T…∏£j‰è>Úœwå‰4~<?ø÷Åœ\«n|÷g5ï@ûòj~,¯˘≈Câ%Î*úp…XçX‘Ì"gL≥?ë¡ƒ>[50G˚Œ�XAÖj],™ÂRÁL™\Ë�v\¸≠£ı‘ßß€€”ﬁ¶}Ÿ^˛f¯„A?◊Á^s“àO–÷›È:ãU
Ó;úµ@&§" �©6já˚$◊˜‡¡YªA˝X?qŒD_ò{ÂösôÖÄíõwrXâπD|†d_ü<È´éıBÓjiƒ?`DF˜ªÚ(‘≠t9∆ÆUÓ¬x¸o”óñüÜkÂ§—b˜¢=Ô˜—€g/,<NÿL8ã⁄|ÛlH€∂hn œRôî*„˚:Ü≈Z®åo'óDñé“À∑ùw?ê7ÑÈ¶X≤¥N?p4«J{Å ´YéæÊ
.Ò®ì;_œ√†ËæIıiπÊ2±HóCQNÜXÒΩ≤n‘‹Ù!imŒ…ò!2å ∫¶pZÅK&˙ªw8uµπ—Î„u≤´cU¢†ˇ”ñ¨XÃ?Fc•®˙¿	∆\æ]§7‡»=J»∏#o∂e¢H\0‰õ≥„ãqNyÜ?èuJQ|ﬁ|ÿﬂgÃ(QÎ¶``¡ﬂæ¬Ô0ädB+1ç"æq†≥—Ji°Óê≠'Sê~«æ›R!;
¢©\í‰u¬¿Hfp∑qÖD.‡≈ΩÙ»‡PÈÒü$N—sSúI1~Xn˝˜¸ﬁÉz�'-õàÊöå§§ªl˚¸Nÿº°t§¥RTŒ{ÃYea©∆7{ìò`xøÁ`›¶ÛcöØ√"˘Éùm≈⁄äó~éΩI¯/ë¸ëBD"k†â˚KD(«ÉΩèı1”Ök]`õ\zqáª.§«¶Ñ.·≤¢`Òë°à÷Ù
X"CÑ„’IÁ›ïF~~ÁZeÆÚ“®jøÙDèT~FEq ëô#¨ï{8Á1ô<h˘_≠ÅíåØ√é+Ì˜ùz˙Ô∏eK
†#¯ÿìpÕ70bœ�1–Ëm<ø§ÍgƒﬁCªUOÿ$XO≤~ú'Õé>ıíëËµ.¸wÁö¯&À%Y#“XeE¥i¸h¿„bÒÓ‡º‡êZ=_í<9?l¡tœRå;_õüΩD˜ªúj®áô˝˝ˆUu‘ﬂqõ+ø ùºôWOÌÔ®pNñÊI®îƒr{Mûç≠L�Àc©QWÕMnQ∞kπÜÍ^2œ–g˛ø¢qÏÜÜ˘
a˚Ö—6W}e–TÆÅ∂)"¥ib.¸∏¨]ÇwQ¿«Fì¨4J3ˇı~Ä‚Å∑Ø	¡q%˜©çj^bŒ©Q§:¨P†`∆¢ñn
†V^“Ö∑7›áíΩé†wÛÚÉ_áì¢ngùEü&¯i
qçÛœzlg†ÚP˝1Qìs◊eáeπ,PK…0I®‡!˛¡ßûeÜU	ê<À>ﬁªxâXrxÂ‚pà˛¨»kê:âV
ﬁ,äıø2VﬂÎ˙wF>òMúˆO!p›D°L$˜⁄RbT‹ß#MtuX=˙≤*∆¬Ìk>D⁄ló=ü “ñç˛PâzV∑ó“Åé…≥»ä∫ª*=Í/Î~Ë@ì1nxöµÖÂLË˚z˜ªÍª¸å‰iVîŒO≠ZO	—û˘$™h6%nVΩ≈…Üû÷ˇR¬KwéycΩB∆ld#§/Lô¶6ÕëìÇ	RbóÜÅÇçﬂ*l uû“≤≈Ça¯…DcÕ&ôæÁ∑kOç~`‰Nºùc\C&øõÓx(xPvâ ø$Ï√„j:”≤p ÿôzÂ„Bü&©ó™~Ì‘
Â¨~¢w√4#/ª“hër83◊+/Y˜ı<é˘≈mô≠"�ë¶õ/ªú‡åfd‡◊¨ûßlÀ˝¢÷Ñ=áò0|VÉ—«Ï í>j»XIè.têeºf’%˙" lÃMÎıúzÓ¨ÊÁVïPDoÌÊ'˘»1•yïçµ2fFˇB
OÜ‹}
oìÃHETD^Ã=r‚¿C¬n¸%µ‘ﬂ3™N◊ÚÉPÀ*÷ß©ˆTØ´x¯M~ßWV¿ÚG≠ö…T)ü%%¬Aπ™¶“x5]”Ò˛ª√Îo$0˘´);‚Ÿ>j•‚˜tØL`3!,ºRÖöÈr2NŸlMª¯oË˝n{˛7Ü[Wü–£è©ñÅh‘r¢ï•“ôÍùBÌÇÀ]v}vGT›ÚAó<”êPàéÎ•'¶?’D=>õ<9Ω'øJàl¬:ÄÒÿ”Y∑m≠ØÒ£8ºJœÛ¬^"‚tz2±≤-◊ìlUB…è÷¥ N|€∑˙k˜ÊŒTµ¨‚fíá…∑rÙ±K	9'NXE[cˆπà®˙Âó	èi2}©Æ†<zühb∂(^Ì)≥VKΩßxHão¸T]æãX¯¬∆¸MÑ4- QÄõjB∂Ù	j0ÉjíµÙ8Í£æÌ!g ¨W<qˇG(d_˚Ä◊û¿«ëal{%Â⁄∞⁄c™4x¯i+V"∞HÔ=F‰¡è¥xµW;Ô›ˆi*<‹À˘l›§†˚qùO·m3
;ßg√∞[ÍZÂ´$Ò.‡íMë›ÆÈ£%K"eaLëÒæ9å.„ünp≠}>¶%'k$9$˛x¡O˛}D	.aÊÀJ�=hœZ˛GàVná?°€%∫~=éZHi0˚~ 7ˆh∞$·gﬂ≈é:¶?m≠SSTTOz∆ÌB,”ôØ?2ª#Œô@öÎ—‡&qfHÙqˇÔÚ˜·I <⁄I∏™«Ó0|f`3_ÉBŒ‡7Mx≤“ˆ<w1æKPÏÁ5˚7™ á%ôM••ÏÚ811?
ØZ2	◊""e[óæ˚ê¥ñû“ÚßIY7[ã†ö•VŒ–ˆíÃî∏ı‰ƒ÷T›ì }–z`ÇπÏ*ùî»g7*ö/y.
ëÛÚªàπ¢ÉÌ†Ù≠ “<RPç9è÷˝˙hÚgz+(cÌ)é5”Ó^±¿7‚’≤Ÿ∏±î`‚R·\1«î]7±Zô`≥¯!áv–ı\µ∞-Ö,’[ü)5™ÜÙ Ë”j€†ø�›îŸ‹¨"„B˜»èç?JwntÓ∆^ã>àÜ(`˜Û.@óÒ€
1ÊâÑ∏Ûâ|£&[∫Ò®*úÚB–óÔJÀ¶˙«¿§ÚZC∞∏�sAp�eñû+ê†í¬m≈b$4W∞ÂOß'⁄edæmì9e^GÈöæ
º…´.òYtÌ÷Á6zHÔ~I”Vïådçß^£«¡U‹8SN}{õÀHÄov!û∞ÎqXä»xqÙÎV«´˝PΩo0Gh$ó ¨∑-ox¨¬v∞ÒJ/¸»gy™PΩ”i\nÚi∆2B˚ŸÂà0
É¡≈Fbµıe5Z.Ë9Ój)l√ËbíòºÂ‰àπnB$Ó©±–õØ≥ù‘˛ß	7\UƒRÙ/eTvAÓa∏�h›mâöRà‡>Å†Â=CƒΩI§
°tÇ<≠‰jú¡yﬂN®	«®È1Ò[ÃXHÁÓ2â"ãOî7⁄qå9´.Ø#‰#‡PcjŒOkTI¯≠ÿíˇªaΩHÁ†ªç»˛˚µÔkÕãT∆…‡8‡Æ‰Î≤n¢œ˛«@)Ú�¥
≈>f≠Z;¬)<SÊ:≥û&Jæ˝ï“#ﬁB7çQ≠ Ç¬%¶ÒMBÉ3h˙£†K6ÕFﬂ’Äb–‰ÍIÂ∑Ù≈«äÏò›_‘Äﬂi·¨¶cGF‹◊LEeOzÛxºxı€¨î©®ê$Xí%	(ÙÇúÅÆ§u1ë{?ä©ìÖ™>Ù:Nê
|òæQo˘#˝ìﬂ'	�®ßõtÿgƒ*»	˙®±ÚB{‡%S÷J≠ñ]ñÚ)^jãt™≤==ÅtP`ü–qÒÂê
ñæ∏‡´¿tpLÙñ9ë{˜¢√fÅ!≠„&≈é˝·∏£¯‚–æò‚#ÉUµßª(rÖFÿ,;h~≥•§UkQ˛◊fÊûÌà~DÛ?bMÕHq”IJu∏@bn<`¥m,µ
†@Ïv¢:±æï& ˛%tï´;óåt‡S§Vò+©3œêX¨*—ÿR°7øA˛”FÅ@t¶ı	VÖõæz’§™¡H$q°ûª∆
Ò_Û)ìÊ≥ïkG«∆2‡"$7&I%ª;ïR¡¶Òtù6⁄ÆËŒ›Ø7K„\-ˆc∞≈Ï˚GZÖô+?]gÀJ2ﬁÛ¿Ã˘Eª-Ä∏n¥hWeÉs…¥ífdJÅIZ<ëπOwé˚Òì' Ï‘#l‡πÇåÊ¨-"â≠£¸ø
1,tÍ<µÙ©^Î‚õ»sÀ]pN C˛úxJÛµ9	”âˇÚ;«xMBsÀä†î3äÔ≈ºz‹�WèOr≠Ì≈¬*©W¯É%lä Ëú=R,}oK_(◊π˚Ùü∑?›ù]≤á6⁄ºÛ!K®≠_(ı„´˚®:öƒ Ä*Œ˙~ “F•úâÄâˆÍ∏˚ª÷Zﬁh„”˛Úﬂ1!Å˙}ÀC=Ÿﬁõ-ïÊíà3YØY¬-%¸Ó“ÁDïÊﬁÚ#
Ñgº.å(SÌãf(L(Ú¸:∞äˇ∆˜?è[Ôz»ÿ:}á;ó)Y!»eè]5ˆ´HıvMdÈ˜
dv^ØS•*≤^)Hﬁ˜˘a°ﬁÈ-ÍZì)In$ciÔ˘vmô˝„!ÚŒWÃuËÍ~�.Å·›fΩﬂ€úê;`‚6º~m& X∫ézÓıxú|Ü.èùXMíΩÔo®©ﬂπ¿çÏYß¶àYΩ6k–ù∞
Í˚'-·[ ⁄DF&0¬Wª;ZZJe÷@'êwÒ}¯RˆÇ-,cIª¿* &)›ÊÁöÌ≈SvñŒGã´!Œ¶ƒGë}èÈQãΩS6üEu@Œã˙Øc˝{ÁâZˆ Ø˜¶Ó0`6‚≈Z:¶ñÇ‡@E7Å˚Olß›∂`§j˙⁄ÈK7«.ƒY3B[|˙T©^˝%4ø ÷ÃÈ,ﬂäM'ﬂÌÅï@óÏˇÈ Vsd~Ô≠r4bæØ‡=ªc<b
áÑBivÉ˘∂])_πCi†“EËFâD¿—.‡}K(Âî˜ÍctÀn‡øø∑>O2˜Fõ÷L}z£>‘Z%_H(∏QÏc"œÃƒ/0˚îEûﬁ÷íèÜ√¯Òûuwæ6:˙ﬁúæ‘6n‡`bÏü∆ò“Cv€Rx[¬3IíÆ¡v÷sÚ1?√z~(ôüAcÏx2´H¬Îé∫Bk†3q9&Û¥D˘_flZ⁄¨Üå@7„*s&Ô™ë3oÄf÷√+kéÏEÄ‹∑ ~[‡7◊)±àŸ¿mZ0)€o≥W=S±~aOf⁄’¨G˘ 	ÂzÊÑ*ÿº†[ÛE%\ç∂:®’Aãv$Òüvè~‹yíÆDvú|Î:7Y`m¯öﬂO…ÿ÷F∑Kw	è	‘|⁄∆f){ÑvùUˆ_∑pÄçæõnπ„vãZ)gGﬁ—ÉË(Å®Á^˘m£—4µ…d„
%≤§
at˜+#À"—≠G——¶@]∫Åˆk—«UùMõÊu›π?±÷ÿL©bÒm9xöQ§ˇOV¡˝]ÎalÎvZ⁄æ%,Ùmd≈ÊW•|sÇà€˝G±≠O|W$7˛7ãÍ«õ·Ó0/ÔˆˆK‰Ü¨1óÔƒ6(ëd`%ÖÈôZ„ÿ0Hò˘»>>i:“ö3MM:Ã–… <I=ˇ—^£B_,9#V÷W¬ìSÓOﬂƒ5AÄ¿¨ûThÍeYeXóß÷ÀÄà—QLGós˛˛ße=j≤Vù{˙õ2`‰sJÖ™c#ôJ⁄÷‡˙ÿzŒ$A.‘úoÂÔ≤bèlë|AáÓ∏,µb©òΩt,l‹£0BÊ˙É´\:k%ø´œî¬W
£∆•~£(ö€¿h©¨›U^ÿÜ„Óƒn≥fR<

*kPMÜé$ø	°<ÙÜ√{z∫∑b∏‘ˇì;πêJÀZäã…ÏÏp&eÓ'ûcúú˝˘IûÂéC`\;¥ÆáÌ›bAù}êÌ”';%¨æeﬁ7^îP°∫‡||_ˆDrv∆úÄÙp≤$9£√≠Ñ˘`)=|7õ»È—E\±U9™s™Î_w‚‘óªﬂ≤âì•π
#k≥ÃÌ`C∞≠≤0à˙kÔ¢	Ï Ü¬ËÚ‡os ì)˚#⁄HÆ∑yœ∆Q¨îÙÏAÊå‡9<�t»ÍÂDz‰H˙≤R2C‹D”Æq˘ÌG»ÑÊ€�€&¢A›Z˙Ÿøã-pıPù√›5ß"x
àz%—
\^¸†?À⁄_Äç)Ü»Y≤˝\EÖSC˝˜'PËl¡‰*¿ÿz›I˘‚U:h<ø““N–2>}MØ{àëøõ8quÙSËìºxùdv˘ªçµŒ:ëz‰≥¶U∫˙°Âã�]´F|MåÌ
'å4
¯¿ß£ÊVÊ@‚;âá)˝19 e™5Nœô=¥>fN[∏≤˛ø=�≥z(˝”
Ñ”Œ∫∑Z˙,∞SÔ`†ôßí8çnÚ-F/‹@oÖ≠Y∑2m≠›⁄5Ù
<´\P„/f Ó≈VI~vÌ6tl	˚™É•xî&m¶´‘Ü¶L∂¸mdA†]ÀN;
ŒÆîQ‰Ù9∑ΩuRŸeH±¯
!3L≈Ø”9Ájk/èÁ˙°k\·A\ßèÈFﬁø√ﬂn¬e≠c˚¶d]*#‘˚™y˙ÈoˇÍ††jÎt¸†Œo˙ÇæñE&∑>Ò)∆Ä1d‰oí=x"m—D / >j°Œ¢8!Iñ»ƒ¸zU¨?AŸ´'|—ì3k˚så˛âA™X…ÂLhÓ"WvS,\[ˇAπÈ_60œÇ‰Aä	„“…ÏÚﬂ™^µ≥ŸzIgáµKC>èÒY∆·ﬂ;/hÌ@4AEüe÷å√9|svêHdeÕªï◊3K BınAü$RâK2oΩ¶há‹∆Y4:Ì,\=˝us≠iÜVAç∂gƒ±ÉÀp¶=´O´a’X≤Ãr
c¬Q"SÊàÿ7rå◊#·Ä,¥ë‚7ÇªT›˛ñõ˙qüÿà«∆¨w‘]@PA‚__6 aƒ.ùºT°Î¿a^¶!π˘.::ò‹~9Ñ8N≈	•¡iÊ.@Ôë‹‡S;[¸ﬂåè¬Ádo'¿PÜ”u¸yÙ@L—YÃ@»o$¯ÂÕÙÏ49„U{˚qK)|wkW*¡e
}CÚ
_>foï·Ëú·äõ4‚˚sπ⁄SC§ñÏÚ"9X∂í∆òñ±Ê∑"ñ_˝èuYI49lç	À≈PõX.Ï$PN.ôˇl‘
çëo≠YEõumu—å|˚2∞k-ÇI≤∫X
'OP πµƒœ¡˙˜SV[Ëˆ¬†
⁄<¬›5˙c#WÂ€º®;T†ø∫Ü‹¥⁄x⁄•”ˇâ)7‚/∑ÚÈmí˙<ô›√ôÍûIÔ¿î”8ˆ∞øÖ+ß≠†àWF£™∞,¥ˆ!TπNz
ö:‰M	≥gÿøeÀˆÄT®ÿ)Ÿ(–&øÅ¡GæﬂÏ(a;æ8˙#£ƒ¥ùU(<X∂=Èô-∫&ÉöÊ	î·†e4F67CFåÕ€*Ó¬Y;Àg�¯cÖÑ P ≤Á˙˚åï”S9°	>∏⁄ ÑÄNå à‘ft¯gÅÍ*
Ö∆Á‹@‰ê·ﬂKÚ»æΩhöœÑ	∞gP=¬áxtÎYEÈˆ7íxÈ÷e∫ââÖª5∏bÄU:À∑âÖNEAaO≠#/y˝;mŸ^Æíö]û5Pv’ †D~[™ÇóùÀt≥Ùa&-—Å«⁄õP¶∑‘z5.LêMîc‹ÑV?•<w»èù›◊pÈè’sÊ†ˆt∫ó]¥ú æåN£ΩO~∆∏F13x¸/só‰,q¸—@∆∞Sï#Û5SñÕÆã~∏L Ö=£-1Y›njzˇ¨ÕÒˆIP µÎ_¢˜âS-íNæ¥⁄ñ¢+5™Ôﬁ
∫AÈU]§"ØV<+oÿóTÇSL5>Ê?¿™€h8ÿíô¶±D]¨ºâa˛Ù	*v4«3ˇÅñßÄÈ6¸NÎHR∞∂z¿«¯π3Ü…`;yP†‰EÛËÆø	∂q∑óQD+#3˜r ‚TO∂n=ˆgxÆ§›€Ä£5¡9}†Eôƒı=�Çö“û”]ŸkSvÚÒ=UÈ&∏C-ﬁnGrø“Ìå’k◊R9?∆éBX∞Çõ˝⁄fîÑy}∫#-√%¥±1I≥YÕƒt•n∏·8SxQ„\‰ÁË?e‘IúO6xÿ≥˚≠ú≈’ëäßvÑ‡Dÿ:ÖıåK=w§¨öãûÄZE"4πÛ„ö0í.Fô6$ç#3— _N23'*ºg”-òƒô‰c√™ßpmöpì[2◊Ô§^‡tàﬁëC˜0U»ñS¨˘6ˇ‚–ºGfÊ&∂ÁvßòÊgÓ\‚b@jÌp∂[≈K∑b´˛Í√fj£ÓÏ∫‚≈ÙuÃKXù≥®}´¥¡'ŒS‚¸é‘¸xúJTW®ë7ÿõ5ÔﬂÙµym˘Ù€nÊ¥F£›π	∆[î+	ã—•‹ø9Z”8T?ﬁûnÇ_@ÚÀô"Ú:°[úc˛4°¶)ARÄù∆MñAíOKdzsLmæJ¬Z◊ø”ˆ'ÇÊƒƒÖªÆ≥Pá.&rª{ó&b≠›Ã°xÈ‡M'Å∆�!>@	ö–. ‡≠öèÚY¢3T}ô*√@ê I6«ÊD–˘E†dÒ#ÂE©EQ+òË∫%úÍ›¿ø◊H=WMæ”É◊öÓë®Œ0…f˘S§ò˚∏ê¥Ñz¬È}zº≤¬‰y)_cåû*[v÷ùt¿HÜ¬v;˝z/#MÆ®]ÄsıªU˝˝-:
m7ñÀ6[G∂[1ŸZ÷¨¢·£∫BÂ√ãEZ
F¡T±˘UìÖeÑmM◊J˚∏K“@ÊÂ/p~îÅ‘´ÉÙZ≠àa>.◊&ûƒ ºπ2Õb–∆≥˚Ï¢1ø© …“ŸÂyäåZã2]π∂“9ìæFºRxÇÃó\_ÇqqıÊÃ`™ˇKz¿˚≠:ÓQ•+?ˇ°åêòÖs4UŒPôMFÖª#∏ƒfÑÕ|˜∆9ù§˙À]£âÆq»ªe’{®rA>âŸÎ®íX¸ı,≈_1|ı4z√∑Xmt:™?} ?`»©oî÷8`∏íêÎ§lbñê{Ù⁄hrıçC&¬ªàK?VIŸ#⁄ÑY…kÓı˝êbìò“¯É®/Ëı(}ÒJ‡˛EˇVÜ§¯-ﬁﬁr%z4Zô sò¿†§ﬂn‰¶<^=Ü1ÊªÌ/%ÛäËG≥·´]Át9Äzs¡ˆ˚ÍËõ–È"òP˘—aµtLïù€…º.÷¥éèë F·ä#=2'Òö91wï(ë±luÉw–•^¨ıxF˜¶ßª÷˙óë9â‚ÍOVVVÌ(ﬁ<Œi÷‚à@#ñë µ≥Dµ6™◊±"6dßxíp´-üs#ï‰ƒˆˇëãÈp§Ÿ
30‰EkS&rl⁄V´ÎÊN≥–.[:$Í≥Ç\I
wÙF±´Ë[·ÚÖˇÉZ†åS™^óPÔ•+û®“Åı«7öOÁ
“:svû⁄e∑!b—Ø‡ÓCìi=∏#‚Ç1Éz
µ<Ÿ~†´CÎUÒ‰G¥¨àﬂ”‚±'ˆ|ä´j∂ÈŒiœ‡é`à>¿]ˆ∞µÀËœáΩVúc#óGäâ'e|÷~C¸ÔÆ®kÑ:Òƒ¯åÒ˜ö∆¢á
ﬂÆÏ⁄øùË∫,≈
¡ItìÌq®‘@~õ¢ô‰£Ê∂;æ∏è4üLõ∆•¿wS\A∫@ó©âÉ¨Àm“Ä»∫D•—∏¬“…∆ëÃÇ=„ﬁxb
≥f,KWö€˛-•Ω<‹è(»Áπª<ÆÛÕ LR≈Íˇ›2çD*º]Åü5≠—§Xcx∏∏9-‚qÆ˘5	Ñµ›¢Ê≥Õ“ú+OMºöﬂ:-π•¢?±áÙÖ-˜i´”DË<4ãÃÏgﬁ√ÆØÎ„¥ –g„/(L(èUqüâñóo#+yQp‚∫çì´kã(Ûp§ /ø5Ø‰¥VÉ¶E`*¬Uç±yUsΩÔ≥‡T∑&u˙rK   –˘'ﬂQıT±Y"ù�ÄÓ∑«huF6.à‹œùbøú¢SPXh%≠=}ü
uW�æ"{“öê|“	:—
∏bp>y∏g4·KÈp€D‰ÛÌ�µX∂i[ﬂÖÁÍ*'_8Ì£®ºò°o»â”Ë˝{B§y|∑—æak≥2ƒ—Ô›≤zE«ÁÜ˛ÁH≠’ÌhUÿ•ŸRjÎ∫*W¡w=Æ⁄à2ÅƒêCü@"\–#Ê§∫bì�Ô7Ä(IC˜ë@º\\Ì≤5©ÈSmU°àîKST‰ÁIÒ¢≈}~˜ä>t9b,nu·˜”aQ⁄±ÕU‰8õ‹ìÙÂ&ˆˆBªå]Ÿ’≈Êè®B-ÃYU¶f":|‡ı\Á5⁄çÁ¥0BÔ°Ωπ†ÔóP*â»•SÈ\J•Û∞5âv¿OîÕ|9Kﬁ·í¥œì•ïª%ªÒıÏ™fÖ^∏)§ÃB
˙}Æ£r¿}©h7óNR’‚…ÿ≠÷1˚Za˝˘§dï¸⁄ˆ˝lQ$s¸@ZÖm
åç+=ãdlÁÎÌÏÌrà√˜f∑ò§^lg¢ˆ¿‘7^’Nk…RY`7V˝ì†0!òˇÅlçS	Æ‚F ¨ÅïR≈dµQΩès‰¬ÜB!�ıT
›â›ˇ[û&Ç��á…Õ\–xSIŒ√Ω¡ﬁ‹I√≤˘‚¡{‡Tù™¥ƒÕom&p¿•ù«{∫‘⁄d\|$m¥F}»37ìû“;lî√ü5˛R›∞Záø¥´SˇcÅ3˜÷ól$∂§»†¥å[{Yt9ã9Ω ,∆ú¸¬◊‘ﬂ ¢EqYF¨Ñ�¶øä k§ñDäfjÑ˘OùA◊x@Í˙¯aJ2 “⁄RqPN-∫PØ€∫·,z<ÆW€¿¿nRQÌ4¯&N8UiØåä¯ú’C"¸a£È°Ωø√úîHı
ùŒO’ƒI;œKp§f'™ñ≈E TXà≥ãR≤CÓ~ımÓû¨ﬁ¡∏*á1ïf"Æ|Wª!rM“È04¥?b…3Œë¸’„µ5LfùyÏ)‡E¡ÛçÌ^â^)—»≤Úxô~9ÖhGÙdÔ~(ÈQ=˝yÈ,¸ë€9#R∆≤â(ù]©;ﬂZísZEnº∏bÖEJõE3gƒiw2—h9±©€Oc÷t™	À+√(Æ≥!Ç7+0)çqñÀ®Øﬁ∑ìxF÷ﬂÒÉ˙g+G≤2ÊS‡.tã {ÎxvÁ◊≥”†ùãK	πçﬂ�¥í˛|ﬂm]¥{T∆õÆÀ∑Ë á0á»∆ªä“ˇÙ4˛:+,ª—«%k'u|yO\£Ë˘D¥z£ t5}yü4ÇÁ• ∂„XX˙ÓæˇA-j‡Áπ‚S¸UÚUÚÚwKb¯wÍ√πb"∑ie’µU v5±’ò˝êFÉC%ç°“
,ÿ£r}K7Q4Üøè†¡XUuó¬êÊgﬁfe¯˝*ç’.Œ 2€0—„c∑·‹9XÊ¯Å¶P’·¬Ö⁄Ëùæ†‚è_°∫xjx˙µÚØëb@ﬂivö,≠+ 
|æÖØ|(?£1y˝È>G˛°¨'Ë·¶pÒﬂÙ¯y\JÁnhUŸß[òa£Ñ4Õç¯Ï9}o–dwNvﬂJ+˙l¶$—˛éö7§cÚ«O∆,†÷>ﬂÏ ØLhˇ™=ﬁöïéˇ≥àƒ÷î!H˙∂‡¯Øé-C«œ~ıÖJ`Âò)ù\*¯1V<A.!ú†QÍy\»GlÛ∏øTUá‘2(J\ˇB©¯ôÅ\¨j†gµ]……ëZñòåÙ∆åÄÄ´`íPm±$(8Œ&gp<û∆SHWEm';`™\Ì;h#y^†D“◊G•ÿ–í6ªiWa™†Œ¨TU2°&Æ<â NÃÜÅT´FDJ6˚$“TñkÛ‰Âg‡º1≥¡ùÓ)≥ù“õ(2˘ê∂ñY\6"¢·©D◊pG
oÙG ö~q”]oÀ∂Ô)K˛¿o‹Á:Î>åïªèÌv¯û|}ﬂ§Ú{Ë†¢#cnÔã±Ÿ◊.”‚0=∞Üß~5◊ÊÄﬂcŸÄ◊∞˜Í˚ßf¸Œ®ÒmÿÈ‰Ì˛Å};cÕ!1¯ã
È–Ó:±¬9ÚS¡y<l‚ô¨¡Ú'[¯D¨cOL‹°+ˇ≠≤,zŸ
˘k≈cæ+û˚äb4ê¥8µí∆tÌ'^+§‹≤‰çE¸\‹©¸22a[˝sGUßa≈¸”õûÂkÉ+<AœiÿëæçJˆqÎ “ŒHÉïmvÂs˛D´Ç'Õ!±Õ&û)K<,bQ
\pÉ÷œƒW!7ÿ)ÿDUKí∆Ÿ^Ó⁄_≈»œ‡
üKÿ¿
«áåiB¢K#Œ¨ªj·›€Hª˘Çó»ˆ.M1¡+πuDµ‚∏=
Cbæø%I∞ÓÓ3a>⁄màèÒõ¿	Ó¢VÊàÓ÷Mò‰›⁄<Ù®U0N.ùÄ¨Ó”	ı®eÏ∏$¸∏7›Ò≥zGös¶5ããkq∏O{Ç÷Û?Yp≠”«äÀH
Âﬂ�¿'ñÜYaâó{]„`Å≠‘ËŸwÑñﬂ±]–Ωﬂ“¬û≥!BÆ‰˛)"~7!tfº˙Ö›º⁄“ﬁY£îÀ¬ÙÏr,häÅ{[d™ÏgÖi$Óèú‘˝:UÖTôl]†;»"‰S™PBEØπ8dZl¿€©>btXuπ®OJœIO©>s„∏A≈RC=⁄Ÿ‘]∞6∏˘æw˚¡Àh¸ëV°˙
Vc8∆\Ë]ﬁVt¿ 
Í"P‹aKæpçP.f	7®¥∆≠–©˚å›DD•˝‹ŒèºX•é–˛åæGÚ˛ŒëíùSî.3¡∆‹©Ñ|ñ9ìUŸî	õˇSS[|J’¡Ô≈* :Û5 ïöJ†ÈbîX†Ü1;˛ä"Ò9¶¥$'+3pf˘+ÊójBw»ÇKÅîÊ‹:ì˜<«Á∫Œ,¸�'ﬁ<*æ˚ä´“sß– ›„:˙$/ﬁù∂é’Ï7ãy‘1”/AnA�ˇ\ﬂ˜atmJ*¡sˆ˙ÑŸÉtÙÑ&b”&CVû{b$ñù©·‡›Ùá°õNa…|ãî:•≠»óÂïcx(√4‹!Ú,¸`fË∆t›öÅrç'™„ÂF`vê∫J>»Î" %díÅﬂÆŸ2cê"ﬂ€rÄ·ï´çD6Aüπò¯¯ÅZËﬁÉ ˙W|Zf‘3âTEÿvkÑ†*&ï»¿}9ê–Bc!Ôçzî[≠qê]ïûë†jg}áxJõ—Û]”¬†R´{¶lg/�ª~ÌöOk∞Ï’ô¢ALP4¨‚P8ËÙADYv/—t⁄…@˙\±~:ÊÜ˛≠˛Õ-¿˙JÄ≥Ù“èEkawòŒ(VëoÊo|Ä”ëØ+˚◊YbT
◊ù≥ÁuÍ–™ı∑Íèdˇa6•êÚ>”>pBWf°ıﬁ≈¿≈'-M%ëâ*D”UÁ;fl1"Ê&˚íÚ|ÑTàùJƒ!ß]sÀÀGÈµ‚59ê∫V Û†náK
Ø¡®¡Æy‘9BòÜóM;ÆûW,µ˝Í—>¥ªõ°âÀ‹æ‰fΩ R´¨Ã,∏ (…‘ÑyŒZ‘ï(˜tı,∫ìø≈X∆”~◊Æˇ˝À�»|*{ˆÜ÷*ﬁ!ﬂ"Yˆ0ø∏CÿÒ#◊	>rÇMM—PQÄd©zÕ&∆£\Q®ù'„ô∆,¡4à˛yıñ—±ª˚ˆ#∂
——∞? —âa˝6áŸäjp¬o°®jåÎ≤§yh≈-∑‘Ω∆µÌ	k±≥¬&ÚO^*Ó#·ñª˙,òü„b)áQ¢JXΩ«∞¢
¿∆Ñ–à(]—NJ‰ekæÆ)^Sª√éÍ}d∑∑òeU˙)ZlPv—¬Œíz˙10˘[ovµi-@EGçj3#òË‰Ü≤âî≠Ä'„*ï5‘¥Â}‡±*©Ü
ÇéÑóÙÅpír-ÿc7tæe⁄≥ßåcúF@6
�<Û5A,„≠óôièmkπ/"Îs™≈†c[•Ò
_˘ †˚%¡´(‰X∆‹jé0Óuõï[ƒÒı¿OZMÏ¸K`N}˜÷ Í(ˇ≈ñ˚ŸúÚ“Í©Ô$´ÄΩ◊≥(º9F∞\íp¢°¿hröô‡Ç*Ï@o§ªr%Ê•K€™A¥dàëÑáØ≠ô‚PœnX„èáŸ˛Ë9ûVJéç÷á®ëïbípT“‰û7¸≥É”oƒ‚≤Æuxf«;Xv+3(K�È	\qa±”
_toÎÊm)ì§Óèä2bu»ìckOéb\ÖU49Lc’(√a”l8:Ê¢~Ú"‹Çµ'J˛¨»˜
ø
Öñj«®¢[¯P´ñ¡~i_\¬¸êaC#ÉLçÕ±<&Í_ù±HMX≈µ¡øæ0«√∞ß+Â4Ê0\qÈZbÑio˝˜÷;ëJ≥ƒàŸSÜauÛrXZ·≠¿˛‹4Nt
#ßË•Z}ãE˝ıRóé
‚\Å‚Ù%#&:ç◊!<)l"%$˚OIê\·fA*Í‰≥˙vq~èØk(∑b·&Û^·©õ‰ŸÓ(”~'nñ'∫ËˆC*ÙÚ3UÈJztÂS:Ñ!öπÌèÀ¯”(ü:ëo¡Èr∑uTC›Îs,yYåœzOÚG3H∆∑®î*‚O&·€ÒÌœßUµir®b¸^?ñ|TVÏyU<äÄÙ�¶L@AúäèmÃ	 ‹†˛à«ıóG©∑A5ìæÜÔ∑ípáÄzº‚6ˆ‡ˇÕÍêOﬂ‡0„°9Ï9}ÿUî´¨∏8€r€ùoüîNÏ|Ãàkçàì∏´~±‘˝
Âoæeéqò<’bö¢nk¢Ç,øä®í9W�∫÷‰dÒhºWE°9¿y¯NƒL≈¢e$•¿XE·1Ûe`¡óõ"Bóﬁ™˚∫˝�‰op@Ñπ¸·s±8A[ı$2&âI™Ø≈Ç_®oJ7çÊ“º¨†…®r>_°3f… !é,Ô°µMˆ≠1J6”è
–®w‚+¨!ñ¨Ü;1„ˇ?Px¿K>búh_]™Ø:¨!Ìx�G„Æ∞1œ•Ì)ÎcûD"�ÛÕOÀÜ8=¥¡ƒíﬁ,Îid›ÉÕÒØi?—BóNl«EÙV£ú;ª\óyÕÄ>tO‚Ö≤‰Ç¸9dqÔ∫ÙÃ#«Ólo¢É∑Ÿ~ﬂFcÄ28u¬Óí]¿œhsi"|Ó±[Ù]hûÚm	µΩWÈ‰?A{G⁄ëKAèCºz/ªá¸ç˚
?AÉ‰Öß1Å£Cı
VÍéO≠¯–ôñ}]l6É68´å∏_·h8—s>ùì,ÿ˝∏E»±<¯LFÙ,´¢1=8◊AµG0Mm
 #¿Ùâ†ÉËm=|Ù&‘æJ>˝∫∑∂: ˘æ
K=*†*n^R¬_ã5;_ˆ˙dÅ0Êƒ˘sî∏tmöµØàÙ“%e∂ﬂó∆µ7áYÚfŸçäÅ<|Eµb®Tà_—¯tl¢7Â.àWÖíŸÕ¸Ωó&≈µ+Ïßíü
‰¿wÅ)¨#$∆9ÈZ ºcRÓxêìMhßâSû›ù‰∫·ŸBCuço§PÜæQø!L÷™ß	Ç»"ú5WHºÀs–¬ù™(ﬂ‡.Ìÿ£—¥U6ÆISÉÉ„≥uëÖ} Ä¯å•∫d8`ÿ¡ìuÁ_TÙIııÜ=Ém≈ e'-ˇ�e”8≠;∏‹ãmíúu∆0i8-˘ä«K®OV·k√ò´¢ÛÍ!J[˝njà
Ë™Û;]Ç£µ§≈HY¶∆“„ß
≤ìv€"AfD ]£@Ã\—≈d
Ä�ºÓ◊≤ôÃV7·]ÎÉŒó~l≠jCÇ@/�äE–ı’∞krIÛ<–èâê0:~hº‘]c»≥”bÑÜ>ˇ^SR’≠»∞lŒ≈T›k&*�˛˜iWaEaÔ
ì:|∏ù£‰sïGd›ùío�>’.ÿ1^ûnM9ß˚—-≈◊`=v‚î%™aˇ¸O"Éé¡íTpW¨2ûç∞¯¡yÛ+∫Svƒ$ˆ[c¯KúíxˇG‚πÄ¬ÍûõÎräæê[˜&LÒòWmlñ%fJUEÁ¿∞««QX*zéBƒ‰5o¨˝Ê—ƒ6–,E»EüRSŒ‡ô37ÊaB≠A}∆∞nöz˚4Xﬁ∆~ΩÙï±ˆÙ 9jë˜rFÆl÷ÁÒâBoÎ3®`T∆œvRáz‹Pú√édïƒ(IöÌÈJìSV¬S`¶zﬂ-¿Iø^±W∏ñs≥S9»ÌfSwâ‚hÈø/¶l!E≠»iU‰h ı3I·∏ß∆(íµaÄæ≤ßˆ;wTM'kãÏÊPÕf70”S˚|Ül\Ä`gs%ﬁÏÍ„H€9‘∑|π#;¶c∂
≤«~|õ’ƒ§ b◊®§”æ‘ÇÂêéf}‡:£SY–Eœo)¿ Ós÷ê�g?ß ûŸÁßk..á;Ò^4ìNÈz
vÅ"˙A§ókÃ:‹†‰OËæ„Uuœt≈v—qúO·D
ìˆÆè˚T`
IŸæÀm≠≤ÆŒCıÚ®-v†oﬁsl™ÿmS8˙ØcT¥@÷êUÀá»«sRÓL¿3õ◊
ƒ¯{¬*?πN÷3Q>]Ñ¶ó%C(¶HÍº6Á2Uéo»Bx◊◊O¶Ç∑i∆©á \±’Ô◊·ØùëE¬‡MS≥Ö∞sJkM˘Ú“S„»ˇ†’R%C·tkÁ˙Ñ3›
‰ÒP>Rg›ddv˙us…HÂÖ÷Ìoôt¡Â{(Õm]&P
Ñ8ûo˝‹Çx7Ñ©Â±√”C%MKq„Q4ˆ°jÑ‚ËÕRù$!ßJ•@§"©ˆ^"›Á6y‰îºπ∑K�ÔZ1§ÔN]Ò#Ébí—h˝CºU£€ë¥≈>j;»,,µ™~wíæ!ÆrÃ@º¬™„ àÃª_]Aü{∞xu
ìDÕù∆ª⁄7ßåŒ#›√)=q[0wq˝}{õ•¬_⁄ππ≠¡≈fˆZ®Ãª=O]™ﬂù„{º_óoQp∆…ø˚ÓÎ %Æï<‹ëßç8/ÄÚ«ñJÊéΩn‰H—π˜�XKñõZÃàM˜Ô®<óD@gŒ˚ëï·~ú]íÍSgÿ1kéÌqøl˘ú∏ÿ�,@Ï¬Âpd‹Zà‰cíúm\π‚vqoëÌç4ØNáT4á}r"â¥ûÄûzâ'ZèÂ˙IÃ·!è°YàDGùﬂT}CAhµ
ƒÄ˛KÆÒ|NdÖ’¡’◊2|úëﬂxﬁ-p}rÖªπÍ†^˝“5N°\E
™êˇ‡ü_Q€õh]•§sL∞Î‹{:÷å‚cV(œ_pT!ÅıÊiRÁ˚¶§Œa√⁄‹7^7Òù∏_Ø/˚¬÷Õ3ÀÈ&›iõŸV�-SπÆ«QÅµ‘äûNuÄ%î ‰~£å…—5Â˜jÓ’ª[˜c}ñ<,ö‚¥ˇ˛^Ÿ∫%Ìa≠¬¨öÛ∞"Tâ ÛxˆUYÉ>˘:KØ«Ùéf)‘Í
÷î¶a§güﬁ∆À“iHﬂ<kÂÙˇ+åFAπ!P;KÀå∂7Í–lÜ4¥≥>–ÿ3Åüv€Úµo@'L†5õ Ôe2m˜n∆‡DÈ	�õ©∏7{é-rÙ`“ˇ�
¬*≈[~º/n¢uZÑ‚Y≠IBäaËØù;ÜŸ=“ˆ+}5»ºTŸ∂π%µæ≥ºëg	 ¶≠PÂeƒ}ê”(’Û»•Â"Jfçä0ØŒÍ∂û;…ﬁJXÜ>¢T±˘Ú7Ò’Ì£*ÙáÁl⁄�îùÿ„ÀÀìÜmÈ≤S;ÇÎúPÅd}}'Rÿ˝dÚ&€ñÒER∂t÷¢±ÎƒãQ
ö ´˘îSmÛBu§„á∆¿¿Yé0y8”∞¢áL«ÈΩb~Âë4∑"´b€∫¿
˛2,ÏÀ"	≤ä|ÁMüÂµ—ÿJå ë‰?q[’ˇ˙r¶¿PÍ1¬_qC ÕkqÅΩ’W>ÔªÒÅeÙƒ⁄é±≈Å-k|—iDÑVB„Ës�ñã∆˘™‰x±°QÕQJ÷LıﬁE7„ÖW¸LqsÊJìã.æ¯Ø&ÎπÚp◊6∆z¬∫_.9˜gˇæﬁ<°¨ª›ñà4€∞—,ó˚gÀç¥ Û+‘ß˛b$î‹¡ÏV≤ﬂ'\ÅQœ,`3˙NÔÛíM÷¿ÛÆãn^Ó€Áå∆¿nˇ8m≈ãÄSXK]7∂≈æ£¢≤ÎÌvÚ)ıÆ¬
A©µıY6Êl¨¶ùse€π÷˛óøõ!uÒa/÷°Áyˇøˆ∫^€1Ñú™h˜Ôi√v∞Ç÷ËôŸ…cÏ†ˇ4Mã»‹¬ELÑìwÙâDM¿Ω∞Eœ2'TñœûÆZ˙T√ÃöG4ÄÇm!gÚsaÊtûèV‹c÷[E˚r°dNV⁄îè—0·q†‡G⁄mYˆ¥∞Eéañ9n8Ô”–ã˛&wkﬁª˜œáA/›¸¢X2m§⁄ÙjG[ÌVM7Ùvnç£>ÙÈÌ0™‘Îoc¡ä$Ä√ $â?˚<g‹€QöÊNã˜÷yy¥V;rƒÁ˘ÓL–òD:¨ø–`Dé7#s^ó·nÓƒà{—˛ó@‹/0uŒFÛ^ ÈÕ–»»jIÁhìÕÇTW‹în™4g|WJ»øÙÓÄÕå®Ó&«&BkŒ2kÈÅdúIXÅ7qNÛ/1gÚE√Q¶ˇeYœ©8‡q/Ç;€ÜÄz‚E…”ø¿b]pL¸=BÓ“ƒÆú(C»˘áÎ5›G⁄dCLuÄ›Ì1Ù„h‚[z@Ñ´Û;vsÉ≈Ÿpm“P`?k%πÀc_X´‘c.+’TÙÚêñ¬˚›≠/ËHÇ¡—e0°—◊¬±§Z�	xæÁC≈°Væ23wa„L∞7≠§Üi•Œp'¸ü®¡Yˇ–Ñ&ËèÉK–’xmŒÒúúÆÑ(ôµLS$CËY„òÜ\à•w~± âfl2.@gGL[^tø‹
˚˜{œ–QÕ‹Ì`±ØRjåÑb&>áÄ◊7WÊL1Áﬂ©uaÕfPt≤ÇäI‹ô5îò7bÛÉúQráËØÉy}”Úä‰§d⁄^ˆ‚p9√Ÿ�sﬁ9„%P◊Ÿª^%—⁄Ç£„Y»Ò<∏YﬁzjA¥Í…ó„˝d°ëõΩ‹ˇ%=Ó&@l¥£‹ï≥üÔ>ﬂ¢$¿≤h.@%∞N>YËπ{ÚßF;¡t¶Äeà´˝Ûì«A†"‹Äƒ5&[÷Î%"JW.€é∫®f˘—Z¯ÎÆ’3Ëmâ√dâªMÔ4Ë—<˜(áßÔ—Ô5M#Äå‹–[Xà⁄@ùÎ˛=¿iMH¥;"Ω(¥X∫'0ìºENô°„é••B]¨Ω8]‡ôíƒ%¶®˙¿â⁄ÃXÓi�Ê=æ¯Zı3Ì‘ıÔà¡®i5›—F7”'7÷c˜õ<jAzEeäΩ∑è4v‡œE÷Æˇbá«πer\Cé‚©àá∂°eöóÆ√C1S3Ø∆2n–≥ìc±Ê¡	°/óåÆ˛Zè–√∆Ÿ|Gn]vçô¥|k¶æÀø¡yóF'Ûá≈ı3ŸﬁìËßú“c{hÙåNÓ'këvŒÅíÓvQ≥Ô·må@åÌ≤Ñ,»nˇAcöÁ'zìßmÈè|`Ç>¯ùné∫˜Œ
Tûdz|UÒA»∂cúØ/∑ÍKp'ò^rYƒÁ} ùæ•iÿO@¬ºDeÏìÉl¡W™=puéfÀ∏∑^ôX¢€A˛?Gj
]Ï"ßÈ≤? Ï◊x@tÊ<„§´‘ÈƒßI?¶9™¯Ó;la|P—Ûâ—á#óôÈ∞>˜i>QyˇΩPkØgYÃ5ÚDHì∫‘ûó(ñ9˘AÂhŸ¡_Cà£™ÀòËâTç«¿e)¬ê®¯üJùè∏`%µ˚ÇŸ√ÁÂ∂Hëfÿπ∫À#ûŒÆBßÖV7˝C†÷Åß≠ûΩDâ‡‹˘51k	Ü€≤4˛r7√
WSü©˚™Ã‘nV’∂Í®ÙEÑö™!®ﬁ˘™^IêEeŒ»;Î∫ ï^Èl9\:˛Xï$ì:!‚Pï«˜û9lC£#≠ãïÜ»¥≥*€‰õw∂úÍ[Õw¨€âƒﬂ#°yâÅòÄtqå]÷àÅ»1¶I/æËyz¥uﬂGªÈ[%kÆV¸!Õèb!Ï6RˇÎü…∫X"äÁªh[x ®æ%≥Ú¯ÎÅú≥XÎ(l∏–ÕÿõËél&6ï/—K'=<ö?‚úîñé‡˛çLzMÕë(‹9[T 2b#=ßa’c¶MëñŸ—kÊ#yÉåÄ•ßiÊ¿∞t5}e,â"0À‘>%ê!h58µx÷ã4«0càMYwµcu|Œ™ùÏ`-aK*LŒ78—Ì1(∫+N"k∂ﬁªßL’j˙[YUì[x_Á\–0≤+£.üúp·t>≈m≥
“\”∑¥,ù ¸—uí∂iı~w�ê„ìNÓyœœ^îVêÇ/∂øuuÿöZ;
7ﬁ!ô‚ÈaWd	¸ÛÂZ≈ìU*elMz πÛçÖŸó °AwºAqQäd—ñ?N⁄
Å†ÿÑÉ≥è˛∫0Ë†/iÜ7˜≥(´ï∑OÄ%Ñ«»®ñ¬ó>ËÛ†yW“ çƒé`mÃ¨ekÜ¨4ˇ£˚D^2\æ7¸GÎ&j´èøÀ≥é0<Ææ¥Ï›∆øé®á?òÛÈÁiæ˜zëkáQ¥k t6RG ≈
“Ω:#ÃqO∂Òôòà®-Êß†ãW
#≤B‰6äÌmZÔç¯í'Q1‰˙çıcq3~~ézË÷DAé‡2f~]$Hç‚§]yX˛LìÌ¨É2|ÔªnsÉΩU
ıÈæw‘¿Czƒ’î◊YÃæKO¿ß|.ãÔË†4…ƒ<~w∏vYax*æ˚À&Ë®∞'òs	Q¿‘/x`œ‰ÙjüÍÊêÃE¸rp éÙs[¬‹π]ø3,EHx‡ˆ*™„_ùå‘
.9ö@m¶ì•¥à¯“)&•Çﬂ†/»!ªÊ’ç
¬˚WﬁÈ82–¸GÇ¯¬L÷ÏÅTQ®F™’¯êØ∏uòXp7ÿ
à÷@®#Î-ÍüÒ·f—ÖtE©R–ÑÌuJ%¶ø.ÃAƒ;ºÌ¬`ï{4 oñúÀœxË£›±À~ÅåNeëçP]—·ÛÏwt≠≈“ˆô1&)9ù¶”Õ$˝Q®[ù◊Z˜Ô∏°î	µÙêÈÕímÊﬁk¬oF ~“Æe˘ú	Oé|„5∞ÔımSÏ¶ÁŒ∫,√
”÷C16˚[”©ÿ±Å±u±åÕ“Cí› ‡Â�¢å–¯Œ‹ﬂ´„«Ìfœà˝¢€+⁄›â·0Ω�-%£Àè∑xÓù	y
è‹ÿ=¯_]bÃEÎÙ‰L∞¶›ƒnôÇ¡'4˘jÎÍsÇ&�±X"•‘MNHÇ¯–∆˙◊õŒ¥êj&%ûEœ¸_$™§F,å∂ƒpêﬁU˙˚∞Éπ-˜Oc5Ñ‹h¨ﬁ∆™N.+2ﬁÒÊ5ícV€§„\8{êﬂLÜ]Kxf∑ÛG‚î>⁄àÓïØáøs”Îeçe RƒıQ∑ÀNm2Î¯NmÛ≤O•M#åFºñé&≥>&ÙYÿ`'ıÆˇSØµ« Ù‡À:*î”%q$âs’¸ì«ª¡CCU◊]‹^Bt~é•GÌ˚˚≥
ºç¸ˆ+∞·ç„˝á~EÏ~+‘i_á@—r≤£fy$Û#ﬁ
¬ˆ—Y∞ùT∂‚fÅ2«7ˆcõP^7˙7Z∫÷Tr
vﬁ€™Ç«˜“lÃ€Ê‘öüñû"¡&¬±º?ù&õ∏1”Ô≠YZR⁄6t¢w-2;ÆtkˆR¥"”•“_fÜÅÕï´Ëz	« ¬}‡r‚›vi@áy„rûõ∫œœ´ &{c∫°%Dotπ®Q∂∫ú/ñ^á»à]ËÈùhZç�˜4ˆ∫ù∫"'ïj'òˆÇtI©ƒ6à®%È
X–òÉ4	≤À'/älKÈ˛§Ø'T79	CçŸ¸Ã“t8Iå˝AùÖ’óÃ◊T;òºËõ;Æ€BÍ”\øX˚/8∑ŸïÄ�Cµi°vµüN∫Å!1QÆrb™˚¢ÃK(Ëe÷8Y"“w‘LÓ@ö≠$ÑÚØÊπìë%#<oôt
◊◊J·˚Ñh⁄Íd
w#Ó
DÅÙ/ô,ÿÄLÚ◊Aiµd2∂à,≠TW%1ﬂA
W=&++Î[÷ﬂfÚß∫»µw÷#∏X‚[WÙÿ>Èø∫“FáÕ”CpÊùÉsf	(bP7xM8`£®„�ÅL⁄¢I∂.∞RËKÖ¬…~zéÑ˙˘0brHœX9B˜}ÄB¯O@Ì¬æÀ˛
˙oŒˇ/òIìA«G≈€pù©hUœ†˛eûÜ1∂˘à¬«‹ÖGX(zØ ‹8ßjk*–y>˜ˆé+∫€ˇb˜Ëw©’∏vQOÎ˛ÊÎˇÍ™IË4˘anäïª‰DVŒã`)ÙQ#êëqw3GôO˛oîP0Uï$4ß F=JÇ'Bÿ4LRû»ab™èU˚@oÚ=n
7xj¥∑> Ãq˜cEöêSº9¢∫
?3j⁄ÿY≈£ìo
ÌHPmÇ @≈ô@ﬁö03üuU/÷:ø°@∂Lê¬*FÏ2sC∆?ŸØ”µñeûH˙2Ò–ƒn8£…z‡‰sl˘◊g ‹Â<Ä=òP«BÜlÍ-ù¯¨ÆMzÁ0Í6ƒö†°Ó5i]∆)A¶¬§îÃ¨fÑ≤LVMl,Q€&π±E=ÔKREk¸ì>˙N$fæR}
ã‰
≠gˆP˜(ø(®¶+á‹ãV‡ÓÉ0%‰ûe(y≠¥œ€§6ñ≠ŸtFé©Øµˆ¬JÌ3µjÂ"U3öBâÇ4áoΩ2≤Tä´◊vß©∫ãa~»èî6'Ú®ÍíµÏ2rÔ“6âs7Ôﬁ8øñ…£ñπs≤öï¿PA2qSµ±<Õ1
®ÿæÕu·ñ^è!Í"‰^U®Xö�GpòUBx38V#˛kW�à∆ı\Îè∏Ó,∑„|45†™òı⁄wfïHC.ybCÉŸõ €ú42πÀ÷ŸØ>Öë∫¬Ú$Øs|‹^[16¯≥¥£ûyÜ6E«ôñ"¶@òJÏ∑<‘Œàà≥J!∫ËòO&ƒ—–íÍiôwC` E€Ôñn#!Õ…ü›õOÂ;µ^ˆå!‚ïÖ”?Y›üŒ¥&îXu*€ÙuÎéY“–kdÙSã6 pà˚Øh/;Z≈î÷◊ßA–6j
fÑÏD_j/˛.z∑:#[≤¡Ú˛¬2aƒt©˚ﬂB˜+ph„ätÚ«¶úçZËlTl*ÆÁ'≤ò≈”U>YﬂbB∆"J“Õà…
ò£·ZêT˜¯À}ö«ƒ˛ŸqC! fı`˙‰€∆%äì%cÿ\QıÌ#ox�ßõFqÌ›l–∏_—ìj±üÛJÓÍˇLë ¨∆{ÿ˘^¥ˆCT#≤C°K¬ë⁄9ïeUœÑ›Ö¯°Eñ]¢VÊœÜ3e)‰GPv•Œ˝åû¬\ûpQ/Ç≠G/¶À1¿µ‹~€m∆yL·DÛ:ÃI]∆√M
2ΩÛ;O90yÉÙˇË_79„ë˜ÿ¿ÊO)·-*ï0[@©Ω(f‘X00ÊØ≤bLTÃz˜çjî∂U^≤Ìèú*øcêmé„	†‡"£Å≈„Dlûb3”∆Í‘X(“¿%�†bPNDç}∆Hè›Á∏{?ﬂ2ÔBø’µ´snL™˜’_r√ôΩÂR¨5l…•l)”+˙~∑Ç)éÍ˛˙pˇ;®?À*…+∂k9 ¸
+ˇlêÙé»‰9íˆi:⁄BÈ√@IÆX&H¥a◊.t@g8∂«sé§Ñk(SΩùjYπ	†Ø_µçñ,˛ÉˆÜÈjãX·ú¶ÛúÛ˚±.ø+ïC7€ºà’:Í¨ÁúK&ﬂÔSåÕ˚U{4`≠¬~MüÙxbXﬂ¢ú˚¿\Pô…:ÂíÏ©‡mU”©µ–R@¡ö°µ≥o˚Æ�bqÑâ˜ƒúó=≈˛ñƒíE\0å¥ü¿h\xù bûè¨|≤ÂßY¡ÕZÎﬂè«Ï{ë“ü¿«-ˆ0ŸXoNÓ±Ê¯!N√pgka6’çÀ˘Í÷Y>9ºêGÜπùÁ∫+”≠êäaÆr!⁄jÿ±<-lèBí…@‘µfOòõ,a≈ûÀ™–IœÖ˙�ÑúIR#¿ˆ£∏ø7F@GÕcùÊË‡‹õyÑ÷‰}9â˛=≥ÁBK˛+<E:øú7+äi∂U5eõΩÿØ,VA.&¸Då6íàﬁ{€z%~Ò≠‘H◊-BãåóQ:w√ 1n}X0ÀÒ±∂™Jq0ôÖ1ì]ø”Sr]u{Qˆ:ÑyI¶“kœ;âWÙ≥ÕˇOﬁ©dæ3v∂«π$®~Æµç’ûwSπ·ΩπËËçä

∞Jˆ,≠ÿˇ≥BnùiuIÕˆ[xr ˘-∆ﬁP„°Ì´õÿàé——∞¢É…¶¢Ånç4ﬁÚE
)·!÷?‡®ƒú9Á≈†AÇ‘@g¢`®¶l˘%X¨+*†”ME∑»ù/-ôz,l¬÷at∑N†Gdßî[i∏Œ§j9ﬁÿˇËˇtb,·ç:.	œPä”…,∑;H#L‘+™o@Ñ»I·cp)´xÿÁ\Ô∑n§⁄∑
‡À�G‘z…Eÿˇ@∆äà-Z9ÙT§6ßl¯?9/©ô≠-Xµíiû_!S˝:Í+•+˙˙ç«k≈%øÛü¥IàÎ"Ì´LY‹´îïFÄ#“Ò*÷û=„ ì“ÒFûn<ΩHô·r¬Èü<A‹l~S3È˚%ö∏y–EÃØ¥òòÛÌÚ?ys•‘‡$Ï &˘\‹4U\–gTHõˇÚÊÏy≠ËtVg·gΩ0Bo¬°
j·CBh–’∞ç+-”pÆ¡Ö“i˚:8<u›∏k		êæ1™}~ÒÓäõ]˘.`“ö)…Ÿœ!æ˜DÂK◊≠éﬂøm¢+˝\aá£Y	–Ö’≤Òu~ØÄΩ¨s€hP/ø≤ÓñŸ·¡¥î–3á‰EÕıi¥åœ#öxæ˝[ÙM~ÍªËÎë€km∫Tb9ôÊ“e·HÆÂÅπõx‰Îõ«åAÙ=8ë6F‘∆îôyr˘{úNóæ°s0‡Û¢ çè’sΩæ.¡—ñ–kCIm@5‰⁄¢vbU£¢•π∆yYuÿ;è◊›`f
7ò”¢Ê∫ı‘ßêjƒBõ&ß}Ê…Ã.ˆQÉÀ1ß:Ã„Ã`”lq/â	1ı˝°o@4áE˛àiT†¬¢#¸‚b•–èàD¶n)Â‚ÁWÁRÃ∑©ûÀá…Vàär˜±˜\iﬁMˆˇ)í‹TÔ§’ÅÒ¸ÍaˆS˜É˙<R∑€K≈öóoF8èè`˙ü◊#â-#àyrCsb˘4≈÷é%ıa;òSˇÅ˝2÷ôª~"Á¢VãÔñ
ˇìSŒm¡⁄ïˇë^:Èˆ÷¥⁄yã◊ˆ›Rö0é£S¡ô#d3P ◊`e…∆©µ;j•Éç´�`°9_Ü�π=M˙ﬂ‡•pˇÈdÑõÁπl> ÀCxön68¶6nx–]∏Ô–ôN(2πÅèJÛÏh–L’||Ì1 Es_ˇv(ËßzjîÔ»RŸ]w?A±∫ V•-Ø(£˚]™ev˘kü®zQ¨ïßlªîíkx∆Ë°é}Âß#>k_¬.~Ã5„A[Áô⁄ÿcÆ17ıgmh=�'ﬂ_E0]üÂ’Fu°¬lÀq#N¬‘"ø76P+A™ÇlktePà¸´ﬁ‡Z.ºŒ˛ PÎıŸ)ìÚólæÛ–îäËä'ágë©–#_*–I˙d,£é"Xt·4ñ:æ™œ‹ÔÓoF;Æ»Íf\¬qvˇQ1›’Ú÷ÀåY/—óÅM@*jéìÇ≤:
pÄM√˚Ñ•€”’deÎ}P3-+¶Ì7-ø)U&ˇª”‚§ÙYvıM†=Ü‡Prê∂¡∆dû∂¯ÎîÆ�$˝˙d–‘SÒ€CX∏◊[W„°º∂⁄ŸÓë@_R≠'Õ⁄†Í§ÄÅﬂÉss]¥'ÄPX“ø∆®¯õÀ·L™Sc[Âˇµ:Qˆ≥f"√E°Ó+)=§ÊUŒ˝¥åvÛÊØ…⁄JëÄËÁ;j\c´≈9YÀH
Y‡öÌ[—È;( /ò«⁄íKàÌûœü”HG€UíMÊ˜Ò’	»"π(©Ã@+>\ pñ5Nπ∑$¬^7GÂ®iŸÀ˙∂¨‘ﬁ∆∆¬¥VD€au“¯#ÓA!ıƒœz¸∏a©�Ÿpó™=Q„Y=¥kpfÑ”PeÑﬁ Ç“~rD5lêÀ^Â˜‡SÚ0à»z&Z¡Oì˘Så◊˝¸j	öŒ!_÷åwëDr"¬ˇo ≤å!�[&ÙqÜ6oQ)g∂2g—ê°µ±œ%ìÁ¯∫NåjÂr·˙˛4ç-stAy1®à%�aπ˜ûUj—)Mdávx¡éíVrq¯t‘Å¿MÓ/∏º˚‡é>ˆ.'Tùñí›œË'Ô»§Ù
ŸˆàNbü¶Ö1¡«5å4”xÁŒo˙∏≤„£ÜçöÍ^Õ’# { ©wPm¥B˙crU}|&L`$qshl∑4ä˛Ú1º_E¶gKABﬂ∞uy/€¶∞«∞•?§Â˜˙Ú≤µæQÄáÃg∞›}py∏—zõ∏«Ωµ¿IOSR Åæ'Ÿ-£ëÏ09LhÉ(—©Ö≠9ªÿ&Õ®Ï±<"ÉiÍë”ÇÈ‚ËB	d'ÏßMRé#ÄW"r∫BîÏvö'>É∆¿Hñ™†FHÅ°ÄõiñÙz
*π≤aö˜˚ùº¯=Jùº28∆î¶AÜ#Òó’LÒnÛÍå1Lñß†h%+Ìï˜Æk”ÃVÎCŒ§s8-æO©•ÄÏ^≠t›ç Ê÷˝rﬂ∫úôˆ/∂≤3G–¡+Ï∑¸¯`∞„9õ≤ Çá™·ÜÉYPF(ÍbÚ]ƒ
ö„Dﬁ 2ÉıÄÆ‚7Aøvu≤ö«[áQ˝)U5cüŸÅh≥z=ïøç@f§\ˆ$ë¢xÜµQæò˜¬Ó%búÙOtb”/÷™ô	!¥µ#nf4¢ïÁ”ÌÖò+ò�[W±Ÿî*±È¸ëålL£éÃåü⁄&±“ﬁ6Ò6‚˜ﬂnXE D.(#∫¶J)…B¿¨x%ÉππxˆÓ•x…é‡PNh“]´™>5Ë”à.Íwà¡%Ì¶‘FÉ¸˝0˛˛E≠Ø"˚w~äﬁl"
∏—œ=Âvœpq“:ë‡—±un`f‡Ú|˝;‚w —#F„Áz&`aÕËùÈòﬁ◊•°ñ'>Œí¶⁄4¢‰ªµ3a∆˘öm^JUŸ‘˘◊ª?-X‰Sªì'üπAmıK¥æBV"%T-a⁄f¡Ñ§µXxÏVY&∞9Ñ‹π»íF;›´~∑¡oÛL@ˇè¸6Ú∏�N{÷∞†u√+>÷çÎ‘Z/I~≤@+ãå˙€¬D≥2ÌÉø8Ù~º&Ù…Eˇs6
'nk%é∆ÇHÉ€πí?“ÏíÈbWMÏfı˛î`Ç¯?	πJ"MÓ¸á“ò∫Àë%+ÜÒ_À&≈m€·VÌÜôt„$ªÀ@–∏¯mT1Ú	9In∞ùBõ∆-56Æ˙4&98õURX˚'"8|»zˇ¨Œ|Îd8“@ˇ-‰‘29Zâ ê—<\êÄΩÙ–
:t
EG3Áˇ¬rã§$ÌnvL#{wßÏ◊HOﬁÃ‘˝.x¢ö,Æ∆t0S◊—lXbæµE¬Zõ€êzæ*–LBuï6“~…¥≤Õ∆ı¿ÅÓ8Ì®€Äö÷nñÍ∏˘–„ò»qÛA}‰”∂äºp8º•ÄÆ)Ÿv∆Ö ¨`Sj£O∑%üﬂÀç".›˛ªY—?!hwPÚ˜Ì!j’€i¶ª›xY˛h
jŒ“ûÃ—|VôK∞”Ue¸|˘XDÁ˘¿∏â‚ÑêÛÕJV¡0‚Ù0¶ÌOÅoì’w≈Ø[œ˝+).i=¿Nró%’èâ_”≥‰ø¢º Z5∂/HIzB[Y0¯‹ÅÁØã‹Ë˜–C?„ÅáW6mô÷2zyMˆv◊Úﬂ∫_ﬁÌp£aFWwô�€c„Ë	«C˝ﬁ…—X»„ˆwO%$…À5o®∞ΩûóîÕEóÈfÃR-BxhÎ„™À„ˆX–
˘ˆ.—•˙0È˙›¡CUÖyZi
d9[πÆàg‡u˝	√ærXz≈–˛‚çΩDÜã8xrñL|û–jm<∏«#$íR∆–¿Aé∫�ˇñ~2‡ŸW‚ÀÂÿf¢‹¡79|T¿E»ı…≤à˙r˙ñÂ	–Õ&;¸ó¢ÿÈ»0¡ïj;t∫ío.∂Ä„¶õmŸ«ﬁ®Ø‹Ö€á4Ñ«≠À.¢8rº	êKVΩyÍ,kX-≠πB^=DB5÷éd|ËzÙœPØzGt\ën»˛X	˙ÅÉñ•DÃ%dπz‹3´Ú˘ÒÀôÀJ˝≤JÄ÷ØÊr‡≥dâ
xõ˛™‘¿ÄÊÀ N9"◊I®IVÁTOv;Ï¶ÿ9fr‹∆)Âg–T6xü≤˙@Öu›~‰‡óÊ∞&”∑≤†j|	°òs¶°Ñn:ÿRf¯RV‘`™ë≈1ΩØìTjÕZexâ·¿»;tã°^ªÌ±SndÅ˜π,ã5âUÎ÷ã«Ljúº‹˝©y{œîÕÄx€ç`ÙiÜâç∆7ﬂÑ˜E·–Ô$öœΩπj47În\Y:?a¯·ÇÑøM°ˆXVØ!ZrÏØÍ{ﬁ'˙ÀÁ¬'•Æ*N$üØ#±=…i‚ Äá8˜ÏÂCP–⁄∂◊Àhÿ8ß≤¯µ:q⁄∑ÆSê¡w5Ñ˜∆©bÙ·Œ
9ÌS∑5B¥ﬁXf‡ÇÕ!ı⁄£À)eI-›ò	ævh&ß√yO$MØ#£Œ§'~úqûñã„∂¿ã&%fp-≠é?wò[ÕlRç—wû√ßhôtWB?Ã2§ìã≤Ä_ã(ù√c?û
UòÊ;M∆L!ó∏z'k≥ËuaTf¶õNÍ%Rcì}ŸımÆ¨∑êaLVb—ÅÅ—~Ed™6Ÿ∑&¶yw´˛SN=MÂt;\¢Jµô§ûF)√mcEn/72>‹â:P
∆4*¶ß∂∂p›—9
‹ÿÚP¡ä"GGwt-MËÌÁ	€êŸÇùµ˙MΩ∏|Dâ¸ijö8Ûè˛7É“ïÅ4Rìà'sEŸOàΩÎ	œíBÃk3~üª(FºcËoª2_'Â‰µ˙πÅDD˛eÌ◊†‹NRËWeëÜëFMƒ!ÇP`(!lP=PÀ∑‡Nœ�‡îEeëq•:%hÈ«Æ“6û¢&ÓÜJ—˙â@Åπ’ﬂÌöv®ÑsG}õ‹ ùÀü—›£ª·Êã@X}Q‚ír/üUøäª€∂Æ—Àeáwå,…hñîü∫πëVÂ·KRò¬íy’Üf˜ }TﬁKü}≈Œ�∂_]
‹hV§µ≈˛†^…ÿÙ4éaEî˙`dO≤0DANí}≥ƒ^O6+ªåÿ©∑DÍöóäôß ‚*%Ìªa™Û√’Ùj®jÊhh
ÙxA01R.∆ÖÊ_◊[¡ºΩæ5Ï;Røôƒ:èìhDı2´É_K`ır<3:çî/—M.…8éıKg≥T%ïÜ°Îﬂ‰8≈ıMw9Q±¥=ÇúoÒé<≈`øóà>M26 &Nsç>ËPi˜Üé3¯2‡™ã}÷�h¨πü≥‹ﬁˆá¬ØÍûZä%öìxÍò#≤—ÅænUÅ≥]†¥snb◊$¶1 πl®⁄“AVSåX¸*V˘É;∂ªk÷*‚nEvJ¸n»Åu–f{ø7X%ªı©¨ñIÆv]≠ìz®Xˆ∞=Ó^g6ç,◊ü6âØblÌZÙÇ„á!ÜË¿Ô†ÿ'A8øùÁèÊ≥˜∞•- f¡ë®.D6cËÚËrk‚ÿ'Ï‘1›øÊGvÇs“ä¸OxzÙú%‹‚Kaoò;÷oõ AW◊fºf˘1IBmmW·t±µaÄe|úì*9R�?ûr; d\˘x3Ñd¬ÿö~fã¿ç%G˘∂∑‹Ë|°;⁄˛Sãö*$ﬂ†˙´F˛ﬁ$:•MË±µ¿õEE"]•ÏßâıJè^• /œüy¨Ë‹+á›}E€¬"¥x∂ßztı+´∫m˘‰§4´⁄r° à}xë8Ù¯oVD ⁄ôZ®˝—20°ùÊíiw"!"(Íﬁ⁄…}ÛGZS”Ø"ˇUÑÒ
=pΩ%€πΩΩ∞!Ç≈¸Ú¬G°Ω	[@™¯sÂ4≤#dêÎ?¡SÓ'∫i¢™˙K	¸˛«]’ñ~∑´E Ö’æ˚‘uÊ.xπu<SVoèì¥ù¶]>C/ô´†–⁄*ã–˜vsÆÓ´ìú6ò!Û[˝-®e›´z!yÊÓlCﬂ-^/Xj+øÈ“∑¡Úöë_∫R˚-ÆF16tÓ<ß¢i#ª”PkwÀÌ§ˆ\øÛnËÒ˜,Ói´¥5≤`BM0ñÃÙ\SC°¸‚˚˘9‚6)
ÿ)’ü€S7ø¢#FQ‡”ããn8TtïÅÙÇ˘$πÈΩ%]¡nsÌÚ
}‹T4√¨ô�wÍú@∞Ω~#≤3ıﬁ|€„ÕÊE#—õÅ°É¨û3Á%2Ñy¯3ö;Æ'ÿÍLAÊM	\HëB*:Äüóò∞GJ,lSœJ≤ŒﬂÛtßÙ\y¢&x—9&ñ¸é#Nä|Ñ—ﬂ\]T<ÎlÙiaƒã»ﬁ”âC˜<ÈY¿*∞œÇMÑÙt{œÊ0˙BÏıóï‹±∞v˘…}ötmï∫0%N	Öoﬁ•9§<πWÉ\9 ÏˇN?È¨Ø<{\úE]q.É—(y¶é2ˇ¡ørk∏WLl¿5«•)VómÓ€òD-ïÍº?)ç
µC:Ï\P˘˘_}c∞'‚åájÄêË˚ï¿BB¿ﬁ&?$ïuFr—ãŒá§C¿¯4‚ÎHGóÚW‰≠æ†q_w¥U@¥55Û7úAÂhŒ‘"7>íî1∫Œk:É⁄πJÇ  Ë™˙4GcãÛ1 lBêWâA—=‚Ë–F4m$>ÛIÏ≠‚cß∞vöËÓ≠óµ€Ë”©D.ß˘·J\xµ±5˝h‘&ÜjKo¥ªòêLúL[íÄ
%»=q5!‹Òôc…HƒÔûkÕ±Ò⁄„í€ªæ9Y˜±¯™UàyÙ›ìçiVl
è4Áü‚œØ≠ÍôÇV˙áK¢∂n�∑síÎæ4f"|Äayæ(ıtÈ}Œ√%]ØÅDÁ+7=å±@ŒÀÈŒ4ú Ê◊aqÑ}Î`∫\¡UJŒè≠Ã≤}¶–‹G÷Ï¸Ï|.©‡¯◊æ¯4ª¿rZmHcÓÅ¿:\Ñ1]»À„ñ˘’eÛYLœFÒpë∑÷√ÈÑ[Dé5uF∑ëΩé#œ¿FF@#⁄2Û/A¿Z8ü∞‰Î˜voAuÊ4ÚŒÙ"p`‘Tí ˙T‡›T$⁄HïOgQû€l≥πÄI?óÓ:öÛÆî†ï¨ˆ©÷Ô{·ƒ«ußJ∫—tñcrüàÉ(Óˆ†·ÆwYcV!ôã¥≠©Ã±¡⁄±1M!äaqj9ˇµîTZ c¬≈≠:Dg~`éıAQ÷…˚+ÿôWÊÚﬁœ›[˘ª´€|
˝	M2tT;‹∑ùDTyà ‚ßQ?é]∏ƒu‡.‘y∏ó"ªOÜÜ�Ñ\ü;£â“ç<5‡‚sÁﬂa÷g;6Éui Ùh8•)Ë:‚ˆùÚ‡>ÂI˚~9õCZ¸¶∏ò€´©ve`ÃDù>›	∂_ºTS)<Õì79ˆò‹	ç0–/”[ç)´ÁÍLòpKBÛ—<¬˘òS/˝€◊g§È‹¯D*˛)õÁŒ5Gñ±3^∞“î1?Á∫F$º7ËP>á©P=“¢áêp6˘ÎÊW„ñî´_ „sù≈Dz€´¿ìàFZ[›†XøTP8iI˜�nÊ”¸Ui7%¬%\∞á‡ÆíØ’
&±¡≈6-EP!ÃÂbﬁ|DPÓW˚•Aû…R∂?«/‰Æùwµ‚L~«˝ñ‹œëxqsg…É¬4⁄NÖ’%Ÿ÷n‚•éÃè&∑i/XÍÈt;+YπB3ô�<÷AôÇƒjÛ≤aéHÀ„ì="
“5ù£.dï!´o|¡Ié¥∆Ôx€∑‚ùº
ªœπ®ﬂ;É≥ºÀﬂE“#FÑﬁ¶≠ÙW«òƒ5
™¿u L⁄ `* e@t—‡›
F√†·‹åcÉ\ôê±Õ≠@i,+(WûVZº¢ÃSr≥±Rh/∫G*Ô^¡Ævœ‰dÅÔ2ÅWU“ ¥"�9ü‰<û+I‚s»
∂§ø
hUVï/∑ƒ˙R˙Ÿ:�¶Œ~óèiÑÿ°V¶◊º¥≠»‚!ÌÊñ"ÄgëL{Wk�√∑ä¨®•é0täßòÙ?«Æø¬∂e:DÖäÃ,æõä!8NÏO\‡Kê˘Ω‰
C^fw¬
UTá�«∫∞∑¸á,|
≠Ù©ßUÚ2_{·Ì≠IY1#<ºJ÷∂BÜﬂZ}â7.ˇ_Á¸ˆ›Mp«ﬁò,“ˆ¬≈$I5ª“TŸÏ˛Q∫ÍRZ@@èÇ@«»Ñ¶ı…ìL≤téûÑëMFò‰ñMŒßÕIÎo∑^~ÈYZŸNºbõqC^è„÷7§óWb	r$“•ÄﬁmÊØd7ˇ§Ãós�Bf X¥Ç≠æº˘∂+çìãZ¬ﬁ$lÆrù¬ÒoµwBêÜ√7
◊råtºÖ◊Ö�
ôOö*|.ªnâÁYü%FdwwDìío>l1ì√>¿‘‹∑zr»h ΩÎü‰µÀ€ÇÍ‚Y≠'Ã<Ü@)¥æUfûß:¿À¸Ç	ˆMﬂEﬂ»o)"€PîI&¯ûfª	lø'¸ºê}¨	3sÑ·56çπ;ÖkÀ•˚Ÿ∑(nû.
˘‡	ÊÈeù)a`Áî1ÖÎ¨Ñ~√2Å˛Œ‚œõ*∆M	ﬂ¿|'ú¨LÀY›*.⁄„?Ç»6ÚN≈( {æJzEMÑrx˜-6˚À=Œ=çÀ2èÂ¬µoÕlK=O∏´£∞∆øÔJŸã(ı‚¨^ÒT§‡·∏f≥ï⁄÷§ä°<=Çıñ˘=5_êı¶1D1…ïøFK'ü‰K±¨».¶K{n-+ìæJ†µUY«„€ ¬ÙCGÅJÉ=ØH
ıÜòóI≠Ÿ≠…x2ú`ã/˜iA
‡¸+•◊«àM¶Tø/åçZ·:¨fÖÍŒîj]
ßˇ"»Í4_6‘?Ñüf‡£+sŒs]‘oF?R”ì˚≠"qmBû¢ayÉ#®‰«QS@jc˜íÿ‘ØCî˚äê¡IÑag¡k9Á˚Ùpñ£bmôëµKéÆÈ–Úõ∫qTO®x4oaˆué}∏^Ã[ü{Ú†‚
?+É6BÛo\#FÅŸFœÁ5áñwÉ…„ﬂç…
ı^¢∆äôËN_¸≤4yôxÆÅrÓΩ´qF⁄ÅÎ<Ñ©l¢Ú?m°Pê?ÕÖ$§ﬂÅ∞H°bªöaZóÍlm_Œ\Í6Ä¨
˘P\ÉTq@S3¸—oÇ%˝ïC‰áàêj`ôw∂5§dÓõ»ÌåÛô9ñó¡‡«m+˝ò]aß/6•ª	2…∏◊èsA*|~íÖ˝‘D]±4¬D5Këôe2“»?√(�£@˙µ1&(@¥nsΩƒÖ$W$÷
‘œ∆ıé4¨ŒÊÉA°ùíîÖï�ÍRì]«óông¿5w=dÂdÊx ≈í€‘˝é˚"Tÿ,∆ÒFÎ<‡S&*Îtª¿º¥É±è"‚±0Uâkî*ﬁQ=[ùHP?gÓj^9
Yq≤¡-‡((†g%™q[/“r˘dáC3_Y9 G¬Ÿ_æ≠vùU˘ÑlÊ∂sÛ‹aBåÖ|’( s“›?†NMÑA1Á√¨	x´À™\„Å¢J≥yKz•pœ‚ô∞Mœ˝Eç¥ÕßÂ“±	2ûØ˜8˛n˜H·ä‘0ôËL#'˝7—ûÑF1afèÀ˛¢Á©"‹£Ë,d≠⁄¡∆ﬁ∑+¸o≈¡Æ!Ô3Ù1]óúœj)nRq‚åß≈s'∆IÉæ27m�ØÕ„◊û∑dAAøEÎQıQƒÎ~o.:gaI@~≈5âÍ◊,+àMJbˆR‘ˆRñoû§Ó∫Çﬂ¢Øß´A[jÆ±@-ÑŸ2<Y›ıè…M$	Ç:À˝AöÍED“ÎÁSpt&ÎÇ"%urò∂ì/[⁄∂%ØvÏ§0K˝	?&’R“Åí&-€*∂⁄t&◊<k
+MF¡=)∂¿˝«Ö#æ√ík“o”MX+Ús©≈t˙è°àß—;◊âGÊ„˘&«7F±£ΩÓ¸/∞z=@qÛ‰}d‰zﬁ¡˝]ä—Õò-¿áXoÂ‘¥�Â�2"∆U¸òπù-~é àw<aß˘L›iã\
≥ÕGÿ:˛‘¡≤/ù∂)~¥.F+Ç°*ÅiÚï°
Ö¡6
a∑’ÇŒ÷F|ÏHT…8Nh¿êÂ˙1ïhfÇ\L/¬}3˜
n¥∆Nó†EG4ïΩ∫Fö9ìÿ.óáÆ<¥;õ
∏ﬁØ-B-$~ö…ﬁÏ√N∫ÇuÚŒdk€y£∫khê™K¸ˇ'⁄G'+·2ÖÃB5]<2Û“`p#srK/≈e«ê$û;Ÿ¡ø='AU˘{ @_|¶6Í◊¯/2ß∂åœîœØ‘PU9}-ÿû√Ò√AHî˜ÜTÍ|õú¸é–?ÙPzàûﬁ…9 p�í∏†Ëéùc|Ñö≈◊
wn^ 5|º¡–∫≤ ≈¿dÜ®i(-àEÁ•Ì5�“√ïÃπC4éùß≤»‡pè–…˜Æ©¬ñˆŒ˛·€;÷åì„WÌ_?‰Òzç¥ ‹kP1RÓÂ'òj´ÀQUæL‹¿Ò¸-º&ì/R'WÆ¿A≥«‹°‹&,Æù·Énq	Ÿ⁄⁄G∏ø9qyLS∫|Ët‘Ïw»w;„
?1ïª∞˘heªátÂK~l¨8HeCm≠∫G˛Ú‹¥èM˙tzïÈ¬‰3˛yMπ˛ˇÇ+≤N<Y∏lß˙~é™uÓp|DBÆ‚§IGcö©Áı-≥ñˆ&*Ë◊Ωf‘øÜxMÓ[>íÊ¸?®Æ[ ˛û .§≈÷]'?i#5ì‹Ïv?yå€íπ'‘â¯Nµòwœ2
ô}¶AFèh	ì»!dmFÈÎLnì2“ï´˜ôPƒá**(˜Ô!°X¿[ı–V°z?àdÍ◊"d∏Ê„{£Rüã(^FFS:V˜nÙô‰Ãa£™[*q|eEò:2e4VmdËê^Ü¯¢ı˚ªπ˙˙#0œ_WA÷πK°∏b(%%;≤'Õ`=
∆¢i¡wg�˘®§^qèzÉiÿÜäJéÔπ‰&kIìvÏg–"´†zk:u}é‡IÃ∏≤®_ÇG∞Pñ+X∞çÚ%œ›V&ØºÅ¸:˜'8–£Yé|€ÊÂÏêM›¡éûê&S@≤ÿxï:ÉáÑ¥≥Ú2ü$VùR…Ó£Ñ,SÜÉËŒçÒ–|O˘ÉkèçîÊËëíÌ|Én¸m¨„*}?äÚpÏø'¨‹¢„Ωÿ?˙≈±üqã˙8AsÛ®7ÛXµ˙®»J1 M?êyh…‹fT∏∑ò"«$‹nPÒ∆^b`ìˇ^ù1ÎàO, Ù’â‚ˇÚ�L`ıNΩ É¥«ØtÍ¥÷\≠ õç¸]à˚ä{U˚ö˙ù=Omù9G[∂ä‹ƒ®ÆôæÀ]€E≠Ú@Éwı–U—˚«ßA<ºaØ§cß„∏Õ]âoáqUxÈé<SMhØÏç�B_Ä≈€]\ú»uÁ–zñßú≥§JBúb]˘j≈GrÅ⁄‚å@Á£5†™¿¯ÔgàA?TëH&¸∫ÔyW^Ö ºDÄ,DÍ≤}âj®I6b/œúUΩF¨|p"ßl∞≈]pLˇ›∂i
≠”´2h˜sﬁÖ
Xp®ﬂ»¯ﬁE„„6Ë‚õêZpëHÈÌô≈FÁãÒØ=(,≈Ç‹∞Ÿ1˝ÓÿØ∂É∫g[bôWÈ «öﬁZÙπÊÉ£<L8>Ôí{;*!ÌiblOo	û´∑∞£5Å~îrmíàÄ)¨�-^TüK—2zò5˚w‡‰«;‘∑Âä©dÇK∏ﬁZò÷K¡“Cx]AT©SßÇÿƒj©�å.≠Ï]Xé2æc˘R÷ 6≥ÀØ≠ó.õ±œµe¡ÔÂi,⁄‰}ù.{€–°µ|‡€.”ä*J]]ÄÚgEKuvˆq¢î6©…aPˆF®Êç&Ì:i";˙∑ë˙°DS`Iﬂ=ñ»ãîya‹0F1xÎˆ˚Ç"Ö	JêjKıëŸxcø-ã
√Ã»HÇ˘®<*xøåõßÑ„R‡l˙‚úÆï˚;éò¡cˇ™#ä3_¢Ö!1‚àœqÔç◊AÓEOèüi•\‘á°PπrïÜ?(^M‚pqWù•cΩ›ßŒ·4Íjü;8Í<ªµ¬`ä„cí˘UpΩ´ùû∏)[H¥äG’'5≥=G«àW¨5ºµK™∆˙j¸ ÿ=TJ
 ñJFaÀBkø©üo◊ô}Ç~Tƒèÿ•@$®SØ÷r"c[ÂÌ¥K.)ﬂâf√ŸmNπø∂‹Õh(Œ"ñƒûﬁHp@~⁄˚C∞-ÄΩ(ÊÊ«∑æ‚˜UàUÜƒ⁄≥Ûj0‚ÛrKUÔ·∂;ùô‡¯
•ûl‚u:ûG?‡k0ï™\vv¬Gˆπu≤î	� Õu<Àéæ≠«¬â5¢¨wFÄ>òkSY,:LK~◊Ø9»£≠˛8∑ÅOêfÌNz[iÚÛÿ˚9
	§ûToKxΩñt9o\õ™¿=~å+8ª≥+¨ñávy"πYäQª›√◊º«ÕÖ´"·ñNB”ÁƒÆ,Wèêq˛U:„|∞«∑8;~`^#-˙HsñQùs)ÏiíÊ”™!ÓΩBSÓN”Ÿ~‹`ù0 21^—⁄Œ“Y”ﬂêµê!s∞¬ÀR‡Í1wﬁœkh∫√de(»9\6¶SYªËµd¸`∑‚V/¡D%ˆåêÚú3Îq=Ñ4}"Vp'›0=]µŸ.•.‹∂≥$Ïœ”ß\JEµ‰}◊µ~™Ó;≤Â^j˘ÒÒ[˜�≈¸âò≥q…X¨Ÿw»„Â’ƒé€Oı…tv3Q`kÉü‘„:¸Ùo ˛T\‹‹OÿûG<øåwTYô¸G§Ó∏/¿f=§ô∫√U©¡hÒﬂ`™(œØ∂`$û‡ôè¯u´*õ:Òl>íè˛◊∏ö∞ﬁi^˙ÂGä3$öNsé∞y˜˚ô2”˝‘«»sÕ –¨íﬂ•@ÜÏº1_˜Q}£ÄÎ'Ó‚^[Ûg∏jWˇ’‘$Æ˚Ã∏˜á"mq0¡WzkõÚ2<ÒB å€ëLVΩÈOX—Ç�ÏÇYÊgÃ°g£–QH™©Æøk≈á√WÍÎbŸëç¿{4yV>Ã{˜Ó∂bÄÛˆú’Ñtâ>]ÕÃÖµ¥1•a>}i)—◊Ü�
dÖŒNæ#®ã≈⁄ÃéÃ1{:ÏYÆùS)e“˝˛È*‡˚I¬U`ø≠S÷J›(çµ$ÿ…¯ó√≈ßﬁÏ?àI?§»vÉ»C—°$„	,†KgˆÁ>ﬂJµb'“òï¥
[-≤∞!–⁄ø+»˘îk•Ùeü¶ñëFà(∆òJQÅC§’göÃ°(ˇ{Bö≤&y4≠E'?}i'ÜÌ4∞vû<ı6Egïk*�ƒJn†ú*ë< l‡S»Eƒ'àÉ¸/Jé£Â§q:0x‘¬ßTÿ¯±Œ«†t|	⁄õ\òΩo^3©%á⁄lìÜh˛¡á:ãÅÆÊ[C¬[�’¸è3ˇvç?é’©}9Sì|Ç$˜{¡í°AR`É∂hÏ|˜ËsË™„≤«ÚÇy7Ú‹∏…¬?SÖ∑#&ãÀW1o∆ËﬂÀß6x_ièÁ°ìYM‚M¨j5ºXpè¢núö$«ë∞¯ÂI3èÎåª™≠ﬂI}ﬁtt∏i‹2éøLËÖ^æºqOÍ0˘pÇä.#»'å⁄gqÖn£P,/ËÓåâ·•T&Ωö◊˙’/∑»6éQØ“,°“Ï®\±£ÎHä„dbO~%UÖ4ﬁ¥ã‰ÎVí«·f&(∑6XU^5)Íà|º
≈I±˝{Û‘ÛﬁâÊ™¢TçØq»C)¿ÏdBnm$4ì∂?õ-¢ı∆ÚéJWU‘°¨ì$zQíﬂ~˝-JGu¡òˇıoqQÛæq›*¸+˚..ìfäsΩE«â≥:øºû>/) ΩÛ˛pI2"$·∏Õ.Põ.◊ò†#Á‰ó∞⁄:!†`îEk+„4î±ôÁÙâ“⁄Å!∂E´%4wq˚|ª†ø§≈µ ¢ºg%d≥çÀŸ∏Í‡Í˚lÎ!Óüñ¥/|ÓŸÀ Ìù∆⁄â?ŒGì¡Ñ/ƒÕçLÉü’πŒ<$\SNŒ∞ˆî˘Ö∂ÿÙ~)@ùê<[≈—€?uO„ì?Œ{‹`®„tœ€é⁄-;ŒÇ≥µn˚C¨◊U…4ÙùbVèÒ√}π≤Ïå‡ﬁÈ<ƒu/∆l¯E«´æi~vxÏË´h‰[Ò+˛Uè–›¶öü¨Àk)˙a·‘¥@Oúâù8Dó{wÀ dn‰hGXﬂ¯7â6ƒ·[2NA+ÙaÛv»≤ûººﬂhÃU&ü‚Û_î≠àòòƒ0nGm>•7¬˙√tEÙC∆ëIÊäw,nÓ]®–sUtYÏ˘©
¡-Ì˝hèTGıÆÕÁÇó!¢·Ô·˘†Nåü√Ÿ{ÅÇÎÙáæ€˛›“≈
∞Ëë|P#û˝TÑœM∫©X{xﬂ)-øá∏!v≤ö£¬MyQ!c˙q©QmQÍmEÜ–/≠çÂJç€Î2¥8!¿aß€Ë¨Øæ|@ £]∞⁄'i´T˜Î{"¯Ä˛ÇáÀJú"x}Íz±	îé}£‹Ã§í˘èº¶ù±ïeÃˇÁŒEl˚e B‡·í±À´,%&¨¯õÊˆ#”¥)L{◊⁄·ˇƒP±:
$�Õ§πé©˚.†:lFÊÊaøŸ£•gáÒÄ]Á≥'Nï]|Z≠F:*·~øÅü,û¬πôÚÇ’≥ˆ∫Á©/7g=á8ú‘ÜAù≤~π)M*¥Ôh0öy!ÍË-ÂD;N´≠PŒòO¢n5’∂⁄≥2gO%Ω5£=é∂∞ï|¶%ºßÛ≤4MÚZˆ Iı ∏Å˜¥iã7‰w@˘4ZëKß∂a†:@)ΩôﬁmeE›µ´∞ıœ‰joÛ¢OM–˘çH±‚[ﬂÕç
…öª£≈›ÚXHÊfƒëì…EÍç˜:¸Ñ•WÀ¥¶9yMjŸ<	˚üÃ$l¡f˛@∆ŸS¸£áB1∆z`™yÊe3
´ç¸S“îSéé‘<'R+.∫¿ í«µ„5˘ÒkÁ·†ùÂ¸#¸kÒ_Ê@ÜÇt0*Ø˙ïÁ9Î5Ç5ó¯MTw ˛ØÆÈ≈L:ÑÄ»Ü#iNÛGÛ/0bì≥˘‰Ù°ò‹|‡ÇâÑ^z–B(nFmiïFv¢ù‘C®eªÌ
Ò{≠≠ëÏãÚ©ã‹®;I£ä⁄JZë˝ΩñÏû“ÉÇÆ~£# ù¥çUπ≈Ö£dÑeQå™í≥‚-?◊/D*:Z˜XÈu≤◊á¿ü„YbLªº°q.®{¬[^øÇªåØå{ì ⁄Óyç¯£âﬂ/‹æ�áo•Ωñ«(Üπ—È∂y∑áH°ŒÖπÑ€Û«‘F˘®∫ÿ˚BC°ãˇÙ=¢QgÜDvåÈñÆ/¸o™NˆÃ0À‰ëkd\uÉ¶'≤¸ùÑXË◊ﬁ∏ÀB¬∆‰õ›ïï–˚DéoFÕïr°‚è“B3≠ßrƒÌ∆…[°—@œü8π)-gú®¯Á"ä∞À°S~!@∂åè6MÔ0çïòÏıÿ·#≥¸jÛ:∆√˜ö≥ZW,zÛü`çÀ¸Ê8
±Ç˘ΩüµB¥R¬y$/ıœ<çñtÍì.º=M†SªÖ+^õ!Îãùçß]@¥´>‡ÓÌÀS7ë∑8‰d¨˛TJynùÀ-û‘ÄùE(�pCd™˙7…{%‹Î∞®¢„äTAaÙ⁄0˜&Ë‚m(f≠O‘ﬂ&Íz√‘ØkÈÅd2’§;k’_:üˇÙ*´EBR´–º“îˆ:fDkîÇ_Ç∂E`Qvô®ÁÂ4b.ØÿπÜ&!C¢Áb¢ˆ"wt§¨
Õ±ãbˆﬁ<.^!`ˆƒÈ-!Å!E∑>˜[Ö‡˘Œ1ô›h‰Â9ƒß(¸•Ä2*Ö‚ò-≈œ¢&ÛwªÀ®\S¶∏‰âˆ¸ÃT˜ÀßDﬂp†4$É.À∆˜'”À62M≠Ô(øƒ⁄ó,äj&®ŒÄmRt2§ÂŸ%Vd(†ÆÀ‚≥[¶êS÷ƒ¶ZﬂO>úéH∞«˜ !õHt·a"Ñnåtˆ∞…y%Ú°m√≠¿X¯GAwWh¸.õæÄVYÏÔA◊ÕÎpäy ∫
6H· $1≈6d=˙sÈómö{Ú‘≥º]e)epˆò
ˆÀõy±Æ‡≥<
\OO|ﬂ¶Ÿo£¢`H@òã™23Î€}:#ÚüLÇ?ÙÁêE @Ã–>cei'x96ÜhQ&‘HlÃ…â[∫!h1›e6…Œ#ÉS:wU÷ﬁóÄEn»9rh–äB˝LúﬂsÜGV§	ÖíÆíÛ˛πûPûON»Zöq‰•ÍÆ≥‰—∂‰˜{†^ç˘>ŸÊdcV€ö·Î*Z€«ÊìiSa÷1
G.€6çd©=ﬁ<WÄU@aON¨Ã|[© R8%2˛ı*83º/èxÙ¥âÔÜ<b≤≤Ì¢≠Áæ‚ñ®?ÃâR∆O˛É,‰D*[ÑêÿgiA˚'ïmïmb¸`˘Ÿ¿¿+äò·HuyÃ|≠_È	Ø:H'ÅˇXﬂ˜√íááp/TeÅﬂ%�Ó#ës§Sä˘L«⁄Ytõ,∞äEñ@ÿÒ&◊	kBgmH˚Œ¿m@ù°ØøC

´ (X=˘UÖò‚‘>0”UàÀ	nq¸ˆßeñµOßÏjhJ7b÷√É¡N�≈WI⁄ˇé˚ÿÖÒ}ã='aìèâØ9ƒ[Õ‰‹µ⁄v&]Ó(Ï„÷ÌKñÉìv®º=0÷3;,Ï™%Ÿõj~Ãt¯‹Å∑ByA‡(u" H„ﬁ$‚=F≤í7∏éump#)√ô6”~xêhõNzµ%¯ßICÖ]›’P’ﬂ∏‰YÆfitf™πG¬]QÂÒWƒ•—9‹îIà3y¬ÀR–ıË·rTA§´«ÍöÜõÉÉøG’•ïfΩU@π{≤gDÁ“¬[ç_á"◊Ω´Ä›Ø0x!ˆ#Yº¥ﬁ ñ≠‡oîO— âqY:ŸË!õlÕ†∫B)?Ë4îî‹ÜçÍJ5˙ùND”s*ç}ã°∏,ò'/œ
ƒj?:ï1Ê‰˜4ÒÜI<ﬁÙaÊ+√Ô«Ú†?F
pk»ì»i(Vª∂≠9+éTo˙ 8Ó»∏˙ú$∞Ô¿Ä2≠vÉ(U˜Ω)ì™U qπÏ+Êº|√˚‚Ã ΩID◊íqüèH_˘®ÈvCs&≠∫	å0≈C´‡”WåX?cËM§ã}ñ§éï¬¸¨Ë #ÁîÙ≠ºõêù®g#ßli/,Ç\È®À˚M‘q∞µãä´W„»™Ùöï©é˛ñz^’t¡o
BŸœÏ*>Ω°∏&÷ïP≥ì>#€á£o†N˚g°Rs"$ˇ
◊äˇŒt§=úa≈i1¬_PÅà<≈á’(∂:ø›Wµ¡ó"*HçH0º£4‡∫
u˝q
ë“vl8©`∂u–eÑ–]”N.|Î	4|ÎÃù´Á5kÆÉÂ;® ÓÍ∂dìÅ‹é¸Ô2NJ-ÜÖõ�)ziöµoô"ëø4’´Û‰ã˙£õïAÙ˘˘i-*iNª‚�w‰¡‡ˆT#"BÊÊ„ò ‘†>·gÔ‰…_ü≤˙ø6QÆ8K	[8µÈQ≥0˜@ÕîZy8πN∫2«ì0£P<‡":Ô§¡ªπ{Û€§°Ñ�*£ﬂ"˘G;Ì˛4 
oùkP76ú=Oá≤eP7í≈Ë5HM\ßÙ≈I«¬«]c=+H;óh∫ÇOÚ≈EÀ∫Îl3á¢Àú3Ù˘∫Áöè∆õùhﬁJ˘p∏$•‹‡ˆKäÖoºu}é£45%∂l'°KŸù—ƒ‹ç5O¶vU˜v„
Ç/$ë||““.9‰I¿ç÷∫A—ÄÅ#˛¡/)˙ÍtÆØYX ø+ 	Ã§2Zrw[…Óè(sXﬂ"(:ˇ›ÙNUQ8˚`ü≥ˆë-ræÏ(VΩ]#€Õ·:Åz‚ÀØ≠7≤—èÎÜ‰Tßk`£¡ÔrÜ˘ÜCâ÷–,ˇäó‚X}UáôÈÙ…Ú.ô°|^y§˘‹Zó+Í?˚|v#6›&ìsïˆaÒ ⁄ñ≤†˙
«$ßÉ4⁄J¬Ô±C,cÂ“H¯ÄÎ‰NÉë≤ÖT0Ô|L«+ö∆‹åòÍÅÙ.øãNæÑÔ>§ì+Èw�íyá ¥rêD:uÿ}d√,Æ˘ø ≈—F∆gÏIÏàst‚XT?rº&œS¬êL›ùØªﬂªŒä„FØ∏Ê'Béá`!ò–≠ÿ≈¥p±‡I∏cåJi1JIâps»�Ç[ºÀ}ÅÄË∆$QKì›±v1h°X◊NMòXGxö,Ñ Ó’⁄X5í4~dZ8É¥Ó∂Aıç‚?Yœ¬ÕN	Î	m¬Éy W-ÓÃTi⁄À¢Ì±˝kπ‘ﬂÛ‚ß®8∫ŸßÉG…®@qdw≠Ä.ïÁo¯õ6∂ÅØ¡ŒDøÔƒy∑∆üÂidb•¯“Œ ÁO$ÑjDAë(@{CØD√ü`óíºU„LÆ5È∑Ë`ÅêoAbwñø¨ªJËSÛYnË˘≤Ë°√%*aôq™s�É¥ºﬁΩ√úFå
©´°≠(z«[!ı&àñıÈF±yYÚÖïœÔ≠]4»Ú≠™ÊΩ0íÁΩõÄÖ=òıè=°≈3)AÒ+´˜H∑ôIÃ|íK›ì∏⁄6èÔ(1Lˇ,cl—pS�dê¿ﬁ≥©Ç⁄á:âcgØMƒí"˙<7tˆÏmÇwMTü≈Tog»&øÍ»´ÿÕ°;-NIz7.N√ï'á]5©»ÈÏﬁ)R€˚πéÛ â∂ZüÎQ©éı@$“≈≤|ó‚‹~O,˘Ö¸”rzhB2»k‡úAf ÛU¯›ñpEõ#5¨L*¢solúB‘Î/;ﬁßè∞•ym5ÕT0ÑëÊ&´õÙz:≤‹	päO¿Z˝âV∏‚o$ªzè◊P˜-êAh3«ˇ|TÂ˘F√DdCè˚9l1©4úéÔ„ÖÏNéIß<¡¯£∞]ÍCÄc’πT⁄ªiY¿p{Kıà„˙ıÆ∑√uÆO*‡Có“V"Q7áÀÿR1j∞?xQŸeﬂÿÀô/[/.[máSÂAP~ª§…/’=—ÂT%´˚JüÔÓm¸ˆ:£$Àı‘6kBk–ÜB‚ŒíOæAÄá¥ò*o5»aP∏˘Ó†ù«û<™¶b´h˘Àô¿ÿê:ä¥O&âùF1q»Œ
.Ï§Ó¥ÛÓC%ÌNH?¥Ö?ìr¿œ"B\1ÛÉ	Mƒ_O»E⁄yjÛ»˜Ùá‰ 7ÔP��æ7(ØÑTccÆH‹˝‚_˛`˛0]˛Ÿﬁ]D*™fRÿòÒn`;ˆoÉ
jlq"
Ø¯w!çoem%t|ó¸•∆˜ÅÂ
(ﬂ
É‡ëıW(∑&›¬4à¸ù›˜∫lKj<”ıﬁπDjHR∏∑a7—2yØMÅ‰HT∞
Ïêº?˛n1Õíê6Â‹V;Ωß⁄œÈ^æt6æ+òØG"Ä~ó~=<¯ F∂!ƒãccßçÃ$ÑÓﬂ&\±ß”%∑?ÿ(Â‰≠¨¨g$Ó§sŸ3‚Ën◊L(ÑX…v’z’‰Ãaë‡(C¥ﬂæ<zﬁQ}´Í~ëûSB‘˙\�\rYÌ“™x@s.2h>)Å4Û;JÏ∞í∑%
⁄à÷^�˛bsêT˜…Õ°ùM?x◊@°£	˙ÈByÕ°¸£ºgpjT˝«v^ÇÍı≠˚∞—f
†@kd:ÚpÈéIg@ÅùMÁ}Û∫n–'~“s·◊«†…ˇ£òÕª—© A*]ªmœŒ ˚Ì≥⁄∑jîCØëñ);æùµ⁄Å'U?o˜0.�4åÎéynn;VÄø≥ÀyÁ≠xªd2Rà´òN†+Êü¬ÍØ√VızfeV9€Ñd‹áü∆“Bï„rÜÊq«á“bw†£√9◊ú^Z9O?[æ—Ñ·}"kC
yêÔÿ.ü©˛…}fÊ˜ù-\ESò«UÅ¢˝¬6ﬁAÿÍ?é⁄yòmÊ/ûÓ´€5É≥:lª]¯jD3§D*Æî!]˘4µ)&R%ø3Æ®„ƒ0Qøú¿éµÔ|¿›ÅÕ\ø¡ü0(A&√KûXßY∞.,¨ùR∆òb;ˆ¨·C∑Ú‰äÌ∞dÁ˝åê•¥l˜I»v_î˘ãí†=:ßg¥*ò‚Ò◊#±¨_»ø:ç#ÚMΩÜ–P‰zL‚(Ò≤Œ!ï¸°&¸vΩåM¢í˚ÁÜ øËÊÈÜ5(›Àê
©@$YÀ„‘˚¶QMIŸgbX=gK´˜wÊµ^Œc∫tˇEl˝Ëﬁn®IÉçTy/h˛gd«÷¬)¸"ÑøZÂ¸’H
 ≥0˙∑`Í’”\“≠<”Ωdæ•ûV¡@ÏNúK∞Âi~&�LÔà»tH)A”Êäœ\Hˇ;¨0®ß"a≈nJfÇ/ÁN’7¡ß ñ	ï9ﬂÛ«ÄË…R◊AŒ“,áw3LD≈≈W¢f®∑\"uÔ∂Àﬁ€¥Àﬂ‹Óu&bD€£Ëz¿3c™Ú›◊Õ—juN¯Sœ{≥Óc¨ÿÅ´˙=¸π¸Z≥ì¿nJß‚ÒˆÛˆ!DHì-tÃ˜ˇ∂h¯µ/!∆ïJ˛#ÿ
Ñië¶.•M'@Ö&¨}nüx˛ú√◊Ñr¨u•>Ø1ÖY®Za§ù^3ı»ÓD}[ÃEÃ3A·:ÓøµÜlµ„ÎéË&]Û·X™sn™-Èπ¿<H∆√az©ñåNÍÅéÚ’ã¨3Û6%·Ûc5ﬁ‹'KÒ$z_;	‰°oÛÒÃ^Ø∫ZíË –∂ÅßO|.dXlıjD`©øzY¿_<3öË⁄ûNä>.S√R|aèâÎì≥ÿ0Õ∏§ˇZDCî;Ë_GoÒÏ_ÂKZ(‚0Pçöti’!e‹“Ω’*®ëàsé˜˚î:+^°ÉE∂ 7Ω†◊_àYIn'∞ˇ§6ÓâZåQQ¢·˚KÑmvGJ]Ç∂ÖLT5fØ4J;_ˆ∑/ZúqW?ó«{«⁄<iÙ¢Æ%ÂLIpqÂjH~Í8XÙπ˘Hzè!h—Q”ÙÈ'≥h&§»¸Y⁄&∂D
áQÂm9·ıCC»^ÿ¯k±ïÌbEQkÑñH≥∞‹ ±ñà4„25œ≥Ê≤nC¯ÙÎŒ†π|ƒßª‚å·—≥"Ù(ÖÍfë≈(]é&£Œä0·NóÒ'i9‚{/¶%¡˜“hî<q+‡ΩÕ_Ï-‚‡ûQı”e’ƒt„-æÆyıq˚
–FûÅ®›.F⁄ˆÕlaÆ�æ”gsËºª2	´¸˘Féêí∆2
TîdôÂ»;A⁄[L¡ø√›¡�ë©|Øúi≈ �#Itr¿~&˝Õ˘r«P?ûˆú‘Ó∆‚nC<¯4<πk°âÖô¶è_ÚÛ¨òºkz˛Â„Y‚t©Nìº˜ØJØ™k{º	∂˛y(≥M¸fyƒ…óVN≤ˆLå2#-çcÒ’ãî‹4+m‡$-»È:à5M⁄–É"9(_ t¢oæ0Àif§,„'ágbõ%Í>»JÎ(ﬁπLR7∞<õ]tu©ÉÚî˚5˛0™� YJ÷`◊Døñ€Y‰·Áú./O}.Œ1Fn˙¬Ê§VÛs§˛úIºëê\›…®GÒÄÁk|�D÷·ÃÂçÖ2“\g‰Õ@©≠8ﬂ{ªZ¥Óõ∏ü√ﬂÃ6µŸç≥ÈLÕG,Jîó‡Q§fô™é»µáVqJAr?äìX˜QÆÊî‚™Â°‹∫Á.P©Æã¶JÎ∏˘VÔ%£ë«›|§#±ußRßXñcÃJ’Ÿ√ø¿∑uƒ˚˘XëvÎÆCΩ6U™Õ1t…÷Y<p)…ççVº€±%ì'!tÎÚEÿt≠™bø<*¡"≈+iÖ¸Ù¡g˝ÇƒXyfyï=!eíN+ì¢ŸÊ]pN‘´¥ÂAÿÒZ∂9ªè˜7ŒSöCÇÑ9~ø~ øÁxVÿãJÆZ∂≥Í±ô∞ô¥@Í˘´ﬂÓ˛oãƒxöÜ!:π'h~úΩs€1ø(Ç~üN‹Ü°1dß#êÉ£Øµ� o^â∏¶∆ªˇo¥´’zñm‡Ò·aÖ,¥ÄF√tÈTRx·ÉÔ◊¡Á8#:;®~Ì.J_£îÍπ*÷Au’Æ‚D∑ºJÁ¶ÒΩ£≥W‰òû!“}k!%@á§:{sK6Ω&∏º^`~rfºvπBÿ;©⁄PÕ>\ƒV®˚^0 &Í},tzûVS˝ìp
åfó?È/¢¬8Ø4¥'ƒ˙ÃôjbU˜C¥ı≤c,•ùäM+x´ˇ(«p„≈Ê~Ø'øgíy∆EÑnlãMÊ‰◊$
†«ï6¿Úg¢.ÓßÎêÕ(∏À?'V√FÅ+JbTΩ‹™;Ä/inLt<\ıºDQKΩÉh‰ŸeœÃ
∫–éﬁ°Bÿ$˘kØÎŒ~�ÏSˇZ¥ûÈz∞¢√‡-ÅﬁzDf&�ÊPœL”	äƒ]&å{üÒííö √Ve¥†K™	˛Yˇ÷	ÀÀ`a˚à}äû€Ã`wH�7_Æ;W—#@Uc§|db€xb^0‡q¶*Ru0VÚ *»’Îº/ﬂ¬}8vÁ–,∏vCC5Ÿ+c3¡≥‘«CèFìG0ƒˇÿÄãz/4u80’YIìÀ/˘+ıVõò‰æÉÂ˚ò–mè…Á∂Lﬁ‚Ôπ¿°†D∂—èır‘i‚ù∂¬™È:–37∫ÿ†7rX·3âp:ŸWóóßxõ´«{?#úZÔê;º\/π£c?ÉFeì†Ôõ≤ë∏&*π0 ªÛﬂ•è∑¢À<Ó∑›ÌEº"hãˇ√≤“YLæmÈ ∞iî.~æåöÙ
*V9Ëãhár‚à˙˛vÂ?-%–˚fPL y˜§î˚Íöº√—}È{ÈD{ıE‡+¥Åºﬁ’⁄àW¬éWÀ·…*�—‰{sW=ñ‘[@^îÄ!_ÇDÌtΩÿl´Z9o›≠ﬁoÿ|f¿‚â¥M∞÷óiø˜Ã#d™B(ª≥/∑¶qfì¶•§‚P'˛ZR@=®©ﬁ‚ÿ˙¨Œ¬®õ^é“∂	áUôˇ3UcΩíÒ˘TNΩpçDÒπë[˘L©nﬂ4ZfÜoc¬é;IÀìÆ°*®/y+¡¯9ëÄŸﬁÅº‰cQ
„%¡ †nÖòàtGVå®œñÂw}cÕ˚v1‹b?%˜«ãM√ä≥_.�V
YWÀ1~z|ÎU#ı=K∞Übvä¶±ä	˘‚®®"h˝“®Àµ‰§â¸ÖíHóUü‚Õ8≠ Né+ºˆ>.µ{©ÓNµﬁæyëJÿùÛUÂÅ¥g]ßÂ3<Å›äÈ7≠a∫6[q\ôô.á‹ãå©êpCS>/@ê0WT·°˛‚–pÒn\ÕÅµGì`{<.M'ŒÏØ˚Cw¿∑˛‹\4mË¢ıë›ÆO"6ÛjRñ≈,©mÆ}99˚#‹Iˆ¥H£ÕÜ`Ë“1^˜ ìSßf# ıëß‰\≥µh∂�j9¢u;Ì≥Â]oõ‰}>ùî^∑Ä´<nH0ôËª∑kg
ˆ„:Z˝xWÓ Ù2VdßÛja˙›M
P`©ÌºH¶›¯üsﬂ�Òjß»˚ÂvÎä∫^ôÌì:veM‚çâï©6î3
˜ˆºV√˛�{**
9K_–#Ø,4e˘T&z≈ŸÅùDoª
‚* N·€Aø◊#®&≈#CvpÏ?°D∞pß…3,˚Ò±ú5ˇÌ<ÙíY?à.ª≥%|"∆{¨ôﬂ~V(‘–ˇõŒEp¬6~S<¯8 §¨`”YÚhıÒ8'ôÌ?GÿIÙî™¥[∞RÌaÆë´"€�v‘—î„DŸƒXnôH“<C=9è}è…LÄX™HY /ˆó.—\Õ¬w¨‹bœD¥ªÿr‘}`íJ)`oË!ázá9∫YÙ˛4ÅzDµ⁄Yî!|phìßÔÚ
@æﬁGx¢Ç˝˚_T˛Y]K‡bÔüµ∑.O"ıgL‘¨ë-@å«V¬§%—∏
n_õ◊ﬁ¥<9ZcCï¸©a@[_zSo∂M%¨jÜÚ0œ>pb˛J¸-põΩZrOB≈±

yVô^_·ﬂ˙Ñ+ﬂXÄMÅ¯°”∫º*ä¯8oıÏJßÀ:íwÙπ≈p‹L®T<VùÙX:◊)¬∏Çbb0só»G«`˙£Ë=—7g„>≤ƒ√¥‘Ån©‰ı)ÃA’ı9lıe˜RgEïÄ˝3πh»G/˜JRyxI5√,:ï˘q≈�±Pv~ñ:<Crå$]&°
„[*üOU&™<[?µ–∞K_ô∫´váiv¸Ÿ£kˇÆ‰RÆè^”Æ©%ÏI⁄feÂ-)í¿ç!˝∆ûâ·/Ôú0¥OÛò{ìÕõcÃéBEÍ[*C .§⁄‡.∏Œb˚Y∆,Ô2Lˇ∂!‹vZKò'lä@?Xöé6cBV?\FöÜÛœ/Ç!géa*ÌU¶=äøπŒB£É¬
÷§”D◊bedp¸~ãJø‘ªÌ¸9MóÀ6±¥û?K31—]e‚_z‘ÊÖûù8J>Djw∆Êl«¸ˇJa≥ãLâ≤Zã#^Ú≠z‘ıØ?™u√Võ1où6,Mw%S€•≠U»o†¶Âòfioóõ∂F©É≈»√.‡E@Ö”⁄%{è…c»fÆHæÿœ‹8TX•π¡±ì8{NS„s„<ç7UqúûÒtÏ{◊´ﬂ@qhA’h◊±~!=ÃÑ¢ì¯_#N◊°Lò ≤ÏÅMÃmÍrƒÙmiÛ7£%|â‡óB√˙ÚÔ∞&7«è0˜0ç˘úi†nèÌq.	uß©Nè[â€√îu∂hf–˝”Ù;o€êIfe(ª!æ∂˘¨®‰Í§ˇGqØ}D’õ⁄ÏÕya~(æÕ3Ru|èª
N∞
hÄ¿Dˆœ˙,¢^Y5Ö{◊%£Ñ6Ñbï¯mÀ˜Æ≥ ¨ Jÿ›Ûºî:ú&∫s2∑em€æ¸≠_ôˆ£ìË|ì‹É—æ]ÍàOƒXv√<ÂC}<˙!SºâO*\‹Î˚·òå•◊+&Ø"É“È∂"Ñ˝(ö[Jg˜Ï™®ÊjË∞ŒLüÕ�xt÷◊=Ÿúµ,¶˜H;§n9
á€äÑ)Åó™e
Ê0ò…˛cÎﬂ⁄uæ ;g‰&ç·uCl‘a?vÙÉ1r˝QßNø˛ı’Ÿ:◊≠ÎÑÂç 	≠ËS!¸P
o8:"Ô{nª«7õç6gX˙.>ê0Üe≠wë˙kﬁ67)Ñz)cíË¨ı=&L{x*¢™d¢ö#≤ô7\ÊhÔ76ÃK1å˙Ê.,^°dÒ0ŸÎ∂átaötªOJÕ®Ô©1Ù\
<÷6◊,ÖÉÔœ≠±Áƒ/ë“û9äe„T
K·Y1ÎÄ¸∂Ó7PØﬁÖÀz/–ﬂ©3Rí/eepΩö¬NÎÔ1PËFKÔ‡˚íÌˇüìÇ·ŸÈŸ∑pÉöø_CK˜à"Ü|œY.3%£∑WŸb†õy‚CS/>FãgÕÓt»∆$ﬁÃÄ”zóÓnFa{&æKÄ\.oØ¶Ò¢¨®úQµ¶´ü√Êa?HoZ/Lc$;I=Ë
óÔµ?w%9I˜£h¿"‚^í‡´!PÄ@ç•�'1nö€n⁄Œ¢ëÓKK:“—âë¢ôÂ1Æ5M◊<<ìØ—∆»≠ª$ûÚ˘T◊ê=pa39˝õ/©2˜oæÊ¸≤~=d-;Î…'ÿ>ØÇ;Aa≠„ò¿|ãN‰´÷Ò{K Ç·s’Åˆ∏ÔG◊Ñ?ΩT™¡î«û
µñwÎz√¸™©E◊ıˆm`J«›N©)vb¨s£™f∫Ìı{
?ÊÔ#@Åì>ràëø	‚≤iöÖ
0˛Õ‘Å¸Îb¬·R"«⁄1“Ì>Mì^ŒŒ∫æºUê∞vıQ)†o˜$J˚	mÈÿº`0iå€=G…g¸'ìt∫’W⁄êΩ)�öïfë˜X‘àcÌJ„∑,€Fe#s{ûö#Û&k
rªLŒnGBB˚7´qô”"ÎÚ‰^,oIº˙]YçÛŒÀﬂÚÃ*ehÔÍóãÕ≤∞§ÆËefg‘LÜ´ ®æHÕKf√™tÖÒrk\è	≠ÉµPÌja)¡€¨à2˙¶tmÉÉ-
ﬁ>≈ŒˆÇò,<º	?ò3	&«“<e”Bfƒy˜ﬂW`	á®‚Oø
˛ºu∏f6ì∑Yö0'ª4jì®ºÅrµ,T∏È√JËiK.YH∏¡ÒñÌ	u,¶BÖ"÷ˆç/}L
ë}Ò_"Óœ6/L”ípnÏz]Uâ.∑Áå"·{÷nÒ™:‹•ÂFAêó\•ÒwÄ≤“ÔDÇ¿«ÒZ∫}"•G‰NUHÅì»•™O%fuÓ„Œï%aé≠»◊áµ+Jé$3˘›
ÆÎØ™˘ æõkÁÜ?µ‘ñ–è2Òˆì9.J•?
¨wæ˝Ì`TZlè¬•p˛∏hÏxŒãp’M§	MŒ˝0ÓKóÙŸÎŒÕπ‚∏ˆ∂8˝0ÎC,p‡çB¥Øí?’zuÀmpïèpy9”ú’Ωµ€°oµ…µ(∆¶±≈_µJlœ–-^~˘mÑ<$˛iÿ}∏–”Â%ÈYÓEäôW◊‰
…≤609zåd™Ó2≤∏…HA◊ëÎ|X “»^ƒ†=ÅÄÖ'Kég[>Fò(?§˘>uYÅ≠µÀ;ÖÆ0†>e…ÉÛ[´ûMÜ]◊¬r.Ãø·˙òb~;Ô¬µÉ÷|	Üåmp!˛öîNÇQFÕººÁTÛf"‘*ü2îf í
∞§mø`˘ü—ñIbQØ'ú}W¯tÎ®$¸Å’aıË*ˇ∫6ªÇ‹ñÇ∆nHNT`ÿ=tÅú–^√ë”˘'XNæ¨h¶Sºv·∆≠±p"€*O>0⁄[´±
ùrà$¸;T±«~ÅÆ5∫(˛∏2˛{˜‡£r]ÜZ+›whHU«Üç—…ü¡^ûí´óÉ$Äi¡r∆¯\àûhjﬁ¯A≈ÜHÿ“Èßºè©—bbÍ
ÃΩz±Úÿ—õ…Ü‘£ØÍ01®≥ÛÍòÍícåsB‘∏Dƒ.õ[Ø4GLfã9ç¨—¯⁄ô«ØÄ¡1_^ú{—ƒŸn(+ã∞XUËèÔÿ9yÚÑç—{ôòNuç^zR@›ª3‹◊{ )∏√,@˛”©ÚÑ„Æè°∑êÜàit‡ı≥ø∞Ø˙:≤ˆ©âjËÖÈ….,
ÑC¨ÚÒ[ŸVyπ‡e+”Méc|8>GsP∑®Ñ‡†€‚µ§,c:ôÛ◊¢!~óÑ8È�4~O¥¯1«†óC¢+ > Q:b…k82#6∂F·€µt
˛8µF’ç≤Ä/ÙICØ"óâ´ú`*ˇ∏”?äp66|í∆cc^`ºˆ¸≤WÜ∫…á,∆˙íFãîqÜ’“‚$ı≥Á}‹ÊêÇyt∑F´ß XoØk˙§tg˜≈y∞
f—(Ñßs—:£Z¬ﬂ[…ÈÅLK¡≤à7œë4L(±r•6÷®:É$C_gñô˙Õ‡]úÔG˘|›‹$úºÜÉ0 PÚÁÍ∏BÅ4nÙG	c8Ö4œ…*øˆjN◊dP¨bÀòõTØ9AÎÂ¨õL¡M@x⁄}ËÊÒ¬ÓN‹-·äùó±õ<4é‹+1ìﬂ∑à„E∞ã‰˘·I´∑oÙ4:˘§i6±n√&‡Ynogj=±áü|Ÿ$‡‘igº[LLw·Dö]:Ùp„U|Ã,”#qí”~�—Z é˛Ò∑A∏∂c`•≥Á®XV"Æ“¯«÷RÅ7Ò˘òòœüD>cÄBFoUË7[tãÈ÷3;"
¡2πaï∞Ò·®]rKtlF‘[ü™ﬂ¯ÖÒ§D7∞–øç^>Á(∆—›[6Úì∂ 7#ÔNô/Û‡7∫≤}§ëI≥Dƒ‰∂Y‚BÖ¢a;+|UÕò†)nÂÓkÆïzÙIP7UmÚu}Ö>r±Sïˆ¿�B^ÉéOCj√kv÷	õ+√V*R¶î˘Ñk˜ú"$J„≥ˇí<ZÔû˝t≠]úigQ¢◊Ù±e>
>›·z/$„i›ç\,è)#â•¿EÅ”±z‘©‹	€Ú«NF„Å-Ò}pp^K¬i«_{9–eOú≥±îE?YOkßg
—√2yÊ‰«ŒlÄÒ§Æ™ú•ì<aΩÄõ÷á°o∏¨ uﬂ›$–Å∏ˆÊlö¶ÔeﬂnO)áµ{-è¶Ω0ní§∑ﬁâF§–|eÚy0_7ÉÑoËá∫ÌÈÓ¯?œÌÃ+ I®‘˛r‡π~
@kP5°…Z~´sÉ…·$–÷D'ÂÉ|”êÖ’%◊ß Fg˝r*Ûr=™nZ
¶="¥•C3h#”‡∫√1‡s¸∂È‰©÷¥	!
û1I°ÔËÇéÖ·[6¸;…‹Ï»›Û	ÿ}ÁÍ"Ê@˝F¢zƒÁ6≈]µ¶sÎoCiÏÎµÎäº‹À˛Á›ç
õ&@
D‡…W„bô=∞FvˆdÓ|^K.â�rË7Û˘ci∏êã't*ö8trÜÓ¶
YÙôp>s’òÿˇ�+¬á˘ı/èø≥–n
w4…Ù ÃŒ$xÚ·J›lœ’õÀ|ëk%“≈qã)’/3NJœdùˇ∫&EΩÈ‰⁄Éûíºíáè+ë&ıÙxõeÌ˘^ì≈ìÀTx˝‰¸À„F∏Ùÿ†9œmh¸ƒU=≤z‰⁄è©’sºêí÷!Ÿõ„‘<˛bs∞Hm~â^Tyê©Œ⁄—5!–cÈI¡Sö0j}£˘Ñs‚GjL≥Tçl0Ñr=©Ÿ€\¸)C�gu√7«xü*›Z<u±
gnﬁ=„oı∑ùêyÑea§ptL±Ök”›=qÍ0Ùe?ÚPÖß‘‡∏≈8¥tC™JÀÁÆ◊v˙ºaÓAÚ√{ÆÔ(«1ö°"H≤∫?RÙ5O˚Nd’
3îwÒ‰U4ó%≠ ≥Nmº˘®á°≠pjK˚AÌcSˇ qÉ;†ùXÍCü;6B„�x$ *nı&˙
#ô•pñ*ã9ê„Èˇ)≠∫∫åI˚Ú◊≠ﬁ˛Úâ	;œK«ûr˜~ñMÿ˛˙€	ﬁ≠Èr®\y�ÈÔﬁ"Mó8ΩØ9>áW
äõ˚*êŒù^Ú”B‡≈®oÕÙÖº»|R◊Ê-VÚ‹æuk„Ôb;f¡Ã—èÈ!¢S€Òäç˙gˇZê\d!÷˘_«Ã]ˇ©/◊_“›Èv≤ı=9µiÜ}Òr¨u!U
r‰
ô.:8ÎÍˆûÓâ- Kîb8h˘˜%î©Œ∑‚f$lÑ√óãÙúÁÔT ∏	ÍËÛôã∏äïÌ∑Ë|≈î°ˆKÃ
µp.îb‘zyQxŒ‰qA¯¯ßdÒ◊|îπD‚°Y»ûëÊâÆxwÂÃ´&táîtIH∞_ÔXÇì√.øˆŸ‰É_∏¶®∏—¥ıIr∫ÀÜI÷"°ÖŒ˛Ï…£> 01ˇ4*s‚®nõ6Ë¯jsÆep‰CNÕSß»ΩsbÌ¬ØÔÎJTëe¬Ì<G˚€˘s—{`à=zÈ5;Ør÷Ç:ÃMÅù∫∂JÂ|´ΩI≥ä ™ì?¥°Ì"Â¥ﬁ¡jêa√á•x>∆Õ¥Ífs„ÏSÖ.+"ö˛òHÇx°p°çî∞ÍmÓà g<ﬁG7®õ 6√°b“ ªETÔPÄ√≥&v§2T •ê“Ê£?|ìZ§Lp≥ÜÃ–œ+*9Æ¸’ﬂ¶F!◊ˆ˙"vˆÍ÷±Â/∞¢∫eX°[,$.ä`-+F;bƒ)	)ùìÎ˙⁄i"◊öz8á|Ã
S-Ê‡]t S∏«*åuuÂ∑ÿ™7‰v@Ö˙mã2ØLNÔƒ`ó©i3ÄπkˇœÔ±∫úm4Û¬ûìæ)
V]ÓU®G$¥Ôµ ê∞E2Óe6F± ±`R—˜Ó€#Üg‘äıÙHEºg∑ß‡•/1Ë˜ùÍÿœôa˝ß¢;iªTÎO„\ÆÔ+|7:¡‹AE®wtüò5ııô|™Zæ≈Ç,Oó´Úû+ü√–d˙I+ü”T‘~–*ˇÌJ@Ø#K¯ªn`B
\ò+	S≤íø3¢^°}ÓB,˚‘íâZésåÔõ‰Ò‹¿ø/=∆ÜsD˚ãóÄ
≈¨Û∆eÖì2à'A•�˜±=;xtÀ⁄©˘hÍX6õ:}—ﬂ]U–t∏ÃúØÙå:bF˛(ü«
¬;í]@*¬k¯Jr^]`ö{π[¢)u=}»Ω‰'(QâV&öä±mHy…v[s�¥ﬁπèÇÇπ&˚øi£ÿuË!™ÇΩâÿ∏…÷êëÙEwÓ∂£8€YâŸ
π–÷';na›tZâ[!∫‡NìEÚ*lÃ•9È“7ırŸ„
˝„√âd6√˚¸]‘SbzX@ÓÄ	¯ŒC‘˚Òs´T1ê˚Qóµ¿Wí∏çP] j
©YÑÖQ>PäÊê‰)sAIB›≠ú—M?Ì^<åÕ~uavâ·˙é £àgë%.ÿf
ÒËSjïV.d±›={…óK.\Ô	7/¸kjß≈òûp}∫°¥IT<Û¡Ô~§Å«íÈ
wo"Gcó
—™ëÄÚË¯…Y◊æΩŒä¯c?:⁄›⁄øBrO∏ôùÆÙˇ'Ò—fyÕ1⁄z⁄îÏ¬°êâ±‰PÌ∑πô%Œlé=˚Ëpç©¡∞hˇÍ˘Y
, 9∏√IÙt(Ü˝¸0S/1ºìÎ}ü‹]ˇS>n”—¡øb;Ü%√t»O÷*Æ˝≠ì‹‰ít*?,l- —ﬂ	+;_∏[‹ı≤kÛ)€-aºBñm√vÎ`U`ùÙÛW}˝ö¬âƒËb≠KóF-r€ÉÑå´GÛiYxµ”!¶H•ß∑◊∂ìÜàŸˇP=Hˆô¨–›g�åŸ-0Á¬Õµjc6Dﬂäx2√T
π÷U1
Éh™\Ø/£∞¯Ü™ÏOÉ”D"Å-y<Q6É\∆öT8¸Rÿú¨v¸¬u√±|k∂OµÃ[…≤XºKËäÃNÅDÚå ¥ò£ki⁄{∏°√,N¢JZ§x«c]ÃqÕÀÓRŸÚ.√B
%8Ï∆ÂJ°aﬁ‹;¢1"ÍF¥¨§ú™=é) ÷AÊÅ°¨ò0˚¬J’–2ç–¬Ô°Ç‡W*∞πÅMÍz“ˆsähC∑qcˆ<ÎZ6.°ßBb∂¸Éﬁµ	L1æ,ﬂ;Í
>t√
˝5äP¢á:n˚wx|yeﬁ¢°on∏&Ì	°vi‡∑ƒÏ˙„N»)ú¯Ö¸WwèõT≥¸(bs?äX˛7l«Ñ*9«liÙÃ∑3∫]√“tvcﬁœo}◊H""±˛k"È`Sˇ8Y∑5…_v¢áO8mª≤S0Ål· G$Îá%€/Œa`G™9¢]s`7°ì!i)I† .&~o:+··|s≠Û°-•WLsÊ¯ç)≤«ÀìîsGÅÄ!qv|}»{LZ…˜Å!?#ˇõ!áã~)Jcƒ
öz¶1sÿ—¸Fv»xÜ˛√ŸåŸÒdô¿õﬁ“ÔL◊ù$9S+ È>}‹±˙±$€…¯ûπTù÷
mƒ´2E70"ÙÔ5÷ÉËOÚb>j¡>›æß)°8’a·jÓwòjõ•Ö§Há¿öË:˜¸£·^§ñcN�√j©∏◊Ÿ1√A]D/–Ï,/{lFgâoÜÎ]Ú?–˙nÑ÷π©ày
∑ÔåŒ´¢(ù9’â”‚ZjÇÉÁï•÷∫Ç‡}/ﬂ·¶1∂å≤,ffg4˚Ã˙üÜøù‹!Âb˘‹êWÌBÁ∞~¬ˆm6úÀíâ,∑(õƒ4÷OBjOTO√ö…ñ†®©í†eÕu»Ô⁄Kg[t‰ázád^
qDôõˆa;Î≤1ÇË Ø È¿ƒ-⁄y˝=D{xÏXÇ/3i)–´§ÿ·äMÿo˛:ã~Ñ˚àk∫> ;/=—XÇˆ˜R≤
â4ƒx8ÌZè8Ò∏Gƒç. qh
q”®ícSãvﬂ¡ÊÇ¶9gS&Êq˙Nﬂ“æ¿3·—)7∏ŒaTèF`hîiMÆ‘¡À¶ExwlÖ5HGÒJ¯≈∞N>°¨wh∞M¬Jâ±#-”ô˝ølÓD‡ÇÛV´%>¿Ω%BÈ{Å=„æ5 àëI˙&∑ge”2Î;Lˇ|k†—UÎ·}4„ÌîÅr≥lu#ï‚î3âû_=‡Dƒ�-z+“ø;—´˜8≠öB˘ÇQùS∞’HﬁÉF[È|Œá=ë}`Õ€C˙ä2¡E6xILÏ»ü	ÛÒXsœã⁄ˆ!∆EÖJ-œ·Üt»Ê!ÿiá4Ü'Xã7íp†n$,+⁄.vZ<)"=ÀÌ¿©Ã8∏#Áı	5nèT)¬g˝ÅÑ≠3`ÒîåpÎˇêNû‘<õ¨=˜RìÍ%öv8F∏«˘e¿P„ö∞
Ì˛Lüô¡{ÏÑ*Ë—¬nJ´˚Hºú∑%MÚhE—tØÀ’≈†\⁄{|ëäU⁄¨√NVø—·⁄§Œ?„12w0A<YO§∏”¿¿;n—∞Lúú*mõÉ¿jﬂÜ≤õM∂,…esÚk6bHcï–¸úæmÁ,KZî“
ÀMFêwﬁ�ôsÌ©ò≤L≈üÖØŸø¿™uò_¡f…≈EG∑Â˘sç›Yõómç\ﬂ_mÃÄé\™ús‰Ä¢Z;cGöÿÏz˝ÜÙ‘Ë‹tp¨±‰>ÓsÂeK/7B$∞˘˘›°Dıh§ùvM7ﬁö=XFmd^◊/’gh”b—¥jº%√Ëú‹àæE–¸‡˛†∑Ÿ¨Æ˚R!ÈíYÎÂ¸QLèÂÕsMV'«úE5zOa˙ßNõLY3¡"É!Á‰Ñ‡ }I™§¶ûwæ√»qà¥^§xÒ>¸ÿ”õúO¿Ú˛
√e+F5˝ßõ3à™J€Åh Æ,j&»Wy •∑∫èâ„~ØªyÃË&"Õvt&$àP»Îc¯∑'ßkÅ:≥¯!Ø93„b÷”ˆk£Ÿn	2yÌØåÃœn5LŒ≥1∆‹í‘ç †Y˝≤˘wwPC99»‹√S%'µ`w∏∆KÚﬂ¡iqUÚOÜ 6–A1U*ÎUr¢õŸ˛W•`˝U^ê|Rób!†êß3+I¶=/)¥Û˝[ÆD…⁄LéRø-Ü¥:.˚@≈∞ÈsAMUõ∏tÙ”lÔ¿@}[B§Ÿ◊bá6ëí˘‚ôLñ˛a–MªÜù¬HæÊá'?ºåµ◊îå∞QŸ;ô¯ù\/–ñ yæƒ
Ò`Á˙ƒ7Ï≤b,îY÷NN´â$´]zµíÃˆ3g!'ºimhéÆ¿eévrõ±muÁ´g£œvåW
ûoìÆkﬁŸjçœÅK|Z∞Î¶íS8˙PjÜÒ^·E˜ZlCí£ï#`+Ú>)
¬«â—gP2˘π‰˚ÍZû∫˛éd£î?˚Ô dù˜§“0]êrPrl¿—Û§"-K#àúÿùgnù´Æ:f¥!�¨É‡Ù™˝Ñ÷ø≤≥^ê¸πRô§åîÀ˙ó‘HMm]EøÜ^y|{ÁßZnWaØ[¯"5Ã£uÍá	éBßn^˙”í∂:,Á¸ÿ¢ﬂsa⁄yX¡Èe≠®Eâd'c°&c◊«D[Ù#c∞m[”√Í�‘YW1◊Ü\ –Mµoˆ.¿:–ê\©n4s•íÊu|M&”s=I»Ô».j—ëÇ`£gÈò∏®A©ﬁ]¶A;€ÎÎàª÷SZêÈçì2sı‘è≠ZõÏﬂÚ|_˙Xí≤Œ≤%ª4ÑÃ¢Õ∞6_V¯„
≤4ﬂì‹¿◊‰‚qÆî9ºXŒsy§0n(bﬂ
…ë∆>?í°ÁâXX]∞Äp¿ä“ø~í”jC∆Õ3˛•“ô…ÒÍ‚ìúÄ≤„¶dMˇ«©x;wÙP .À1ZJûU,"}4∆_óÓTa«¸ÑæÄÍ¢†2Z√Y|Ò⁄[W¬–§¨vLCVDV¶1=∞§ƒunçò∏C∫rQ„√Ô∂ñìƒ´i±ˆ˘_ãT‹Ö1%ºjû8Z¶„(˝≥eøôæº'ÔÒO9ﬂ(Çê§õ©÷⁄çµ‰¥p'5)0(>P)0{Ò}(ë€•¯Æ‰ﬁˆ¸‰hP"NAùnÃÿ\ä4JEû9ﬁ°VÒ√7\˜ñtBF©nW¬q˜ÙÙ’≈x‹…·»ÿåc_9u2á—ál"í*ó]bÜïúm…ë©9†Q·Øïèè?xUhŸ>zÅÒÈ†fç´ó—÷k4V÷E#—.Á*ËÃd*Œå<˜,^<l|[æ/˝≥«&rÁ∫ıü8Ñ
�è:‚¸§'÷uΩÀ+LKïôáÜ9*»-¸Ÿ»‰∂~)ˇBÜÔ€–~¸ºRøÃ)êz@£îös4=√¨Ë%Ü›÷ö•à£K>'Çm5j2:6ã¯ZûN‰Ë09"€¿õNº<R#ë ∞ïÚ≈€Èe¥´é¨0Äg0ß∆2ã=≤å“g«πËª^®´Æ›aı˛ºZ˛&™ü	Ô⁄‘ê(t”/~,$•ıæeq“öxj»∆*y◊˛ˆ∂D£U˚ö)ﬂ®{k”	Y*;I†ÇèÀÕ‚\©bæ«è&i`÷—Ÿ˙…By∞ò|dπ*ÒÈhÏ8ﬁ<≈`ª‰‡x§ê®ålœP÷x∞Ì7jÙ9\¸N¥5tº?k∏È≈HPaﬁÖËÕÀ…Çô°Oø⁄ÕË"I¯û*È+∆,¸IwôÏC–Îmöπ6@Gﬂñày‘ÒzŒ5=ﬁ‚I‘4s¬∫ñ)æëN¯7≥ƒƒóõõFmùvézáˇî°ØA∏èä_&ÓÊ@ı©Ç≠D¿Öh2Ùœ)•Ìø®ÿf⁄ÿ1DÅ{W®@∑±≥øÿ$?O	v™NÓ#Å©k\Nú‡ÉH'$√∑ZÊ	˚x¢¿±rjÏ&0˛-"ÿô(Ü|^æ¨y≤∑∂¡ˇÅ|+ÙÏåµIêp≤ß[)(� ò&ÿ];¡8©î∞Á¨©’Ë∞U˙d˛˚']XÁ†¸ß$™Ÿﬂ;ÒÃiëHˆ€ø 5 ÷≠ÔìÍ#Tm%‰&ƒË=“ßÒÚ'jÏ/îË°ø¬⁄/j	‡-Å›ÜÔìo˝í1å0)çÿÂFTG^ç9‰J%DBe�taãâe˙DË&+_D†lù£›™ä√‡~lÊe[o≈|v£�Ö�ÑÔÒ?‚Á˛p”èG8¶Xm∫O1“LKÅcÆ∆wñ#k6´ùœã¶‚ªÑY6*—£µ√^WÉI#êƒ€Wøj‹ÓhR'˚ıÔT“<\6æ2œŒÈt¬≤¶�rßxóÊÍAtÄN©IÜ8çúà˘¶$2W˚˛»¯ö·ÆÔJ)≈¶§©Â
f>‚ T I≈O/õîŸµ∆∂N∑ˆqÙFÚqz∂ß9ô^y¡&ŒÂH}£ŒÆIpÇèˆ0»«®7R˝8‚Õè‚ÍbŒì√'Pº;:√ ≤Ôë$öy≥´JO⁄tRÉçΩ.ØŒ±KTéiì2zÜ5'âTækzJ	°–PÜÑ*Ñ◊7¯’L∏ÎÀÍnoÃ«C›˜K°º≠Xß0cga√O≈Ÿn—O›ÜF5W{7µ3J3Áu*”ÿ5WXûàd3ﬂ‰hÓÕp¿à:j—ì}ªG,G’“∂MàTH¨F˝ÿE◊©äÄﬂ�ZÜŒ ]©˜˜TûnÕ£(¯Åä«¥ˇ

˚‚ÏS´tIﬂ ﬁ≤ÃÙéª*ÓóhÄ∏I}#àÛ¨÷É%˚®tKÒœ©Mç´FÃº2ÊÖlÆ¬°@˚˘)EÚ¶b«B‡›SsCÜYdhãåJ·4ïSƒî¡SUÀ≤K!
îåZaua0ÃÇ}<Z'¸B|äAÜ6ﬂÄûëÀâ—Z¶PÔÑUŸ2Dπ�Oöu>HºTÓ¬
Ú:i≤7_≈àÃá™“{™;(%¶⁄›?2MïÔOŸ7ReﬂíI˝+ËÓ…±Æ,9<-¢wâ}Ú¯BÖµUjﬂ$ÉQ
‹P∑'
Ë¢ƒòË+Ó£‰cûˇ…’AÖN˜"≠z,ØV5Óôf‡íÔŒﬁ)iß¡¢"«„>™ŸrÖ:ﬂèç≈ª◊œÉ¥÷Eç1hÌ¸A˙µ~7ä¨Í‰rìŒu˙:Íû*›b∫lRËùÿπÀnˆ&€˙]`˙äÇ8ÃûÜZï‘-\�˝3Œj√
}-U2ÀfÎ-•¬ÄonÕ¬U-Ö‘˙>à&∆˚ﬂE
—⁄{˙it]Ω÷∂J»àÃ[P˛ïƒ¬ã∫4"1≠ØˆÉÑœœï∑Æãb·ﬁ`&|Å=Îc“mƒﬁ4¢ü~£è$-
[V•‚«û@~È÷g«ø]û¢Û¸Jh≈ñÑÌ 
6IŒ 4Å€ŒîQ\Ô3T›Î›
æ›mŒQE≠Rá|dâB·xI∫XJ•ì÷ÇGé◊Eû+VVÀ0’˛õÓ„áˆÿ≤¯‹©¶2.má%Âß5*Î¢çÅ?4≠û8
jT∫HY_Ã!â£ñâyö≈`SJ…Ñ9Á38‡ÖÈ)vîú€ﬁ©ÏŒ<bêˇÂ:ì≥G‹8ç˙›§ˇ±‘Éˆ¶˙G≥◊¡åF∆¿0-º:PÑ∆ü_[ò†ràº}(."∂öŸﬁCΩÃcù™¸±Sëwg/t¢s1|^§kFœŸ]ö£2˝.¨TÌ+ﬁJ.Ë•3ìO…á'†¬æ˛uäz˝êÿ˘ÑjpºÜ
“ºãœëoƒ=u·z]àóÿiÊ˙ï“ùåX¯wΩ<°:HY˜ €œóîÖJI¿+¬uÊ◊át˜æI”√ÈÂ"†tiÜÙD"€¥ÔÖ9~˜)⁄à&xóﬂQO√EuÎå5®Ô†kPÓ˘NÚÄô$‹‘D:,ûÒ&^òõ{˙I∆MÜπﬁ˚F¸'ΩÒé»,ŸMÊ‚Âÿñ@”≥J±)%:Ùû0
å÷.y±ìî%†ºM6&gë∞q(I#J∫¢Nº›S6q™"Öd3πŒgSv�W7$ñàÚ◊ä;p  �oõAÛB¥òq,sÏ›<Ôw†∞‘Â¬∫⁄êh1?nKë™¶"SΩO§•FTø±Øµ!óo·êK�?Òÿ'ñãzE&f†ñê>0Êíƒ∑˝GB^∆ßˇFè�É∑yÖÀ
πú‘=≤é&<ﬂJ#Æå	‰⁄œªÍ∑{Ü˜P‡‡Kÿ#`Ó†ãEm„
At!L™ã_Ñ‘@©ŒÛñπ‘€√EœhíΩ¥s§Z|Åò™âhŒNõ»ÃHÖ‚¢∫ÂØó;∆•∂E‹Ó‹~ò¬’Ôò0ù‘(†Ú¯WÒ?K†VÊ:3+⁄4ì¡öYZÇldŸÊq}ÖÔ∆¿EØ® VO/Iã’<¸©“ﬁb≥ˇƒ˙Ü7zêgÜıà$ıg:ße¢
≤ÔH2Ä±S+ÈœhaÓÿS83‡£π=É√øÎ17F∫SË[Á‚œ÷.yÚíÍ>dKÔˆôUj¿2hÅÒLù±ôªl9äl‚ØÈˆ¿(≈Ù˘°≈{U…⁄©ßæ¸ø|¨‹Ü∫∏RŒÏEçLc˚|Ÿë©Î‹\êxÆé∫XÑ�±•©u∂’‡rÁ»sˆ-‹’ÔÂk°W„µtîÖrnÀ¿ø˚‚p€n‰ß∞}rMz‹><Œx¯ÇÅÍïi≥4ÿÍÇ˜Mı˜U~¸ºù]ÍŒ˚>˜X-i∆¬ ∂ìÆNÖ ¯™ﬂ.˝l3vg*Ï“Cm4y÷Èp iR�@èL¥BÜÈ\*âÏÂ‘rﬂÎ»BÂhoVá®ä’í«s„£H˙;ìèﬁœcÏúè33
 ïù|9C¥S)ü`èXbkO^4Ù5.È´ÖM»0r?âÍN_‰H∏≤Q€òZœMÙtÛä¢∏¸Û÷ﬂµ
‘2ëÕè8•e,>∏Á!¯ÉœçFß€
Ù£:X‹mkG>(y®y‚jªyzJ…±ú@çô\≠8ñp†ç÷µœGè√îåtvÊØ¨FO‘Ø¡ƒñˇ˝∏A=ûOæƒ¿kÿQ;à:÷*wŒ^¸
√·,¯≤P_Î	14à‘ÉBHïïÑÏpuÃ¢⁄>Ôõ∑b«Ùö£r
z¬/üuŸ+ Ï∫z˘rˆ}ñR¢ÅVMÇˆÖ¿π Qøy´Ñ¯“uÏmÀOS¢À*„Ù∆U<æÃ5
Tq∫ó"ÔÆÈFÛπØˇÉ4≤Ë5∂˚9≠[öaÁuuùs£9Êé#YƒBm˜DÚFf0]F≠°¶DTû °∑ﬂ£Ú∞∑≠>\˘�¥}8‡q‚â≠›
Îñzß…´´+4G/%øöZÍÜ
Y=b4~%ˇÁæ°¯?É&˘Ü∑Y’∞~®©¢#0ì »Je†}ΩäÊV≈∏énOW”*u—8%rLı4˜6kﬂ3∫ÓÑWøMDrEßª≠∂W≈≠.eÎ§
¢˝x)ı‚¬9Gy5¡àÃç¶Uò¸GæK6g˘SnÒ»+ =%rO^≠I|Ê‹oÆ«
6≥◊É[ˇl�¨ØÅÈ‹l∂THé=Õ€9‹{.•öÙx
åm#‡f"e¸ù7˚^“ 5F7ôªs_Œ Ô$"˚Ú§nçg”Xªw«‘ ‹!#ò2»>%»¨\+Ç £jdÒg¯Ö1ãHÁÃ∂f'dNbŸÈHËß´ë�aÅ∑éñ,ƒœ±€ïYÍµ‚ö«ïùõg;Û0ﬂ1êP?∏3≠•∞p†Kû)'?ˇËŒ
F,ZH@9Öû·Â0ﬁ0`/°VÜ¯r®{a–-ùu √’ÕÃÚΩ≤lYt˜ä∑Âì^·(œKÃD-ø'Hˇô˜,ÉÁÅ”Y€¬Æi!.À±úÇ‰ñH·!SM?aƒÛ‹A∑ eÒ=ï_èTfFVo
˙á˚ƒ‚≥o«á3ø fê¨´5¿Gº9"¬»uû;≥‹JôláKÑø¸b”%}M|‹∑·™ñg{∑ZL˙"¸edò+»lkRè'5õ£ƒoz@0z!´≠rÑ#%yV�3=ËØTVa
J¸BúTïô¥ı°Z6ïe¢Ávƒ"‘ÿMM6»#ò•ΩÅg∆«b ‰k¨ÙcÀ"bÅ¢¸B€ÚRIH—p÷TsƒâÿåÒÅ˛B°Xπür»sîç`‰ë&£¯Nöuo≠ﬂ∂&∞¸nﬁƒ€÷�gí�¶íRã2î´Õ@èäÖ00Ë∑∆aºbﬂy_Ä#±ãæªGÑÁÃ∆,_P∆Ûön«‰D Ñ{ØCTÑÑ™øf~œGÅdÅi{Sà	ÜÁ/5è`–€°'9Ùf"£
L»!π¥Ybr9ÌT#B‰∑∑©>¿#Ú8Dªm&nÂ<à“∂]Ó÷åÕ‰GZ⁄Ÿ∏Qˇ7ˆék
√L~mê@Cùdü â∂qﬁ“2+ê«≤znÀ–(ÑHüÍsPAö'Ù÷∂ÿ´åÿ+óC<-nL6(%h|¬‡£1√Æ8JwOF8Ï-’=s@ùÁjª	™aÚπÁ!≈~ÈØ‡ñı›∫mE¡K*?µyÕ+#ÁØ+ñ2e˝äÎ$ÂÆl~OlEΩ‡-ÿ6Ç,˘≠≠±WË¿èÚ`âàtªêä ë√∞6*—Åx≈n
6�j,Õà4Á4‰@Y,uaRÇoç»=Õö6ëjò0ñ;ï˝FnïññÁÔLï1ısL∞Â(Ø√'ˆÃ^kæ£Äî@c¥π†nÖÀ4{–π	›~�%9çÒìﬂÊÀ”iÛ¢DÀW∂tß?´†b4ˆ…@¨LÇnfØ2]∂,8Œ¥Fé∑ù}Êˇ8∆≠23ÍΩnı6mîã[sûg4ù:>)¬‰Yè\\=oÔˆ4ò
úÜ õõÂ®≤#N√n+øàQƒÚ>áov∞˙_}E˙€‡íˆZ∞Ï^uMrÏ∑ròë°`ÜÅxµ}NÁ√¯Y≤U¯Ì49XÜÃﬁõs^Ö;+_b
uf0çÚŒï ,◊O_å_üU£º•¢k«[≥›Î∏˘2ÇNÌl˝–Å2xŸÚ°,Aplæw◊”=IáöTÖÑ˚Kz⁄gŸ∞[SÕI§„ƒ:«8~CıˇﬂØÿ9ösÌ c}øßYX$∞•ŒJä\Ê:nr≥˚|@÷≤◊ÿ¶_œ…ßÍò˙t˚ØÏ∫ñ%ˇ¡ª!•ôÈˇ„»Õ»}Îû‹˝æ/ùÉë R|T∏fl&kêÇ≥hûGÓ≈ﬂ3ãÈÙQﬂ⁄aÊ°´Y‡çß "∞†%Œ/[¨¥ë+q¬z$âe9±&û1¿ÛZ√+û’ E˘‰Èú›90P£ÀsÍÌÊ
ÚÙ CVÕQw	Ñ¬‚±p⁄-Ë~Ÿäaã¯’H∆ó1Êk>òFßn‹V˘™3∫Ñø¶…vîÍ∫LÍÀ@SÑ¸?1˙ÜAÎÙütóŒWãT˜¬ë Ωõ˙ÀÊS‹ÚBπ=ñJŸÌ‘
[luÅÆv§ïé´ÁÆó('ÄÚ8mÈÎ©c©∂∆Ô≥§6QØ€†ÏáøN„õÈËÆl‹–øQ¢»ë£æÆ:}-ﬂõI^u&ˇDΩ≈á+¿B¡Q∑§~˛zhÄº˛ùá.f=˛ˆL gÏp|˚_V*Ô6z)Œ£—®!Zøˇú¡(7Œ”†1:R…e\†_<”1˜◊´¡ñQ#ÂTgÆ-“rõ_c*DCbΩlnEU∑ÇTâÜ¯6U∏OG‘_Û6¥ã5EÙ»7øπ€ª¥‰e=E~Ùùéèùﬁé∞À
}æˇ„»≈öí›èw/ﬁ™xhö2™™«â¿î,O¶™ƒ<fdıc™P•G•¨¸ù9ù+8≈bFqÇ°*áY[>ñó{wémúâO˜˙e' ¨.√ÛDvÉ\ÃK‡Å7;∏Ié
\\@f∑Öﬁïò§S†C&‘πÚx:éûçÆ˚¢N∞œÓ˙ΩÿºO¿<c vHú7Mˆo"S<vîıS∆_Ó2$˚ì^á2ˇ
=`…wö4˛vï=—>è$äX˘¶¯ëOêàbˇƒrÏÊp∆Å.òìI_Ì∞¸ÿä#ºƒjÉ';Uöyw˜Å¥ê,ﬁ',ÅÙm˜π®ïÖe1‰ÚÈ7ˆwnIÌ=ª0µH∆ƒ”±Z9S^Z�v§m]k4y®ø}3∆&´f£e¶`ùF“ÂØ@Mø �;”mWùFﬁ´£b8û…z-`«ÛÌrMVWËìΩÿo„UÓŸf¸`œ}ÚuæÇ˜6◊n•ÿçE®†‹#ok™ﬁ$≤Wñ@	V®>WÖÂ+÷˚ºÃÅ∑Vo0§mÒ©ºXBƒ'uh‹ß¡6R[y[Ï ËØú∂lúîà
ËãÅˇå!t˜ù¬«ê¿WÈü√Xï.a3>k 8%îp+‹◊•.›2ÉßzGC76G¶ààg˛C5MŸ$¶%§†£'çbÅ¯Ót]\9É]ûâƒÁ·hèo‚$¯VF<ñ©›dÀ‰Zøt[ü…X•à»„‡;GÀ-
ê’2—C]¥Û≤uØÕÓéñN§£îVÿLÆVPérïóD*OÑ‹Ñ2bÓ>MﬁÎÆY™∫Ø`ry/dÕjup≠nIèÏ"&uÃ◊É«uÕã3pe¶@9–¢ŸÊ¶rÁΩÏ⁄gÚUF–?	¥FH≥%TÊˆœTmôƒS™7$ArsíÜ]∏ÒS5hüùQò«P≈òÜµJ_ßqDóÕq›E±bJÓ¸R
0
¸`b F˙.CôÒ´›}Á#e¢R%x‚€•≤πÊ?R|$ßQ0ﬂbg≈ä≈iK¶>É◊/ÄUcyñ¸¬˚öj.~à∂Gﬁ—ösG'p ˘ªÛÿ‘DΩ9D0åÂ¸°-£fÓ™‡]) b8	
Œc´$À∂ÌId2ÂÏÒ⁄E·S÷ÜûíD\Òë7w@ÄmKËh�É˙0^�Ëç^BãX‰
œçÿ˘kÓÇ¥ÿOë+,#U≠RTRRÊI®Ø hO`ê
Ö± >A\p∆ÜtõBZ€Iì≈ì…î0+›Mö&÷gUÛ˘FÓ∂HM¥J%‘æ8“4∞XÍj…$VŒB»N≠A≤¡∏©Ù´ûﬁ·Ò≥¡åãﬂu<#≠ä\
ò|R$—…R
=»c
©N,nzëÏ;Ä\'yRE” ˚øKô˝'Œ¿ä0x¸C hó>ß¯æ¿yÔ9ºî≥∆}{Øwûw“P¨ssÏ„h}0πA*ø`Æ‚Ÿ ¸Öˆ‡Iíÿ#ƒ¿æÚÔ<V*É‘Ÿtœ>&TÜˇ†Ú™ª¸ïé&®Z˜QÂ¿ØKú*5‰±gTœﬁÔƒêyhµÉ—pWi⁄}ü¢PÈ< IÒ9>·6æ…É" pl‹ñ¥‹µj”πX.íÂ“{Ør Qìä3éHÜ#ÓÆÉOéß*|p£‰d0
äs◊ﬂ_1Àç^€4]`†j≠…fO:≈J-¢ñj¡{`R\
ºn^2ëqÊ~‹T˚rH€^õ◊y&*hÀò2;&l§Ì“)œ˘∞=Ï‘˙®ÊÎ˙sh*∫éqßª·‡R˛'ÆÜ∞h•“pÇÙuBˆ3_)±|f!,¶¯Ìm¨’⁄à¶‚(v0
P¬X#}§dÙ∂â&Y}«À+q£«\‡}„ŒÜŒNƒ=—g‚Äú£1]Ê∞°lGÂÊ[Ö5~Ó¡¥‚ëÖΩ≤úPn
.‡9 ÛˆR;—tZù‡˜∂≈(‰Ìï≤EÅi‡lñπlNPÿè±Çç$O:Óq}„Oñziˆ›ïrß›¡ü{å@%ÊÙm_∂Ú‚öˇy´Vk7˙¸å5“.úY∂SâÄIΩPã‘ˇùñØõ�Iå?(5XE¨KHíglN#}°pE¥t'fNk/�gg2∆œeÍG∑á6πRm|„9;x|ïnÃíú ê√Oˇ¶á·scQÔíjqs£w⁄÷˜“£À”é£û
0ÌüøÈ[≤…ñÅÊI·‘N	¯ïµdˆ¿„]9ˇï>dΩCëõïıø>ùj=\D∑?>À¯◊eóN`ùmd§—z
†oÉ¬WÄ_÷$"√‘*≥˙Æôd"òJßxÖ.A�◊¿Eúı‰ói°!G≈”ﬂçßÍÕü‹i[àÄ3áz˝å˚J¬
:J8E7©©uÈqëÕ? nK»∏r$2ûÔ}îh!∞‡w¸v'oÓfEq“ñUxÔ
jÒ-”0Œı∂û8—9èìi@TÏT~√ïb¬≈@ÈÉó∏˘”s¥«ÊÒàGdCÁ∆´‰wéÁ9÷¡ÿXm†º[â$òµÏæÅÃ a0ÉF&\ÙÜóª(∑ÿ˚UÓ]déÔ÷*[¯ôåÛKd<_%ø¥_È/ƒz\¯Ï«íä~Ø»2=ßÀ∑ÎÒïÀÓ∞Û2o TŒƒ»sˇÙô‹Ã÷BEKÄ|p¨Í– Ö3+T([Ÿ∏ÅâNÂúµ◊lıı∏G,ç{{#F©°∏nÃ\£Õ{d˘ {^îFe¬Ú¨ìQ[”ÒîÅvZÜ¯∏ÎúâJåÓ2e5gÕ?Â)êÄWÌ±ˇÒ"œ`pp9üÿ4Œs7Í(X≠‡äø∂c÷¡g¢∆√ÓÄãæ†ﬁe√¿≈Èœ˝/’&L£
nÁ0÷übYÑp‰Ï(P™	´Ù≤€ r™Lá¬‹Hq-Ä.(ú≈~‰ ÕAY::–◊zÏÈ$zHï{ºk)˜d…÷ ˆJ°€}°ûM2¸Tˆ«†¸÷^◊≈2v±ypétà¬^Úçï7]≤VÅ‡ËZ≥ñCöf#ÒÙìo&S^Jo2¿„ÃlË˛T‘¯x‘ÍzË?GYﬂ£Õx1l˛K∆î˘<ñ�Ñ- _<[D|§≠LÄörÉ√g'¯CÕ§<ñ®'“b$ß/•Â2”n80√/)π2=wtﬂk?‘°[:-9œ†=˘‘°KiÔ¡¿˘Wˇ˙Ó?¥[Oµèãcˇπò®d2=´JQò≈ô_◊FÔ«Åˆ¸Eé6QÈ∫H¯ïR©Ó‹.)åjë
Vyô¿_ˆd*ﬂ˘›eW≥ŒKÎc√∫¿∏E<‡û6/ŸÕÓÛÔ8SA◊^~‡$Á%�&Ñ≈‡Su©Èú¶
≥í÷"≤î¬ﬂ7ﬂw?ãê∑�«ºJd˙YqòP<ôERﬁxb“îm≤≠KÆ:Â)∞‹ö~∫OÙ`ôàÖ¥VÆVÍ2∆—ùB'Æ◊^]ît∑H�1˚qø~DƒEπ3˛ôﬁ`ö¸(º$C§`}¢'ÉœÀ‚tqYWx"¨sG'»æø≠„ë±eÁÏArÂ,:…›7ˆ°ó{¨3∞hv-eyèVΩ‰ã:'À1RπäÒøfˆﬁóÃ.'TÈwë,Û™ÔG€è-¢ijLÅ!¬zﬂ3¬SˆêŒ/Î¥nY‰”ä<–Í.Ü1÷ìƒüNK|b�ü(8}ïø4¨›C ¥˘)Ö˝ºrRô™A˝y)ê`K◊óñ˜0±)N.ƒ˛ÇOÒPXÌGX"œPÔ|äX;kÀ9ˆÁÅﬂXóÙΩıπÜ?“a˘Ñ@;b|à'3nç≥ŸÄÍÌL≈h&¸‰´Ys?≈ã›Cy˛î7ú¯àÉÙ˜Ò˛˜Ò≠˚yïb{e±#«v_P€,«gÀ‡ê∏ãÖ¬Ω±í	ã`ééV.„	w¡áõ¬≠àÏh∆∑ÀùvM)NEK¥bû«ñ|πH
îŸçåÈ è^]Üåﬂåπtî¸â®g!Ë)ˇ˛-Ê*û1F”_Cö≠ííÈµê<üR#ËÌ“Ù…ozÜÍ>/±ìˇù%Ì“\Y’¥›Î∫˙˘¸ §IOxGåtﬂUguû2…+µzS·)¯˙8ﬁµ¡c
±ƒPÉÎrÁÑµ¯ywØ7ˆnﬂ(¸†ô«ß&vÎ≥©«?ˇΩÖT	©e»Q|™(Ù#Å|ùçÖé…Åuöª£ëÊ˘V%RïzˆËlÑÊ£Gbü÷Æü◊xN9–¯1GkÎ@˝~ÜfÂük⁄¨EÇQ«Õ–K±áçS¨¨ãK¯´±jl¿˚ôƒŒ†Öú‰≈Øî>1+Òf˘®ˆQâƒåzÿ´†ÔÜbeã{Ë=íÜe§ﬁ˛í‡”&jú{<%PôWÜ® ø∏µ”~Ù¶L¿H¨éqüﬂıu∞j˜|´Jã∑úÈÈ∆ëü∏2ÓZ˝ˇ¯¯‡¶ò$D<•ÍÈ”2 vC£�‘�—ÙÛ	å6Î—ê¬PFâ[˝$›¨{Ê.˘m»Ô$ÂÍºk<°'J4ñœ;Ì“Th•En‰0Øüõ9ˇè›!2Ì9"∂∞w¶≤8:'»ÜF∂Ò}Q{l/ „Mˇ‚“3f˙1|&˚1§"π%+πæÅV„\“7E¶ãìø‰ø≥™S“Ô1Ä¿Z_J$™ˇP™“ÌáTOPºy∞ÕV∂Ñ∏^πì ï5Ã±Îr4!‹s»b?÷Úbøîm•*”w¸K¸=√OJˇæø¸ıÒß!F“#˙Z9Ï„◊Q`˙JsΩÑ+4ËÀ¨!¯�!÷º7h<%HÒEÎL2j≥c∫QR®d+bBæ@miUÃÖI`k„çi?ÍàŸ¨Åx)í◊B∞Ï¬Œ\ãé∫ÔbÔÛÃå7äv-?NUÿü¶Œ^∞?≈ƒ¿C#∏}àÄy/:ÌÄ~`èöÅ xM©æıjß(o(Ø”vˇZmÇ»V#æ”kÉ∏,–Wˆ	@í!0°Ï,~2>Ä≈lh¡Õ–
πè ß≈∑«J1x´êp<⁄·Í⁄8úßÿ–º(uSWπx˝
d‚Õñº+ºº+⁄™Wâ›6˝2Á5=íÒ58ê«Ωo¡Rö–˜⁄lr#Äá‰«∆x©Ä�¯~T∂Ê!†W^Òq™ôJu£Ò{ôÆJ\ÌOƒ˙3›úÃ”=Rà_Ë»wh}£AWøˆÄ:2ó }St�Ùˇ‚
Sw∏pÇπ®Ö•å‚≥Õ0&_ƒ˝K	û
ÜÎ´T@D1qrN˛¨≥e‘ﬁœñO«Á∫5(ìV{ûNTK˙jS%À◊L¡ﬁ1ß’≈à¸»d~LÖ ∆)x`Ùﬁ3”m™Íî6tQ˚⁄b'Å>çlx÷W⁄+‡®Òª∑¬@¬\ lÛ…í}®P‹LõfÓﬂë&™{Ía˜(¿⁄ùÛâ"ù—œaúÙ§ª•òπÁ6U~ìb¿œ˘ß˛’9⁄,}#ç"gﬂYÅ' 3ØÊ˛—ﬁé≈ò˜⁄J2ùbjï{»9ÁerÁkÕ#@$V§…N®&C⁄™Ï:J¨;EÆn?5#ò¡6Ñ˜ZxÉàJ“ 0¯
ò¸ìSM◊∑_+˙00'Ø{m{ﬂ·‘YÎía-„^±ÅÀïäÍvä™‰®≤N¬îDw∫Æˆõfééß¬÷àÛÖ9≈•Ä∞h9 –Èÿxsi*”◊tÛ}P∑âÀè4!fcı£X„5dQB˘Q¡Ö+\Å·0Ê4`˛◊UÁ€·ùıˇÒ
:q>Ü’ıT¥ﬂf
Ÿ^Ì3[≥pÈÚAîjÕ∑4T„[	—Ê8ëï	âCı∑w ™Rl˘≈L•˝#t»˚Ó◊Lï…»p«¬^@±Ÿj∂hfR4§ï{¶b⁄ˆ‰ÃåuãÅÔ¸Ãß‘Ú3rç%˝V‹ü!_u"f$HÔ)NÒìjíº≤Å·"bá#Ñ6´•¡g\ ëŒª∞8G?Lä3è(@˜l∆ÿ0ﬁrÃ6`“cÉÿ
#J›2,vÜ	6“_º∞ÍÚX¿¿*N•ÌVi�Úör®?ı˝0AÃoD1ñêt†“`~Oi”˙]î03âÌÅ¿5îÑò]Áz¬z√“[G!ø˙#"§¸·:€,S|l9>Oœ®¶˚ı©ŒÀqSHæ–P§≠⁄ÄKLmæ∞Àæ'<∆Ñ¯Õ¡ÙWå[Í2<©∑ÁyµÕıÂ[ç`˚¸.™≈Ã¡ïz‚æ0◊vß˘≤ÇÃ~OÕµ·∑< ,ËŸ´íµD_\s'`—÷2œçHXÇ›(Í& i¿�ùãY*—*=^ÇúÒ¿√∏‘ﬂZı–óP„∆Bw§WÊv›bñnqOt•Ï0\ÕœÂ≠*∆áfåN[5waAzWúW
A-àTqv7B {ÇÚc´ÓøPèlÌ”›√õ:á%¿∆‡Zm”a…ÚÙ¸û^/d)ªÍœÅµÁ∏¬.^hô¿q{í
}—≤Tlq&+x¢u øuØøœTQâ»æÈ6zG∆ª±¸üã†pÿv∆5*∞g
GÛà2kVZ;ÌëW¥ØÑÊºÔíÅFœ˜ßª¯8
¡_hêì(£pôíÊÊ'H“ﬂÔp0ﬁÃYcy®≈PË•Æ∞b]á¶Q¥'a„á‰-Gü≥s•]˛WõN¯§XÚªH|©ÿH*˜≤sÂ«∂Lπ–m£@¶|¨¢8sÛwÊ≤ƒUÀ\ßÚŸ3$åõùûí´”–√¡•˙îÒÓ~Êg6⁄–ˆ~x·«¯ö≠ÎÍ»›,˛:∫b ûŸ[l	Ç/'ÿÛêö~—Ωw¢÷◊u‡Xõrß5ÊâåÌ¸!YΩTeäªk≈…�ê˝2‡®t$ñËSâ-ß‡à=ÕåYi∞µ†~©Qô∆ìoî\ÿæ3oıbﬂ›[ˆIı°Ï¸"K*—	ÂqÅø#…çÏ6¸Ã˝æwó¸0˘5úœÚÚÓıêd,q´9´ÃY„±A‚Xxó∞∑4L
º»<p�·5®bz7é“y�ía~ì‚¬Ëä‰3·âsØGIwı;œ'◊c2˜◊ı#ΩGUU"ÒˆgHã1≠rÒ0Áâ∏®+ãfZ÷WúÒb‰≥‹]DfªM’ÛÇ.tÌöï∂}ö∞Ø|‘hﬁÍ=lÊUÛS1ìBÅ πÒgóFµ
ºÀ(Ÿÿx0ﬁÕ n!¡	#:◊Å4ô»O;ÿK^˝0ZËÏò∞ÉdÇQ»k$ÖCÉ,πòhw!�g-∫ùlr,àªºi§ûKó4Ã7ÉSÃf∫Î?Î –9„h#ç·Iy#r∑Ñ40‰õË.Ü—}£≥¯ëå-≥€UÎ∆»ıæn‘- ˛Õ≈NIF-
õ¨I	WØ•,ï/mœob¿<’Œ‰¯∆3éÚ˜ú¡2ÂG~ÜvPVêÓ#;g>Â4N∞óÎ““ùÑÔ™ƒÑ„≤®˚Üÿf!„π
H™ëàªHâ„w"ÃDârºg•"=K÷©pi)⁄∏	á(âz6C5�h…"\Tn∏¢ÁkJ”l‰‹tÇÔ¡qQÇ7•:Kv“…Ü*È)˙;‘“ﬁ…À~dò˝§Õ∆åä*ä<Hv2∑∂«¯'˜hòÆh9ÑÈ„˝4§ —–] Ωú	ÿv˘YAH»'›W\Ò5ÅógÀº|7∆kÙ9Œç®g4>Ág…hÓpGPt°M´0oÜ3HÌ÷VÑWsy◊=ØÏ=>–Ä+êﬂéÛÂvºÁòÃïâK≥ÁT>»heê”˚'Æ
IPÄ¿ŸxƒâÀ¯»KıÚé_™c≤®$ıÇ^Sq±q@‘c;≥0”ÁâØ»*‹Ωæ¸Ö¿Úú˚*ök¡Ï,3{T«ûjµ·�áaW“£xD+@@¬"ì�Õå¨`^ÿıB]‚PÙv/@Ÿ§Õ6fµcLñåY´áÛôÓJëP∆O˙¸Àó¶°|ÙÓVÂLØ⁄jsM¬π¥˚LM5ÊiQvê__|ªÄ_?!û™®øi€è¿˛ıó37ã≥8h�hH√ÇZX‹˘–éZqcÓöZF+Ú4&ÇÌÊ‹Ü¶äÆÓçÀ|∏Ì∞
‰.“:ÔÖe¯ıfŒ™‹™&(#≤•¢Qéö˙4LI¶é∏©H¿)é»Ã€Ì”FÉù1ˆ—±
ƒ∏âdn8]|·„˛ú#≥r¡]{+P0£ΩytAmü;ç\ÅŒÚÓßˇ!ÛòiÃµF≠=5X≠√(öUág¥ÉG`b˛0F‡FN˛&v%¶:éÔH˛_”<;\[BûBÈ�ƒ„¶õïJ Ä§±¶;kò˘Æ~◊¿5/]Å?]éA§COwìÈÖu}≤Ò“·~ò»Pe:}¯ Vû]–Ò√'«Z$W≤Ôo˜ü´$‡†‹Æ˜IHkbÙ,<˚9+`.O
eLM
ñu2 ¿\Œ%H—Çç'˘¡¥
µÇs˘GF9Kk—%‘˛gñ{¯éÆÍ1˙åZÆsÉQÂ∞™Õ∂ç$ºñõ∏¸◊dù€ÅráÙága;“b√ﬁ	πá∆2ÕŸJÚ…ñ|/nÂ,�t$∂˝y˙- ıŸÈ∆¨\≥ïm X∑8Ωπís/]Ωr¬ï™õ‹ù6¨∂ ái¥~fZ
ZBA‰,˘sÛ∂~ˇúôπÔ‡jsafX˛„YR·V √ÒÅZX&XWé…˝WBéúaŸ¶°K€±≥5{cAn¢n{∫ÿ©Wv” 8≥Äg‡ëXÈ≤Œüê≥Œ4U>¿êd•è$eƒ
~
Ç ˚•©œá‡+o4£f,∫ñm˝ê5”jm„–(m£P¶Lﬁ¿o¿ﬁÅAôòÖô
@∏¸”ev”ûCW)óSÎ=W•≈üõS&C∑]™y;p¿ì„&+„¸˙0÷™Ò™	˜_QΩ÷Nßé™§6HyRX~˙≠ƒÁbÄ˜µ"TEı¶no∞(ˇXÃÑÅı·J«Ü—©”ıàO%ô=îvu‚Í W¢Fû —õ3ås3ÛsÎÀ9^fX\L	adÿ´çE|£v4+‚ﬂeõÖãªÓ≠X·R˚b‰:‚±oÓüŒ∞z6Ÿﬁ¢J˚_2lµìè‚NÊ^∂Òé~T=π◊|Bü‘Íq¨3ÆSdKﬁ»:«uYåßZã¿W'ö|E]å‘`ö∂©Åµá,†åu)º3”q¶¶—Mz'�%kŒió[m∑‡®-›ç~ΩüyHk4 ì≤ƒ4ÚÙC?‡≠”\HV è˘ÂÊ*œ)Ã°'†¨åÙt_ÿ∞a˙|WLæ¶¬)z∞ãÆG™ó≥Æk¥ËÃÒgÏŸvâA`’çG§¢ÿA�ˇ¯ú_L¨äÆG∫Å®m
&”>‡ˇ£7bıOê	≥·˘„‘Jy?•Ó¸k?˘#…´äÂ¬ˇb{*±áÊŸö¥∂√Öâ‚àIÉâ◊úxj,IÒ›æÁÖâ.¬∏}ãﬂä]6\§h#«se‡BsP·‰ÖÀ∑qˆV©“∂ß•ˆ5ﬁ√&S(5Ævî@ÒI˜kÌî	h,ËÅ»åh5îìı1&◊^!Û’:!g.Ò$ìÆÃu&ïñ�Éte“–LX¯ìÀ¡b◊˚Y¯˛<s,€œ√∆â~ıwÙAÊŸˆœC^ËÎı0Læàï⁄‘{"@∫ŒZ⁄«—¢?œƒ†`ÁÓ†W
=ñ§ÄsÆc≈ÉO\\2Ìq„¨öRˇtìÌ“NjQπª>�*ÉﬂÖQ˝9˝(›l¢Gb Ag‡H÷çêÎz¯?	’√if¢œ	:∂dø9B 9É9≤3&(st_‹#Æcv’›Ê˚h¥≠|j2Üﬂ≠+Hÿ#˙[Ô√µËG40Lü Ü„ˆãÚ
]÷_ªVÈ2Âx¿£•dffå-HS/ê”%SO÷’tjj›ƒÌ«‘f¨pÍ·¸Ü§5yø°ÂÔdzú_Z|lu˘üÕ•L—+ùWV∫¿“wﬂÒp¨c'œE©:bAïi®jÇ‹’»ÒñOä{ñÜU—ê1k\°ÛûFùaq«;Kì€a€˛˛‘ôT–ÌÓZÌÏbuÁYp§¿^«m˙]Ømï∆≠øá*a�‹+ãxñ1È‡ú,`…ølJÑ≤àõÙpÙ`ò9j6æﬁ≠iè‡"C∆ëﬁ∞?	^?:394îSò¯˙`¿;RsƒêRøÆ„':{ä=y≥vî £fÑç&“ÓÔKìa3˜ÎÛ˚<ÌˆΩ’:∏ºAŸ‰0ª‹WL¥¯-Ñø2‚¿∏P\J
?Õ˛È@j®ﬁΩÊ&◊6∏ÂÀHh-ŸËLKPGæ6éuOmdë]v3êL=ò©jõ!◊í‡\FK?ø5!ûÌÃŒ$^ú˝Hy”ØRªíôeÄøôXïºÆoÜÄ-EpI∞s≤«ã<¿ﬂµZ±OÃ€)K-EM'}éï¨Ìlok´_rTk3[∫¢a"Ø¨L∞‡�ybn(—Ö§á∆6 ¡¨À∑rúªï1∏G#√£M:¥|¥ﬂ?€ﬂ°ûØd3[~¯e}¬‹~ﬂ≤3úPÙeìÖøWÁ≤ÿ“xˆå∑1QE∂—�◊æ∏zÙ_>J⁄≠k‹u)Bˇt®0Z_8‘¶0(†PÎ¢»√}K√F≠ßÍˇc%Z™!yI’Ö˛…˛4Rgq)äã∫Kûﬁˇî1B§|Ç≥}âø8os{<5 Ê∂´:7Zí’!⁄‰ø∆ÛÆ©I%Z»é’OPú ∂!Ω?áÃÛ%v˜h
MŸÑ ¥Ba-Î5ÈÃJeL˚–5ÄòO˝5ñc˛5B9g£ÆÆ.§äˆö£pqª—–“ÿ∞0“+∑£ﬁ\ca¥ª‰ºº£Aá≥∂]QHe«$6Ÿê(ﬁÀ2¬kÊ¶Ë˜óäéırÀbÀˆ+bs @,ú˜-p¥h™Ãòò„§àTrÿì2pKYröóh˘Û-∏.˙∑TD˛Ä:n bœUµﬂELG{`j4c0Q%†≥÷Gå:/(ÜQ[¸Œ¥Çop§#rˇÈ–†πÊM~iÜAS8*ÂﬁB{Ã¿åc<ËæÍyè¬Qâqm‹\Cjíû¿ê^∫Í©S°‹∫6!  Ij‘·ŸÈPHBçä�ùX-›Æ4èÚ•«b‚Êã†øÄÇ≥‡Ùùfõw&kKü˜@lEÌòø…¸{ËFIıjﬂwsàjü≠∆ãÈ∂1y©�´Ò2L<¥9I
Ñ8%<#‹¡˚IE∞ÿí9zéå©H˙˛…F ‘∫˛B¬äIíQÍ·È‚‡	*]Ò	Íc¢SMÒÎ»Af“ò Yó¬¨Cø•!Œ(˙Ä;}UÂËöMÓâºª≠;1¿"˝6
a˘u˙¢.¨CÅıD˛<¢ê∞Äu*\„êB
¨6í¡º©ß“Åx˛:*í£ßŒùØíÏÂhõÚœw≤C¬„V#§'h±®ÀÒ~™Sã]¿¶◊œ,ﬂ=ÿÉü˚"ò˚&l}z˚	N§f«‘W–pÂ¨™5ÊÚÎ‰_äufÍ†o≥≠ıüpà$·‹
1*¯(ø�qj‡uí∏P‡4íì8a¬Ö≈0oÊá¬Jı&/≠~†Ê@u*4]iÃ»≠¿ÁûFXÉˇË*·4éÈK¯´πMÌU≈dõ/S9M7(X÷do‹@NÊjl=N„ß∏öé¶€•¢¿∑4∑É,U€{9qƒ–ÎŸÌ¶“¶ŸñÔ'ks>üÕ¨FË„„Hƒó„Ω!Réˆi!yTwh2‡î\
˚˚j…›Ωi?éß¥™◊Ã´∫ÔDp§û?ßO+Ûæ^œinÁˆew˜Ω‡\∑ñπÎ˘ É∆§÷€ì&ƒca72Ω>… —G˙3ôÔ9Ê∆…∫n¶c O—ÂG&ÊØpØ^¢ƒ•ÕàQ1b,„H[mÿÃæn”Ú®)?˙ñ≈˚]w%8?äŸû†Y—ã@qÑﬂÑ«7õ¿‘—BrÔt°UkìeÂ&%èD7ÈD∞ZÂS√@#v!hÄr∂ïºΩùKQ6ê,<ŒbÙÌÖΩÚñá‰¬ZoÅû\õ_◊¥fÆ8j¢Öpº‘p√›ˇt©ÑQ÷Cò$¿–ˆùqû™=’(
'⁄@}*Ô=ú˘WVÕ;o
¸‰w-ê¿U5kÀ5<ìŒ|[ÊΩ@∫ÖéÜHøë5?€Î8]ª(3w`v5¯]ªaƒ˝-ü¨ﬁ·q#1Nul¶˜dM;:Ã0êú í’[é◊˝ê˛2ç*¥ÔØ¶«GhÖ¶Ãaœï%<�-Û�éüz‡ti–§©OÈ‰…È’î÷5[Ï£äô%’¡FÙ√˘zWºx≠[dø}è~}B„K?	ˇÑ*÷Ü~ky~™Œ\µ˝ÇyÔ8)BÚ•r√>ã„°˜-7g¿‡0‘∑™’Î©ªñ^#Äüﬂ€sÉ´r±â˙RÆ?˛‹˜õñmP˙√@Y˙π ÓÊw& ÌﬁLõuÕZ2µLZ‘…ì7,æ∞—�˝ks´¡bò|™Üí‹∑Z—:ƒl§Ü|’√O=·@dΩ(e=çR·,C{´Ö;zVŒSzc%ZèLµt…˚‡Äë¯î	£Éãqmª≈âD~´!8¯ı]!∂NYùr5w¿*0•Ï"ˇø-D_H|Ìs˜
nªœB^•ºæÍ“?˚Û,˝…®ﬂ0æÚZŸ|€$€⁄URÔ‘‚∑∂D
6ÏA∂SeKbkzïôíÑ¸|˘F»†ÌñN<AŸ‹;åñkÓ∏êq¿óﬂ‡ŸvÌÔáËRYÁﬁÿº©*•FDÉ&é˘•r»∫A,r*d˙ÇD}4*√+⁄≈úπ»sT\4€ÓÅ.™5?^]<Ú6Àå´Ãâ≤6„xè[πPñË¸aûú€^›	F∏
ˇÕI◊≥ç©≈ïŒt˚¬g»¢›.béˇ}ìÖçZÂr’∂ÇD√=$]∆[»¥[ã¥?©®∫Lk)zÿg‘vUj")Æo={˙ëE(A$˜›PI!¿Âéπ…√n(!!
[L{jÍrá˜ïqWÑ’÷óÃ:¶÷Ãèßπª“#∑ZˆN�	Ú¢®{ÆM´±Sß&£7iïÚbŸ√ƒ´kZù°4º
êXÍ[…}QZ=IL#)MN¸Zì˜ÛôíÅvQ=≠˝›ë„t?=‡P(zÄ+ªûîÁÖxXA”ÃKÁäI•2ÉÓ/À�hrpâ+Í÷	›îK&Ùè<W“9§eıé/€�‹4r™›~>/<Ô¯ƒDYEkÏ¸ﬁˇÿÛÆBWˆ¿oZÔÒ:ô´~+Ç[‰~◊îHfõKá\c—Cß_ÀF-¿÷M
Œ˘Yû�µ^<üÏå
¸s~i‘gﬂ/QøÎÕz∆≈˛Ùk*†Ó^Ùì+ï◊kY¿¢	FÄÓ
ª6¡*¶È ≤úây"«*7z»8R≤l4U˘fq¶|›Ëx”SŸ2U'«#≈~%¬ á¨ìÖ¡Ïß¨√Ó`]uÙEê=Ádf¥ä8›“|ùë‰mÿ7ªjé'{Zûù∏¯XÌ◊s‹¸•j≤Ωû‡KZï–˚· ˝£"…ÊdÎäD÷0¨“Ø„ﬁíFJj˚ê� 	®É€r¢Ω2gWì.Ü∆{cuMÍ}•#Q~ßÂ≈∆î&ﬁæ\Ú˙˘�t≥∫ZZ}™j4„ ˆÜWç)v!¬≥Ññì92Gík:ºòπ»?qı†§9ãÌ}Ucö™ùáßáTã83˘í7πvÄ $¬⁄^÷kÚ)»”ÎÒø§%GÍNÈwFÕÀú¥ΩΩl\ ]Òª+ wF!…?77ˆÅ›…x’≤µGàÔ*—â–+Ä"ÙÏâ»T¯ø·î“€^˘§®n 2Íj_OÈ**ˇ^ñÓÆ7÷⁄YPºπÒÔ“(»3%@ˇuïÓ˛NãäJC€_‘ù¸Yk`vXÉ`Q8%¬ùıÒ
pœL¶Wñ>^P{-=[xŸUf∑ÙxÔ(Ã÷5≠¡L∫)°Í,π∂nÄ÷”ÀŒæ•=]àﬂ
e÷ õê˘ÀX’X™?t;H8i=Ÿ°”ody(T�.”^sWü{¸r]=Eı¡-Qé?6≤.€5°öé}ü°ÔÆ’í/D√Îy‘ZzÊQq–MáqZË©rlò»Ï˜∞Ëß˛ﬂIºπŒ@)¥ ¿NŒ≥t.yë7Fü
œìTwdé‘Ï#Ú≤ÉÜ…EﬂH äeqÒ◊-»µÚzO
�–Œ¸ˆ¶ÅèMî!A%ËYG±[º“H8,Kº˛ÆI€òÈC#¥s!É„Ï5h¯E¢ß…Œ~X®Z¸0)&œZ·`#Ã¸	˚˙ÄYB2Âv∏∫
r
dS÷È©s‰æe›ÌÏÆïúhÎe0ó_ë«œè
≠§∏⁄;µ¡RyÛ°b˛œƒÆR6å%
;/DKÑÛ#w xÙ5◊Ú∑#Zpõó±Ω6«)¨‹Õ]¥ûDSH:j°>[ã-^1–y|hKƒvªb»˛ˆèßÎ·‡A<r√ÃxBl˙Äü[ÚHB≈π.®tÎîuP:æ∞wCkCc¢]4ÄM
^‰‹b©‡rUÈÄA∑‘»Ç°≠«4T@JÍû˘K«0P”hπ⁄n(U∫˚MøÅ(+£”:Ôë“‰Ωú·œad9õªød≤}ùÊ€ØÍ«B-´ÿ˛á≠⁄À±m*WJms /*›l[ÿœÎ?6ç òtJ¬~œ6Û(•¬≈¨|˝éG*CàÌv¢⁄=Í‹]Í„+Ôrv:b–PÆ°t÷◊óø¨2\AÑŒ∞‚ƒﬁ¶¢ßkÀ	~¿#hLºä#»∞T:>ö˙Œ#À*Nxπ∏O-k√6úV/ﬂV9úÌƒ7÷(s	atMÕ´ª\ÿY%ˆ√DíëR8Å}˚±VL
ﬂ˙áë∑$øàÅO2ìÔß≈ÉWÙzøOÃ¨qîµ	Õ˚9fbÃﬂÖ�◊n˝∫Bu√®øl¨u®¿E«bœ~ ¨†iw&ı?{µÓ°®îíxôn¸d)’⁄umDüäéú¿/^Ÿ©c
ïcÆfxÙhc0t îZ†T ™OI;«¿cÃÌ/˙¬`-o$√YxÛ◊*m	3∫Æ∑Â∑	q\òæKÈ/â⁄’]iÍ+™ﬁX√@m,R˚“0)]M¡>"hº‡π[∆Æ+
ÁWÅ¥ø√¿^ÙπY“©Ÿ´h⁄�S\Ó/ÊdÅxàãÆG„ı√≠xô®**CZdêl:1≤œÈÕb_�k;ux-—ô©ı-cG…•>œ�’ÕÑØüá˛#”^Ó– ﬁ‰(€]ê≈ç
≠◊T≤v}¢»5¥Ùˆ“§(k?¯‰r¸ú	¶¯<zÜtÎ!ˇX‹“»-π_€à@´D‡∞ÀN∞√âﬁ†*Ï&˚≤^ˇ'≠¨ô™±É≈R≈¥Á,!n^7∆¢µ	˙#¯Øê£∫ØM≠ŸÚmªâc>î`R“µkoTøN�Œ’∆ÃGK®Ê¨3O\ÓèÍñ\~ya[úHfÚQ‘ΩÃbÿRÀ
sYÄn
7ª„ïÑ£,(¢U˜yòë60˝<7ãËÓÛ@Ï,Wõ´
eú6@ﬁÇFû Ø~'gê1e èﬁq	4/©7›îîßaUÛ÷h±.¨Øµì[≥èl≥v
õ¢àß†º√a„,‰|Î°A®€R6…nÄ_√◊´Ó˚Õ†Ÿå?[Xd—rÜˆLQXµ_–Õiº¸ﬂ≥GÎÚ†vﬂﬁ6p Ñ9p)≈ˇÊ∑å∆‚ÌM˘Î&‹⁄.Çß†n,ü 'ﬁÖ4zWG±>Ù„lK]xÕy`«sﬁW≤'û[ïnÊøπÓü2îlå-ô_iü XŸS˜Æ/pv∏?,€¢Ì„ä7”ë{˚ç%‡A÷ÈÓ!fWf=2«u∆ÖH˚?ûÌ1iÄ (3˝.√	øûŸ=#äiÆBÇïh∫mﬂÛzÍ”	
#≤è|N,#bvÛKn†¿<Hÿ¶¯á˛˘»!Õ$5™Üœπ=ú•+Tï€#Å
5æ¸H}èdEõﬁ¯j*ˇ¶∑˘¿1®a◊,”çó&€ë”…Œ *õπX(∑;´‚õºG˝G¨ÙdIÔ^µN˚=Iz#‰ñJ¯ö&›
´xô±˚fñOt4¥+ä6ßV~oª”b%ÑQ“∂»ñÒ*(É÷≈˛~∫˛SUÃäãXŸGΩã¢. ã¡≠ˇæ†‹âgºô)Oa∏◊¨±Q}ûÎÉª∞ΩæÃd‡º°¯—â&ù˝ˇÆ[√ †
√…Ïl€ù=n˜˚√ÍÜûI"$.›é +ı~.∂c˜7∫kïùy5aN{¸±o^¡Œ7Õ|miÍ˚ÜZ˘FJcaâ»¡˝ﬁ Hd*«Q©—RT›€m‰à\ØÎ˜±Á]àHj#ï*\@ã@E√.Eù§˙«Œr·¥IÏD)‡õáPÖ£%ı"k.í	E'¨9[ÎÛ—†Îm=s®ÒK|ˆWHD©≠`·æ^˘irs@$7Õ^s¿.i:Ÿ8ËiÙ`TÄW!R›E	"•8”®ÖVIVÛw˙ôπ¨°ıúx,ÎÛ	_DÍ-§ �`ÙÊ|LF
4H≥¿¬ä¡a@B9–J€>
Ï·ıƒŸÔÏ–ﬁ÷—˛xÔ6iu†U¥ø°w£·Fx§ΩhÁ∏q�]‹j¸œN _€A•ó€·–˝¿ÜeßŒWEBI√>,~ÿ+cS^–{LÍI´Êª˜Ùè¢æ¬ﬂ�“≠÷£,J¬dâä@W@ê«,
È≥ù‡√ÿk(~’Iƒ¯2©N°2QıÚä∞Y⁄˘√1è®‚8Ω[∂‘—ñQfÎ"˛Ê›ÏàN¢»ü4†Ûµ⁄Ô¸¨3ûÃ›ˇÆ9Êv˛öï\ü´z≤EÛÉ+Eàlè◊öﬁ>ÿˇìˇ2˚Ω0N�—.£WQæ**Ú,∑/Ÿƒ€Ì%hvg√±y‡ôÂ2ƒÌ"\›?•Ühïö 
ùWAd3»‚ßIf=’]Â$-Î ÈOπJQ&ír-„‹ÂAi¨_´&LˆΩ∑∏Ô�ÒÒmC‚ò…”
aûÓû=k‚Ø¸…0yŸçÁ‹œá/æ⁄&:¯ÀC2D”t…¢bÎÍ‘¬·€ ˜ôúÑÁÎ([
tùç±œü∫ Äï‚≥òŸ◊M6n∫6„"∏¸˜¢ß√»kDüÙàﬁËœ≈U„«˜U'öWHäöåŸ;Ô�Z®¬ív√hgŒaf∑]H‚Z™¥|ùUt⁄0˘{[@»R—≤èt\¸≈(†‘¸%º-c—QÖ–©€¢Uq%1ŒPIqa∏˝cË‡Ö≤Ù˙íçÌé?R8GlZ¨
œ§jÛºÃπ—V‹Û3µ=¢^iN˚fzSénÃÔªä©C&xk/Ö%mÛLœD‘œUYã9«>Ípç≈0YuÂ3
ıiî“CUò›ÁìIüVkL;=“‹ÚO∆,û'Ì$Q“v%Kßü««,}2Tlˆ˚«.[.ı≤NÃ§ÅÎ*<ôYâ˚ë—≥=�˝VΩ_‰Åœµí/ÛVwﬁMÌ≈¶ïvòÄªÆˆærø¡ÌHQæ÷w‘û»Õ£∂í√À0~mõË¢WYD◊Œ√)+µ¸
î˘6
<tüc–A�uú*Ú$§€´S∑–®∞D%pËW¸
±€ñÆCLVÉ<0LﬂLY·P
"Ií≥Ω#E⁄œvºyüÚ†˜r
pëW]5åK5éªû&¯œ(¬=w—$´é&h›PÁ//ÊÙ Œ ∂ãÒBæ∏¥0⁄TZ8úë�œ3æñ∫¸¨Kmå§µöFEVP¸Ë0VXúﬁ°ıùmggd…•ÎxfyïZ©ø€¢èfhq§0ÁéÉ◊ê˘LÔbÕaL bàvpãª#´4 √õ/Æ!_ÑπG7—ªﬁyi ëe¯
[◊	⁄¢É8f#9∏¬º˚“ffˇse¢Hñ7ˇ	Ú⁄±¨ıçP2ëBnz¢…WŒ(õCu°µúhN§Y<‘*Ço^k®•ªÉ9Øú:o”€»∞Î÷ﬂ:u„gèú§hæãøÑÛ�°z«'h(I—ƒÉ¨H/7ﬂRã>ª©˜2˚µ+0öÄ¨ƒ∆±SÌ_ê'Áù-g˜Dµ0A°£¬!µÔy#…ç{A‚ô"ò‡Ç∆*â”BÈ∑-ÎÄàLÑŒŸ&ƒ–= 7ı™¥p®4ÍÚî-¨@h9‚Iîï=‹»ö1!9≠kûVP»|Ò$%#·eû}`xawç∞–˙Ûn®m¯4ÿ3ÁT∏ùÎ›ÀR>ßË0Uæ€ñÊo®ÄqÜ!NÇŒ€cñj*$|≈a—|pã‡µP(Ù”ı‘;Ãƒ˚XŸBœY˛†§«„ÿ¢›í@!Q·+œ
/Ú1∑Ô«_O˘ì}‡|‰j”ƒÎ§€*£G	3Ö‘Zl˛©x…oø∆Tô} 86t=Ê45“AR~Õ!ñ†∞&∂òQÙÃÍ¢≥K‹ÚúÎxˇ,†çä⁄7ÜÏ3=tZz3„ÀËc 'ŸÌIÀ:Ô'©hÿP§a$a±çÚÄçéØ:ÕaΩ¸≈'Äí¯"LuÃ™Ä”¢…‡h0®–:T/Ç–ò0∆õy®∞DœdØç|±&ªgv;˚8ºÍ±oW6SK¬#˝<µ…Ö‰ãΩÉ§cd∫mæµ&íXÊV$¯1Ï’∆^GrƒiØJ≈µ•ΩΩ?Î∂E±˚Ê—–Õ'ƒœÒ≥wücT&Ù’|¨ﬂ7SWøP–çÛs KΩêà%§èGÅqÃ2Pòí≤°¶œ-@cœ§≠íá˝ÂÆ®ƒ4ˇà)∑≤Ê™ÛIVkõ—Ô¿9˙Ä/0MkES<4Í”˝©”¿~™@\\O≈—:…WeòhèÅKùf∫≈≥â=»6’2‘l5ÿQ›ÒÍï]U¨¬∑o⁄˛P§Ø+é»€≈⁄√æœEˇ–Zÿ“Ñ6.8oÇìqYDr—√.Œ¸ï™ãŸ∏U∏˚˛.Ø7K7ˆ…óTÖYqï&[3o…¯©Rûﬂú∞ã_Ôwjz%F" äMqm©Ão B´Z‡˙í\7£œ≈m¿RgÛtpÉÆÈä«XıÏ0∑äâ±–·Ï∫KÔÎ≠S©hc!$Åˇx9‚pYä1…*Î•˚nß;»+∑Fz˚Ëı…è˜z0V¨∑F¥Ï\d æw≤d¶πZ+›˛ ∆�;c‡zQ≤Ç√3XkÇ"Å[8õ{∂1ÖÀZ?gYÊßñÅÙ7ˆ∑Ó2œÎ{“⁄8B_ó28¢å}”… i˚i/‚’U˘»Ç|™?≥õ∑π¡>sî|\kœÇÛ/¥–T6"∫ôÒ`àﬁq2ˇÔ∑?@==Nº 
M®Ùzã~ˇ€›EèpTPÓ6ßZ6¿ŸÒi‡Œµ�Ö{+=x£s≈[æ¢D3íÙ∆(Àè˛îÇqJ(øM¬ÚﬁP{yÕ!Ú≈≤≤øüq_ÆÍI©±≤$«◊=nO�·-Û€⁄√“5rE]Œ<‡(,°i9ÂVÒñ§F›íœ5W¿∫Ú7ÎI$$YTo.C(ÜÃâ⁄ùÆËëeN�Ëvö B,≥ö|2›--°Zò¶⁄:ªÚNüËUı¢–ˇsh.ö–%∫{hŒ+Íj÷@%\·∑®Dj◊ì^ß¬Cl_Æ7ì‰ã‚P·µbäıx÷æk M+é_j!Á≥¿|4)§�yò›Wêñk∏ztyÒ£Q€ïãø¥;0pú$HE]É‘¶#◊wífTﬁrÅ’”.qSì¡•ä‹ØEy‚z95—2Q‹ª£'
ÉÌa‹ƒÂ”&¯˙2çDÊ,◊ã∂ZcË¥–ïVÂ.ÕÕ∞∏Eº»öM¨Õ
0ÚnsÕ1˝ëQ±‰Êâ=ı;x˚¨K>>Ü&˝ºﬂ(AŸ ù°T≤Øq¡7hå¿ØnáîéäOY ¡$ëüÇ£ÇƒÈ¿◊≠∏Ñ•≥!˛ÂÖ™ßœÃ∂59k1¬◊“&Îe*ß∆E�'N}õBäÂld3Œ◊Wr•1ä% |Ï≈/·Ü”·ÉÉ+Æ¡Öm±#W(]ÒôGÍh∫µ0GÁ;¬2qï›%¯S)›∞”R∏¨q^Få,9ìø=—“Øø†B…X/F;"AzÊÈ*ë\´B∫ÆLcKk—2
õªÚt
Ï	ïbìﬁi%�ùe” ¥ÜÕœ»ºò≥ynPﬂ4oÿF*äòb’z‹≈»kâ á±)od±Ï•ï¶h±¶±©π≥U&ØT≈¿gÛèŸDÖknùıô‡D⁄Á˛pÙD&æ†ı∏Ê-ºmê€>òf◊xÇı«Ääıî‡}îèæpƒxˆ+ÃÃ©ú©:÷Ó^œ·2îÕWX’˜?Îøˇ¶%!I}gÓ˝†kÃY⁄¡ô9∑ù∂&© 8MΩæZºO_È>—>·„S@EA)Õ|Òõß˙W«ÑvºÉF¡:aÃ{∂R%å≤ãˆ‚¯–åﬁ◊~\˙¥ãi\≈©∂>ﬁ¬çQÀÂÒS˘xAf:µé∫í_&∆b^ôπ¶£ﬂë*zuˆ˙çÆ8<£“ŒFÒ1y,˝–N-å[õ˜¯Ü†ìô¯Ér–≤n¸i≠<˘ULÔËøºCcòSg˘∂¨Sˇﬂﬁ¥∆rµä‹+K‹Fóó’#I§áÍ;D(©å^h´¥º œ6ﬁzv◊?UX
åÄÖ(Åî2ÜË˜ù±0ıé¨írÊAﬁÜk4n∂R�.[5¸dtGí ô] ô0eÀ\—döçvç%	‡ÕŸ”‰ﬁ˛ÊôçowpæT—Zâ—e"ÒO4Êˆ∞U8<åh‰9ˇÜ&tNqrúUñÔ^h‹¸ë}¸Æ0èâ==á	˙7Ω£1|“£YiE‡∂øî»˜”C∑ﬂ*°)ûbAÚ˝»h8u“∂Ú!ÂÏ®°>pFœ∏rèöòâüì°U¶˚§]HÉvuñàØ⁄	ËM‡´&R`íO‡˙π÷@JK=Moú´àd»è$ôÕï•å∆uãdH2êøi®ÌÜ´—Íc.2‘eO…Àú?"ó–Ì|#Å‡©È∞¿K+Ò∑dÇŸ`¢¿ˆÔ7√¡v¥yD˝^VôàAƒ«Èy˙÷%€∆†cN&ÍÖÔutY!€ñùOP_ñ‡q|U‰ãÏÃHãuÓ—§	S¯“¡î°ƒèràÏû¯=pît à>\nBQÎëW?ôU∑Œ«0–ãsíGî¡«ç•òìüyR)ıˇ˜"ﬂm[…∑/å≈n¿ø±üUÈÌlsªD´‹ÃÔ¿ÁC$gY*∏];Û»jm˜œ2Ã0/é=AÜäv†®m'Çt+
YUÁªú›�Ô”∏›tœ∫U>ó}“Àé∫Ù"’ ë"ÒÍ!„ò!‘*øìW‘5bÂ˙ÊÜˆäHjvŒI"‹∂5‹˜‚¸M˘¿ºà’ØWc(Ö˚ä⁄¯·‚Ù∫¯¢Ïk®÷-ΩÎ=_°$©E€?Ë‰'ÆÊPß7'àdû∆Uï‚[‹W=,˘zØ·$ÍÆìDˆ¥zÊ)h–≤
8Y„?•aêÆõï‹Ê,Q·ù;…•ı˜!,¿ác°ªÆ¿π¨ZaJ”ßÉ‹/®˛Ñ,∑†)ﬁÏm÷]J¬¶ãﬂ◊dU=Ÿ˛<È2Æ
�t¬íÿ
Äªµ™úˇú/Áê)%ïÀ«›ûl˜ÂwÈV¬ïí#˘ƒúã˛L6+úfÆVh@≈ÇØå´�Sˆá�r¸iÿj)C]C(ÂS~€À˛T
jπ±±QW´∏Ï†V1˛Às≈qˇè|x4€,›ùq“È<b¸}ï˛∞ïTñò}5ùÊârc≤ î©è�|åë≠jwÛ“≠_ˆï◊ ƒ™Å$Â÷ùjX6?€yo∑iìùòN´÷ko!≈ã}©ØıT˘EUâûÆü5»ﬂO·K≥ÎÏ57≥¡≈é≤1�BAÊìcS6)C¨˙∫≈˜úÉùüú<¢§. *0x√˛·Üu~π„à◊GTııÙ>ÍÕ^N©n˙Bc£Ù≥ﬂâû`(®Ñãd�·Uµ&^L@ÃÙ¶êqùëG∂1∆ˇà’a:¥ïﬂƒ#§Øµä’ÎÉ¥∆rB'ÿÉóBóæ≠?´N!^9Í=¬i3–ﬂ˝t6ëó·»ß£}@x#Ò∆•]£V¯â›ø´/Bz{Xw
<òN>ÚÔ5\�¯Ç\–jù†À¢˝è	˘2ﬁwg;ÿü|h€Çº†¬A\√Üﬁ±$ûbA3Yw!ìéúº.∑h!M§bÅõ=urë%Cm
œ$£Mreºè.~¿-ÁÆLYO?Ô.œö∫"õ»?âk’~z{5&»ZExb€í—>	*π oKm—&d^L≠“U≥#œ=¶hKv I˝’’,@Ïv˜ﬂùÖ^üÓ¿ŸY¨ÀÖ·Âlü∫ØIìñÄï©nl±ãêêü`ÕTˇº´Vi◊´¯B…"'6W6˙dôù¶•Î–1ç˜ja™‡ïg·^Ωßº“.mlò5∂ó}«ÏÇî◊Ów∞ængÂÉmΩËI;c€¬fÒÍ™20Jk¨„|)=Ã¬n}ÆÓ`\à‘a�áo›jìñ+˜tb¶®D∫*éõ˜d5öG˙îxËM‰’I≈Mú@›P
ÎÃ·Ô•èüU˚YÓ…—çÛ£.ulT±∫'á@bÀ(Jœ9≥´%çù„¯oª%˙b
[ËèÜ•πlTjπ"‡I´&Èq.”ÚlpÉèëë‘)”˜$êG1vÃöëñe˙y¶´˛6°ë◊gIÖ+˚ ›â$ƒÕ0aÁ°¬\∏•©Ú–«Â÷⁄>B∏L`¿´Å+à»)M˛ÂYˆj‡ÎØ‘i!∞—çì.å§_f$í‡O˝(MX)+%À ØGÍ`^[ÇMç°:ﬂ/ÙˇtÎ!Q5ì
ÄÅB^Mù≤Ä˝¯8A–≠ö~Huõ∑~”eúé‡√à∫YÛaÑ3 ∫®÷√⁄»_≤nP¸õ:)ïI›)Ï∆ﬁÅ‚Ö–ÿ}ö6©ÓU7ø¡ÖI;◊èøûóπ](Wªf≈$ÿc∫ÉÒ#`jE‰GèıB	ı∫ôIÜÚ/Y3∑Ã&∑X4˘îÔÊ�©p8ö»‚n Ètòú.9ÀSº´¡LZB_]cDï@—¿Ab¸8˙7«›ÇcÚgof…
ŒZ<@Æÿ~–wwFÅ„ôÀxrVã5Ωûù£	ﬁÚM—5!HI˜[R€Â˚…πS™G£∑üÌeÖ§#UÀN5V¬p"¿Æ#öûZ"rs£∆⁄Ê‰Iu£:ûA¬ÛÉ¢Á7˙qáÕ⁄ A©¡Ê”oÍ>Ù√`#’—5ÊYßïELƒSEÓ‚Vt·[ﬂå6¿€ò˝Z6lÊäæL
˝vd¨Ù“Cxs´Ã}ÆËàçºs
"™%uÿEyB…æ(àµAd–÷‡Ì9òu≤ÇK2gÈN73npyî–W=Å‚Èf®˚\õ˝≤Ã…ıì∂9ìÚ÷dhœL–âıƒ˛¶%ÂqB‰ïÕ#î®¨b.ßrü-O¡Ä4+¥CrxÇ‰ÊÀ°Å97_ 9¨*’ˇ?n¡¯9Í¯Nç•r˘PÊÚ$⁄ƒ’tnMÕÖœ∑µQvéiΩ‘†ÊÑ–û	rŒ7UÒxù#µ!%¡FEÿ
–f¬≈'4Ü÷¶^ÂçÌ{ÓŒœ¬.dˇKæ‡3˘¡ó4P∏öÙ$qíúnpºÈÁw„¿”$3ûIﬁ±_HﬁŒÃPCxºˆˇâÔÑXÔz{64¨Ë•‚˙/{Ô�ÔËÀ3ΩyÄÑ¡x*‹4lí©/JÌVŸ
ŒczB`(bÁj∑/hT°sKVÂ•|Êc~∞‹˝Â5ÙA‘∫Hß@z,<î˙Vr£°…'‘xÒñoX÷TV+k¢€≤$l∏{#·ïÜxΩEÙ˛t6∆~ˆsU€W‰k
tÅq%˜á™/_ìD˙/«sùg⁄€
fQY kàe°YÉj°ù∫Î{mπÀXX{f‡`Sπ‡)'¨0Á3µ√AU‘Ÿœü≤o€⁄·sò`§ñKî˛lKÈJ§ù◊ñN7Ë�´‚ñMß!Hv¨8ù{|¬¯øt>j·∞ù»6pcIG¬ NÄ°&Ó¶n‰%2Ó!í=Wåìã∏∂,.`‡
ôr
ÓoKŸÏºÓòÉ	√ÖßîPÕrç\<Z±6|v˛…LDÒÙa4¸Õ”[{àıµfZ*>;W˛2∑„®y QS`
Üì†«y7j˛C[˝{È§∫á7rBg”x$Ïô °\o|3pá˜⁄U$Qù∑ß€wù®“E62ƒ/4ºfR.´Ò˙…jU_1»:∆»≥k|œöuqÑ~MΩ•Y“”ÀÁ»`[
œ„'(H´%°()}“pÀ¸≤6«æcçáÌîFY¶§&yè›0z¡ Â=©O*O¢¡πf”4ŸWrØÃXπ¨£lÿt¿«Wº(πDâ÷K⁄j@èXËÁQwîÆH^±˝=ÚœΩ‚ï+‹›SÛn™w|"Åu‘,S‘ØÂ¨∞¯º“Mº„X~I•”}¿iÔ3`fy˚z}‘m˙€ŸKï7åó(´‘I†ùÁá˚ªÍtD-B˚7Ωu©˝%ÇÕ)V¢ÓI√gaÚÕj™∏≈y „≈™ow]¥˝Í{JäŸ∑™U≥3ìÑﬂœ‘ıAó$I'GÚqâ7ç∆∫˜Ã™Êµ/àÇ{ö¸™À«Î;}ó§Ç°√˚[üÄ ≈‘P®™"7†vüj_“V§K6U˛ËhßısÛÕn3OŸ.v6h⁄Î¢5™Òí‹}€;Rÿß
Ô�îh⁄πy4Œg(ìµ%«]Œ—(èsÃò> ƒ˙6tdI‹õè®”zú¡0ï¨0¨ÜuÆã˝Rj€(Ü≠ÆåH|mÆwÕÛ¸ï˜Ç‡G`≈ßø>·8ƒD°+¶5Z{pﬁ»l¥£8*j˝Iô÷ù¡l5Åâ™Úœ÷”bò≈√•4&ø“∑z—ânwˆˆ�3Å Ó$í$›“ì∆»Õ∂Ô–N‚!^‰¢N¿Á’;qéêñÍÍ	MÒ∏Itb˝YW≥Ü¯€⁄õB†ÉÒ$ÎCÌ œ√∆¥·¬W•Z { ≤sÊytÿH‡
º*Õìöntü2ìëøêRÓË∑6∑≠–=Ì~‘Œ¨Ó0⁄££ù€£l˘ñçÀ˜Ñoº?1‘¡πÁJ*tìXÅœ4»˛Í˚ﬁ_™imˆpŒ˘d¥bû-ªáH2l—≥0ÖD`‚‹‘
U˛S"û“AÑ∏ö”"5a£“åyÃAt-·Ÿr˘MKm¸B^´πym◊Å!JÉ’≠ü)ì/î‰é^ˇ€ñx∂f´ÀÖÎlÌ€ö”ÿœÙk`ÓåÎÿ•‘Raç,Ì~≤ò«t):0À)|ÚÁÍºs¢ñ∆k⁄˝Å‡p,áY^EË_H8Ã°àFÈ?tF(É∞Îàﬂ´≥–Â˘lπcäÍÃ3MÔ∫)û‰RJ¥Ïø†#pﬁÍ>ØCòmÄ ≤‰%˛P)@»&£∑rÕ>r
Ä`0Ó§]D≥πØSI›,ﬁBJïç\CPU“I5qa–z…≤r±Gãñ‡^˜ÿ´ ≤JÖf8û"hÖet©â~‡;wëfπñ¢d¢d›}›Æj
?º≥TÄ∑XW[8xàô–˚Á]ø)¢MHˇTÖÉ}Zræ }≠©·]Wõ√Õ:OQﬁ¨L;ÑS§<Eq˜aiÛ‰¥xV6Î˚J™ÿ¥.Æ~:éGú,ﬁÔÏÂ≈NÁr…W‡©=oyìt©	Ñ^c6¥;!>™‡…óülp
˙∆Ì‚Ÿπ¿£/Û∫’íı®çm åΩ-ü„…ÖjçÚ˘¨û±Ãô˘{óÿÆ≈[�«Y” »Î]SK?7L€±
∆˛.ia*|ˆWU.�~v2èQy˛¯“™AEââ"Úü≥1¯÷W	ﬂÇÜﬁwhRFÔÜ÷ØcXû>ÇS3œ≤Öd<ñNyÅõÎ.^_ba‰&·G ‡1∂Jº˝ôÑŸ,°+{0˚D∏_„Äfu$%s’dñUﬁÀÇªµAÑ˙§«€zk‘[¡/ö»x–ı?˜N	7‘)ñ =ê6ÂB6ã¬¬å9ÇÚI‰…÷s®}1ú‡	ˆIÜ8ÔkÌØxmÔπˇÇø´çHqñk> Ÿ_é¶V
Û`ÏASÖ«#◊ﬂv∂5Á€TÁ ï°ìr`‹≥Çœr)æí¬∏ªo’Óì\Ñyµ«cÛ
Ã‹´¬Ãò™‹∆¶	?Èˇœˆ8˙3ı˚ÚÖ˜o ˚í{D¸c6∞X∞⁄πÊCc∞UÈkÒëŸõi¸IBk\$
-û/ü≈˜|µL˘CÑ|=„!◊í√ÇÌƒöò/ã≤tw!	NÊ@öípÂ'WNpÊ@AC/˝
U˜|”Èå≥*†ÏrÄ5[’~UÂç¡÷^U0–o>Ï¥˝◊ÃÒ°´Ê%(ë©phÉ{¢.˘ê$Âª¥ ¥Pn§∂NPóFó1u2¬É≠—tXÂ‰õ©”5nØdF”µõû.r]D},˜< jØ °®ñLâ‘h¶‡πD5"≤|√TãG¯«^†›Y£›qØ¿:!¿°ÚÇ|z(Q$‡‡±É,”]∂µïËﬂ¥¸Q·Aº
Âëhµgé`4ZTË8˚¶ıæ•O78<n¿W1VÎOœ#"Œ⁄ŒÁløç)“®@x-p˚üî/;pL/∏ç_†õ¶”æë§≠»9äpÖ
§0kÉix∞ s©}.z¡À¬oØßÜ›=*ø|´G€j!…ÔfT|`K/˝: üµœVïj≤8â<+‘ìßä
¿üœj{Y±‚—blÔ©Í|ïãI#PåÁ33fvã›5éêVŸb,)Pª∑◊!KWÇ”ÔPxcÍ˛ìühÇ;Œ4ÉèÙ{?TÁË©ˇG°m2˙r¸Ãaa8lA∑1`≠
„úëÉ}Ω�JLáZããúTr9`ù0Øo™YÅ‡Åfå°z\Î[ËXoÛ„	¯dfˆ6Olùx $ä5≈©ˇÑ!µÔà˚∫µd≤AS◊·È±&à¥Øõ;g©ˇnπæ∏"ãFoO¥8 Íq14∏;[ó∂ê™r¢8ùõ£eLQº≥Tˇ86ºº›‚=¢ÅÁ∏T©£q»µT—˘˙Üéˇ¸√j38™Ì7¡J-XÀ[wL˚œø∂ãV
VQ†lTÃg ØZ={Nò0?$ªdÁ˝´˜∞¿/v‹¬˛™¢E|]Œ∫ó}Å‚<c≥–ä7⁄|‘˜ ∫n‰ìˇ+‹@FAúÿ\Já≤∆œﬂ*:&KÑTµÿ~NŒuî÷˜Øå§˘Û·®Â
2ò˙–n)Ó≤>ı#ım˚IV´◊µu∫º´Ùbä
```  
