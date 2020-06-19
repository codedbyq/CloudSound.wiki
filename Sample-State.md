```js

{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "BUTTERFLY EFFECT",
        artistId: 3,
        commenterIds: [1, 12],
      },
      2: {
        id: 2,
        title: "A man",
        artistId: 3,
        comenterIds: [5, 16],
      },
      3: {
        id: 3,
        body: "Lens",
        artistId: 6,
        commenterIds: [3],
      },
      4: {
        id: 4,
        body: "Chanel",
        artistId: 6,
        commenterIds: [2, 4, 7, 25],
      }
    },
    users: {
      3: {
        id: 3,
        username: "travis_scott",
        artistSongIds: [1, 2],
        commentedSongIds: [3],       
      },
      6: {
        id: 6,
        username: "blonded",
        authoredSongIds: [3, 4],
        commentedSongIds: [7, 11, 20], 
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Song title cannot be blank"],
  },
  session: { currentUserId: 1 }
}

```