# Database Schema

## `users`
| column name      | datatype    | details|
| -------------    |:-----------:| -----  |
| `id`             | integer     | not null, primary key|
| `username`       | string      | not null, indexed, unique|
| `email`          | string      | not null, indexed, unique|
| `session_token`  | string      | not null, indexed, unique|
| `created_at`     | datetime    | not null |
| `updated_at`     | datetime    | not null |


## `boards`
| column name      | datatype    | details|
| -------------    |:-----------:| -----  |
| `id`             | integer     | not null, primary key|
| `user_id`        | integer     | not null, indexed, foreign key|
| `name`           | string      | not null |
| `description`    | string      | not null |
| `created_at`     | datetime    | not null |
| `updated_at`     | datetime    | not null |


## `pins`
| column name      | datatype    | details|
| -------------    |:-----------:| -----  |
| `id`             | integer     | not null, primary key|
| `user_id`        | integer     | not null, indexed, foreign key|
| `board_id`       | integer     | not null, indexed, foreign key|
| `title`          | string      | not null |
| `description`    | string      | optional |
| `created_at`     | datetime    | not null |
| `updated_at`     | datetime    | not null |