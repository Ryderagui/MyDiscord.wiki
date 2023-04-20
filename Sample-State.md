# Sample State of Redux Store

```js
{
    entities: {
        communities: {
        1: {
            id: 1,
            title: "App Academy",
            authorId: 5
        },
        2: {
            id: 2,
            title: "Star Wars",
            authorId: 8
        },
        },
        users: {
        5: {
            id: 5,
            username: "Ryder94"       
        },
        8: {
            id: 8,
            username: "Patrick96"
        }
        },
        membership: {
            1: {
            id: 1, 
            memberId: 5,
            communityId: 1
            },
            2: {
            id: 2, 
            memberId: 8,
            communityId: 2
            },
            3: {
            id: 3, 
            memberId: 8,
            communityId: 1
            }
        }
        channels: {
            1: {
            id: 1, 
            authorId: 5,
            communityId: 1,
            messageIdList: [2]
            },
            2: {
            id: 2, 
            authorId: 5,
            communityId: 1,
            messageIdList: []
            },
            3: {
            id: 3, 
            memberId: 8,
            communityId: 2,
            messageIdList: [1]
            }
        }
        messages: {
            1: {
            id: 1, 
            body: "Who has watched all of Mando?",
            authorId: 8,
            channelId: 2
            },
            2: {
            id: 2, 
            body: "Who can help me with Redux?",
            authorId: 5,
            channelId: 1
            }
        }
    }
    session: { currentUserId: 5 }
    errors: {
    login: ["Incorrect username or password"],
    }
}
```