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
| bookshelf_ids   | array     | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

## Books
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| title           | string    | not null, indexed, unique      |
| author_id       | integer   | not null, indexed, foreign key |
| description     | string    |                                |
| published_date  | date      |                                |
| cover_image_url | string    |                                |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |
* index on `title, unique: true`
* index on `author_id, unique: true`

## Bookshelves
| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| shelf_name  | string    | not null, indexed, unique |
| description | string    | not null                  |
| book_ids    | array     |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `shelf_name, unique: true`
* index on `book_ids elements, unique: {scope: book_ids}`

## Shelved Books
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| bookshelf_id | string    | not null, indexed, foreign key |
| book_id      | string    | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* joins table for Bookshelves and Books
* index on `bookshelf_id` referencing `bookshelves`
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