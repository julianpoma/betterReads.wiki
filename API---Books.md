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

Retrieve a collection of Books.

Attributes
* isbn
* title
* author.name
* author.surname
* description
* image
* reviews
* quotes
* genre
* likes

Success: `200`, Error: `500`

If no books found, you will get a Status `200` with a message.

***

### GET /popular
Get the most popular books, which have more than 10 likes.

#### Attributes
* isbn
* title
* author.name
* author.surname
* description
* image
* reviews
* quotes
* genre
* likes

Success: `200`,
Error: `500`

If no books found, you will get a Status `200` with a message.

***

### GET /{id}

Retrieve a single book.

Attributes
* isbn
* title
* author.name
* author.surname
* description
* image
* likes
* quotes
* reviews

Success: `200`, Error: `500`

***

### GET /genre/{genre}
Get a list of books that match the :genre

Attributes
* isbn
* title
* author.name
* author.surname
* description
* image
* likes
* quotes
* reviews

Success: `200`, Error: `500`

***

### POST /new - PROTECTED

Create a new book instance.

#### Body (example)

```
{
  "isbn": "1231237812478123",
  "title": "Deep Work",
  "name": "Cal",
  "surname": "Newport",
  "description": "Book of productivity",
  "image": *File*
  "genre": "No ficción"
}
```

To add quotes and reviews to the book, please check the respective request.

#### Response
* _id
* message
* code: 2

Code: `2 - Book created`

If the name and surname on the body matches an Author which is already on the DB, the book will be added automatically to its array of books. In this case, the response will be

#### Response
* _id
* message
* author._id
* code: 1

Code: `1 - Book created and added to author`

Success: `201`, Error: `500`

***

### POST /quote/{id} - PROTECTED

Add a quote to a book.

#### Body (example)

```
{
  "quote": "An awesome quote!",
  "user": "Test Test"
}
```
#### Response
* message

Success: `201`, Error: `500`

***

### POST /review/{id} - PROTECTED

Add a review to a book.

#### Body (example)

```
{
  "stars": "5",
  "comment": "This book is great!",
  "user": "John Doe"
}
```
#### Response
* message

Success: `201`, Error: `500`

***

### PATCH /{id} - PROTECTED
Update some attributes of the Book. Currently available:

* title
* description
* image
* genre

#### Body (example)
```
{
  "title": "How to be a greade A student",
  "description": "Book of productivity",
  "image": "path/to/image",
  "genre": "No ficción"
}
```

#### Response
* status
* number of attributes changed
* message

Success: `200`,
Error: `500`

***

### PATCH /like/{id} - PROTECTED
Like a book.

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

If no book was affected, you will get an `200` status with a message.

***

### DELETE /{id}/{name}/{surname} - PROTECTED
Delete a book.

This route will delete the book and also remove it from the author library that matches {name} {surname}.

Success: `201`, Error: `500`