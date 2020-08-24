## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - Returns a user
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `routes`
* `GET /api/users/:user_id/routes` - returns routes for a specific user
* `GET /api/routes/:id` - returns a route
* `POST /api/routes` - creates a route
* `PATCH /api/routes/:id` - edit a route
* `DELETE /api/routes/:id` - remove a route

### `jogs`
* `GET /api/users/:user_id/jogs` - returns jogs for a specific user
* `GET /api/jogs/:id` - returns a jog
* `POST /api/jogs` - creates a jog
* `PATCH /api/jogs/:id` - edit a route
* `DELETE /api/jogs/:id` - remove a route

### `friends`
* `GET /api/users/:user_id/friends` - returns friends for a specific user
* `POST /api/friends` - create a "friend" relation between two users
* `DELETE /api/friends/:id` - remove a "friend" relation between two users

### `comments`
* `GET /api/:route_id/comments` - returns comments for a specific route
* `POST /api/:route_id/comments` - creates a comment for a specific route
* `PATCH /api/comments/:id` - updates a comment
* `DELETE /api/comments/:id` - removes a comment