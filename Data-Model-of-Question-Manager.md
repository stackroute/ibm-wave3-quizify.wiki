```
Admin {
    "id": string,
    "name": string
}
```
``` 
Question {
    "id": string,
    "type": string,
    "statement": string,
    "options": [string],
    "answer": string,
    "leve": string,
    "admin": Admin
}
```
```
QuestionSet {
    "numberOfQuestions": number,
    "questions": [Question:{}],
    "point": number,
    "time": number
}
```
```
Topic {
    "name": string,
    "imageUrl": string,
    "subTopics": [Topic:{}],
    "easy": QuestionSet{},
    "medium": QuestionSet{},
    "hard": QuestionSet{}
    "admin": Admin
}
```
```
Category{
    "name": string,
    "imageUrl": string,
    "topics": [Topic:{}],
    "admin": Admin
}
```