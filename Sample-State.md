```javascript
{
    entities: { 
        users: {
            1: {
                id: 1,
                username: 'andyle',
                firstName: 'Andy',
                lastName: 'Le',
                birthday: 06/02/1996,
                bio: 'I love coding!',
                education: 'California Polytechnic State University',
                hometown: 'San Francisco',
                relationship: 'Taken',
                websites: 'www.mywebsite.com',
                socialLinks: 'instagram.com/andyle'
            },
            2: {
                id: 2,
                username: 'amyguan',
                firstName: 'Amy',
                lastName: 'Guan',
                birthday: '',
                bio: '',
                education: '',
                hometown: '',
                relationship: '',
                websites: '',
                socialLinks: ''
            }
        },
        posts: {
            1: {
                id: 1,
                body: 'BookOfFaces is so cool!',
                authorId: 1
            }
        },
        comments: {
            1: {
                id: 1,
                authorId: 2,
                postId: 1,
                body: "You're right, BookOfFaces is cool!"
            }
        },
        friends: {
            1: {
                id: 1,
                adderFriend: 1,
                accepterFriend: 2
            }
        }
    },

    session: {
        id: 1, 
        username: 'andyle'
    },

    errors: {
        userErrors: ['not sure what to put here yet'],
        sessionErrors: ['Invalid username or password'],
        postErrors: ['not sure what to put here yet']
    }
}
```