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
        id: 11,
        artist_id: 4,
        album_id: 1
      },
      3: {
        id: 3,
        artist_id: 5,
        album_id: 2
      }
    },
    playlists: {
      11: {
        id: 11,
        name: 'playlist name',
        user_id: 3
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