![Capture](https://github.com/user-attachments/assets/ef353252-440d-42ee-bde5-6039a7bb671a)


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
| address     | string    | not null                  |
| city        | string    | not null                  |
| state       | string    | not null                  |
| zip         | integer   | not null                  |
| phone       | integer   | not null                  |
| ssn         | integer   | not null, unique          |
| birthday    | date      | not null                  |
| citizenship | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `stocks`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| company_name| string    | not null              |
| ticker_symbol| string   | not null              |
| current_price| decimal  | not null              |
| description | string    | not null              |
| ceo         | string    | not null              |
| employees   | integer   | not null              |
| headquarters| string    | not null              |
| founded     | integer   | not null              |
| market_cap  | decimal   | not null              |
| price_earnings_ratio   | decimal   | not null   |
| dividend_yield| decimal| not null               |
| average_volume| decimal | not null              |
| high_today  | decimal   | not null              |
| low_today   | decimal   | not null              |
| open_price  | decimal   | not null              |
| volume      | decimal   | not null              |
| fifty_two_week_high| decimal  | not null        |
| fifty_two_week_low| decimal   | not null        |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `portfolios`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| portfolio_name| string    | not null              |
| cash_balance  | decimal   | not null              |
| total_amount  | decimal   | not null              |
| is_active     | boolean   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table

## `portfolio_stocks`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| portfolio_id  | integer   | not null, foreign key |
| stock_id      | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `portfolio_id` references `portfolios` table
* `stock_id` references `stocks` table

## `transactions`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| stock_id      | integer   | not null, foreign key          |
| portfolio_id  | integer   | not null, foreign key          |
| type          | string    | not null                       |
| date          | date      | not null                       |
| stock         | string    | not null                       |
| quantity      | integer   | not null                       |
| transaction_price| decimal | not null                      |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `stock_id` references `stocks` table
* `portfolio_id` references `portfolios` table

## `watch_lists`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| name          | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users` table

## `watch_list_stocks`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| stock_id      | integer   | not null, foreign key          |
| watchlist_id  | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `stock_id` references `stocks` table
* `watchlist_id` references `watch_lists` table