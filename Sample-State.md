```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'thorpup@aa.com',
        name: 'Thor',
        gender: 'M',
        age: 7,
        about_me: 'like pats',
        looking_for: 'human that gives pats',
        location: 94806,
        hobbies: 'chasing squirrels',        
      },
      users: {
      2: {
        id: 2,
        email: 'tysonthedog@aa.com',
        name: 'Tyson',
        gender: 'M',
        age: 4,
        about_me: 'so fetch',
        looking_for: 'human to throw ball',
        location: 94806,
        hobbies: 'eating',        
      }
    },
    quizzes: {

    }, 
    questions: {

    },
    chatroom: {
      2: {
        id: 2,
      }
    },
    messages: {
      3: {
        id: 3,
        authorId: 1,
        chatroomId: 2,
        text: 'hello'
      },
      8: {
        id: 8,
        authorId: 7, 
        chatroomId: 2,
        text: 'Bork'
      }
    }
  }
  },
  errors: {
    login: ["Sorry, incorrect username/password"],
  },
  ui: {
    loading: true/false
  }
  session: { currentUserId: 1
  }
  
}```