![Capture](https://github.com/user-attachments/assets/aeaae16e-d7a6-49f2-a75e-186a08769d99)

# **Tables**
## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name  | string    | not null                  |
| last_name   | string    | not null                  |
| email       | string    | not null, unique          |
| username    | string    | not null, unique          |
| hashed_password | string| not null                  |
| profile_url | string    | not null                  |
| created_at  | datetime  |                           |
| updated_at  | datetime  |                           |

## `garments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| title       | string    | not null              |
| price       | decimal   | not null              |
| discounted_price | decimal| not null            |
| description | string    | not null              |
| inventory   | integer   | not null              |
| category    | string    | not null              |
| created_at  | datetime  |                       |
| updated_at  | datetime  |                       |

## `garment_images `

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| garment_id    | integer   | not null, foreign key |
| url           | string    | not null              |
| preview       | boolean   | not null              |
| created_at    | datetime  |                       |
| updated_at    | datetime  |                       |

* `user_id` references `users` table

## `reviews `

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| garment_id    | integer   | not null, foreign key |
| review        | string    | not null              |
| stars         | integer   | not null              |
| created_at    | datetime  |                       |
| updated_at    | datetime  |                       |

* `portfolio_id` references `portfolios` table
* `stock_id` references `stocks` table

## `cart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| created_at    | datetime  |                                |
| updated_at    | datetime  |                                |

* `stock_id` references `stocks` table
* `portfolio_id` references `portfolios` table

## `cart_items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| cart_id       | integer   | not null, foreign key          |
| garment_id    | integer   | not null, foreign key          |
| quantity      | integer   | not null                       |
| created_at    | datetime  |                                |
| updated_at    | datetime  |                                |

* `user_id` references `users` table

## `favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| garment_id    | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `stock_id` references `stocks` table
* `watchlist_id` references `watch_lists` table