```
{
    entities: {
        users: {
            1: {
                username: "man_of_steel",
                first_name: "Clark",
                last_name: "Kent",
                email: "supes.io",
                bio: "Just a simple farmer, nothing to see here."
                location: "Smallville"
            },
            2: {
                username: "dark_knight",
                first_name: "Bruce",
                last_name: "Wayne",
                email: "batBoy.io",
                bio: "I'm rich."
                location: "Gotham City"
            }
        },
        followings: {
            1: {
                follower_id: 2,
                followed_id: 1
            }
        },
        boards: {
            1: {
                user_id: 1,
                name: "Country Life",
                description: "Take a look into my normal life.",
                date_start: 04-20-2020,
                date_end: 05-01-2020
            }
        },
        pins: {
            1: {
                user_id: 1,
                title: "Fields",
                description: "Something nice to see outside",
                link: ""
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Invalid username or password"]
    },
    session: { 
        currentUserId: 1
    }
}
```