# Welcome to the Camify wiki!

## Database Schema

### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| album_id    | integer   | not null, indexed, foreign key |
| duration    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `album_id` references `albums`
* index on `album_id`

### `albums`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| artist_id    | integer   | not null, indexed, foreign key |
| image_url    | string    |                                |
| release_year | integer   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `artist_id` references `artists`
* index on `artist_id`

### `artists`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| image_url    | string    |                                |
| description  | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `playlists`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| user_id      | integer   | not null, indexed, foreign key |
| image_url    | string    |                                |
| description  | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`

### `playlist_songs` (join table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| song_id      | integer   | not null, indexed, foreign key |
| playlist_id  | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `song_id` references `songs`
* `playlist_id` references `playlists`
* index on `[:song_id, :playlist_id], unique: true`

### `follows` (polymorphic join table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| followed_id  | integer   | not null, indexed, foreign key |
| followed_type| string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `user_id` references `users`
* `followed_id` references `users, artists` or `playlists`
* index on `[:user_id, :followed_id], unique: true`

### `saves` (polymorphic join table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| saved_id     | integer   | not null, indexed, foreign key |
| saved_type   | string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* `user_id` references `users`
* `saved_id` references `songs, albums` or `playlists`
* index on `[:user_id, :saved_id], unique: true`