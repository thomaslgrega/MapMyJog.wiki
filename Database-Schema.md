## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `email, unique: true`

## `comments`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `author_id`       | integer       | foreign key, not null, indexed |
| `body`            | string        | not null                       |
| `route_id`        | integer       | foreign key, not null, indexed |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `author_id` references `users`
* `route_id` references `jogs`
* index on `author_id`
* index on `route_id`

## `jogs`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `jogger_id`       | integer       | foreign key, not null, indexed |
| `distance`        | float         | not null                       |
| `completed`       | boolean       | not null                       |
| `runtime`         | float         |                                |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `jogger_id` references `users`
* index on `jogger_id`

## `friends`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | foreign key, not null, indexed |
| `friend_id`       | integer       | foreign key, not null, indexed |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `friend_id` references `users`
* `user_id` references `users`
* index on `friend_id`
* index on `user_id`