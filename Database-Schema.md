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
| pet_type_id | integer      | not null, foreign key |

# ProductTypes

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| title       | string       | not null, unique      |
| image_url   | string       |                       |

# Images

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| product_id  | integer      | not null              |
| url         | string       | not null              |

# PetTypes

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | string       | not null, unique      |
| icon        | string       |                       |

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
| image_url   | string    |                       |


![Petsy DB](https://user-images.githubusercontent.com/89945390/156268260-987604b9-bac8-42ee-b9c7-fae9a575e022.png)