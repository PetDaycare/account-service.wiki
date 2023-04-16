### Path: 
/users

### Method: 
Post

### Description:

Registers a new user. This user will not be activated and can not login until activated.

### Request Payload:

A JSON representing a user.
It has to contain an email, password, fullname, username.
Example:

```javascript
{
    "email":"a.b@c.de",
    "password": "password",
    "fullname": "max mustermann",
    "username": "maxl"
}
```

### Response Payload:
Empty




