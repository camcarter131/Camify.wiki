```js
sample_state = {
    entities: {
        songs: {
            45: {
                id: 45,
                name: "Mona Lisa",
                album_id: 231,
                duration: 308
            },
            16: {
                id: 16,
                name: "Sicko Mode",
                album_id: 25,
                duration: 202
            }
        },
        users: {
            13: {
                id: 13,
                displayed_name: "Joe Rogers"
            },
            435: {
                id: 435,
                displayed_name: "Jakey Jakey"
            }
        },
        albums: {
            132: {
                id: 132,
                name: "808s and Heartbreaks",
                artist_id: 37265,
                image_url: "http://www.kanye.com/808s",
                release_year: 2009
            },
            42246: {
                id: 42246,
                name: "Texas Flood",
                artist_id: 37265,
                image_url: "http://www.srv.com/texas_flood",
                release_year: 1983
            }
        },
        artists: {
            982: {
                id: 982,
                name: "Travis Scott",
                image_url: "http://www.ts.com/images",
                description: "Rapper from Houston"
            },
            4112: {
                id: 4112,
                name: "Stevie Ray Vaughan",
                image_url: "http://www.srv.com/images",
                description: "Guitarist from Dalls"
            }
        },
        playlists: {
            869: {
                id: 869,
                name: "Pump it Up",
                image_url: "http://www.trampolines.com/images",
            },
            8209: {
                id: 8209,
                name: "Slow Jazz",
                image_url: "http://www.jazz_hands.com/images",
            }
        },
        playlist_songs: {
            5254: {
                id: 5254,
                song_id: 43,
                playlist_id: 12429
            },
            122: {
                id: 122,
                song_id: 43,
                playlist_id: 928
            }
        },
        follows: {
            71: {
                id: 71,
                user_id: 3,
                followed_id: 41,
                followed_type: "artist"
            },
            625: {
                id: 625,
                user_id: 3,
                followed_id: 922,
                followed_type: "playlist"
            }
        },
        saves: {
            66161: {
                id: 66161,
                user_id: 4348,
                saved_id: 12,
                saved_type: "song"
            },
            9022: {
                id: 9022,
                user_id: 904,
                saved_id: 446,
                saved_type: "album"
            }
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { 
        currentUserId: 25 
    }
}