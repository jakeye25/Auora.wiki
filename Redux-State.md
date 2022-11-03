``` 
  store = {
    session: {
         User: {
        email,
        username, 
        password,
        avatar
      }

    },
    questions:{
     allquestions:[{questions}]

     questionId :{
        Answers [{
             id , 
             answercontent, 
             answerimage, 
             questionId, 
             questioncontent, 
             userId,
             username,
             avatar, 
             createdAt, 
             updatedAt
       }]

    }
}
,
    Answers: {
        Id: {
             id , 
             answercontent, 
             answerimage, 
             questionId, 
             questioncontent, 
             userId,
             username,
             avatar, 
             createdAt, 
             updatedAt
        }
    }

   topic:{
     topicId:{
    
     id ,
     name,
     topicimage, 
     createdAt,
     updatedAt,
     questions:{
       topicquestions
     }
    }

   }
 
}
```