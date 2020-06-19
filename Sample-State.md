```js

{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "BUTTERFLY EFFECT",
        artistId: 3,
      },
      2: {
        id: 2,
        title: "A man",
        artistId: 3,
  
      },
      3: {
        id: 3,
        title: "Lens",
        artistId: 6,
      },
      4: {
        id: 4,
        title: "Chanel",
        artistId: 6,
      }
    },
    users: {
      3: {
        id: 3,
        username: "travis_scott",      
      },
      6: {
        id: 6,
        username: "blonded",
      }
    },
    comments: {
      1: {
        id: 1,
        body: "I love this song",
        userId: 3,
        songId: 3
      },
      2: {
        id: 2,
        body: "Thank you!",
        userId: 6,
        songId: 3
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Song body cannot be blank"],
  },
  session: { currentUserId: 1 }
}

```