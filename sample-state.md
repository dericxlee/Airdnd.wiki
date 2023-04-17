```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'marion_moseby',
                first_name: 'Marion',
                last_name: 'Moseby'
            },
            2: {
                id: 8,
                username: 'cody_martin',
                first_name: 'Cody',
                last_name: 'Martin'
            }
        }
        listings: {
            6: {
                id: 6,
                street_address: '123 Main Street',
                city: 'Boston',
                state: 'MA',
                type: 'single-home'
            },
            9: {
                id: 9,
                street_address: '789 Waverly',
                city: 'New York',
                state: 'NY',
                type: 'duplex'
            }
        }
    }
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 4 }
}
```