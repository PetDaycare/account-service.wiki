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

### Responses:

* Status code: 200
  * Message: User successfully registered
  * Payload: None.
  * Meaning:  The user provided was successfully created in aws cognito. 
              The user will have to verify their email in order to log in.

* Status code: 400
  * Message: Invalid Request
  * Payload: None.
  * Meaning:  There was an error registering the user to aws cognito. Probably fields missing or malformed values.

* Status code: 409
  * Message: A user with this email is already signed up.
  * Payload: None.
  * Meaning:  There was an error registering the user to aws cognito because the email adress used is already registered.



