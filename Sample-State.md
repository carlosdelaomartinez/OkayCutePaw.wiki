```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'thorpup@aa.com',
        password_digest:, '123124213213213',
        session_token: 'asdfafasdfadsfadf',
        quiz_id: 2,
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
        password_digest:, '12312321fdsdaf213',
        session_token: 'asdf312312f12fadsfadf',
        quiz_id: 2,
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
        author_id: 1,
        chatroom_id: 2,
        text: 'hello'
      },
      8: {
        id: 8,
        author_id: 7, 
        chatroom_id: 2,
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