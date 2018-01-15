Welcome to the betterReads wiki!

This is a brief explanation of the supported endpoints by the API.

# Models
The APP itself consists on 3 main models.

## User
Attributes:

* `email: String, Required`
* `password: String, Hashed`
* `name: String, Required`
* `surname: String, Required`
* `dateOfBirth: String, Required`
* `gender: Enum: [M, F]`
* `library: Array of Book`

## Author
Attributes:

* `name: String, Required`
* `surname: String, Required`
* `dateOfBirth: String, Required`
* `dateOfDeath: String`
* `gender: Enum: [M, F]`
* `nationality: String`
* `language: String`
* `photo: String`
* `books: Array of Book`


## Book
Attributes:

* `isbn: String, Required`
* `title: String, Required`
* `author: { name: String, Required, surname: String, Required }`
* `description: String`
* `image: String`
* `genre: Enum: ['No ficción', 'Novela', 'Poesía', 'Ensayo', 'Terror', 'Filosofía', 'Policial', 'Fantástico', 'Biografía', 'Autobiografía', 'Diario de viajes'], Required`
* `quotes: Array of quote`
* `reviews: Array of review`

Where a quote has the following structure

`{ quote: String }`

and a review

`{ stars: Number, comment: String, user: String }`

# API Endpoits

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
Attributes:
* name
* surname
* email
* library

### GET /id
Retrive a single User.
Attributes:
* name
* surname
* email
* library
* dateOfBirth
* gender