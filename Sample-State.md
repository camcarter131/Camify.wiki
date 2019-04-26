```js
sample_state = {
    entities: {
        songs: {
            45: {
                id: 45,
                name: "Mona Lisa",
                albumId: 231,
                duration: 308
            },
            16: {
                id: 16,
                name: "Sicko Mode",
                albumId: 25,
                duration: 202
            }
        },
        users: {
            13: {
                id: 13,
                displayedName: "Joe Rogers"
            },
            435: {
                id: 435,
                displayedName: "Jakey Jakey"
            }
        },
        albums: {
            132: {
                id: 132,
                name: "808s and Heartbreak",
                artistId: 37265,
                imageUrl: "http://www.kanye.com/808s",
                releaseYear: 2009
            },
            42246: {
                id: 42246,
                name: "Texas Flood",
                artistId: 37265,
                imageUrl: "http://www.srv.com/texas_flood",
                releaseYear: 1983
            }
        },
        artists: {
            982: {
                id: 982,
                name: "Travis Scott",
                imageUrl: "http://www.ts.com/images",
                description: "Rapper from Houston"
            },
            4112: {
                id: 4112,
                name: "Stevie Ray Vaughan",
                imageUrl: "http://www.srv.com/images",
                description: "Guitarist from Dallas"
            }
        },
        playlists: {
            869: {
                id: 869,
                name: "Pump it Up",
                userId: 685,
                imageUrl: "http://www.trampolines.com/images"
            },
            8209: {
                id: 8209,
                name: "Slow Jazz",
                userId: 7747,
                imageUrl: "http://www.jazz_hands.com/images"
            }
        },
        playlistSongs: {
            5254: {
                id: 5254,
                songId: 43,
                playlistId: 12429
            },
            122: {
                id: 122,
                songId: 43,
                playlistId: 928
            }
        },
        follows: {
            71: {
                id: 71,
                userId: 3,
                followedId: 41,
                followedType: "artist"
            },
            625: {
                id: 625,
                userId: 3,
                followedId: 922,
                followedType: "playlist"
            }
        },
        saves: {
            66161: {
                id: 66161,
                userId: 4348,
                savedId: 12,
                savedType: "song"
            },
            9022: {
                id: 9022,
                userId: 904,
                savedId: 446,
                savedType: "album"
            }
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        session: ["Incorrect username/password combination"],
    },
    session: { 
        currentUserId: 25 
    }
}