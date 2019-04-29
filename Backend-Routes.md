## HTML

* `GET / StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users` - returns user information
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`follows`
* `POST /api/:followed_id/follows` - follow an artist, playlist, or user
* `DELETE /api/:followed_id/follows` - unfollow an artist, playlist, or user

`saves`
* `POST /api/:saved_id/saves` - save a song, playlist, or album
* `DELETE /api/:saved_id/saves` - unsave a song, playlist, or album
