----
## users
* `GET /api/users` - returns the user information of displayed products and for the User Search feature
* `POST /api/users` - sign up


## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## products
* `GET /api/products` - returns relevant products (filtered by data/params)
* `GET /api/products/:id` - returns product
* `POST /api/products` - creates a product
* `PATCH /api/products/:id` - edit a product
* `DELETE /api/products/:id` - remove a product

## carts
* `GET /api/users/:users/cart` - returns cart of a user
* `POST /api/users/:users/cart/:product_id` - adds product to cart of a user
* `PATCH /api/users/:users/cart/:product_id` - updates product in cart of a user
* `DELETE /api/users/:users/cart/:product_id` - deletes product from cart of a user


## comments
* `POST /api/products/:product_id/comments` - creates a comment
* `PATCH /api/products/:product_id/comments` - edits a comment
* `DELETE /api/products/:product_id/comments` - edits a comment

## cart_products
