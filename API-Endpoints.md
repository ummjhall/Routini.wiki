## INVENTORY
### Get all Equipment available for purchase for the Current User

#### Request
Method: GET
URL: '/equipment'
Body: none

### Successful Response
Status Code: 200
Headers: Content-Type: application/json
Body:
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

Get all of the Current User's Equipment
Require Authentication: true

Request

Method: GET
URL: '/equipment/current'
Body: none
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:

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
Buy or collect a piece of Equipment
Require Authentication: true

Request

Method: POST

URL: '/equipment/current'

Body:

{
  "equipment_id": 1
}
Successful Response

Status Code: 201

Headers:

Content-Type: application/json
Body:

{
  "id": 1,
  "type": "weapon",
  "name": "Sword of Destiny",
  "description": "The best sword ever.",
  "cost": 100,
  "created_at": "2021-11-19 20:39:36",
  "updated_at": "2021-11-19 20:39:36"
}
Rename a piece of Equipment
Require Authentication: true

Request

Method: PUT/PATCH

URL: '/equipment/<equipment_id>'

Body:

{
  "equipment_id": 12,
  "equipment_nickname": "The Throngler"
}
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:

{
  "id": 1,
  "type": "weapon",
  "name": "The Throngler",
  "description": "The best sword ever.",
  "cost": 100,
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-19 20:39:36"
}