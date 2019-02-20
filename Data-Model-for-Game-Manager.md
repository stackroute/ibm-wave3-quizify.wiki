
Question {
    "id": string,
    "category": {
        "name": string,
        "imageUrl": string,
        "timeStamp": string,
        "admin":  {
        "id": string,
        "name": string
      }
    },
    "topic": {
      "name": string,
      "imageUrl": string,
      "subTopics": [Topic:{}],
      "timeStamp": string,
      "admin":  {
       "id": string,
       "name": string
      }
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

_**GAME MANAGER**_
```
Game{
      "id": String,
      "name": string,
      "liked": number,
      "imageUrl": string,
      "rules": string,
      "playcount": number,
      "level": string,
      "timestamp": number,

      "category": {
          "name": string,
          "imageUrl": string,
          "timeStamp": number,
          "admin":  {
              "id": string,
              "name": string
            }
         },

      "topic": {
                    "name": string,
                    "imageUrl": string,
                    "subTopics": [Topic:{{
                                          "name": string,
                                          "imageUrl": string,
                                          "subTopics": [Topic:{}],
                                          "timeStamp": string,
                                          "admin":{
                                                   "id": string,
                                                   "name": string
                                                  }
                                         },........}],
                        "timeStamp": string,
                        "admin":{
                                "id": string,
                                "name": string
                              },
      "gener": string,
      "tag": string,
      "questions": [String:{{
                                "id": string,
                                "category": {
                                              "name": string,
                                              "imageUrl": string,
                                              "timeStamp": number,
                                              "admin":{
                                                       "id": string,
                                                       "name": string
                                                      }
                                             },
                                  "topic": {
                                            "name": string,
                                            "imageUrl": string,
                                            "subTopics": [Topic:{{
                                                                  "name": string,
                                                                  "imageUrl": string,
                                                                  "subTopics": [Topic:{}],
                                                                  "timeStamp": number,
                                                                  "admin":{
                                                                           "id": string,
                                                                           "name": string
                                                                      }
                                                                 },.......
                                                               }],
                                             "timeStamp": number,
                                            "admin":{
                                                      "id": string,
                                                      "name": string
                                               }
                                           },
                                  "level": string,
                                  "type": string,
                                  "statement": string,
                                  "options": [string],
                                  "answer": string,
                                  "admin":{
                                           "id": string,
                                           "name": string
                                          }
                                  }}],;
      "admin":{
                 "id": string,
                 "name": string
               },
}
```