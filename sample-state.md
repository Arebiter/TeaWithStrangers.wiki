# Sample State

``` json
{
    "entities": {
        "user": {
            "id": 13,
            "host_status": 1,
            "tea_times_hosting": [1],
            "first_name": "Pasan",
            "last_name": "Dharmasena",
            //is this information needed?
        },
        "teatimes": {
            "1": {
                "id": 14,
                "host_id": 13,
                "start_time": "2021-11-25T12:00:00",
                "location": "somewhere in state island",
                "duration": 120.0,
                "city_id": 1,
                "host_profile_img": "https://somehostingsite.com/"
            },
            "2": {
                "id": 6,
                "host_id": 5,
                "start_time": "2021-11-25T12:00:00",
                "location": "near prospect park",
                "duration": 120.0,
                "city_id": 1,
                "host_profile_img": "https://somehostingsite.com/"
            },
            "3": {
                "id": 20,
                "host_id": 20,
                "start_time": "2021-11-25T12:00:00",
                "location": "santa monica pier",
                "duration": 120.0,
                "city_id": 2,
                "host_profile_img": "https://somehostingsite.com/"
            }
        },
        "cities": {
            "1": {
                "id": 1,
                "name": "New York City"
            },
            "2": {
                "id": 2,
                "name": "Los Angeles"
            }
        },
        "attendance": {
            "1": {
                "id": 1,
                "teatime_id": 2,
                "user_id": 7,
                "status": 1
            },
            "2": {
                "id": 2,
                "teatime_id": 2,
                "user_id": 9,
                "status": 1
            },
            "3": {
                "id": 3,
                "teatime_id": 1,
                "user_id": 13,
                "status": 1
            }
        }
    },
    "ui": {
        "loading": true/false
    },
    "errors": {
        "login": [
            "Incorrect username/password combination"
        ],
        "teatimeForm": [
            "All fields must be filled"
        ]
    },
    "session": {
        "currentUserId": 13
    }
}
```