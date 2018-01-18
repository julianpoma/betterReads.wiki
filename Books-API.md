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

## Book

Default URL: `http://localhost:3000/api/book`

### GET /