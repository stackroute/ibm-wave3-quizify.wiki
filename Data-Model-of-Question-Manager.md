``` 
question {
    "id": string,
    "type": string,
    "statement": string,
    "options": string [],
    "answer": string,
    "level": string,
    "point": number
    }
```
```
Topic {
    "id": string,
    "name": string,
    "subtopics": Topic [],
    "questions": Question []
}
```