The components are organized as follows:

* `Root`
  * `App`
    * `Nav`
    * `Main Component`
    * `Footer`

The following routes, defined in App, will be rendered in the Main Component between the Nav and the Footer
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/library`
  * `Library`
    * `PlaylistIndex`
      * `PlaylistItem`
    * `SongIndex`
      * `SongItem`
    * `AlbumIndex`
      * `AlbumItem`
    * `ArtistIndex`
      * `ArtistItem`
* `/home`
  * `Home`
    * `PlaylistIndex`
      * `PlaylistItem`
    * `ArtistIndex`
      * `ArtistItem`
* `/search`
  * `SearchBar`
    * `SearchResult`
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
    




