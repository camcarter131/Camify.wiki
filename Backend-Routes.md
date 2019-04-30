## HTML

* `GET / StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`songs`
* `GET /api/songs` - returns songs
* `GET /api/songs/:id` - returns song

`artists`
* `GET /api/artists` - returns artists
* `GET /api/artists/:id` - returns artist

`albums`
* `GET /api/albums` - returns albums
* `GET /api/albums/:id` - returns album

`playlists`
* `GET /api/playlists` - returns playlists
* `GET /api/playlists/:id` - returns playlist
* `POST /api/playlists` - create new playlist
* `PATCH /api/playlists/:id` - update playlist
* `DELETE /api/playlists/:id` - delete playlist

`saves`
* `POST /api/saves/:id` - save a song, playlist, artist, or album
* `DELETE /api/saves/:id` - unsave a song, playlist, artist, or album
