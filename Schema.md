### Postgres Database Schema

---
`users`
---
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              |     bigint    | not null, primary key     |
| `username`        |     string    | not null, indexed, unique |
| `email`           |     string    | not null, indexed, unique |
| `password_digest` |     string    | not null                  |
| `session_token`   |     string    | not null, indexed, unique |
| `location`        |     string    |                           |
| `created_at`      |    datetime   | not null                  |
| `updated_at`      |    datetime   | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews` (made by them)
* `belongs_to review` (made about them)
* `has_one shop`
* `has_many listings through shop`
* `has_many listings_watched`
---
`listings`
---
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |     bigint    | not null, primary key          |
| `lister_id`     |     bigint    | not null, indexed, foreign key |
| `make_id`       |     bigint    | not null, indexed, foreign key |
| `category_id`   |     bigint    | not null, indexed, foreign key |
| `listing_title` |     string    | not null                       |
| `condition`     |     string    | not null                       |
| `price`         |     float     | not null                       |
| `location`      |     string    | not null                       |
| `color`         |     string    |                                |
| `year_made`     |     string    |                                |
| `description`   |      text     | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

* `lister_id` references `users`
* `make_id` references `makes`
* `category_id` references `categories`
* index on `lister_id`
* index on `make_id`
* index on `category_id`
* `belongs_to lister`
* `has_many watchers`
* `belongs_to category`
---
`shops`
---
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            |     bigint    | not null, primary key          |
| `shop_name`     |     string    | not null, indexed, unique      |
| `owner_id`      |     bigint    | not null, indexed, foreign_key |
| `location`      |     string    |                                |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

* `owner_id` references `users`
* index on `shop_name`
* index on `owner_id`
* `has_many listings`
* `has_many watchers`
* `belongs_to owner`

---
`shop_reviews`
---
| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `id`                 |     bigint    | not null, primary key          |
| `shop_reviewer_id`   |     bigint    | not null, indexed, foreign_key |
| `shop_reviewed_id`   |     bigint    | not null, indexed, foreign_key |
| `created_at`         |    datetime   | not null                       |
| `updated_at`         |    datetime   | not null                       |

* `shop_reviewer_id` references `users`
* `shop_reviewed_id` references `shops`
* index on `shop_reviewer_id`
* index on `shop_reviewed_id`
* `belongs_to shop_reviewer`
* `has_one shop_reviewed`
---
`listing_reviews`
---
| **column name**         | **data type** | **details**                    |
|-------------------------|---------------|--------------------------------|
| `id`                    |     bigint    | not null, primary key          |
| `listing_reviewer_id`   |     bigint    | not null, indexed, foreign_key |
| `listing_reviewed_id`   |     bigint    | not null, indexed, foreign_key |
| `created_at`            |    datetime   | not null                       |
| `updated_at`            |    datetime   | not null                       |

* `listing_reviewer_id` references `users`
* `listing_reviewed_id` references `shops` and `buyers`
* index on `listing_reviewer_id`
* index on `listing_reviewed_id`
* `belongs_to listing_reviewer`
* `has_one listing_reviewed`
---
`categories`
---
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            |     bigint    | not null, primary key     |
| `category`      |     string    | not null, unique, indexed |
| `created_at`    |    datetime   | not null                  |
| `updated_at`    |    datetime   | not null                  |

* indexed on 'category'
* `has_many listings`

---
`makes`
---
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            |     bigint    | not null, primary key |
| `brand_name`    |     string    | not null, indexed     |
| `created_at`    |    datetime   | not null              |
| `updated_at`    |    datetime   | not null              |

* indexed on 'brand_name'
* `has_many listings`
