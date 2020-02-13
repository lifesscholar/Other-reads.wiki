Components are organized as follows:

* Root
  * App
    * Navigation Bar
    * (Main Components)
    * Footer

The following routes, defined in `App`, will render as Main Components, between the `NavBar` and `Footer`:

* /
  * If logged in: Home page, with SignOut button and search form.
  * If logged out: Home page, with Sign In and Sign Up buttons
* /log_in
  * SessionForm
* /sign_up
  * SessionForm
* /users/:userId
  * Profile
  * ShelvesIndex
  * ShelvesForm - To create new bookshelf (only if current user matches :userId)
* /users/:userId/:shelfId
  * ShelvesShow
  * ShelvesForm - To create new bookshelf (only if current user matches :userId)
* /books
  * BooksIndex
    *BookIndexItem
* /books/:bookId
  * BookShowPage
  * ReviewIndex - shows reviews of the book
* /reviews/new
  * ReviewForm - create new review
