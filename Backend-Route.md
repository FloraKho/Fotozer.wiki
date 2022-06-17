# Users
* `POST /api/users/` - sign up a new user

# Session
* `POST /api/session` - log in to user's account
* `DELETE /api/session` - log out to user's account
* `GET /api/session` - restore session user
* `Get /api/demouser` - log in as demo user

# Explore
* `GET /api/explore` - get all images in database (in the `/explore` page only)

# Photos
* `POST /api/photos` - upload a new image
* `GET /api/photos` - get user's all images
* `GET /photos/:photoId` - read specific photo information
* `PUT /photos/:photoId` - edit photo information (title and description)
* `DELETE /photos/:photoId` - delete photo

# Comments
* `POST /api/comments/photos/:photoId` - write comment for a photo
* `GET /api/comments/photos/:photoId` - get all comments for a photo
* `PUT /api/comments/:commentId` - edit comment (user only)
* `DELETE /api/comments/:commentId` - delete comment (user only)

# Favorites
* `GET /api/favorites/users/:userId` - if user already clicked fav before, the fav will highlight
* `GET /api/favorites` - read all favorites' images
* `POST /api/favorites/photos/:photoId` - add photo to favorites
* `DELETE /api/favorites/:favoritesId` - unlike photo

# Albums
* `GET /api/albums/users/:userId` - display all albums
* `GET /api/albums/:albumId` - display album's images
* `POST /api/albums` - create a new album
* `PUT /api/albums/photos/photoId` - add/remove photo from an album
* `DELETE /api/albums/:albumId` - delete album