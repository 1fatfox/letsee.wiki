##  `users`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `username`      |  string   | not null, indexed         |
|  `email`         |  string   | not null, indexed, unique |
|  `cart_id`       |  integer  | not null, indexed, unique |
| `password_digest`| string    |  not null                 |
|  `session_token` |  string   | not null, indexed, unique |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |

##  `products`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `title`         |  string   | not null, indexed         |
|  `description`   |  string   | not null                  |
|  `image_url`     | string    | not null                  |
|  `price`         |  integer  | not null                  |
|  `shop_id`       | string    | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |


##  `carts`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `user_id`       |  string   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |


##  `reviews`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `body`          |  string   | not null                  |
|  `rating`        | integer   | not null                  |
|  `image_url`     |  string   | not null, indexed         |
|  `product_id`    | integer   | not null, indexed         |
|  `user_id`       | integer   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |

##  `shops`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `name`          | string    | not null, indexed         |
|  `user_id`       | integer   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |

##  `cart_products`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `product_id`    | integer   | not null, indexed         |
|  `cart_id`       | integer   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |




