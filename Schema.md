## MVP Schema

### Ideas

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| name         | string       | not null |
| tagline      | string       | not null |
| redirect_url | string       | not null |
| image_url | string     | not null |
| category_id  | integer      | not null |
| user_id      | integer      | not null |

* belongs to: user [topic] [collection]
* has many: comments
* has_many: upvotes

### Users

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key |
| username     | string       | not null, unique |
| password_digest| string | not null |
| session_token | string |not null |
| headline     | string | |
| email        | string       | not null, unique |
| website_url | string | |
| image_url | string | |

* has many: ideas, comments, collections


### Comments

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| body | text | not null |
| url | string | not null |
| parent_comment_id | integer | |
| user_id | integer | not null |
| post_id | integer | not null |

* belongs to: user, post
