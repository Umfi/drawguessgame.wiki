# API Endpoints

## Register a user
POST http://localhost:8080/users/register

`{
    "name": "username",
    "email": "useremail@mail.com",
    "password": "userpassword"
}`

This returns a JWT which is required for further operations.

## Login a user
POST http://localhost:8080/users/login

`{
    "email": "useremail@mail.com",
    "password": "userpassword"
}`

This returns a JWT which is required for further operations.

## Get data from a user that is logged in (Needs token)
GET http://localhost:8080/users/me

## Logout a user (Needs token)
POST http://localhost:8080/users/logout

### How to send token
Send token in "Authorization Header" to authenticate user

`Authorization Bearer token`
