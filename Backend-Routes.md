### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
#### `users`
* `GET /api/users` - returns user information
* `POST /api/users` - create new user

#### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

#### `pictures`
* `GET /api/px` - returns pictures
* `GET /api/px/:id` - returns a picture
* `POST /api/px` - post a picture
* `PATCH /api/px/id` - edit a picture (title and description)
* `DELETE /api/px/:id` - delete a picture

#### `follows`
* `GET /api/users/:user_id/follow` - follow a user
* `DELETE /api/users/:user_id/follow` - unfollow a user