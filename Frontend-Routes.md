## Frontend Routes
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/products`
  + `ProductIndex`
  + `/products/:productId`
    + `ProductIndexItem`
     + `/products/:productId/reviews`
        + `ReviewIndex`
        + `/products/:productId/reviews/:reviewId`
          + `ReviewIndexItem`
+ `/users/:userId`
  + `UserComponent`
  + `/users/:userId/cart`
    + `CartIndex`
      + `CartIndexItem`

