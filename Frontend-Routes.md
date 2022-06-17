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

# Photostream /photos/photostream
* Navigation (sessionUser only)
* photostream (user only) `GET /api/photos/photostream`

# UploadPage /photos/upload
* upload form `POST /api/photos/upload`
* Albums select form `EDIT /api/albums/photos/photoId`

# PhotoDetailPage /photos/:photoId
* Photo Display `GET /api/photos/:photoId`
* Delete Modal (photo.userId === sessionUser.id)`DELETE /api/photos/:photoId`
* Click Favorite `POST /api/favorites/photos/:photoId`
* Clicked Favorite `GET /api/favorites/users/:userId`
* Edit photo information `PUT /api/photos/:photoId`
* Comment Form `POST /api/comments/photos/:photoId`
* Comments display `GET /api/comments/photos/:photoId`
* Edit logged in user's comment `PUT /api/comments/:commentId`
* Delete comment `DELETE /api/comments/:commentId`


# Favorites /favorites
* Display all images that like `GET /api/favorites`
* unlike photo `DELETE /api/favorites/:favoritesId`

# Albums /albums
* Albums display `GET /api/albums/users/:userId`
* Create new albums `POST /api/albums`

# Single Albums /albums/:albumId
* Display all picture in specific albums `GET /api/albums/:albumId`
* Delete album `DELETE /api/albums/:albumId`
* Remove photo or Change album name `PUT /api/albums/:albumId`

