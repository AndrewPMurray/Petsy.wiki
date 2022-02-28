# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null, unique      |
| email           | varchar   | not null, unique      |
| hashedPassword  | varchar   | not null              |


# Products

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | varchar      | not null, unique      |
| content     | text         | not null              |
| userId      | integer      | not null, foreign key |

# Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      |                       |
| rating      | integer   | not null              |
| userId      | integer   | not null, foreign key |
| productId   | integer   | not null, foreign key |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |



![db schema image](images/db-schema.png)