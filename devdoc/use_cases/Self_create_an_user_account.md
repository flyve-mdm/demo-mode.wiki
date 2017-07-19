# Self create an user account

## Self create an user account requests

### Obtaining a session token
The dashboard must first acquire a session token issuing a request like this:

The user_token is the token of the service account preconfigured in the dashboard

```
GET http://api.domain.com/initSession?user_token=45erjbudklq5865sdkjhjks
Content-Type: application/json
```
Note: **the header is required**

Answer :

```
200 OK
{
   "session_token": "83af7e620c83a50a18d3eac2f6ed05a3ca0bea62"
}
```

### Instanciation of the user
After a session token is acquired, the dashboard must create a user account. The property **_newsletter** must contain a non zero value to register the user in the newsletter.

```
POST http://api.domain.com/PluginFlyvemdmdemoUser?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```

Payload 

```json
{"input":
  {
    "name": "emailaddress@domain.com",
    "password": "p@ssw0rd",
    "password2": "p@ssw0rd",
    "firstname": "John",
    "realname": "Doe",
    "_newsletter": "1"
  }
}
```

Answer :

```
200 OK
{
   "id": 19
}
```

On success the demo plugin created the user account, an entity for him, and a default fleet. An email is sent to the email address to validate the account creation.

### Account validation

The email contains a validation link to the dashboard. The dashboard "converts" the request from a HTTP GET verb to a HTTP PUT verb.

The link in the email contains a validation ID and an associated valdiation token. The validation token is provided in the body of the request, the ID can be provided either in the URL, either in the body. Refer th GLPI's API documentation. 

```
PUT http://api.domain.com/PluginFlyvemdmdemoAccountvalidation/4?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```

Payload 

```json
{"input":
  {
    "_validate": "6543654dsfjkqs5465786764"
  }
}
```

Answer if success

```
200 OK
[{"10":true, "message": ""}]
```

Answer if the request fails

```
400 Bad Request
```



### Logout after creation

```
GET http://api.domain.com/killSession?session_token=83af7e620c83a50a18d3eac2f6ed05a3ca0bea62
Content-Type: application/json
```

The answer should contain an empty body

Answer if the request succeeds

```
200 OK
```
Answer if the request fails

```
400 Bad Request
```



