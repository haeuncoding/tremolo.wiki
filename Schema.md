### Postgres Database Schema
***
`users`
---
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| id              |     bigint    | not null, primary key     |
| username        |     string    | not null, indexed, unique |
| email           |     string    | not null, indexed, unique |
| password_digest |     string    | not null                  |
| session_token   |     string    | not null, indexed, unique |
| location        |     string    |                           |
| created_at      |    datetime   | not null                  |
| updated_at      |    datetime   | not null                  |
---
`listings`
---
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |     bigint    | not null, primary key          |
| `lister_id`     |     bigint    | not null, indexed, foreign key |
| `make_id`       |     string    | not null, indexed, foreign key |
| `listing_title` |     string    | not null                       |
| `condition`     |     string    | not null                       |
| `type`          |     string    | not null                       |
| `price`         |     float     | not null                       |
| `location`      |     string    | not null                       |
| `color`         |     string    | not null                       |
| `year_made`     |    integer    | not null                       |
| `description`   |      text     | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |