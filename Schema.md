# Postgres Database Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `username`        | string        | not null, indexed, unique |
| `bio`             | string        |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `songs`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null, indexed, unique      |
| `description`   | string        |                                |
| `search_tags`   | string        |                                |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `artist_id` references `users`
* index on `artist_id`
* index on `title, unique: true`
* stores album cover in ActiveStorage
* stores song url in ActiveStorage

## `comments`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `song_id`       | integer       | not null, indexed, foreign key |
| `body`          | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `user_id` references `users`
* `song_id` references `songs`
* index on ```[:song_id, :user_id], unique: true```

## `follows`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | integer       | not null, indexed, foreign key |
| `following_id`  | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `user_id` references `users`
* `following_id` references `users`
* index on ```[:song_id, :user_id], unique: true```