## General comments

### Headers
All request must be send with the following headers:

`Content-Type: application/json`

Some routes are protected with JWT Authentication. To access them, you must obtain a token by login in with a valid user account. More on that, later.
Once obtained the token, include it in the following header:

`Authorization: Bearer $token`

If a token is not passed or invalid, you will get a `401 Unauthorized` response.

### Dev mode
On dev mode, the default URL is `http://localhost:3000/api`. To start your local server, you can type `npm start` in the console. The nodemon included package will execute.

## User

Default URL: `http://localhost:3000/api/user`

### GET /
Retrieve a collection of Users. 

#### Attributes
* name
* surname
* email
* library

##### Status: 
Success: `200`,
Error: `500`

### GET /{id}
Retrive a single User.

#### Attributes
* name
* surname
* email
* library
* dateOfBirth
* gender

##### Status: 
Success: `200`,
Error: `500`

### POST /signup
Create a new user. 

#### Body (example)

```
{ 
  email: test@test.com
  password: secret
  name: Test
  surname: Test
  dateOfBirth: 2017-02-02
  gender: M or F
}
```

#### Response
* _id
* email

##### Status: 
Success: `201`,
Error: `500`

___

### POST /login
Login with an account.

#### Body (example)

```
{ 
   email: test@test.com
   password: secret
}
```

#### Response
* token

##### Status: 
Success: `201`,
Fail auth: `401`,
Error: `500`


