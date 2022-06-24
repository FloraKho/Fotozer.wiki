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
            photos: {
                photoId: {
                    imgULR,
                    title,
                    content
                    userId
                }
            },
        },
    singleImage: {
            title,
            content,
            imgURL
            userId,
            comments: {
                normalizedComments,
                userId
            },
           
        },
    allImages: [array of images for the splash page potentially, or all images for a specific album]
}`