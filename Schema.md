# Database Schema

## `users`

| column name       | data type | details                 |
|:-------------------|:---------:|:-------------------------|
| `id`              |  integer  | not null, primary key    |
| `fname`           |   string  | not null                |
| `lname`           |   string  | not null                |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                |
| `session_token`   |   string  | not null, indexed, unique |
| `zipcode`         |  integer  | not null                |
| `created_by`      |  datetime | not null                |
| `updated_by`      |  datetime | not null                |

* index on `email`, `session_token`, uniqueness: true

## `businesses`

| column name     | data type | details                 |
|:-----------------|:---------:|:-------------------------|
| `id`            |  integer  | not null, primary key    |
| `name`          |   string  | not null, indexed, unique |
| `address`       |   string  | not null, indexed, unique |
| `city`          |   string  | not null                |
| `state`         |   string  | not null                |
| `zipcode`       |  integer  | not null                |
| `category`      |   string  | not null                |
| `sub_category`  |   string  | not null                |
| `description`   |   string  | not null                |
| `business_hour` |   string  | not null                |
| `latitude`      |   float   | not null                |
| `longitude`     |   float   | not null                |
| `phone_number`  |   string  | not null                |
| `parking`       |   string  | not null                |
| `take_out`      |   string  | not null                |
| `reservation`   |   string  | not null                |
| `price_range`   |   string  | not null                |
| `created_by`    |  datetime | not null                |
| `updated_by`    |  datetime | not null                |

* index on `name`, `address`, uniqueness: true

## `reviews`

| column name   | data type | details               |
|:---------------|:-----------:|:-----------------------|
| `id`          | integer   | not null, primary key |
| `author_id`   | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign key      |
| `body`        | text      | not null              |
| `rating`      | integer   | not null              |

* `author_id` references `users`
* `business_id` references `businesses`
