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

# PhotoDetailPage
* Photo Display `GET /api/photos/:photoId`
* Delete Modal `DELETE /api/photos/:photoId`
* Edit photo information `PUT /api/photos/:photoId`
* Comment Form `POST /api/comments/photos/:photoId`
* Comments display `GET /api/comments`

* /photos/photostream
Logged-in users are able to view all your content here.

* /photos/:photoId
Show specific photo with image, title, and description;
Users are able to edit the title and description;
Users are able to delete a specific photo.

* /photos/upload
users can easily upload photos to Fotozer.


# Comments
* READ: /comments/photos/:photoId
* CREATE: /comments
* Update /comments/:commentId
* Delete /comments/:commentId


# Favorites
* /faves/:photoId
* /faves/add


# Albums
* /ablums
* /ablums/:albumsId
* /ablums/create


