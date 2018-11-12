----
Our Components will be organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `Cart`
    * `CartProduct`
* `/products/new`
  * `ProductForm`
* `/products/:productId`
  * `ProductShow`
* `/products/:productId/edit`
  * `ProductForm`
* `/products` 
  * `ProductIndex`
    * `ProductIndexItem`
* `/products/:productId/comment/new`
  * `CommentForm`
* `/products/:productId/:commentId`
  * `CommentShow`
* `/products/:productId/:commentId`
  * `CommentEdit`
* `/products/:productId/:commentId`
  * `CommentDelete`
* `/products/:productId/comment`
  * `CommentIndex`