```
Admin {
    "id": string,
    "name": string
}
```
``` 
Question {
    "id": string,
    "category": {
    "name": string,
    "imageUrl": string,
    "timeStamp": string,
    "admin": {
    "id": string,
    "name": string
}
},
    "topic": {
    "name": string,
    "imageUrl": string,
    "subTopics": [Topic:{}],
    "timeStamp": string,
    "admin": Admin
},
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