 ```JS
{
  entities: {
    albums: {
      1: {
        id: 1,
        name: 'album name here',
        artist_id: 2
      },
      2: {
        id: 2,
        name: '2nd album name here',
        artist_id: 2
      },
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