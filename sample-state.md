# Sample State

``` json
{ 
    entities: {
        teatimes: {
            1: {
                id: 1,
                host_id: 2,
                start_time: 2021-11-25 12:00:00,
                location: "somewhere in state island",
                duration: 120.0,
                city_id: 1,
                host_profile_img: "https://somehostingsite.com/"
            },
            2: {
                id: 2,
                host_id: 5,
                start_time: 2021-11-30 12:00:00,
                location: "near prospect park",
                duration: 120.0,
                city_id: 1,
                host_profile_img: "https://somehostingsite.com/"
            },
            3: {
                id: 3,
                host_id: 20,
                start_time: 2021-12-05 12:00:00,
                location: "santa monica pier",
                duration: 120.0,
                city_id: 2,
                host_profile_img: "https://somehostingsite.com/"
            }
        },
        cities: {
            1: {
                id: 1,
                name: "New York City",
            },
            2: {
                id: 2,
                name: "Los Angeles",
            }
        },
        attendance: {
            1: {
                id: 1,
                teatime_id: 2,
                user_id: 7,
                status: 1,
            },
            2: {
                id: 2,
                teatime_id: 2,
                user_id: 9,
                status: 1,
            },
            3: {
                id: 3,
                teatime_id: 1,
                user_id: 13,
                status: 1,
            }
        },
    },
    ui: {
        loading: true/false,
    },
    errors: {
        login: ["Incorrect username/password combination],
        teatimeForm: ["All fields must be filled"],
    },
    session: {currentUderId: 13}

}
```