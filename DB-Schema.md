## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| email          | string(250)   | not null, unique      |
| firstName      | string(100)   | not null              |
| lastName       | string(250)   | not null              |
| hashedPassword | string.binary | not null              |


## Projects

| Column name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | int         | not null, primary key |
| title       | string(250) | not null              |
| description | string(250) |                       |
| userId      | int         | not null, foreign key |

## Pages

| Column name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | int         | not null, primary key |
| title       | string(250) | not null              |
| content     | text        |                       |
| userId      | int         | not null, foreign key |
| projectId   | int         | not null, foreign key |

## Cards

| Column name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | int         | not null, primary key |
| title       | string(250) | not null              |
| description | text        |                       |
| imgURL      | text        |                       |
| userId      | int         | not null, foreign key |
| pageId      | int         | not null, foreign key |


