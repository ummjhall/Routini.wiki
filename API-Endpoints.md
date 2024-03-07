## INVENTORY

### Get all Equipment available for purchase for the Current User

#### Request:
Method: GET  
URL: '/equipment'  
Body: none  

#### Successful Response:
Status Code: 200  
Body:  
{  
  &nbsp;&nbsp;"Equipment": [  
    &nbsp;&nbsp;&nbsp;&nbsp;{  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 1,  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type": "weapon",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "Sword of Destiny",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"description": "The best sword ever.",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"cost": 100,  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"created_at": "2021-11-19 20:39:36",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"updated_at": "2021-11-19 20:39:36"  
    &nbsp;&nbsp;&nbsp;&nbsp;}  
  &nbsp;&nbsp;]  
}  

### Get all of the Current User's Equipment

#### Request:
Method: GET  
URL: '/equipment/current'  
Body: none  

#### Successful Response:
Status Code: 200  
Body:  
{  
  &nbsp;&nbsp;"Equipment": [  
    &nbsp;&nbsp;&nbsp;&nbsp;{  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 1,  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"type": "weapon",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "Sword of Destiny",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"description": "The best sword ever.",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"cost": 100,  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"created_at": "2021-11-19 20:39:36",  
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"updated_at": "2021-11-19 20:39:36"  
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]  
}  

### Buy or collect a piece of Equipment

#### Request:
Method: POST  
URL: '/equipment/current'  
Body:  
{  
  &nbsp;&nbsp;"equipment_id": 1  
}  

#### Successful Response:
Status Code: 201  
Body:  
{  
  &nbsp;&nbsp;"id": 1,  
  &nbsp;&nbsp;"type": "weapon",  
  &nbsp;&nbsp;"name": "Sword of Destiny",  
  &nbsp;&nbsp;"description": "The best sword ever.",  
  &nbsp;&nbsp;"cost": 100,  
  &nbsp;&nbsp;"created_at": "2021-11-19 20:39:36",  
  &nbsp;&nbsp;"updated_at": "2021-11-19 20:39:36"  
}  

### Rename a piece of Equipment

#### Request:
Method: PUT/PATCH  
URL: '/equipment/<equipment_id>'  
Body:  
{  
  &nbsp;&nbsp;"equipment_id": 12,  
  &nbsp;&nbsp;"equipment_nickname": "The Throngler"  
}  

#### Successful Response:
Status Code: 200  
Body:  
{  
  &nbsp;&nbsp;"id": 1,  
  &nbsp;&nbsp;"type": "weapon",  
  &nbsp;&nbsp;"name": "The Throngler",  
  &nbsp;&nbsp;"description": "The best sword ever.",  
  &nbsp;&nbsp;"cost": 100,  
  &nbsp;&nbsp;"createdAt": "2021-11-19 20:39:36",  
  &nbsp;&nbsp;"updatedAt": "2021-11-19 20:39:36"  
}  