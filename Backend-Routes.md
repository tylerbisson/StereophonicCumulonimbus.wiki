# Backend Routes

## HTML
`GET /` `StaticPagesController#root`

## API Endpoints
### `users`
`GET` `/api/users/:id` - returns user 

`POST` `/api/users` - creates new user 

### `session`
`POST` `/api/session` - log in

`DELETE` `/api/session` - log out

### `recordings`
`GET` `/api/recordings` - returns all recordings

`GET` `/api/recordings/:id` - returns a recording

`POST` `/api/recordings` - creates a recording

`PATCH` `/api/recordings/:id` - edit a chirp

`DELETE` `/api/recordings/:id` - remove a chirp

### `comments`
`POST` `/api/recordings/:recording_id/comments` - comment on a recording

`DELETE` `/api/recordings/:recording_id/comments` - deletes a comment 