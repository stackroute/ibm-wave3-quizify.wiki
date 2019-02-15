```
Admin {
    "id": string,
    "name": string
}
```
``` 
Question {
    "id": string,
    "category": Category,
    "topic": Topic,
    "level": string,
    "type": string,
    "statement": string,
    "options": [string],
    "answer": string,
    "admin": Admin
}
```
```
Topic {
    "name": string,
    "imageUrl": string,
    "subTopics": [Topic:{}],
    "timeStamp": string,
    "admin": Admin
}
```
```
Category{
    "name": string,
    "imageUrl": string,
    "timeStamp": string,
    "admin": Admin
}
```
```
Game{
   "id": String,
   "name": string,
   "category": Category,
   "playcount": number,
   "questions": [String:{}],;
   "admin": Admin,
   "topic": Topic,
   "level": String
}
```