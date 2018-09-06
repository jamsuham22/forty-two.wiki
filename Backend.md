# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` 
* `POST /api/users` 

### `session`
* `GET /api/session` log in
* `POST /api/session` log out

### `photos`
* `GET /api/photos` photos
* `GET /api/photos/:id` photo
* `POST /api/photos` creates photo page
* `PATCH /api/photos` edit photo info
* `DELETE /api/photos` delete photo page

### `follows`
* `POST /api/users/:user_id/follows` follow 
* `DELETE /api/users/:user_id/follows` unfollow

### `likes`
* `POST /api/photos/:photo_id/likes` like photo
* `DELETE /api/photos/:photo_id/likes` unlike photo

### `comments`
* `POST /api/photos/:photo_id/comments` post a comment
* `PATCH /api/photos/:photo_id/comments` edit a comment
* `DELETE /api/photos/:photo_id/comments` delete a comment
