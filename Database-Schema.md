![Capture](https://github.com/user-attachments/assets/1d7ced38-1af5-4265-946d-79370b406aea)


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
| is_admin    | boolean   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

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
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table

## `garment_images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| garment_id    | integer   | not null, foreign key |
| url           | string    | not null              |
| preview       | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `garment_id` references `garments` table

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| garment_id    | integer   | not null, foreign key |
| review        | string    | not null              |
| stars         | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `garment_id` references `garments` table

## `cart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users` table

## `cart_items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| cart_id       | integer   | not null, foreign key          |
| garment_id    | integer   | not null, foreign key          |
| quantity      | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `cart_id` references `cart` table
* `garment_id` references `garments` table

## `favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| garment_id    | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users` table
* `garment_id` references `garments` table