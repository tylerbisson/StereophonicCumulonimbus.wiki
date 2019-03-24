# Backend Routes

## HTML
`GET /` `StaticPagesController#root`

## API Endpoints
### `users`
`GET` `/api/users/:id` - returns user 

`POST` `/api/users` - creates new user 

### `session`
`POST` `/api/session` - logs in

`DELETE` `/api/session` - logs out

### `recordings`
`GET` `/api/recordings` - returns all recordings

`GET` `/api/recordings/:id` - returns a recording

`POST` `/api/recordings` - creates a recording

`PATCH` `/api/recordings/:id` - edits a recording

`DELETE` `/api/recordings/:id` - removes a recording

### `comments`
`POST` `/api/recordings/:recording_id/comments` - comments on a recording

`DELETE` `/api/recordings/:recording_id/comments` - deletes a comment 