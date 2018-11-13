##  `users`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `username`      |  string   | not null, indexed         |
|  `email`         |  string   | not null, indexed, unique |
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
|  `user_id`       |  integer  | not null                  |
|  `cartsIds`      |  integer  |                           |
|  `shop_id`       | integer   |   BONUS                   |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |


##  `cart`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `user_id`       |  string   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |


##  `comments`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `body`          |  string   | not null                  |
|  `rating`        | integer   | not null                  |
|  `product_id`    | integer   | not null, indexed         |
|  `user_id`       | integer   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |

##  `cart_products`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
|  `id`            | integer   | not null, primary key     |
|  `product_id`    |  string   | not null, indexed         |
|  `cart_id`       |  string   | not null, indexed         |
|  `created_at`    | datetime  | not null                  |
|  `updated_at`    | datetime  | not null                  |




***


 |   |                |                                                                                          
                                                        |
 |---|        ---     |                          ---                                                             
                                                        | 
 | 1 |    `:users`    |`id`,`username`,`email`,`cart_id`,`shop_id` `comments`,`products`,`password_digest`,`session_token` |                                                   
 | 2 | `:products`    | `id`, `title`, `description`, `price`, `owner_id`, `comments`                            
                                                        |                            
 | 3 |    `:carts`    | `id`, `user_id`, `products`                                                              
                                                        |  
 | 4 |   `:comments`  | `id`, `product_id`, `user_id`,                                                           
                                                        |
 | 5 |`:cart_products`| `id`, `product_id` `cart_id`                                                             
                                                        | 
 |   |                |                                                                                          
                                                        |

***

|   |                   |     |                     BONUS                     |    ---   |
|---|       ---         | --- |                      ---                      |    ---   |
| 5 |     Checkout      |     |                                               |   BONUS  |
| 6 |      Shops        |     |                                               |   BONUS  |
| 7 |     Categories    |     |                                               |   BONUS  |
| 8 |     Favorites     |     |                                               |   BONUS  |