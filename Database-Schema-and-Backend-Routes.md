![Auora DB Schema](https://user-images.githubusercontent.com/77218939/197880165-fb646a87-4adb-4b11-8e4e-0b89a6fbc3ce.png)

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string    | not null                  |
| lastName    | string    | not null                  |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `Questions`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| content     | string    | not null                  |
| topicId     | integer   |                           |
| userId      | integer   | not null                  |
| image       | string    |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## `Answers`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| content     | string    | not null                  |
| questionId  | integer   | not null                  |
| image       | string    |                           |
| userId      | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `Upvotes`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| questionId  | integer   | not null                  |
| answerId    | integer   | not null                  |
| userId      | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `Topics`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `Followers`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null                  |
| followerId  | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


# Backend Routes

## Users

`GET /api/users/`

- Returns the information for all users

`GET /api/users/:id`

- Returns the information for one user

## Sessions

`GET /api/auth/`

- Returns the information for the logged in user

`POST /api/auth/signup`

- Signs a new user up

`POST /api/auth/login`

- Logs in a user

`DELETE /api/auth/`

Logs out a user

## Questions

`GET /api/questions/`

- Returns the information for all questions

`POST /api/questions/new`

- Creates a new question

`GET /api/questions/:id`

- Returns the information for one question

`GET /api/questions/current`

- Returns the information for user's questions

`PUT /api/questions/:id`

- Updates the information for one question

`DELETE /api/questions/:id`

- Deletes a question

## Answers

`GET /api/answers/`

- Returns the information for all answers

`POST /api/answers/new`

- Creates a new answer

`GET /api/answers/:id`

- Returns the information for one character

`GET /api/answers/current`

- Returns the information for user's answers

`PUT /api/answers/:id`

- Edits the information for one answer

`DELETE /api/answers/:id`

- Deletes an answer




