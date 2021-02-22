# Database Schema

## [](#users)`users`

| column name      | data type  | details                   |
| ---------------- | ---------  | ------------------------- |
| `id`             | integer    | not null, primary key     |
| `username`       | string(30) | not null, unique          |
| `email`          | string(256)| not null, unique          |
| `hashedPassword` | binary     | not null                  |
| `created_at`     | timestamp  | not null                  |
| `updated_at`     | timestamp  | not null                  |

- SQL `hasMany` `budget_groups` association

## [](#budget_groups)`budget_groups`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `title`       | string(25)| not null                       |
| `month_int`   | integer   | not null                       |
| `year_int`    | integer   | not null                       |
| `user_id`     | integer   | not null, foreign key          |
| `created_at`  | timestamp | not null                       |
| `updated_at`  | timestamp | not null                       |

- `user_id` references `users` table
- SQL `belongsTo` `users` association
- SQL `hasMany` `budget_items` association

## [](#budget_items)`budget_items`

| column name      | data type | details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `title`          | string(25)| not null                       |
| `description`    | string(50)|                                |
| `expected_amount`| float     | not null                       |
| `group_id`       | integer   | not null, foreign key          |
| `due_date`       | date      |                                |
| `created_at`     | timestamp | not null                       |
| `updated_at`     | timestamp | not null                       |

- `group_id` references `budget_groups` table
- SQL `belongsTo` `budget_groups` association
- SQL `hasMany` `transactions` association

## [](#transactions)`transactions`

| column name      | data type | details                        |
| ---------------- | --------- | ------------------------------ |
| `id`             | integer   | not null, primary key          |
| `title`          | string(25)| not null                       |
| `amount`         | float     | not null                       |
| `budget_item_id` | integer   | not null, foreign key          |
| `date`           | date      | not null                       |
| `created_at`     | timestamp | not null                       |
| `updated_at`     | timestamp | not null                       |

- `budget_item_id` references `budget_items` table
- SQL `belongsTo` `budget_items` association

![database schema](https://i.imgur.com/tozzAE0.png)