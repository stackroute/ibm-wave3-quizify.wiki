``` 
Question {
    "id": string,
    "type": string,
    "statement": string,
    "options": string [],
    "answer": string,
    "level": string,
    "point": number,
    "user": User
}
```
```
Topic {
    "id": string,
    "name": string,
    "subTopicNames": List<string>,
    "questions": List<Question>,
    "user": User
}
```
```
User{
   "id": string,
   "name": string,
   "timeStamp": string
}
```
```
Category{
   "id": string,
   "name": string,
   "topicNames": List<string>,
   "user": User
}
```