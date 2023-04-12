### Paths: 

* /users/{userid}

### Method: 
Put

### Description:

Edites a user  depending on the url.
/users/{userid} edites a single user selected by the suplied user id.
(insert the id in place of "{userid}" without "{}" )

The Payload should be a user transfer object with all fields filled out.

**!Important!**
**Empty fields will be set to null on the backend!! 
Do not leave empty fields unless you want them to be set to null **


### Request Payload:

A JSON Representing a user.
Should include:

1. Email
2. Password
3. Activation status

Example:

```javascript
{
  "email": "a.b@c.de",
  "passord": "password",
  "activated": false
}
```

### Response Payload:
A JSON representing the user and some links.
It will contain:
1. The user id
2. The email of the user
3. Activation status
4. A link to the specific user ressource
5. A link to the general users resource
6. A link to the loginsession ressource

Example:

```javascript
{
  "userId": 526,
  "email": "a.b@c.de",
  "activated": false,
  "_links": {
    "self": {
      "href": "http://localhost:8080/users/602"
    },
    "users": {
      "href": "http://localhost:8080/users"
    },
    "login": {
      "href": "http://localhost:8080/loginsessions"
    }
  }
}
```
