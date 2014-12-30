# Introduction to GlyphX APIs
GlyphX provides RESTful APIs for accessing all the functions.  [Here](http://www.restapitutorial.com/) is a good introduction to RESTful APIs and is something which you should read before trying GlyphX APIs.  The important points to remember about all GlyphX APIs is the following

* Everything is an asset and has its proper place in the API.  That proper place is `http://<base url>/<optional parent>/asset/`.  Typically that represents a collection of assets that you have access to.  For example, `http://glyphx.io/forms/` represents the collection of forms
* If you want to identify a specific member of a collection, you do it as follows `http://<url to collection>/<id>`.  For example if you want to access a specific form you will do it as `http://glyphx.io/forms/57ahdj7jh6khsdf9kah76788`.

* Like all well behaved REST services GlyphX understands some _verbs_.  The following verbs will be supported by most assets
    - `GET` - This is a read operation.  If you do it on a collection, you will get a list of objects, if you do it on an object you will get the JSON representation of the object
    - `POST` - This is a do/create operation.  If you do in most collections, it will create a new object of that collection with the information that you provided
    - `PUT` - This is a modify operation.  You have to operate this on a specific object of a collection and it will be modified according to the information that you are providing
    - `DELETE` - This is a delete operation.  You have to operate this on a specific object of a collection and it will be deleted
* All requests will responded by the standard [HTTP Status Codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html).  For most cases, watch for `200 OK` or `202 ACCEPTED` for success
* All response and error data will be JSON and the structure will vary according to the API

#Authentication
While using GlyphX some of (in fact most of) the APIs requires an authentication.  This simply means that you need to attach an authentication token with every request.  You receive an authentication token when you login successfully.  Login is done using a `POST` request to `http://<baseurl>/login/` with the username and password.  The response will contain the token which has to be attached to every further request.  The token is valid either for a specified duration or till you logout by `POST`ing to `http://<base url>/logout/`.

Once you are logged in, all future requests will be screened through two authentication mechanisms
## Access Authentication ##
AccessAuth screens to check if the user making the request has the required access to the asset requested.  In a real world example, if a user requested to see the results of a form, the system will check if she should be able to perform the specified action on it.  Access is defined through Teams and Accounts.  An account is an enterprise subscribing to GlyphX service.  Accounts will have multiple teams which are groups of users.  **Teams own Assets**.  So an access screening is simply checking if the user belongs to a team with the required access to the asset.  

## Function Authentication ##
FuctionAuth handles the **type** of access that the user (or Team) should have.  It uses the magic of REST by using the _verb_ (`POST`, `GET`, `DELETE`, `PUT`) to understand the type of action to be performed.  Each team will be allowed only certain (or all) actions on assets.

## Putting AccessAuth and FunctionAuth to Work###
For GlyphX customers this allows for very detailed and flexible access controls.  They can create teams with differing access of various assets and add users to it.  Users can belong to multiple teams.  So we can have a user whose only function is to scan and create forms.  She can belong to all the teams and therefore able to create forms for all the teams.  But she will not be able to see the results of a single scan since the only access will be of type create (`POST`)

## Authentication Workflow ##
The following are the steps for the authentication

1. Make a login request by `POST`ing to `/login/` with the username and password
2. Receive the access token in the response.  If you are on web, a cookie is also set which will take care of all the future requests
3. Attach the access token to every request that you are sending (Unless you are on browser in which case the cookie will take care of everything)

# Sample APIs
## Login ##
Currently on Basic Auth according to [RFC2617](http://www.ietf.org/rfc/rfc2617.txt) is followed with a small twist following the awesome GitHub developers where all failed attempts will be responded with `404 Not Found`.
The login is done using

```
 POST /login/
```

** Headers **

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