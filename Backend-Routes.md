## HTML

* `GET / StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users` - returns user information
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`songs`
* `GET /api/songs` - returns songs (filtered by `data/params`)
* `GET /api/songs/:song_id` - returns song

`artists`
* `GET /api/artists` - returns artists (filtered by `data/params`)
* `GET /api/artists/:artist_id` - returns artist

`albums`
* `GET /api/albums` - returns albums (filtered by `data/params`)
* `GET /api/albums/:album_id` - returns album

`playlists`
* `GET /api/playlists` - returns playlists (filtered by `data/params`)
* `GET /api/playlists/:playlist_id` - returns playlist
* `POST /api/playlists` - create new playlist
* `PATCH /api/playlists/:playlist_id` - update playlist
* `DELETE /api/playlists/:playlist_id` - delete playlist

`follows`
* `POST /api/:followed_id/follows` - follow an artist, playlist, or user
* `DELETE /api/:followed_id/follows` - unfollow an artist, playlist, or user

`saves`
* `POST /api/:saved_id/saves` - save a song, playlist, or album
* `DELETE /api/:saved_id/saves` - unsave a song, playlist, or album
