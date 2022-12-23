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
|    `updated_at`   |   datetime  |          not null         |

* index on `username`
* `email` constraints to be indexed and unique
* `has_many reviews`


### `cart`

| **column name** | **integer** |           **details**          |
|:---------------:|:-----------:|:------------------------------:|
|       `id`      |    bigint   |      not null, primary key     |
|      `qty`      |   integer   |            not null            |
|  `customer_id`  |   integer   | not null, indexed, foreign_key |
|   `product_id`  |   integer   | not null, indexed, foreign_key |
|   `created_at`  |   datetime  |            not null            |
|   `updated_at`  |   datetime  |            not null            |

* index on `customer_id` and `product_id`
* `customer_id` references `users`
* `product_id` references `products`

### product

| **column name** | **integer** |      **details**      |
|:---------------:|:-----------:|:---------------------:|
|       `id`      |    bigint   | not null, primary key |
|  `product_name` |    string   |        not null       |
|  `product_type` |    string   |        not null       |
|  `description`  |     text    |        not null       |
|     `price`     |   integer   |        not null       |
|   `image_url`   |    string   |        not null       |
|   `created_at`  |   datetime  |        not null       |
|   `updated_at`  |   datetime  |        not null       |

* `has_many reviews`


### `reviews`

|  **column name**  | **integer** |        **details**             |
|:-----------------:|:-----------:|:------------------------------:|
|      `id`         |    bigint   |   not null, primary key        |
|      `title`      |    string   |          not null              |
|      `body`       |    text     |          not null              |
|      `rating`     |    integer  |          not null              |
|    `product_id`   |    integer  | not null, indexed, foreign key |
|    `reviewer_id`  | integer     | not null, indexed, foreign key |
|    `created_at`   |   datetime  |          not null              |
|    `updated_at`   |   datetime  |          not null              |

* index on `product_id`
* index on `reveiwer_id`
* `product_id` references `products`
* `reviewer_id` references `users`
* `belongs_to product`
* `belongs_to reviewer`

