## HTML

 + `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
 + `GET /api/users` - return user's profile page
 + `POST /api/users` - sign up
 + `GET /api/users/show` - return user's channel page

### `session`
 + `GET /api/session` - restore session
 + `POST /api/session` - login
 + `DELETE /api/session` - logout

### `videos`
 + `GET /api/videos` - return relevant videos
 + `GET /api/video/:id` - return a specific video
 + `POST /api/video` - create a video
 + `PATCH /api/video/:id` - update a video
 + `DELETE /api/video/:id` - remove a video

### `comments`
 + `POST /api/videos/:video_id/comments` - create a comment on a specific video
 + `PATCH /api/comments/:id` - update a comment
 + `DELETE /api/comments/:id` - remove a comment

### `likes`
 + `POST /api/videos/:video_id/likes` - add likes on a specific video
 + `DELETE /api/videos/:video_id/likes` - unlike a video