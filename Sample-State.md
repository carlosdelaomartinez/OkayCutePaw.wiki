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
        aboutMe: 'like pats',
        lookingFor: 'human that gives pats',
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
        aboutMe: 'so fetch',
        lookingFor: 'human to throw ball',
        location: 94806,
        hobbies: 'eating',        
      }
    },
    questions: {
      1: { 
       id: 1, 
       question: 'Do you like to walk?'
      }
    },
    question_answers:{
      1: {
        id: 1, 
        question_id: 1, 
        answer: true,
        user_id: 1
       },
      2: {
        id: 2, 
        question_id: 1, 
        answer: true,
        user_id: 2
       }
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