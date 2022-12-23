# HTML
 
* `GET /` - `StaticPagesController#root`

# API Endpoints

### `users`

* `post/api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `products`
* `GET /api/products` - return products
* `GET /api/product_name` - return options for particular product
* `GET /api/products/:id` - return one product

### `cart`
* `GET /api/cart_items` - view a cart
* `POST /api/cart_items` - add an item to cart
* `PATCH /api/cart_items/:id` - update an item in cart
* `DELETE /api/cart_items/:id` - delete an item from cart

### `reviews`
* `GET /api/products/product_name/reviews` - return all the reviews for specific product
* `POST /api/reviews` - add a review to a specific product
* `PATCH /api/reviews/id` - update a reviews
* `DELETE /api/reviews/id` - delete a reviews