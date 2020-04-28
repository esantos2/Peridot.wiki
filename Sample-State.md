```
{
    entities: {
        users: {
            1: {
                bio: "Just a simple farmer, nothing to see here."
                email: "notSoSuper@gmail.com"
                first_name: "Clark"
                gender: "male"
                id: 1
                language: "English"
                last_name: "Kent"
                region: "USA"
                username: "man_of_steel"
            },
            2: {
                bio: "Fighting doesn't make you a hero"
                email: "qween@io"
                first_name: "Diana"
                gender: "female"
                id: 2
                language: "English"
                last_name: "Prince"
                region: "Themyscira"
                username: "woman_of_wonder"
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
        session: ["Invalid username or password"]
    },
    session: { 
        currentUserId: 1
    }
}
```