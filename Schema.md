
# DATABASE SCHEMA
## `users`

| column Name   | data type       | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer        | not null, primary key |
| `username`      | string        | not null, indexed, unique |
| `name`          | string   | not null |
| `password_digest` | string      |    not null |
| `session_token` | string | not null, indexed, unique|
| `looking_for` | string | not null |
| `distance` | integer | not null |
| `age` | integer| not null |
| `human` | string | not null |
| `gender` | string | |
| `about_me` | text |  |
| `aspirations` | text |  |
| `talent` | text |  |
| `traits` | text |  |
| `needs` | text |  |
| `hobbies` | text | |
| `created_at`    | datetime | not null | 
| `updated_at`    | datetime | not null |

   * index on `username`, unique: true
   * index on `session_token` unique: true
   * `question_answer_id` references `question_answers`

## `questions`
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer        | not null, primary key |
|  `question`       | string        |   not null |

## `question_answers`
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`     | integer        | not null, primary key |
| `question_id`      | integer        | not null, indexed, foreign key |
|  `answer`        | boolean        |   not null |
| `user_id`      | integer  | unique, indexed, foreign key|

   * `question_id` references `questions`
   * index on `user_id`

## `chatroom`
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`     | integer        | not null, primary key |


## `messages`
| column name   | data type      | details  |
| ------------- |:-------------:| -----:|
| `id`     | integer        | not null, primary key |
| `author_id`     | integer        | not null, foreign key  |
| `receiver_id`     | integer        | not null, foreign key |
| `chatroom_id`     | integer        | not null, foreign key |
| `message`     | text      | not null |
| `created_at`    | datetime | not null | 
| `updated_at`    | datetime | not null |

   * `author` references users
   * index on `author_id`
   * `receiver_id` references user
   * `chatroom_id` references `chatroom`
   * index on `author_id`
   * index on `receiver_id`

