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
        routeId: 1,
        body: "Great jog!"
      },
      2: {
        id: 2,
        authorId: 1,
        routeId: 1,
        body: "Looks like a great route!"
      }
    },
    jogs: {
      1: {
        id: 1,
        joggerId: 1,
        routeId: 1,
        runtime: 29.5
      },
      2: {
        id: 2,
        joggerId: 2,
        routeId: 2,
        runtime: 22.2
      }
    },
    routes: {
      1: {
        id: 1,
        creator_id: 1,
        name: "Lake Merced",
        distance: 4.3,
        description: "Jog around part of the lake"
      },
      2: {
        id: 2,
        creator_id: 2,
        name: "Golden Gate Park",
        distance: 2.5,
        description: "Nice, peaceful run through a scenic park!"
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