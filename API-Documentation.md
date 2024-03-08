## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: get
  * URL: '/session'
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: post
  * URL: '/session'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: post
  * URL: '/users'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## AVATARS

### Get users Avatar

Returns the current users avatar.

* Require Authentication: true
* Request
  * Method: get
  * URL: '/avatars/current'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "name": "Nmilin",
      "biography": "About Me",
      "level": 7,
      "health": 46,
      "experience": 654,
      "coins": 46,
      "gems": 222,
      "equip_head_id": 3,
      "equip_main_id": 2,
      "equip_armor_id": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "avatarImage": "image url"
    }
    ```

### Create users Avatar

Returns the current users avatar.

* Require Authentication: true
* Request
  * Method: get
  * URL: '/avatars'
  * Body:
      ```json
      {
        "name": "Nmilin",
        "biography": "About Me",
      }
      ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Avatar": [
        {
          "name": "Nmilin",
          "biography": "About Me",
          "level": 0,
          "health": 46,
          "experience": 0,
          "coins": 0,
          "gems": 0,
          "equip_head": null,
          "equip_main": null,
          "equip_armor": null,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
## TASKS

### Get all Tasks of the Current User

Returns all the tasks written by the current user.

* Require Authentication: true
* Request
  * Method: get
  * URL: '/tasks/current'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Tasks": [
        {
          "id": 1,
          "userId": 1,
          "task_name": "Name",
          "type": "habits",
          "description": "wash the dishes",
          "difficulty": 4,
          "start_date": "2021-11-19 20:39:36",
          "repeats_every": 7,
          "due_date": "2021-11-20 20:39:36",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

<!-- ### Get task by id

Returns all the reviews that belong to a spot specified by id.

* Require Authentication: false
* Request
  * Method: get
  * URL: '/tasks/:taskId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "id": 1,
          "userId": 1,
          "task_name": "Name",
          "type": "habits",
          "description": "wash the dishes",
          "difficulty": 4,
          "start_date": "2021-11-19 20:39:36",
          "repeats_every": 7,
          "due_date": "2021-11-20 20:39:36",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
    ```

* Error response: Couldn't find a task with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Task couldn't be found"
    }
    ``` -->

### Create a task for a user based on the user's id

Create and return a new task for a user specified by id.

* Require Authentication: true
* Request
  * Method: post
  * URL: '/tasks'
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
        {
          "task_name": "Name",
          "type": "habits",
          "description": "wash the dishes",
          "difficulty": 4,
          "start_date": "2021-11-19 20:39:36",
          "repeats_every": 7,
          "due_date": "2021-11-20 20:39:36",
        }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "id": 1,
          "userId": 1,
          "task_name": "Name",
          "type": "habits",
          "description": "wash the dishes",
          "difficulty": 4,
          "start_date": "2021-11-19 20:39:36",
          "repeats_every": 7,
          "due_date": "2021-11-20 20:39:36",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
          "task_name": "Task name is required",
          "type": "Task type is required",
          "description": "Task description is required",
          "difficulty": "Difficulty is required",
          "start_date": "Task start date is required",
      }
    }
    ```
### Edit a Task

Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: put
  * URL: '/tasks/:taskId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "task_name": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "task_name": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7,
      "due_date": "2021-11-20 20:39:36",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "task_name": "Task name is required",
        "type": "Task type is required",
        "description": "Task description is required",
        "difficulty": "Difficulty is required",
        "start_date": "Task start date is required",
      }
    }
    ```

* Error response: Couldn't find a Task with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Task couldn't be found"
    }
    ```

### Delete a Task

Delete an existing task.

* Require Authentication: true
* Require proper authorization: Task must belong to the current user
* Request
  * Method: delete
  * URL: '/tasks/:taskId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Task couldn't be found"
    }
    ```

## Rewards

### Get all of the Current User's Rewards

Return all the bookings that the current user has made.

* Require Authentication: true
* Request
  * Method: get
  * URL: '/rewards'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Rewards": [
        {
          "id": 1,
          "userId": 1,
          "type": "custom",
          "name": "Eat Icecream",
          "description": "Enjoy 4oz of your favorite icecream.",
          "cost": 20,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
      ]
    }
    ```
### Create a Reward

Create a new reward.

* Require Authentication: true
* Request
  * Method: post
  * URL: '/rewards'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "custom",
      "name": "Eat Pizza",
      "description": "My description",
      "cost": 20,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "type": "custom",
      "name": "Eat Pizza",
      "description": "My description",
      "cost": 20,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-22 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "endDate": "endDate cannot come before startDate"
      }
    }
    ```

### Edit a Reward

Update and return an existing reward.

* Require Authentication: true
* Require proper authorization: Reward must belong to the current user
* Request
  * Method: put
  * URL: 'rewards/:rewardId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "custom",
      "name": "Eat Pizza",
      "description": "My new description",
      "cost": 22,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "type": "custom",
      "name": "Eat Pizza",
      "description": "My new description",
      "cost": 20,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-22 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "endDate": "endDate cannot come before startDate"
      }
    }
    ```

* Error response: Couldn't find a Reward with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Reward couldn't be found"
    }
    ```

### Delete a Reward

Delete an existing reward.

* Require Authentication: true
* Require proper authorization: Reward must belong to the current user
* Request
  * Method: delete
  * URL: '/rewards/:rewardId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Reward with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Reward couldn't be found"
    }
    ```

## INVENTORY

### Get all Equipment available for purchase for the Current User

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/equipment'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Equipment": [
        {
          "id": 1,
          "type": "weapon",
          "name": "Sword of Destiny",
          "description": "The best sword ever.",
          "cost": 100,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get all of the Current User's Equipment

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/equipment/current'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Equipment": [
        {
          "id": 1,
          "type": "weapon",
          "name": "Sword of Destiny",
          "description": "The best sword ever.",
          "cost": 100,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Buy or collect a piece of Equipment

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/equipment/current'
  * Body:

    ```json
    {
      "equipment_id": 1
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "type": "weapon",
      "name": "Sword of Destiny",
      "description": "The best sword ever.",
      "cost": 100,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

### Rename a piece of Equipment

* Require Authentication: true
* Request
  * Method: PUT/PATCH
  * URL: '/equipment/<equipment_id>'
  * Body:

    ```json
    {
      "equipment_id": 12,
      "equipment_nickname": "The Throngler"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "type": "weapon",
      "name": "The Throngler",
      "description": "The best sword ever.",
      "cost": 100,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }