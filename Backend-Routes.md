# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
## `users`
* `GET /api/users/` - not sure if needed yet...
* `GET /api/users/:id` - returns current users' information
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user information

## `session`
* `POST /api/session/` - log in
* `DELETE /api/session/` - log out

## `posts`
* `GET /api/posts/` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns the post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

## `comments`
* `POST /api/comments` - creates a comment
* `PATCH /api/comments` - updates a comment
* `DELETE /api/comments/:id` - deletes a comment

## `friendships`
* `POST /api/friendships` - creates a friendship
* `DELETE /api/friendships/:id` - deletes a friendship
