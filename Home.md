Welcome to my full stack project wiki!

# WoWelp Design Documents

## `users`

| column name       | data type | details                 |
|:-------------------|:---------:|:-------------------------|
| `id`              |  integer  | not null,primary key    |
| `username`        |   string  | not null,indexed,unique |
| `email`           |   string  | not null,indexed,unique |
| `password_digest` |   string  | not null                |
| `session_token`   |   string  | not null,indexed,unique |
| `zipcode`         |  integer  | not null                |
| `created_by`      |  datetime | not null                |
| `updated_by`      |  datetime | not null                |