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

## Author

Default URL: `http://localhost:3000/api/author`

### GET /
Retrieve a collection of Authors. 

#### Attributes
* name
* surname
* dateOfBirth
* dateOfDeath
* quotes
* language
* ocupation
* nationality
* photo
* likes

Success: `200`,
Error: `500`

If no authors found, you will get a Status `200` with a message.

***

### GET /popular
Get the most popular authors, which have more than 10 likes.

#### Attributes
* name
* surname
* dateOfBirth
* dateOfDeath
* nationality
* language
* photo
* gender
* ocupation
* quotes

Success: `200`,
Error: `500`

If no authors found, you will get a Status `200` with a message.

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
* ocupation
* quotes
* reviews

If no author found, you will get a Status `200` with a message.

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
  gender: M,
  photo: *File*,
  ocupation: Writer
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

* dateOfBirth
* dateOfDeath
* gender
* nationality
* language
* ocupation

#### Body (example)
```
{ 
  dateOfBirth: 1984-02-22,
  dateOfDeath: 2017-05-02,
  gender: M,
  nationality: Argentina,
  language: Spanish,
  ocupation: Writer
}
```

#### Response
* status
* number of attributes changed
* message

Success: `200`,
Error: `500`

If no author was affected, you will get an `200` status with a message.

***

### POST /{id}/add/{bookid} - PROTECTED
Add a book to the Author list of books.

### Response
* message

Success: `201`,
Error: `500`

***

### POST /{id}/remove/{bookid} - PROTECTED
Remove a book from the Author list of books.

### Response
* message

Success: `201`,
Error: `500`

***

### POST /{id}/quote - PROTECTED

Add a quote to an Author.

#### Body (example)

```
{
  "quote": "An awesome quote!",
  "user": "John Doe"
}
```
#### Response
* message

Success: `201`, Error: `500`

***

### POST /{id}/review - PROTECTED

Add a review to an Author.

#### Body (example)

```
{
  "stars": "5",
  "comment": "This author is great!",
  "user": "John Doe"
}
```
#### Response
* message

Success: `201`, Error: `500`

***

### PATCH /like/{id} - PROTECTED
Like an author.

#### Body (example)

```
{
  likes: 1,
}
```
#### Response
* status
* nModified
* message

Success: `201`, Error: `500`

If no author was affected, you will get an `200` status with a message.

***

### DELETE /{id} - PROTECTED
Delete an Author. The books made by this author won't be deleted.

#### Response
* status
* number of users deleted
* message

Success: `200`,
Error: `500`

If no author was deleted, you will get an `200` status with a message.