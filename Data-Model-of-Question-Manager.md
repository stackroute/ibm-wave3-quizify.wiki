```
Admin {
    "id": string,
    "name": string
}
```
```
Level {
    "time": number,
    "point": number
}
```
``` 
Question {
    "id": string,
    "topicName": string,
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
    "easy": Level{},
    "medium": Level{},
    "hard": Level{}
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