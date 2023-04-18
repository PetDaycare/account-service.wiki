### Path: 
/accounts/verify

### Method: 
Post

### Description:

Logs an account into the AWS Cognito system.

### Request Payload:

A JSON representing a login.
It has to contain an email, password.
Example:

```javascript
{
    "email":"",
    "password": ""
}
```

### Response Payload:
3 jwt tokens and a message.
The id token holds all the account information. like nickname and email.
The acces token will be used to authenticate an account against our other services.
The refresh token is currently unused but will in the furture be be able to be used to refresh the login so the user can stay logged in longer.
The message should not be used for system critical functions. Use http status codes for those. It's only there for easy confirmation by a human.

```javascript
{
"idToken": "xxxxx.yyyyyy.zzzzz",
"accessToken": "xxxxx.yyyyy.zzzz",
"refreshToken": "xxxxx.yyyyy.zzzz",
"message": "Successfully logged in"
}
```


