# Users

***

| Column          | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| top_size        | string    | optional                  |
| waist_size      | integer   | optional                  |
| bio             | integer   | optional                  |
| profile_photo   | integer   | optional                  |


* index on email, unique: true
* index on username, unique: true
* index on session_token, unique: true
* has_many listings


# Listings

***
| Column         | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| id             | bigint    | not null, primary key          |
| user_id        | bigint    | not null, indexed, foreign_key |
| price          | float     | not null, indexed              |
| shipping_price | float     | not null, indexed              |
| designer_brand | string    | not null, indexed              |
| title          | string    | not null, indexed              |
| size           | string    | not null, indexed              |
| category       | string    | not null, indexed              |
| sub_category   | string    | not null, indexed              |
| condition      | string    | not null, indexed              |
| sold           | boolean   | not null, default: false       |
| tags           | string    | optional                       |
| description    | string    | optional                       |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |
* user_id references users
* belongs_to user
* index on user_id, price, shipping_price, designer_brand, title, size, category, condition

# Comments

| Column     | Data Type | Details                        |
|------------|-----------|--------------------------------|
| id         | bigint    | not null, primary key          |
| author_id  | bigint    | not null, indexed, foreign key |
| item_id    | bigint    | not null, indexed, foreign key |
| body       | textbox      | not null                    |
| rating     | integer   | not null                       |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |
* author_id references the reviewer, user
* item_id references the item, listing
* reviews have one author
* users have many reviews
* users have_many reviewed_purchases

