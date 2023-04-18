### Path: 
/accounts/verify

### Method: 
Post

### Description:

Verifies a account email. They will need the verification code sent to their email adress when they signed up. 
Currently this email is sent from my private email adress. This will be changed later.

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




