***User***
|   field   | data type |  details |
|:---------:|:---------:|:--------:|
| id        | integer   | not null |
| firstName | string    | not null |
| lastName  | string    | not null |
| categoryIds | reference array | not null |

***Category***
|   field   | data type |  details |
|:---------:|:---------:|:--------:|
| id        | integer   | not null |
| userId | reference | not null |
| title | string    | not null |
| ratingParameter  | string    | not null |

***Entry***
|   field   | data type |  details |
|:---------:|:---------:|:--------:|
| id        | integer   | not null |
| userId    | reference   | not null |
| category | reference | not null|
| date | timestamp    | not null |
| rating  | string    | not null |