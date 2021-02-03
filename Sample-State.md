```js
{
  entities: {
    users: {
      4: {
        id: 4,
        username: "everfall",
      },
      99: {
        id: 99,
        username: "razerbeam",
      },
    tracks: {},
    likes: {
      1: {
        id: 1,
        liker_id: 4,
        track_id: 7
      }
    }
    comments: {},
  },
  session: {
    currentUser: {
      id: 19
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    sessionErrors: ["Incorrect username/password combination"],
    trackErrors: ["Must upload an audio file."]
  }
}
```