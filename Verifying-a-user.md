### Path: 
/users/verify

### Method: 
Post

### Description:

Registers a new user. This user will not be activated and can not login until activated.

### Request Payload:

A JSON representing a verification.
It has to contain an email, verification code.
Example:

```javascript
{
    "email":"a.b@c.de",
    "confirmationCode":"123456"
}
```

### Response Payload:
Empty




