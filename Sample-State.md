```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "thomasg",
        email: "thomas@gmail.com"
      },
      2: {
        id: 2,
        username: "cool_jogger24",
        email: "cool_jogger24@yahoo.com"
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 2,
        body: "Great jog!"
      },
      2: {
        id: 2,
        authorId: 1,
        body: "Looks like a great route!"
      }
    },
    jogs: {
      1: {
        id: 1,
        joggerId: 1,
        distance: 4.3,
        completed: true,
        runtime: 29.5
      },
      2: {
        id: 2,
        joggerId: 2,
        distance: 2.5,
        completed: true,
        runtime: 22.2
      }
    },
    friends: {
      1: {
        id: 1,
        userId: 1,
        friendId: 2
      },
      2: {
        id: 2,
        userId: 2,
        friendId: 1
      }
    }
  },
  errors: {
    login: ["Incorrect username or password"],
    commentForm: ["Body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```