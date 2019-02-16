```
Admin {
    "id": string,
    "name": string
}
```
```
Topic {
    "name": string,
    "imageUrl": string,
    "subTopics": [Topic:{}],
    "timeStamp": number,
    "admin": {
               "id": string,
               "name": string
             }
}
```
```
Category{
    "name": string,
    "imageUrl": string,
    "timeStamp": number,
    "admin": {
               "id": string,
               "name": string
             }
}
```
``` 
Question {
    "id": string,
    "category": {
                  "name": string,
                  "imageUrl": string,
                  "timeStamp": number,
                  "admin": {
                             "id": string,
                             "name": string
                           }
                },
    "topic": {
               "name": string,
               "imageUrl": string,
               "subTopics": [Topic:{}],
               "timeStamp": number,
               "admin": {
                          "id": string,
                          "name": string
                        }
             },
    "level": string,
    "type": string,
    "statement": string,
    "options": [string],
    "answer": string,
    "timeStamp": number,
    "admin": {
               "id": string,
               "name": string
             }
}
```