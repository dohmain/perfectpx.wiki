```javascript 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "dohmain",
        email: "dohmain@github.com",
        fname: "Joe",
        lname: "Doh",
        photos: [12, 13],
        followed_user_ids: [2],
        follower_ids: [2, 3],
      },
      2: {
        id: 2,
        username: "neo",
        email: "neo@matrix.com",
        fname: "Thomas",
        lname: "Anderson",
        photos: [11],
        followed_user_ids: [1, 3],
        follower_ids: [1, 3],
      },
      3: {
        id: 3,
        username: "the_shepherd",
        email: "jules@pulp.com",
        fname: "Jules",
        lname: "Winnnfield",
        photos: [],
        followed_user_ids: [1, 2],
        follower_ids: [2],
      }
    },
    pictures: {
      11: {
        id: 11,
        title: "Bullet Time"
        description: "I've never seen anyone move that fast"
        imgUrl: "https://...",
        creatorId: 2,
      },
      12: {
        id: 12,
        title: "Red Apple"
        description: "Better drag, more flavour, less throat burn"
        imgUrl: "https://...",
        creatorId: 1,
      },
      13: {
        id: 13,
        title: "Accidental Selfie"
        description: "oops..."
        imgUrl: "https://...",
        creatorId: 1,
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
  },
  session: { currentUserId: 1 }
}
```