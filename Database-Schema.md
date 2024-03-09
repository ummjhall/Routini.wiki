<img width="758" alt="schema" src="https://github.com/ummjhall/Routini/assets/131756569/deeac79a-9a80-4d87-978f-66ae709a0ed9">

### Table users {  
  id int [pk, increment]  
  first_name varchar  
  last_name varchar  
  email varchar  
  username varchar  
  password varchar  
  created_at datetime  
  updated_at datetime  
}  

### Table avatars {  
  id int [pk, increment]  
  user_id int  
  name varchar  
  bio text  
  level int  
  health int  
  exp int  
  gold int  
  gems int  
  equip_head_id id  
  equip_main_id id  
  equip_armor_id id  
  created_at datetime  
  updated_at datetime  
}  

### Table tasks {  
  id int [pk, increment]  
  user_id int  
  title varchar  
  type varchar  
  description text  
  difficulty int  
  start_date date  
  repeats_every int  
  due_date date  
  created_at datetime  
  updated_at datetime  
}  

### Table avatars_equipment {  
  id int [pk, increment]  
  avatar_id int  
  equipment_id int  
  equipment_nickname varchar  
  created_at datetime  
  updated_at datetime  
}  

### Table equipment {  
  id int [pk, increment]  
  type varchar  
  name varchar  
  description varchar  
  cost int  
  created_at datetime  
  updated_at datetime  
}  

### Table rewards {  
  id int [pk, increment]  
  user_id int  
  type varchar  
  title varchar  
  description varchar  
  cost int  
  created_at datetime  
  updated_at datetime  
}  

### Table images {  
  id int [pk, increment]  
  url varchar  
  imageable_id int  
  imageable_type varchar  
  created_at datetime  
  updated_at datetime  
}  

Ref: "users"."id" - "avatars"."user_id"  
Ref: "users"."id" < "tasks"."user_id"  
Ref: "users"."id" < "rewards"."user_id"  
Ref: "avatars"."id" < "avatars_equipment"."avatar_id"  
Ref: "equipment"."id" < "avatars_equipment"."equipment_id"  
Ref: "images"."imageable_id" - "avatars"."id"  
Ref: "images"."imageable_id" - "equipment"."id"  