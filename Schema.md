# Postgres Database Schema

### `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, unique          |
| `name`            | string    | not null, indexed         |
| `username`        | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username`, unique: true`
* index on `name`
* index on `session_token, unique: true`
* `has_many posts`
* `has_many follows`

### `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `author_id` | integer   | not null, indexed, foreign key |
| `images`    | blob      | not null                       | 
| `caption`   | string    |                                |
| `location`  | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `author_id` references `users`
* index on `author_id`
* `has_many likes`
* `has_many comments`
* `belongs_to author`

### `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `post_id` references `posts`
* index on `[:user_id, :post_id], unique: true`
* `belongs_to post`
* `belongs_to user`

### `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `post_id` references `posts`
* `belongs_to post`
* `belongs_to user`

### `follows`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, foreign key          |
| `friend_id`  | integer   | not null, foreign key          |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `friend_id` references `users`
* `belongs_to user`