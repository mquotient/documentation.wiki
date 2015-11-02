## Login ##
Currently on Basic Auth according to [RFC2617](http://www.ietf.org/rfc/rfc2617.txt) is followed with a small twist following the awesome GitHub developers where all failed attempts will be responded with `404 Not Found`.
The login is done using

```
 POST /login/
```

**Headers**

For web requests

```
Content-Type=text/html
```

For applications and ajax

```
Content-Type=application/json
```

**Parameters**

| Name    | Type   | Description          |
|---------|--------|----------------------|
|username | string | Username of the user |
|password | string | Password of the user |

**Response**

```
Status Code: 200 
Date: Mon, 29 Dec 2014 14:12:03 GMT 
Server: WSGIServer/0.1 Python/2.7.6 
Content-Type: application/json
```
```                                                              
{     
    "username": "sonaria1@mquotient.net",
    "account": "53ccb487c5a4b3396ebe9a9b",
    "session_key": "urffp5igmtxfpfv2jpnj7hu9berlbo1s", 
    "teams": ["5481ce70db4d08071795ca59"] 
}
```

## Logout ##
