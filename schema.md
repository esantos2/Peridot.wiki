# Database Schema

## `users`
| column name      | datatype    | details|
| -------------    |:-----------:| -----  |
| `id`             | integer     | not null, primary key|
| `username`       | string      | not null, indexed, unique|
| `email`          | string      | not null, indexed, unique|
| `session_token`  | string      | not null, indexed, unique|
| `password_digest`| string      | not null |
| `created_at`     | datetime    | not null |
| `updated_at`     | datetime    | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `boards`
| column name      | datatype    | details|
| -------------    |:-----------:| -----  |
| `id`             | integer     | not null, primary key|
| `user_id`        | integer     | not null, indexed, foreign key|
| `name`           | string      | not null, indexed, unique |
| `description`    | text        |  |
| `category`       | string      |  |
| `created_at`     | datetime    | not null |
| `updated_at`     | datetime    | not null |
* `user_id` references `users`
* index on `user_id, unique: true`
* index on `name, unique: true`

## `pins`
| column name      | datatype    | details|
| -------------    |:-----------:| -----  |
| `id`             | integer     | not null, primary key|
| `user_id`        | integer     | not null, indexed, foreign key|
| `board_id`       | integer     | not null, foreign key|
| `title`          | string      | not null, indexed, unique |
| `description`    | text        |  |
| `link`           | string      |  |
| `created_at`     | datetime    | not null |
| `updated_at`     | datetime    | not null |
* `user_id` references `users`
* `board_id` references `boards`
* index on `user_id, unique: true`
* index on `title, unique: true`