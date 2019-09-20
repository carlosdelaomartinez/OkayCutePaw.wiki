![](https://i.imgur.com/nnCJmRR.png) 

***

[OkayCutePaw](https://okaycutepaw.herokuapp.com/#/home) is an okcupid clone where people can find dogs who need loving homes. Users can take personality questions and find users who answered similarly.

![](https://i.imgur.com/UHjH7DJ.png)

Questions were filtered on the basis of there not being a joins association of the user. The answer would then be generated utilizing state and the answers were then created and added to the database. 

User match percentage is generated dynamically by creating and assigning a match_percent key value pair when all users were fetched from the back-end. 
```@matches = {}
    User.all.each do |user|
      answered_q = QuestionAnswer.where(user_id: [user.id, current_user.id]).select(:question_id).distinct.count
      similar_answers = QuestionAnswer.where(user_id: [user.id, current_user.id]).where(answer: true).select(:question_id).distinct.count.to_f
      # debugger
      @matches[user.id] = (similar_answers/answered_q).round(2) * 100
    end
    # debugger
    @users = User.all 




***
### Future Directions
  * Users can be searched based on distance, match percentage or attributes
  * Users can Chat with other users
  * Users can be like by other users