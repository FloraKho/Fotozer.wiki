
<img width="1340" alt="Screen Shot 2022-06-17 at 08 50 11" src="https://user-images.githubusercontent.com/91162637/174333263-a8fdb92c-7360-4057-a9ae-ed70304eec30.png">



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

# Future Focus: Albums
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | primary key, not null |
| albumName   | varchar(50) | not null              |
| userId      | integer     | not null, foreign key |
| createdAt   | date        | not null              |
| updatedAt   | date        | not null              |
* `userId` references `Users` table
* A user can have many albums.

# Future Focus: Album_photos
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| albumId     | integer   | foreign key,not null  |
| photoId     | integer   | foreign key, not null |
| createdAt   | date      | not null              |
| updatedAt   | date      | not null              |
* `ablumId` references `Albums` table
* `photoId` references `Photos` table
* Ablum has many photos, photo belongs to many albums. Albums and Photos are many to many relationships.



Link: https://drawsql.app/pepperdine/diagrams/fotozer