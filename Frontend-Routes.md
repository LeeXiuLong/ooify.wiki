# Frontend Routes

Components have the following structure:
* `Root`
    * App
        * Splash
            * TopBar
                * Premium
                * Help
                * Download
                * SignUp
                * Log In
        * Home
            * Shortcuts
            * Recently Played
            * Sidebar
                * Playlists
                * MainFunctions
                    * Home
                    * User Library
                        * User Playlist Index
                        * User Album Index
                        * User Artist Index
                    * Search
            * TrackShow/Continous Play
            * UserDropdown
                * CurrentUser Show Page
            * Artist Show Page
                * Top Songs
                * Popular Releases
                    * Album Artist Index Page
                        * Album Show Page
                            * TrackItem
                * About

***


The following routes, will define all the components.

* `/` - Home Page
* `/search` - SearchComponent
    * `/searchTerm` - SearchComponent
* `/collection`
    * `/playlists` - UserPlaylists
    * `/artists` - UserArtists
    * `/albums` - UserAlbums
* `/playlist/:playlistId` -PlaylistShow
* `artist/:artistId` - ArtistShow
    * `/discography` -ArtistAlbumIndex
* `/album/:albumId` - AlbumShow
* /signup
* /login
