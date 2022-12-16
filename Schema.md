### Postgres Database Schema
***
`users`
---

---
`listings`
---
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |     bigint    | not null, primary key          |
| `lister_id`     |     bigint    | not null, indexed, foreign key |
| `make_id`       |     string    | not null, indexed, foreign key |
| `condition`     |     string    | not null                       |
| `type`          |     string    | not null                       |
| `price`         |     float     | not null                       |
| `location`      |     string    | not null                       |
| `color`         |     string    | not null                       |
| `year_made`     |    integer    | not null                       |
| `description`   |      text     | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |