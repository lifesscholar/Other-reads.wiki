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