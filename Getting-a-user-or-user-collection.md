### Paths: 
* /users
* /users/{userid}

### Method: 
Get

### Description:

Retrieves a user or collection of users depending on the url.
/users retrieves all users and does not take any parameters.
/users/{userid} retrieves a single user selected by the suplied user id.
(insert the id in place of "{userid}" without "{}" )


### Request Payload:

Should be empty. Anything in the body will be ignored.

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



