# Database Schema

## [](#users)`users`

| column name      | data type  | details                   |
| ---------------- | ---------  | ------------------------- |
| `id`             | integer    | not null, primary key     |
| `username`       | string(30) | not null, unique          |
| `email`          | string(256)| not null, unique          |
| `hashedPassword` | string     | not null                  |
| `createdAt`      | datetime   | not null                  |
| `updatedAt`      | datetime   | not null                  |

- SQL `hasMany` `months` association

## [](#months)`months`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `month_int`   | integer   | not null                       |
| `year_int`    | integer   | not null                       |
| `total_amount`| float     | not null, default=0            |
| `total_paid`  | float     | not null, default=0            |
| `user_id`     | integer   | not null, foreign key          |
| `createdAt`   | datetime  | not null                       |
| `updatedAt`   | datetime  | not null                       |

- `user_id` references `users` table
- SQL `belongsTo` `users` association

## [](#budget_groups)`budget_groups`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `title`       | string(25)| not null                       |
| `description` | string(50)|                                |
| `total_amount`| float     | not null, default=0            |
| `total_paid`  | float     | not null, default=0            |
| `month_id`    | integer   | not null, foreign key          |
| `createdAt`   | datetime  | not null                       |
| `updatedAt`   | datetime  | not null                       |

- `month_id` references `months` table
- SQL `belongsTo` `months` association

## [](#budget_items)`budget_items`

| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ |
| `id`         | integer   | not null, primary key          |
| `title`      | string(25)| not null                       |
| `description`| string(50)|                                |
| `amount  `   | float     | not null                       |
| `paid`       | float     | not null, default=0            |
| `group_id`   | integer   | not null, foreign key          |
| `createdAt`  | datetime  | not null                       |
| `updatedAt`  | datetime  | not null                       |

- `group_id` references `budget_groups` table
- SQL `belongsTo` `budget_groups` association
