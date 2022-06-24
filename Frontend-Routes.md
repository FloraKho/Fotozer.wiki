# Landing Page /
* Navigation
* Introduction
* User Authentication 

# Login Page /login
* Login Form `POST /api/session` 
* Demouser `GET /api/demouser`

# Signup Page /signup
* Signup Form `POST /api/users`

# ExplorePage /explore
* Navigation
* Galleries `GET /api/explore`

# Photostream /photostream
* Banner
* Second Navigation
* photostream (user only) `GET /api/users/:userId/photos`

# UploadPage /photos/upload
* upload form `POST /api/photos`
* Albums select form `PUT /api/albums/:albumId`

# PhotoDetailPage /photos/:photoId
* Photo Display `GET /api/photos/:photoId`(include favorites table)
* Delete Modal (photo.userId === sessionUser.id)`DELETE /api/photos/:photoId`
* Click Favorite `POST /api/favorites` 
* Edit photo information `PUT /api/photos/:photoId`
* Comment Form `POST /api/comments`
* Comments display `GET /api/comments/photos/:photoId`
* Edit logged in user's comment `PUT /api/comments/:commentId`
* Delete comment `DELETE /api/comments/:commentId`


# Favorites /favorites
* Banner
* Second Navigation
* Display all images that like `GET /api/users/:userId/favorites`
* unlike photo `DELETE /api/favorites/:favoritesId`

# Albums /albums
* Banner
* Second Navigation
* Albums display `GET /api/users/:userId/albums`
* Create new albums `POST /api/albums`

# Single Album /albums/:albumId
* Display all picture in specific albums `GET /api/albums/:albumId`
* Delete album `DELETE /api/albums/:albumId`
* Remove photo or Change album name `PUT /api/albums/:albumId`

