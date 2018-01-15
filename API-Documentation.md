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

`{
quote: String
}`

and a review
`{
stars: Number,
comment: String,
user: String
}`