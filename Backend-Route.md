# Users
* `POST /api/users/` - sign up a new user
* `GET /api/users/:userId/photos` - get users' photos
* `GET /api/users/:userId/albums` - display users' albums
* `GET /api/users/:userId/favorites` - read users' favorites' images

# Session
* `POST /api/session` - log in to user's account
* `DELETE /api/session` - log out to user's account
* `GET /api/session` - restore session user
* `Get /api/demouser` - log in as demo user

# Explore
* `GET /api/explore` - get all images in database (in the `/explore` page only)

# Photos
* `POST /api/photos` - upload a new image
* `GET /api/photos/:photoId` - read specific photo information
* `PUT /api/photos/:photoId` - edit photo information (title and description)
* `DELETE /photos/:photoId` - delete photo

# Comments
* `POST /api/comments` - write comment for a photo
* `GET /api/comments/photos/:photoId` - get all comments for a photo
* `PUT /api/comments/:commentId` - edit comment (user only)
* `DELETE /api/comments/:commentId` - delete comment (user only)

# Favorites

* `POST /api/favorites` - add photo to favorites
* `DELETE /api/favorites/:favoritesId` - unlike photo

# Albums
* `GET /api/albums/:albumId` - display album's images
* `POST /api/albums` - create a new album
* `PUT /api/albums/:albumId` - add/remove photo from an album
* `DELETE /api/albums/:albumId` - delete album