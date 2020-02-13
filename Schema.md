# Database Schema

## Users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

## Books
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| title           | string    | not null, indexed              |
| author          | string    | not null, indexed              |
| description     | string    |                                |
| published_date  | date      |                                |
| cover_image_url | string    |                                |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* index on `title`
* index on `author_id`
* index on `{title, author}, unique: true`

## Genres
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| title           | string    | not null, indexed              |
| description     | string    |                                |

## Genre-Book Joins Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| book_id     | integer   | not null, foreign key |
| genre_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* connects `books` and `genres`

## Shelves
| Column Name | Data Type | Details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| user_id     | integer   | not null, indexed, unique, foreign key |
| shelf_name  | string    | not null, indexed, unique              |
| description | string    | not null                               |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |
* index on `shelf_name, unique: true`
* index on `book_ids elements, unique: {scope: book_ids}`

## Shelved Books
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| shelf_id     | string    | not null, indexed, foreign key |
| book_id      | string    | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* joins table for Bookshelves and Books
* index on `shelf_id` referencing `shelves`
* index on `book_id` referencing '`books`

## Reviews
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | string    | not null, indexed, foreign key |
| book_id     | string    | not null, indexed, foreign key |
| body        | text      |                                |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on `user_id` references `users`
* index on `book_id` references `books`