## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a user to be logged in.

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

All endpoints that require authentication and the user does not have the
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

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the user's information.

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
        "first_name": "First name is required",
        "last_name": "Last name is required"
      }
    }
    ```

### Log In a User

Logs in a user with valid credentials and returns the user's information.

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

### Log Out the Current User

Logs out the user.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/session'
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Success"
    }
    ```

### Get the Current User

Returns the information about the user that is logged in.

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

## AVATARS

### Get the Current User's Avatar

Returns the user's Avatar.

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
      "image_url": "image url",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

* Error response: User does not currently have an Avatar
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Avatar couldn't be found"
    }
    ```

### Create Avatar for the Current User

Creates and returns the user's Avatar.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/avatars/current'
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
          "id": 1,
          "user_id": 1,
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
          "image_url": "image url",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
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
        "name": "Name is required"
      }
    }
    ```

### Edit the Current User's Avatar

Edits the Avatar's name/bio;  
Updates level, health, exp, gold, and gems;  
Equips or unequips a piece of Equipment

* Require Authentication: true

* Request
  * Method: PATCH
  * URL: '/avatars/current'
  * Body:

    ```json
    {
      "name": "Updated Name",
      "bio": "Updated bio",
      "level": 1,
      "health": 50,
      "exp": 100,
      "gold": 100,
      "gems": 0,
      "equip_head_id": 7,
      "equip_main_id": 23,
      "equip_head_id": null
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
      "name": "Updated Name",
      "bio": "Updated bio",
      "level": 1,
      "health": 50,
      "exp": 100,
      "gold": 100,
      "gems": 0,
      "equip_head_id": 7,
      "equip_main_id": 23,
      "equip_armor_id": null,
      "image_url": "image url",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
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
        "name": "Name is required",
        "level": "Level is required",
        "health": "Health is required",
        "exp": "Exp is required",
        "gold": "Gold is required",
        "gems": "Gems is required"
      }
    }
    ```

* Error response: User does not currently have an Avatar
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Avatar couldn't be found"
    }
    ```

### Delete the Current User's Avatar

Deletes the user's Avatar.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/avatars/current'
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

* Error response: User does not currently have an Avatar
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Avatar couldn't be found"
    }
    ```

## TASKS

### Get all Tasks of the Current User

Returns all Tasks created by the user.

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
          "type": "habits",
          "title": "Name",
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

### Create a Task for the Current User

Creates and returns a new Task for the user.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/tasks/current'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "type": "habits",
      "title": "Name",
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
      "type": "habits",
      "title": "Name",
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
        "type": "Task type is required",
        "title": "Task name is required",
        "difficulty": "Difficulty is required",
        "start_date": "Task start date is required"
      }
    }
    ```

### Edit a Task belonging to the Current User

Updates and returns a user's existing Task.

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
      "type": "habits",
      "title": "Name",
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
      "type": "habits",
      "title": "Name",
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
        "type": "Task type is required",
        "title": "Task name is required",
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

### Delete a Task belonging to the Current User

Deletes a user's existing Task.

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

Returns all Rewards created by the user.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/rewards/current'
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

### Create a Reward for the Current User

Creates and returns a new Reward for the user.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/rewards/current'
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
        "cost": "Cost is required"
      }
    }
    ```

### Edit a Reward belonging to the Current User

Updates and returns a user's existing Reward.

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

### Delete a Reward belonging to the Current User

Deletes a user's existing Reward.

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

Returns all Equipment the user can buy from the shop.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/equipment/current/shop'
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
          "image_url": "image url",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get all of the Current User's Equipment

Returns all of the user's owned Equipment.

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
          "user_id": 1,
          "type": "weapon",
          "name": "Sword of Destiny",
          "nickname": "Slicer",
          "description": "The best sword ever.",
          "cost": 100,
          "image_url": "image url",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Buy or collect a piece of Equipment for the Current User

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
      "user_id": 1,
      "type": "weapon",
      "name": "Sword of Destiny",
      "nickname": null,
      "description": "The best sword ever.",
      "cost": 100,
      "image_url": "image url",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "equipment_id": "Equipment id is required"
    }
    ```

* Error response: User already owns specified Equipment
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Equipment already owned"
    }
    ```

* Error response: Couldn't find Equipment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Equipment couldn't be found"
    }
    ```

### Rename a piece of Equipment belonging to the Current User

Renames the user's piece of Equipment specified by id and returns it.

* Require Authentication: true

* Request
  * Method: PUT
  * URL: '/equipment/<equipment_id>'
  * Body:

    ```json
    {
      "equipment_id": 1,
      "nickname": "The Throngler"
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
      "type": "weapon",
      "name": "Sword of Destiny",
      "nickname": "The Throngler",
      "description": "The best sword ever.",
      "cost": 100,
      "image_url": "image url",
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "equipment_id": "Equipment id is required",
      "nickname": "Nickname is required"
    }
    ```

* Error response: User doesn't own specified Equipment
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Equipment unowned"
    }
    ```

* Error response: Couldn't find Equipment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Equipment couldn't be found"
    }
    ```

### Remove a piece of Equipment from the Current User's inventory

Deletes a piece of owned Equipment from the user's inventory.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/equipment/<equipment_id>'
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

* Error response: User doesn't own specified Equipment
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Equipment unowned"
    }
    ```

* Error response: Couldn't find Equipment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Equipment couldn't be found"
    }
    ```