
# Album Comments

## /api/albumComments/
### Accepts a get request that returns all album comments in the database.

## /api/albumComments/add/:albumId
### Accepts a post request to add a new album comment to the database based upon the album's ID.

## /api/albumComments/edit/:commentId
### Accepts a patch request that edits an existing album comment's text based upon the comment's ID.

## /api/albumComments/delete/:commentId
### Accepts a delete request to remove an album comment from the database based upon the comment's ID.

=====================================
# Album Credits
=====================================

## /api/albumCredits/
### Accepts a get request that returns all album credits in the database.

=====================================
# Album Likes
=====================================

## /api/albumLikes/
### Accepts a get request that returns all album likes in the database.

## /api/albumLikes/:albumId
### Accepts a patch request that checks if an album is liked or disliked by a certain user. If so, it switches the values. If no such like exists, it is then created.

=====================================
# Albums
=====================================

## /api/albums/
### Accepts a get request that returns all of the albums in the database.

=====================================
# Artists
=====================================

## /api/artists/
### Accepts a get request that returns all of the artists in the database.

=====================================
# Session
=====================================

## /api/session/
### Accepts a get request that returns the logged in user if page refreshes.
### Also accepts a post request that will log in the user with their given credentials.
### Also accepts a delete request that will log out the user.

## /api/session/demo
### Accepts a get request that will login the user into the demo account and return the demo user's data.

=====================================
# Song Comments
=====================================

## /api/songComments/
### Accepts a get request that returns all song comments in the database.

## /api/songComments/add/:songId
### Accepts a post request to add a new song comment to the database based upon the song's ID.

## /api/songComments/edit/:commentId
### Accepts a patch request that edits an existing song comment's text based upon the comment's ID.

## /api/songComments/delete/:commentId
### Accepts a delete request to remove an song comment from the database based upon the comment's ID.

=====================================
# Song Credits
=====================================

## /api/songCredits/
### Accepts a get request that returns all album credits in the database.

=====================================
# Song Likes
=====================================

## /api/songLikes/
### Accepts a get request that returns all song likes in the database.

## /api/songLikes/:songId
### Accepts a patch request that checks if a song is liked or disliked by a certain user. If so, it switches the values. If no such like exists, it is then created.

=====================================
# Songs
=====================================

## /api/songs/
### Accepts a get request that returns all songs in the database.

## /api/songs/add
### Checks database for an already existing song on the same album. If it's not a duplicate, then the route uploads a new song file to AWS, creates a new album if applicable, creates a new song entry in the database, then creates the correct album credits and song credits. All of the newly created database entries are returned in the response.

## /api/songs/:id/delete
### Accepts a delete request to remove a song from the database based upon it's song ID.

## /api/songs/:id
### Accepts a patch request that edits an existing song's information based upon the key and value pair sent in the request and returns the song with the updated information.

=====================================
# Users
=====================================

## /api/users/
### Accepts a post request that creates a new user and artist entry into the database. The new user is returned in the response.