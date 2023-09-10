### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username`, `email`, and `session_token`
* `users` have many `videos` and `comments`

***

### `videos`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id`
* `user_id` references to `user`
* `videos` belongs to `user`
* `videos` has many `comments`
* `videos` has many `likes`/`dislikes`

***

### `comments`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |


* index on `author_id` and `video_id`
* `author_id` references to `user`
* `video_id` references to `video`

***

### `likes`/`dislikes`

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `user_like`   | boolean   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `video_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `user_id` and `video_id`
* `user_id` references to `user`
* `video_id` references to `video`