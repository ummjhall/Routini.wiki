## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: Endpoints that require authentication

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

* Request: Endpoints that require proper authorization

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
  * Method: GET
  * URL: '/session'
  * Body: none

* Successful Response when there is a logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Successful Response when there is no logged-in user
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
  * Method: POST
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
        "first_name": "John",
        "last_name": "Smith",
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
  * Method: POST
  * URL: '/users'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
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
        "first_name": "John",
        "last_name": "Smith",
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
        "first_name": "First Name is required",
        "last_name": "Last Name is required"
      }
    }
    ```

## AVATARS

### Get user's Avatar

Returns the current user's avatar.

* Require Authentication: true

* Request
  * Method: GET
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
      "user_id": 1,
      "name": "Nmilin",
      "bio": "About Me",
      "level": 7,
      "health": 46,
      "exp": 654,
      "gold": 46,
      "gems": 222,
      "equip_head_id": 3,
      "equip_main_id": 2,
      "equip_armor_id": 1,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36",
      "avatar_image": "image url"
    }
    ```

### Create user's Avatar

Creates the current user's avatar.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/avatars'
  * Body:

    ```json
    {
      "name": "Nmilin",
      "bio": "About Me"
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
          "bio": "About Me",
          "level": 0,
          "health": 50,
          "exp": 0,
          "gold": 0,
          "gems": 0,
          "equip_head_id": null,
          "equip_main_id": null,
          "equip_armor_id": null,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

## TASKS

### Get all Tasks of the Current User

Returns all the tasks written by the current user.

* Require Authentication: true

* Request
  * Method: GET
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
          "user_id": 1,
          "title": "Name",
          "type": "habits",
          "description": "wash the dishes",
          "difficulty": 4,
          "start_date": "2021-11-19 20:39:36",
          "repeats_every": 7,
          "due_date": "2021-11-20 20:39:36",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get Task by id

Returns details of a Task.

* Require Authentication: false

* Request
  * Method: GET
  * URL: '/tasks/<task_id>'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "title": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7,
      "due_date": "2021-11-20 20:39:36",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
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

### Create a Task for a user based on the user's id

Creates and returns a new task for a user specified by id.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/tasks'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7,
      "due_date": "2021-11-20 20:39:36"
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
      "user_id": 1,
      "title": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7,
      "due_date": "2021-11-20 20:39:36",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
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
        "title": "Task name is required",
        "type": "Task type is required",
        "description": "Task description is required",
        "difficulty": "Difficulty is required",
        "start_date": "Task start date is required"
      }
    }
    ```

### Edit a Task

Updates and returns an existing Task.

* Require Authentication: true
* Require proper authorization: Task must belong to the current user

* Request
  * Method: PUT
  * URL: '/tasks/<task_id>'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7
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
      "user_id": 1,
      "title": "Name",
      "type": "habits",
      "description": "wash the dishes",
      "difficulty": 4,
      "start_date": "2021-11-19 20:39:36",
      "repeats_every": 7,
      "due_date": "2021-11-20 20:39:36",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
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
        "title": "Task name is required",
        "type": "Task type is required",
        "description": "Task description is required",
        "difficulty": "Difficulty is required",
        "start_date": "Task start date is required"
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

Deletes an existing task.

* Require Authentication: true
* Require proper authorization: Task must belong to the current user

* Request
  * Method: DELETE
  * URL: '/tasks/<task_id>'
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

## REWARDS

### Get all of the Current User's Rewards

Returns all Rewards that the current user has made.

* Require Authentication: true

* Request
  * Method: GET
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
          "user_id": 1,
          "type": "custom",
          "title": "Eat ice cream",
          "description": "Enjoy 4oz of your favorite ice cream.",
          "cost": 20,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Create a Reward

Creates and returns a new Reward.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/rewards'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "custom",
      "title": "Eat Pizza",
      "description": "My description",
      "cost": 20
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
      "user_id": 1,
      "type": "custom",
      "title": "Eat Pizza",
      "description": "My description",
      "cost": 20,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-22 20:39:36"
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
        "type": "Type is required",
        "title": "Title is required",
        "description": "Description is required",
        "cost": "Cost is required"
      }
    }
    ```

### Edit a Reward

Updates and returns an existing Reward.

* Require Authentication: true
* Require proper authorization: Reward must belong to the current user

* Request
  * Method: PUT
  * URL: 'rewards/<reward_id>'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "custom",
      "title": "Eat pizza",
      "description": "My new description",
      "cost": 22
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
      "user_id": 1,
      "type": "custom",
      "title": "Eat pizza",
      "description": "My new description",
      "cost": 20,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-22 20:39:36"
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
        "type": "Type is required",
        "title": "Title is required",
        "description": "Description is required",
        "cost": "Cost is required"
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

Deletes an existing reward.

* Require Authentication: true
* Require proper authorization: Reward must belong to the current user

* Request
  * Method: DELETE
  * URL: '/rewards/<reward_id>'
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

Returns all Equipment that a user can buy from the shop.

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

Returns all of the user's owned equipment.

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

Adds a piece of Equipment to the user's inventory and returns it.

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

Renames a piece of Equipment specified by id and returns it.

* Require Authentication: true

* Request
  * Method: PATCH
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
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }