## `users`
|  **column name**  | **data type** | **details**               |
|:-----------------:|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null                  |
| `gender`          | string        | not null                  |
| `birthday`        | string        |                           |
| `bio`             | string        |                           |
| `education`       | string        |                           |
| `hometown`        | string        |                           |
| `relationship`    | string        |                           |
| `websites`        | string        |                           |
| `social_links`    | string        |                           |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `email, unique: true`


## `posts`
| **column name** | **data type** | **details**                    |
|:---------------:|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | text          | not null                       |
| `author_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `author_id` references `users`
* index on `author_id`

## `comments`
| **column name** | **date type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `author_id`     | integer       | not null, indexed, foreign key |
| `post_id`       | integer       | not null, indexed, foreign key |
| `body`          | text          | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `author_id` references `users`
* `post_id` references `posts`
* index on `author_id`
* index on `post_id`

## `friendships`

| **column name**   | **date type** | **details**                    |
|-------------------|---------------|--------------------------------|
| `id`              | integer       | not null, primary key          |
| `adder_friend`    | integer       | not null, indexed, foreign key |
| `accepter_friend` | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `adder_friend` references `users`
* `accepter_friend` references `users`
* index on [:adder_friend, :accepter_friend], unique: true

