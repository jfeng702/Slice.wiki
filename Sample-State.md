```javascript
{
  entities: {
    photos:{
      1: {
        id: 1,
        user_id: 2,
        title: 'sweet landscape shot',
        tags: ['landscape', 'outdoor'],
        album_id: [3,4]
      },
      2: {
        id: 2,
        user_id: 3,
        title: 'indoor shot',
        tags: ['indoor'],
        album_id: [5,6]
      }
    },
    users: {
      11: {
        id: 11,
        username: "abc123",
        photos: [1,2,3],
        albums: [1,5,6]
      },

      13: {
        id: 3,
        username: 'joyous22',
        photos: [2],
        albums: [5]
      }
    },
    comments: {
      1: {
        id: 1,
        body: 'gorgeous!',
        author_id: 1,
        photo_id: 1
      }
    },
    tags: {
      1: {
        id: 1,
        body: 'outdoor',
        photo_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["Photo must be selected"],
    albumForm: ['Album must be selected']
  },

  session: {
    id: 57,
    username: "abc123",
  }
}
