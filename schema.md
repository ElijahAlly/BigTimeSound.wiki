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
| `album_id`        | integer   | not null, indexed, foreign key|
| `title`           | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

- `artist_id` refrences `artists`
- index on `[:album_id, :artist_id], unique: true`
---

## `artists`

| column name       | data type | details                        | 
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

---

## `albums`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `artist_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `artist_id` refrences `artists`
- index on `:artist_id, unique: true`
---

## `playlists`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `user_id` refrences `users`
- index on `:user_id, unique: true`
---

## `playlist_inclusions`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `song_id`         | integer   | not null, indexed, foreign key |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `song_id` refrences `songs`
- `playlist_id` refrences `playlist`
- index on `[:song_id, :playlist_id], unique: true`