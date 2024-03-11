<img width="600" alt="schema" src="https://github.com/ummjhall/Routini/assets/131756569/126090b3-d803-470c-a742-6910eeab769c">

### users
  id int [pk, increment]  
  first_name varchar  
  last_name varchar  
  email varchar [not null, unique]  
  username varchar [not null, unique]  
  password varchar [not null]  
  created_at date  
  updated_at date  

### avatars
  id int [pk, increment]  
  user_id int [not null, unique]  
  name varchar [not null]  
  bio text  
  level int [not null]  
  health int [not null]  
  exp int [not null]  
  gold int [not null]  
  gems int [not null]  
  equip_head_id id  
  equip_main_id id  
  equip_armor_id id  
  created_at date  
  updated_at date  

### tasks
  id int [pk, increment]  
  user_id int [not null]  
  type varchar [not null]  
  title varchar [not null]  
  description text  
  difficulty int [not null]  
  start_date date  
  repeats_every int  
  due_date date  
  created_at date  
  updated_at date  

### avatars_equipment
  id int [pk, increment]  
  avatar_id int [not null]  
  equipment_id int [not null]  
  equipment_nickname varchar  
  created_at date  
  updated_at date  

### equipment
  id int [pk, increment]  
  type varchar [not null]  
  name varchar [not null]  
  description varchar [not null]  
  cost int [not null]  
  created_at date  
  updated_at date  

### rewards
  id int [pk, increment]  
  user_id int [not null]  
  type varchar [not null]  
  title varchar [not null]  
  description varchar  
  cost int [not null]  
  created_at date  
  updated_at date  

### images
  id int [pk, increment]  
  url varchar [not null]  
  imageable_id int [not null]  
  imageable_type varchar [not null]  
  created_at date  
  updated_at date  

Ref: "users"."id" - "avatars"."user_id"  
Ref: "users"."id" < "tasks"."user_id"  
Ref: "users"."id" < "rewards"."user_id"  
Ref: "avatars"."id" < "avatars_equipment"."avatar_id"  
Ref: "equipment"."id" < "avatars_equipment"."equipment_id"  
Ref: "images"."imageable_id" - "avatars"."id"  
Ref: "images"."imageable_id" - "equipment"."id"  