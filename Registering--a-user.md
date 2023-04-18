### Path: 
/accounts

### Method: 
Post

### Description:

Registers a new account. This account will not be activated and can not login until activated.

### Request Payload:

A JSON representing a account.
It has to contain an email, password, fullname, accountname.
Example:

```javascript
{
    "email":"a.b@c.de",
    "password": "password",
    "fullname": "max mustermann",
    "accountname": "maxl"
}
```

### Responses:

* Status code: 200
  * Message: Account successfully registered
  * Payload: None.
  * Meaning:  The account provided was successfully created in aws cognito. 
              The account will have to verify their email in order to log in.

* Status code: 400
  * Message: Invalid Request
  * Payload: None.
  * Meaning:  There was an error registering the account to aws cognito. Probably fields missing or malformed values.

* Status code: 409
  * Message: A account with this email is already signed up.
  * Payload: None.
  * Meaning:  There was an error registering the account to aws cognito because the email adress used is already registered.



