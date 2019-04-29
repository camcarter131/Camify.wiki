The components are organized as follows:

* `Root`
  * `App`
    * `Nav`
    * `Main Component`
    * `Playbar`

The following routes, defined in App, will be rendered in the Main Component between the Nav and the Playbar.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/library`
  * `PlaylistIndex`
    * `PlaylistItem`
* `/browse/featured`
  * `PlaylistIndex`
    * `PlaylistItem`
* `/search`
  * `SearchBar`
* `/search/results`
  * `SearchBar`
  * `ArtistIndex`
    * `ArtistItem`
  * `AlbumIndex`
    * `AlbumItem`
  * `SongIndex`
    * `SongItem`

    


* `/playlists/:playlistId`
  * `PlaylistShow`
    * `SongItem`
* `/artists/:artistId`
  * `ArtistShow`
    * `SongItem`
    * `AlbumItem`
* `/albums/:albumId`
  * `AlbumShow`
    * `SongItem`
    




