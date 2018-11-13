   > >   ## MVP List                                                 

***



 |   |                |                                                                                          |
 |---|        ---     |                          ---                                                             | 
 | 1 |    `:users`    |`id`,`username`,`email`,`cart_id`,`comments`,`products`,`password_digest`,`session_token` |                                                   
 | 2 | `:products`    | `id`, `title`, `description`, `price`, `owner_id`, `comments`                            |                            
 | 3 |    `:carts`    | `id`, `user_id`, `products`                                                              |  
 | 4 |   `:comments`  | `id`, `product_id`, `user_id`,                                                           |
 | 5 |`:cart_products`| `id`, `product_id` `cart_id`                                                             | 
 |   |                |                                                                                          |

***

### Hosting on Heroku
###### deadline: Wednesday, Nov. 14th

### Users/New Account Information   
* Users can sign up, sign in, log out
* Users can use a demo login to try the site
* Users can search, create, update, view and show products
* Users can't use certain features without logging in (comments/reviews/additions)
* Users can view and search products without logging in
###### deadline: Thursday, Nov. 15th

### Products             
* Products have an index page (home page!)
* Products have a show page                
* Products have a title                 
* Products have a description
* Products have a price                          
* Products belong to user and can be created and updated by `:owner`
###### deadline: Monday - Tuesday, Nov. 19th

### Carts
* Cart belongs to a user logged in or out
* Cart can have many products
* Cart can be created and updated  by a user
* Carts can be ordered by users logged in...bonus?
###### deadline: Wednesday-Thursday, Nov. 20th

### Cart-Products
* Cart_products belong to a cart
* Cart_products belong to a product
* Cart_products can be created and updated by a user with a `cart_id` of cart.id
###### deadline: Wednesday-Thursday, Nov. 21st

### Comments
* Comment belongs to a user
* Comment belongs to a product
* Comments can be viewed by users logged in and out
* Comments can be edited and created by users logged in who have received/ordered product

###### deadline: Thursday-Friday, Nov. 21st

### Production README
###### deadline: Thursday-Friday, W9D4


|   |       BONUS       |   
|---|        ---        |
|   |            Shops  |   
|   |   Categories      |   
|   |     Favorites     |  

***

|   |                   |     |                     BONUS                     |    ---   |
|---|       ---         | --- |                      ---                      |    ---   |
| 5 |     Checkout      |     |                                               |   BONUS  |
| 6 |      Shops        |     |                                               |   BONUS  |
| 7 |     Categories    |     |                                               |   BONUS  |
| 8 |     Favorites     |     |                                               |   BONUS  |


  MVP LIST  