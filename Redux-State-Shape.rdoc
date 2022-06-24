`store = { 
   session: {
     id,
     username,
     email,
     hashedPassword
}, 
   userAlbums: {
     albumId: {
       albumName,
       photoId: {
         imgURL,
         title,
         content,
         userId
       }
     }
  }, 
  singlePhoto: {
     title,
     content,
     imgURL,
     userId,
     comments: { normalizedComments, userId}
 },
  allPhotos: [all images for a specific album] 
}`