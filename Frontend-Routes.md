The following routes will render components below the `nav-bar` on the `home` page 
- `/`
   - `Splash`
- `/login`
   - `SessionForm`
- `/signup`
   - `SessionForm`

The following routes will render components to the right of the `sidebar` and above the `playback-bar` once logged in
- `/search`
   - `SearchBar`
      - `SearchForm`
   - `/search/query`
      - `SearchResultsIndex`
         - `SearchResultsItem`
   - `SearchNavBar`
      - `SearchTabs`
- `/playlists/new`
   - `PlaylistForm`
- `/playlist/:playlistId`
   - `PlaylistComponent`
      - `PlaylistSongs`  
         - `SongComponent`
   - `EditPlaylistModal`
- `/albums/albumId`
   - `AlbumComponent`
      - `SongComponent`
- `/artist/artistId`
   - `ArtistComponent`
      - `Photo`
      - `Songs`
      - `Albums`
      - `Playlists`


