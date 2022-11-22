## Contents

* User
* Stories
* Comments

---

## Database Schema

<img width="811" alt="milieu_schema" src="https://user-images.githubusercontent.com/72837943/203441812-99464f21-f2d7-4b2d-bbf4-48b5e8313442.png">




---

## User Authentication/Authorization

### All endpoints that require proper authorization

_All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s)._

> - Request: endpoints that require proper authorization
> - Error Response: Require proper authorization
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Forbidden",
>       "statusCode": 403
>     }
>     ```

### Get the Current User

_Returns the information about the current user that is logged in._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/session
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com"
>     }
>     ```

### Log In a User

_Logs in a current user with valid credentials and returns the current user's information._

> - Require Authentication: false
> - Request
>   - Method: POST
>   - URL: /api/session
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "email": "john.smith@gmail.com",
>       "password": "secret password"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com",
>       "token": ""
>     }
>     ```
> - Error Response: Invalid credentials
>   - Status Code: 401
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Invalid credentials",
>       "statusCode": 401
>     }
>     ```
> - Error response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "email": "Email is required",
>         "password": "Password is required"
>       }
>     }
>     ```

### Sign Up a User

_Creates a new user, logs them in as the current user, and returns the current
user's information._

> - Require Authentication: false
> - Request
>   - Method: POST
>   - URL: /api/users
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com",
>       "password": "secret password"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "firstName": "John",
>       "lastName": "Smith",
>       "email": "john.smith@gmail.com",
>       "token": ""
>     }
>     ```
> - Error response: User already exists with the specified email
>   - Status Code: 403
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "User already exists",
>       "statusCode": 403,
>       "errors": {
>         "email": "User with that email already exists"
>       }
>     }
>     ```
> - Error response: Body validation errors
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation error",
>       "statusCode": 400,
>       "errors": {
>         "email": "Invalid email",
>         "firstName": "First Name is required",
>         "lastName": "Last Name is required"
>       }
>     }
>     ```

---

## Stories

### Get all Stories

_Returns all the stories._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/stories
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Stories": [
>         {
>           "id": 1,
>           "userId": 1,
>           "title": "Evening Tennis on the Water",
>           "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>           "image": "story.url",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```

### Get all Stories uploaded by the Current User

_Returns all the Stories by the current user._

> - Require Authentication: true
> - Request
>   - Method: GET
>   - URL: /api/stories/current
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "Stories": [
>         {
>           "id": 1,
>           "userId": 1,
>           "title": "Evening Tennis on the Water",
>           "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>           "image": "story.url",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```

### Get details of a Story by ID

_Returns the details of a story specified by its id._

> - Require Authentication: false
> - Request
>   - Method: GET
>   - URL: /api/Stories/:storyId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "title": "Evening Tennis on the Water",
>       "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "image": "story.url",
>       "createdAt": "2021-11-19 20:39:36",
>       "Comments": [
>         {
>           "id": 1,
>           "userId": 2,
>           "storyId": 2,
>           "content": "Great story!",
>           "createdAt": "2021-11-19 20:39:36"
>         }
>       ]
>     }
>     ```
> - Error response: Couldn't find a story with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "story couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Create a story

_Creates and returns a new story._

> - Require Authentication: true
> - Request
>   - Method: POST
>   - URL: /api/stories
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "userId": 1,
>       "title": "Evening Tennis on the Water",
>       "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "image": "story.url",
>       "createdAt": "2021-11-19 20:39:36"
>     }
>     ```

> - Successful Response
>   - Status Code: 201
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "userId": 1,
>       "title": "Evening Tennis on the Water",
>       "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "image": "story.url",
>       "createdAt": "2021-11-19 20:39:36"
>     }
>     ```
> - Error Response: Body validation error
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation Error",
>       "statusCode": 400,
>       "errors": {
>         "userId": "User does not exist",
>         "title": "title must be 60 characters or less",
>         "content": "About must be 50 characters or more",
>         "image": "Url is required",
>         "created_at": "Created at must be a date"
>       }
>     }
>     ```

### Edit a story

_Updates and returns an existing story._

> - Require Authentication: true
> - Require proper authorization: story must belong to the current user
> - Request
>   - Method: PUT
>   - URL: /api/stories/:storyId
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "userId": 1,
>       "title": "Evening Tennis on the Water",
>       "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>       "image": "story.url",
>       "createdAt": "2021-11-19 20:39:36"
>     }
>     ```
>   - Successful Response
>     - Status Code: 200
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "id": 1,
>         "userId": 1,
>         "title": "Evening Tennis on the Water",
>         "content": "Rounds of tennis between a tight-nit group of people on the water facing the Brooklyn Bridge.",
>         "image": "story.url",
>         "createdAt": "2021-11-19 20:39:36"
>       }
>       ```
>   - Error Response: Body validation error
>     - Status Code: 400
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "message": "Validation Error",
>         "statusCode": 400,
>         "errors": {
>           "userId": "User does not exist",
>           "title": "title must be 60 characters or less",
>           "content": "About must be 50 characters or more",
>           "image": "Url is required",
>           "created_at": "Created at must be a date"
>         }
>       }
>       ```
>   - Error response: Couldn't find a story with the specified id
>     - Status Code: 404
>     - Headers:
>       - Content-Type: application/json
>     - Body:
>       ```json
>       {
>         "message": "story couldn't be found",
>         "statusCode": 404
>       }
>       ```

### Add a Comment to a story

_Adds a comment to an existing story_

> - Require Authentication: true
> - Require proper authorization: User must be logged in
> - Request
>   - Method: Post
>   - URL: /api/stories/:storyId/comments
>   - Body:
>     ```json
>     {
>       "content": "Great story!"
>     }
>     ```
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "id": 1,
>       "content": "Great story!"
>     }
>     ```
> - Error Response: Body validation error
>   - Status Code: 400
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Validation Error",
>       "statusCode": 400,
>       "errors": {
>         "content": "Comments must be less than 50 characters."
>       }
>     }
>     ```
> - Error response: Couldn't find a story with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "story couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Delete a Comment

_Deletes an existing comment on a story._

> - Require Authentication: true
> - Require proper authorization: Comment or story must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/stories/:storyId/comments/:commentId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a story with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "story couldn't be found",
>       "statusCode": 404
>     }
>     ```
> - Error response: Couldn't find a Comment with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Comment couldn't be found",
>       "statusCode": 404
>     }
>     ```

### Delete a Story

_Deletes an existing story._

> - Require Authentication: true
> - Require proper authorization: story must belong to the current user
> - Request
>   - Method: DELETE
>   - URL: /api/stories/:storyId
>   - Body: none
> - Successful Response
>   - Status Code: 200
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "Successfully deleted",
>       "statusCode": 200
>     }
>     ```
> - Error response: Couldn't find a story with the specified id
>   - Status Code: 404
>   - Headers:
>     - Content-Type: application/json
>   - Body:
>     ```json
>     {
>       "message": "story couldn't be found",
>       "statusCode": 404
>     }
>     ```

---


