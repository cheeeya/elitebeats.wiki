# Routes

## HTML
* `GET` `StatePagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns user information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout
### `songs`
* `GET /api/songs` - returns filtered song list
* `GET /api/songs/:id` - returns song
* `POST /api/songs` - creates new song
* `DELETE /api/songs` - deletes song
* `PATCH /api/songs/:id` - updates song data
### `comments`
* `POST /api/comments` - create new comment
* `DELETE /api/comments/:id` - delete comment

## Frontend Routes
* `/login`
* `/signup`
* `/stream` - song list, homepage 
* `/users/:userId` - user profile
* `/songs/new` - create new song
* `/songs/:songId` - song show
* `/songs/:songId/edit` - update song 