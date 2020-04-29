# Backend Routes

## HTML
* `GET` `/` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET` `/api/users` - returns the user information of boards and pins, and for the User Search feature
* `POST` `/api/users` - sign up

### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

### `boards`
* `GET` `/api/users/:user_id/boards` - returns relevant boards (filtered by data/params)
* `GET` `/api/users/:user_id/boards/:id` - returns a board
* `POST` `/api/boards` - creates a board
* `PATCH` `/api/boards/:id` - edit a board
* `DELETE` `/api/boards/:id` - remove a board

### `pins`
* `GET` `/api/pins` - returns relevant pins (filtered by data/params)
* `GET` `/api/pins/:id` - returns a pin
* `POST` `/api/pins` - creates a pin
* `PATCH` `/api/pins/:id` - edit a pin
* `DELETE` `/api/pins/:id` - remove a pin
