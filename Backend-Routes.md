### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
#### `users`
* `GET /api/users` - returns user information
* `POST /api/users` - create new user

#### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

#### `photos`
* `GET /api/photo` - returns photos
* `GET /api/photo/:id` - returns a photo
* `POST /api/photo` - post a photo
* `PATCH /api/photo/id` - edit a photo (title and description)
* `DELETE /api/photo/:id` - delete a photo

#### `comments`
* 'GET /api/pictures/:photo_id/comments' - returns a photo's comments
* 'POST /api/pictures/:photo_id/comments' - post a comment for a photo
* 'PATCH /api/comments/:id' - edit a photo's comment
* 'DELETE /api/comments/:id' - delete a photo's comment

#### `follows`
* `GET /api/users/:user_id/follow` - follow a user
* `DELETE /api/users/:user_id/follow` - unfollow a user