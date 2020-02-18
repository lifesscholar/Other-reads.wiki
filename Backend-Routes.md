## API Endpoints

### users
only: [:create, :show]
  shelves[:index, :show, :create, :update, :destroy]
* POST /api/users - signup
* GET /api/user/:user_id - gets user's information
#### shelves (Only the user's)
* GET /api/user/:user_id/shelves - get all of user's shelves (My Books)
* GET /api/user/:user_id/shelves/:id - get a specific shelf
* POST /api/user/:user_id/shelves - creates a new shelf
* DELETE /api/user/:user_id/shelves/:id - destroys a non-default shelf
* PATCH /api/user/:user_id/shelves/:id - updates a shelf
* PUT /api/user/:user_id/shelves/:id - updates a shelf

### session
only: [:create, :destroy]
* POST /api/session - log in
* DELETE /api/session - log out

### books
only: [:show]
* GET /api/book/:id - returns specific book's information

### shelved books
only: [:create, :destroy]
* POST /api/shelved_books - creates a new joins relationship between a book and a shelf
* DELETE /api/shelved_books/:id - destroys a joins relationship between a book and a shelf

### reviews
only: [:create, :destroy, :update]
* POST /api/reviews - creates a new book review
* PUT /api/reviews/:id - updates a book review
* PATCH /api/reviews/:id - updates a book review
DELETE /api/reviews/:id - destroys a book review
