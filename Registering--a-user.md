### Path: 
/users

### Method: 
Post

### Description:

Registers a new user. This user will not be activated and can not login until activated.

### Request Payload:

A JSON representing a login.
It has to contain an email and password.
Example:

```javascript
{ 
email:"a.b@c.de", 
password:"password" 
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



