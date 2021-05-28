The following routes will render components below the `home` page `nav-bar`
- `/`
   - `Splash`
- `/login`
   - `SessionForm`
- `/signup`
   - `SessionForm`

The following routes will render components to the right of the `sidebar` and above the `playback-bar`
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


