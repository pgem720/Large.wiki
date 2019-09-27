```js

{
  entities: {
    writeups: {
      1: {
        id: 1,
        title: "10 Questions to ask yourself again..and again",
        body: "Self reflection is key to your happiness...",
        authorId: 11,
      },
      2: {
        id: 2,
        title: "Javascript for dummies",
        body: "Hardwork pays triple....",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "Around time"
        body: "Here we go again",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "@pgem",
        authoredWriteupIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "@jsforever",
        authoredWriteupIds: [2],
        imgUrl: xxxxx
      }
    },
    writeupLikes&Comments: {
      10: {
        likerId: 11,
        writeupId: 2,
        commentId: 
      },
      11: {
        likerId: 25,
        writeupId: 1,
        commentId:  
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    writeupForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```