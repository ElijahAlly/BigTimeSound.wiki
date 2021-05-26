 ```JS
{
  entities: {
    songQueue: {
      1: {
        id: 1,
        url: "https://api.spotify.com/song1...",
        albumId: 11,
      },
      2: {
        id: 1,
        url: "https://api.spotify.com/song3...",
        albumId: 11,
      },
      3: {
        id: 1,
        url: "https://api.spotify.com/song7...",
        albumId: 11,
      }
    },
    user: {
      11: {
        id: 11,
        username: "blue_macaw",
      }
    },
    likedSongs: {
      11: {
        song_id: 11,
      }
    },
    playlists: {
      11: {
        playlist_id: 11,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 11 }
 }
```