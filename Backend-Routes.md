# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - logs in a user
+ `DELETE /api/session` - logs out a user

### `tracks`

+ `GET /api/users/:creatorId/tracks` - returns all tracks by a specific creator
+ `GET /api/tracks/:id` - returns a specific track's info
+ `POST /api/tracks/` - creates a track
+ `DELETE /api/tracks/:id` - deletes a track

### `comments`