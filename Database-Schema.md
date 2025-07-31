# **Database Schema**

## `users`

| column name | data type | details                      |
|-------------|-----------|------------------------------|
| id          | integer   | not null, primary key        |
| username    | string    | not null, unique             |
| email       | string    | not null, unique             |
| hashed_pw   | string    | not null                     |
| created_at  | datetime  | not null                     |
| updated_at  | datetime  | not null                     |

## `videos`

| column name | data type | details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| user_id     | integer   | not null, foreign key             |
| title       | string    | not null                          |
| description | text      |                                   |
| url         | string    | not null                          |
| created_at  | datetime  | not null                          |
| updated_at  | datetime  | not null                          |

* `user_id` references `users` table

## `exit_tickets`

| column name | data type | details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| user_id     | integer   | not null, foreign key             |
| video_id    | integer   | not null, foreign key             |
| response    | text      | not null                          |
| created_at  | datetime  | not null                          |
| updated_at  | datetime  | not null                          |

* `user_id` references `users` table  
* `video_id` references `videos` table

## `filters`

| column name | data type | details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| name        | string    | not null, unique                  |
| description | text      |                                   |
| type        | string    | not null                          |
| value       | string    | not null                          |

## `playlists`

| column name | data type | details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| user_id     | integer   | not null, foreign key             |
| name        | string    | not null                          |
| description | text      |                                   |
| created_at  | datetime  | not null                          |
| updated_at  | datetime  | not null                          |

* `user_id` references `users` table

## `playlist_videos`

| column name | data type | details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | not null, primary key             |
| playlist_id | integer   | not null, foreign key             |
| video_id    | integer   | not null, foreign key             |
| position    | integer   | not null                          |

* `playlist_id` references `playlists` table  
* `video_id` references `videos` table