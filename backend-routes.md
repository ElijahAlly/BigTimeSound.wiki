# Backend Routes
# HTML
- `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
- `GET /api/users/:id` - returns all playlists created by user and liked songs by user
- `POST /api/users` - sign up
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `likes`
- `POST /api/likes` - like a song
- `DELETE /api/likes` - unlike a song
### `songs`
- `GET /api/songs/:id` - returns a single song
### `playlists`
- `POST /api/playlists` - create a playlist
- `DELETE /api/playlists` - delete a playlist
- `GET /api/playlists/:id` - returns a playlist
- `PATCH /api/playlists/:id` - edit a playlist
### `albums`
- `GET /api/albums/:id` - returns a single album
- `GET /api/albums` - returns all albums by a specific artist

