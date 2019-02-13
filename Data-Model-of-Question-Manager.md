```
Admin {
    "id": string,
    "name": string,
    "timestamp": string
}
```
``` 
Question {
    "id": string,
    "type": string,
    "statement": string,
    "options": [string],
    "answer": string,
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
Level {
    "easy": QuestionSet{},
    "medium": QuestionSet{},
    "hard": QuestionSet{}
}
```
```
Topic {
    "id": string,
    "name": string,
    "imageUrl": string,
    "subTopics": [Topic:{}],
    "questions": [Question:{}],
    "admin": Admin
}
```
```
Category{
    "id": string,
    "name": string,
    "imageUrl": string,
    "topics": [Topic:{}],
    "admin": Admin
}
```