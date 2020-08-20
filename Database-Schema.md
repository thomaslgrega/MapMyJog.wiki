## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `date_of_birth`   | date          | not null                  |
| `gender`          | string        | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `session_token, unique: true`
* index on `email, unique: true`

## `comments`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `author_id`       | integer       | foreign key, not null, indexed |
| `route_id`        | integer       | foreign key, not null, indexed |
| `body`            | string        | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `author_id` references `users`
* `route_id` references `routes`
* index on `author_id`
* index on `route_id`

## `jogs`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `jogger_id`       | integer       | foreign key, not null, indexed |
| `route_id`        | integer       | foreign key, not null, indexed |
| `runtime`         | float         |                                |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `jogger_id` references `users`
* `route_id` references `routes`
* index on `jogger_id`
* index on `route_id`

## `routes`
| **column name**   | **data type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `creator_id`      | integer       | foreign key, not null, indexed |
| `name`            | string        | not null, indexed              |
| `distance`        | float         | not null                       |
| `description`     | text          |                                |
| `waypoints`       | float         | not null, not null, array      |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |
* `creator_id` references `users`
* `waypoints` is an array
* index on `name`
* index on `creator_id`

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