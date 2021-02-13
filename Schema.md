# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `tracks`
| column name  | data type | details                        |
|:-------------|:---------:|:-------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null, indexed              |
| `creator_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `creator_id` references `users`
+ index on `[:creator_id, :title], unique: true`
+ index on `:title`

## `likes`
| column name        | data type | details                        |
|:-------------------|:---------:|:-------------------------------|
| `id`               | integer   | not null, primary key          |
| `liker_id`         | integer   | not null, indexed, foreign key |
| `track_id`         | integer   | not null, indexed, foreign key |             
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

+ `liker_id` references `users`  
+ `track_id` references `tracks`
+ index on `[:liker_id, :track_id], unique: true`
+ index on `:track_id`

## `comments`
| column name         | data type | details                        |
|:--------------------|:---------:|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | string    | not null                       |
| `track_id`          | integer   | not null, indexed, foreign key |  
| `author_id`         | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

+ `track_id` references `tracks`
+ `author_id` references `users`
+ index on `track_id`
+ index on `author_id`