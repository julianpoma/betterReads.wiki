### Index
* [User](https://github.com/julianpoma/betterReads/wiki/API-Documentation/#user)
* [Author](https://github.com/julianpoma/betterReads/wiki/API-Documentation/#author)
* [Book]()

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

Success: `200`,
Error: `500`

***

### GET /{id}
Retrive a single User.

#### Attributes
* name
* surname
* email
* library
* dateOfBirth
* gender

Success: `200`,
Error: `500`

***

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
* message

Success: `201`,
Duplicated email: `409`,
Error: `500`

***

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
* message

Success: `201`,
Fail auth: `401`,
Error: `500`

***

### PATCH /{id} - PROTECTED
Update some attributes of an User. Available for the time being: *name, surname, dateOfBirth*.

#### Body (example)
```
{
  name: John,
  surname: Doe,
  dateOfBirth: 1993-12-31
}
```

#### Response
* number of attributes modified
* status
* message

Success: `200`,
Error: `500`

***

### DELETE /{id} - PROTECTED
Delete an user.

#### Response
* number of users deleted
* status
* message

Success: `200`,
Error: `500`

## Author

Default URL: `http://localhost:3000/api/author`

### GET /
Retrieve a collection of Authors. 

#### Attributes
* name
* surname
* gender

Success: `200`,
Error: `500`

***

### GET /{id}
Retrive a single Author.

#### Attributes
* name
* surname
* dateOfBirth
* dateOfDeath
* nationality
* language
* photo
* gender

Success: `200`,
Error: `500`

***

### POST /new - PROTECTED
Create a new Author. 

#### Body (example)

```
{ 
  name: Cal,
  surname: Nerport,
  dateOfBirth: 1985-09-23,
  dateOfDeath: null,
  nationality: US,
  language: English,
  photo: /path/to/photo,
  gender: M
}
```

#### Response
* _id
* name
* surname

Success: `201`,
Error: `500`

***

### PATCH /{id} - PROTECTED
Update some attributes of the Author. Currently available:

* dateOfDeath
* nationality
* language

#### Body (example)
```
{ 
  dateOfDeath: 2017-02-02,
  nationality: Argentina,
  language: Spanish,
}
```

#### Response
* status
* number of attributes changed
* message

Success: `200`,
Error: `500`