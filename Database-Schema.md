# Database Schema

users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

forms

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| user_id     | integer   | not null, indexed, foreign key |
| description | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

elements

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| form_id     | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| order       | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |