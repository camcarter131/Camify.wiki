# Welcome to the Camify wiki!

## Database Schema

### `Users`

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
* index on `session_token, unique: true`

### `Songs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| album_id    | integer   | not null, indexed, foreign key |
| duration    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### `Albums`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| artist_id    | integer   | not null, indexed, foreign key |
| image_url    | string    |                                |
| release_year | integer   | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `Artists`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| image_url    | string    |                                |
| description  | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `Playlists`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| name         | string    | not null                       |
| user_id      | integer   | not null, indexed, foreign key |
| image_url    | string    |                                |
| description  | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `Playlist_songs` (join table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| song_id      | integer   | not null, indexed, foreign key |
| playlist_id  | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `Follows` (polymorphic join table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| followed_id  | integer   | not null, indexed, foreign key |
| followed_type| string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `Saves` (polymorphic join table)

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| saved_id     | integer   | not null, indexed, foreign key |
| saved_type   | string    | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |