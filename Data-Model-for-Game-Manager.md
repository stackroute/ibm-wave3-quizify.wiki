```
Quiz{
   "id": string,
   "name": string,
   "topics": Topic[],
   "timeLimit": time,
   "questions": Question[],
   "level": string;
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