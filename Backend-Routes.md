## HTML
* ```GET/ StaticPagesController#root```
## API Endpoints
### users
* ```GET /api/users/:id``` - returns the user information, number of followers, number of public playlists, and their imageUrl
* ```POST /api/users - Sign Up ```
* ``` GET /api/users/:id/playlists ``` - returns a list of all of the playlists that a user is following. 
* ``` GET /api/users/:id/liked_songs ``` - returns a special playlist of liked songs by a user. 
* ``` GET /api/users/:id/albums ``` - returns a list of the albums that a user is following 
* ``` GET /api/users/:id/artists ``` = returns a list of the artists that a user is following. 
* ``` PATCH /api/users/:id/playlists ``` - adds to or removes from a list of all of the playlists that a user is following. 
* ``` PATCH /api/users/:id/liked_songs ``` - adds to or removes from a special playlist of liked songs by a user. 
* ``` PATCH /api/users/:id/albums ```- adds to or removes from a list of the albums that a user is following 
* ``` PATCH /api/users/:id/artists ``` = adds to or removes from a list of the artists that a user is following. 
### session
* ``` POST /api/session ``` - login 
* ``` DELETE /api/session ``` - logout 
### playlists
* ```GET /api/playlists/:id``` - gets the information for a playlist including its title, creator_id, list of tracks
* ```PATCH /api/playlists/:id``` - adds or removes songs from a playlist and updating related attributes like runtime, or possibly changing the title of a playlist.
* ```POST /api/playlists``` - adds a playlist to the playlist database
* ```DELETE /api/playlists/:id``` -deletes a playlist
### albums
* ```GET /api/albums/:id``` - Gets all relevant info for a album including its tracks, artist_id, release year, title, album_artwork, label
* ```GET /api/albums/:id/tracks``` - Gets all of the tracks for a specific album and all of their relevant information including title, artist_id, and runtime.
### artists
* ```GET /api/artists/:id``` - Gets all the relevant info  for an artist page including their most popular songs, their about, their bio
* ```GET /api/artists/:id/albums``` - The discography show page that shows all the albums made by our artist as well as the split between albums and singles/EPs.
### tracks
* ```GET /api/tracks/:id``` - This will display all the relevant values for a track including title, artist_id, album_artwork and runtime.

Although it may seem odd at first I have decided to not let Artists to be able to be created by Users as we are not implementing the Spotify for Artists feature and which is a completely different app. Therefore users cannot in fact do any CUD of our CRUD for artists, albums or tracks. They can only do CRUD for playlists. As well as obviously make new userswhen they sign up for an account with our website. Also it may seem odd to have a show page for our tracks however our nav at the bottom of our application that has the current track played will be our show page. 
