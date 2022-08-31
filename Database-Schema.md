
<img width="1240" alt="Screen Shot 2022-08-31 at 10 26 30" src="https://user-images.githubusercontent.com/91162637/187741527-2b71494b-4f4d-4756-bc76-d95012a35c4c.png">



# Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| username       | varchar(30)  | unique, not null      |
| email          | varchar(256) | unique, not null      |
| hashedPassword | varchar      | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

# Photos
| column name | data type   | details                   |
|-------------|-------------|---------------------------|
| id          | integer     | primary key, not null     |
| imgURL      | text        | not null                  |
| title       | varchar(50) | not null                  |
| description | text        |                           |
| userId      | integer     | not null, foreign key     |
| albumId     | integer     | not null, foreign key     |
| createdAt   | date        | not null                  |
| updatedAt   | date        | not null                  |
* `userId` references `Users` table
* A user has many photos, photos belong to a user

# Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| content     | text      | not null              |
| userId      | integer   | not null, foreign key |
| photoId     | integer   | not null, foreign key |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |
* `userId` references `Users` table
* `photoId` references `Photos` table
* A user has many comments, comments belong to a user
* A photo has many comments, comments belong to a photo

# Favourites
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | not null, foreign key |
| photoId     | integer   | not null, foreign key |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |
* `userId` references `Users` table
* `photoId` references `Photos` table
A user can have many favorites
A photo can have many favorites

# Albums
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | primary key, not null |
| albumName   | varchar(50) | not null              |
| userId      | integer     | not null, foreign key |
| createdAt   | date        | not null              |
| updatedAt   | date        | not null              |
* `userId` references `Users` table
* A user can have many albums.



Link: https://drawsql.app/pepperdine/diagrams/fotozer