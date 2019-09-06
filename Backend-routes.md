# Backend Routes

## HTML
   * `GET /` `StaticPagesController#root`

## API Endpoints
### **`users`**
   * `GET /api/users`- returns the user information for the matches feed on the main page
   * `POST /api/users`-sign up
### **`session`**
   * `POST /api/session` - log in
   * `DELETE /api/session` - log out
### **`chatroom`**
   * `POST /api/chatroom` - initializes a chatroom
   * `GET' /api/chatroom/id` - returns a chatroom 
### **`messages`** 
   *  `POST /api/chatroom/id/messages/` - creates a message
   *  `GET /api/chatroom/id/messages/` - retrieves all messages for a chatroom
### **`personality questions`**
   *  `GET /api/quizzes/` - retrieves all personality questions
   *  `GET /api/quizzes/:id` - retrieve one question
