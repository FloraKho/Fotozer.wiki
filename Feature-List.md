# User Authentication
- New users can create an account with a username, email address, and password. Upon submitting the signup form with invalid data, users will be informed about the validations they failed to pass.
- New users without an account can log in as demo users
- Existing users can log in to their account and check their uploaded photos.
- Only logged-in users can access certain features, such as uploading photos, comments, and favorites.
- Users can log out account anytime and redirect to the landing page.

# Photos 
- Fotozer is a platform for conveniently sharing photos. Every user who has a casual interest in photography can create their own photo galleries and discover creative photography. 
- There is explore page for Fotozer. On the explore page, users could explore the photos created around the world. The photos will display randomly.
- Your photostream is a collection of media that belongs solely to the user. Users can read all photos they have. 
- Fotozer's photostream is like a flash drive to a photo lover. User can easily upload photos to Fotozer.
- Title is required for each photo, and the description is optional. Logged-in users are able to edit the title and description.
- Using a delete button, user can delete their own photo on the photo detail page. 

# Comments
- Engagement is key on any media platform. Logged-in users are able to create comments when they have thoughts about photos. 
- Logged-in users are able to edit and delete the comments they create only.
- On the photo detail page, users can view all the comments for a specific photo.

# Favourites
- Fotozer platform allows users to explore others' photos. Logged-in users can fav an image that he/she really want to save for later. The logged-in user could click the "star" button to save it to Favourites and unclick the "star" button to remove photos from favorites.
- When you fav a photo on Fotozer, it automatically appears in the "Faves" tab.

# Search
- There is a search bar. Enter search, you can enter a photo's title or photographer's username to find the photos.

# AWS implement
- Implemented cloud storage (AWS S3 buckets) to allow users upload and share photos faster

# **Future Focus:** Albums 
- Fotozer has a function that users are able to organize photos through albums. 
- Logged-in users are able to create and delete albums.
- It is easy for users to add and remove photos from an album.
