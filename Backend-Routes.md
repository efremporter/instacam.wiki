## HTML
* `GET /` - StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users/:user_id/posts` - returns all posts from a user
* `GET /api/users` - returns all users for the User Search feature
* `SHOW /api/users/:user_id` - displays a user's profile
* `POST /api/users` - creates a new user (sign up)
* `PATCH /api/users/:user_id` - updates the current user's profile
* `DELETE /api/users/:user_id` - deletes the current user

### `session`
* `POST /api/session` - create a new session (log in)
*  `DELETE /api/session` - destroy a session (log out)

### `posts`
* `GET /api/posts/:id` - return a post
* `POST /api/posts` - create a post
* `DELETE /api/post/:id` - delete a post
* `PATCH /api/post/:id` - edit a post

### `likes`
* `POST /api/likes` - like a post
* `DELETE /api/likes/:id` unlike a post

### `comments`
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment