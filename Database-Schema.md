# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| hashed_password | string    | not null              |


# Products

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| title       | string       | not null              |
| price       | float        | not null              |
| details     | text         | not null              |
| description | text         | not null              |
| quantity    | integer      | not null              |
| user_id     | integer      | not null, foreign key |
| category_id | integer      | not null, foreign key |

# Categories

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| title       | string       | not null, unique      |

# Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      |                       |
| rating      | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| created_at  | date      | not null              |
| updated_at  | date      | not null              |



![db schema image](images/db-schema.png)