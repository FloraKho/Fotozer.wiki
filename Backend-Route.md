# Explore
* `GET /api/explore` - get all images in database

# Photos
* `POST /api/photos/upload` - upload a new image
* `GET /api/photos/photostream` - get user's all images
* `GET /photos/:photoId` - read specific photo information
* `PUT /photos/:photoId` - edit photo information (title and description)
* `DELETE /photos/:photoId` - delete photo

# Comments
*  POST/api/comments/photos/:photoId
*  GET /api/comments/photos/:photoId
*  PUT /api/comments/:commentId
*  DELETE /api/comments/:commentId

# Favorites
* GET /faves/:photoId
* POST /faves/add

# Albums
* GET /api/albums
* PUT /api/albums/:albumsId
* POST /api/albums/create
* DELETE /api/albums/:albumsID