### `users`
* `GET /api/users` - returns the user information of displayed videos and for the User Search feature and User list.
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `videos`
* `GET /api/videos` - returns relevant videos (filtered by data/params)
* `GET /api/videos/:id` - returns specified video
* `GET /api/videos/genre` - returns specified genre of videos
### `userslikes`
* `POST /api/videos/:video_id/userslist` - like a video
* `DELETE /api/videos/:video_id/userslist` - unlike a video
