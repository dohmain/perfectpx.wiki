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
* `GET /api/photo` - returns pictures
* `GET /api/photo/:id` - returns a picture
* `POST /api/photo` - post a picture
* `PATCH /api/photo/id` - edit a picture (title and description)
* `DELETE /api/photo/:id` - delete a picture

#### `follows`
* `GET /api/users/:user_id/follow` - follow a user
* `DELETE /api/users/:user_id/follow` - unfollow a user