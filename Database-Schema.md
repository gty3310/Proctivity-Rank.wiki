## MVP Schema

### `Posts`

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| `id`           | integer      | not null, primary key  |
| `name`         | string       | not null |
| `tagline`      | string       | not null |
| `description`      | text       | not null |
| `image_url` | string     | not null |
| `user_id`      | integer      | not null, foreign key |

* belongs to: user
* has many: comments

### `Users`

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| `id`           | integer      | not null, primary key |
| `username`     | string       | not null, unique |
| `password_digest`| string | not null |
| `session_token` | string |not null, unique |
| `image_url` | string     | not null |
| `headline`     | string | |
| `email`        | string       | not null, unique |

* has many: posts, comments


### `Comments`

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| `id`           | integer      | not null, primary key  |
| `body` | text | not null |
| `user_id` | integer | not null |
| `post_id` | integer | not null |

* belongs to: user, post
