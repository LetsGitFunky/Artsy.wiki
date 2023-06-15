# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - show user information
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `GET /api/reviews` - returns relevant reviews
+ `GET /api/reviews/:id` - returns specific review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `products`
+ `GET /api/products` - show all products
+ `GET /api/products/:id` - shows individual product

### `cart_items`
+ `POST /api/cart_items` - add an item to cart
+ `GET /api/cart_items` - add an item to cart
+ `DELETE /api/cart_items/:id` - remove from cart
+ `PATCH /api/cart_items/:id` - update cart