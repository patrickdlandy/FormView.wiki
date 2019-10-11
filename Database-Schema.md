# Database Schema

## Users:

Each record in the users table corresponds to a user of the site. The user's password is never stored in the table (only a session token and a hash output of the salted password).

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

Forms:

A form belongs to a user, the creator of the form. A form has many elements.

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| user_id     | integer   | not null, indexed, foreign key |
| description | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

Elements:

A form element belongs to a form. The body contains a question to the user taking the survey. The element type indicates whether the element is multiple choice, drop-down, etc. A form element has many options.

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| form_id     | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| order       | integer   | not null                       |
| element_type| string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

Options:

An option belongs to a form element. For example, a multiple choice question element may have 4 options to choose from, each with a title, body, and order.

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| element_id  | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| order       | integer   | not null                       |
| option_type | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

Responses: (To be implemented)

A response represents the selection of an option on a form element by a user taking the survey. A response belongs to a user and an option.

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | string    | not null, indexed, foreign key |
| option_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

Submissions: (To be implemented)

A submission represents the selection of a response.