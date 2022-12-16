# Database Schema

### `users`

|  **column name**  | **integer** |        **details**        |
|:-----------------:|:-----------:|:-------------------------:|
|        `id`       |    bigint   |   not null, primary key   |
|     `username`    |    string   |     not null, indexed     |
|      `email`      |    string   | not null, indexed, unique |
| `password-digest` |    string   |          not null         |
|  `session-token`  |    string   |          not nul          |
|    `created_at`   |   datetime  |          not null         |
|    `updated_at`   |  datetimeq  |          not null         |

* index on `username`
* email constraints to be indexed and unique
* has_many reviews