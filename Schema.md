# Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many favorites`

## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `price`              | float     | not null                       |
| `category`           | string    | not null                       |
| `rating`             | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


+ `has_many reviews`

  
## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `product_id`      | bigint    | not null, indexed, foreign key |                
| `rating`          | integer   | not null                       |
| `author_id`       | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `product_id` references `product`
+ index on `product_id`
+ `belongs_to author`
  
## `favorites`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `product_id`      | bigint    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `product_id` references `product`
+ `belongs_to product`  
+ `belongs_to user`  

## `cart_items`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key | 
| `product_id`      | bigint    | not null, indexed, foreign key |
| `quantity`        | int       | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `belongs_to user`  
+ `product_id` references `product`
+ `user_id` references `users`