### `users`
| column_name  | Data_type  | Details  |  
|---|---|---|
| `id`  |  integer | not_null, primary_key |
| `username` |  string | not_null, indexed, unique  |
| `password_digest` |  string | not_null  |
| `session_token` |  string | not_null,indexed, unique  |
| `created_at` |  datetime | not_null  |
| `updated_at` |  datetime | not_null  |

* index on `username, unique: true`
* index on `session_token, unique: true`

### `videos`
| column_name  | Data_type  | Details  |  
|---|---|---|
| `id`  |  integer | not_null, primary_key |
| `title` |  string | not_null |
| `genre` |  string | not_null |
| `director_id`  |  integer | not_null, indexed, foreign_key |
| `description` |  string | not_null  |
| `created_at` |  datetime | not_null  |
| `updated_at` |  datetime | not_null  |

* index on `director_id, unique: true`
* `director_id` references `video`

### `genres`
| column_name  | Data_type  | Details  |  
|---|---|---|
| `id`  |  integer | not_null, primary_key |
| `genre` |  string | not_null |
| `video_id`  |  integer | not_null, indexed, foreign_key |

* index on `video_id, unique: true`
* `video_id` references `video`

### `userlikes`
| column_name  | Data_type  | Details  |  
|---|---|---|
| `id`  |  integer | not_null, primary_key |
| `video_id`  |  integer | not_null, indexed, foreign_key |
| `user_id`  |  integer | not_null, indexed, foreign_key |

*  index on `[:user_id, :video_id], unique: true`
* `video_id` references `videos`
* `user_id` references `users`