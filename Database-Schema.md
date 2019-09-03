Welcome to the OkayCutePaw wiki!
# DATABASE SCHEMA
###Users



| Column Name   | Data Ty       | Desc  |
| ------------- |:-------------:| -----:|
| username      | string        | not null, indexed, unique |
|  email        | string        |   not null, indexed, unique |
| password_digest | string      |    not null |
| session_token | string | not null, indexed, unique|
| quiz_id       | integer  | unique, indexed|
| created_at    | datetime | not null | 
| updated_at    | datetime | not null |
| name          | string   | not null |
| gender | string | |
| looking for | string | not null |
| age | integer| not null |
| about me | text |  |
| hobbies | text | |
| What I'm Looking for| text | |

### Questions
| Column Name   | Data Ty       | Desc  |
| ------------- |:-------------:| -----:|
| question_id      | integer        | not null, indexed, unique 
|  question        | string        |   not null |
| quiz_id       | integer  | unique, indexed|
| answer    | boolean |  | 

### Questions Joins Table

### Questions
| Column Name   | Data Ty       | Desc  |
| ------------- |:-------------:| -----:|
| question_id      | integer        | not null, indexed, unique 
|  answer        | string        |   not null |
| user_id      | integer  | unique, indexed|


