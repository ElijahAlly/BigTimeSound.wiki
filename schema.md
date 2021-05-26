# Postgres Database Schema
---
## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
---

## `likes`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `song_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `user_id` refrences `users`
- `song_id` refrences `songs`
- index on `[:song_id, :user_id], unique: true`
---

## `songs`

| column name       | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | integer   | not null, primary key         |
| `artist_id`       | integer   | not null, indexed, foreign key|
| `title`           | string    | not null                      |
| `url`             | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

- `artist_id` refrences `artists`
- index on `:artist_id, unique: true`
---

## `artists`

| column name       | data type | details                        | 
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `album_id`        | string    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `album_id` refrences `albums`
- index on `:album_id, unique: true`
---

## `albums`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `artist_id`       | integer   | not null, indexed, foreign key |
| `song_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `artist_id` refrences `artists`
- `song_id` refrences `songs`
- index on `[:song_id, :artist_id], unique: true`
---

## `playlists`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `song_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `user_id` refrences `artists`
- `song_id` refrences `songs`
- index on `[:song_id, :user_id], unique: true`
---
