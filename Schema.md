
# DATABASE SCHEMA
## Users

| column Name   | data type       | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer        | not null, primary key |
| `username`      | string        | not null, indexed, unique |
|  `email`       | string        |   not null, unique |
| `password_digest` | string      |    not null |
| `session_token` | string | not null, indexed, unique|
| `question_answer_id`       | integer  | unique, indexed|
| `created_at`    | datetime | not null | 
| `updated_at`    | datetime | not null |
| `name`          | string   | not null |
| `gender` | string | |
| `looking for` | string | not null |
| `age` | integer| not null |
| `about me` | text |  |
| `hobbies` | text | |

## Questions
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer        | not null, primary key |
| `question_id`      | integer        | not null, indexed, unique |
|  `question`       | string        |   not null |


## Questions_answers
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`     | integer        | not null, primary key |
| `question_id`      | integer        | not null, indexed, unique |
|  `answer`        | boolean        |   not null |
| `user_id`      | integer  | unique, indexed|

## Chatroom
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`     | integer        | not null, primary key |


## Messages
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`     | integer        | not null, primary key |
| `author_id`     | integer        | not null  |
| `receiver_id`     | integer        | not null |
| `chatroom_id`     | integer        | not null |
| `message`     | text      | not null |
| `created_at`    | datetime | not null | 
| `updated_at`    | datetime | not null |


