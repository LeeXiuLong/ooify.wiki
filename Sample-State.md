```js
{
    entities: {
        users: {
            13: {
                id: 13,
                name: "Aubrey Graham",
                playlist_ids: [22, 32],
                liked_songs_ids: [34, 22, 12, 2, 4, 6],
                followed_artists_ids: [1,4,5,6,7],
                saved_albums_ids: [222, 45, 2453, 432]

            },
            20: {
                id: 20,
                name: "Geralt of Rivia",
                playlist_ids: [23, 55],
                liked_songs_ids: [1, 54, 32, 55, 146, 3],
                followed_artists_ids: [1,342,2,23,2],
                saved_albums_ids: [3235, 42, 21, 786]
            }
        },

        artists: {
            1: {
                id: 1,
                name: "Erykah Badu",
                album_ids: [54, 33, 23, 1]
                top_tracks_ids: [1,3,5,2,55],
                appears_on_albums: [44,32,1,4,6]
                bio: "Some stuff about the goddess of Dallas Hip Hop",
                artist_image_url:"somepicturehere"
            },

            2: {
                id: 2,
                name: "Carley Rae Jepsen",
                album_ids: [23, 234, 345, 56]
                top_tracks_ids: [2,35,53,23,555],
                appears_on_albums: [442,321,111,423,6234]
                bio: "Some stuff about the goddess of modern Pop Music",
                artist_image_url:"somepicturehere"
            }
        },

        albums: {
            123: {
                id: 123,
                name: "Baduizm",
                artist_id: 1,
                track_ids: [1,2,3,4,5,6,7,8,9],
                album_image_url: "some picture url",
                label: "Universal Records",
                release_year: 1997
            },

            23: {
                id: 23,
                name: "Emotion",
                artist_id: 2,
                track_ids: [10,11,12,13,14,15,16,17],
                album_image_url: "somepictureurl",
                label: "Interscope Records",
                release_year: 2015
            }
        }

        tracks: {
            1: {
                id: 1,
                name: "Appletree",
                runtime: 265,
                song_url: "someSongUrl"
                artist_id: 1,
                album_id: 123

            },

            10: {
                id: 10,
                name: "I Really Like You",
                runtime: 204,
                song_url: "someSongUrl"
                artist_id: 2,
                album_id: 23
            }
        }

        playlists: {
            1: {
                id: 1,
                name: "Best of 2020",
                creator_id: 13,
                followers_ids: [13, 20],
                song_ids: [1, 10, 234,554, 34353, 234141, 234678]
            }
        }

    },
    ui:{
        loading: true/false
    },
    errors:{
        login: ["Incorrect username/password combination"],
        sign_up: ["All required fields must be filled."],
        playlist_name["Playlist must have a name"]
    },
    session: { currentUserId: 123456}
}
```