### `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `fname`           | string    |                           |
| `lname`           | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `pictures`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    |                                |
| `img_url`     | string    | not null                       |
| `creator_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `creator_id` references `users`
* index on `creator_id`

### `comments`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `photo_id`    | integer   | not null, indexed, foreign key |
| `body`        | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `photo_id` references `pictures`

### `follows`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `follower_id` references `users`
* index on `[:user_id, :follower_id], unique: true`
