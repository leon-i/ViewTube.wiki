```javascript
{  
    entities: {  
        users: {  
            1: {  
                id: 1,  
                email: 'user1@email.com',  
                username: 'user1_username',  
                firstName: 'Bob',  
                lastName: 'Bobson'  
            },  
            2: {  
                id: 2,  
                email: 'user2@email.com',  
                username: 'user2_username',  
                firstName: 'Joe',  
                lastName: 'Joeson'  
            }  
        },  
        videos: {  
            5: {  
                id: 5,  
                uploaderId: 1,  
                title: 'How to eat Rice',  
                description: 'This is a video where Bob teaches you how to eat rice'  
            },  
            10: {  
                id: 10,  
                uploaderId: 2,  
                title: 'cool cat video',  
                description: 'my cat is funny'  
            }  
        },  
        comments: {  
            18: {  
                id: 1,  
                authorId: 1,  
                commentableId: 10,  
                commentableType: 'Video',  
                body: 'wow I sure do find this cat funny and cool'  
            },  
            20: {  
                id: 2,  
                authorId: 2,  
                commentableId: 18,  
                commentableType: 'Comment',  
                body: 'I am glad you found my cat video funny!'  
            }  
        },  
        likes: {  
            25: {  
                id: 1,  
                likerId: 1,  
                likeableId: 10,  
                likeableType: 'Video',  
                dislike: false
            },  
            27: {  
                id: 2,  
                likerId: 2,  
                likeableId: 20,  
                likeableType: 'Comment',  
                dislike: true  
            }  
        }  
    },  
    ui: {
        loading: true/false
    },
    errors: {
        login: ['Incorrect username/password combination'],
        videoForm: ['Video title cannot be blank']
    },
    session: {  
        currentUserId: 1  
    }  
}  
```