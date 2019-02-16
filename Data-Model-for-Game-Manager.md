
Question {
    "id": string,
    "category": {
      "name": string,
      "imageUrl": string,
      "timeStamp": string,
      "admin": Admin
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
    "admin":    {
       "id": string,
       "name": string
      }
}
Game{
   "id": String,
   "name": string,
   "category": Category,
   "playcount": number,
   "questions": [String:{{
    "id": string,
    "category": {
      "name": string,
      "imageUrl": string,
      "timeStamp": string,
      "admin": Admin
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
    "admin":    {
       "id": string,
       "name": string
      }
}}],;
   "admin": Admin,
   "topic": Topic,
   "level": String
}
```