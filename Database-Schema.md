<img width="758" alt="schema" src="https://github.com/ummjhall/Routini/assets/131756569/7158e61d-356e-4b60-a2da-911a16b9a8a4">

### users {
  id int [pk, increment] <br>
  first_name varchar <br>
  last_name varchar <br>
  email varchar <br>
  username varchar <br>
  password varchar <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

### avatars {
  id int [pk, increment] <br>
  user_id int <br>
  name varchar <br>
  bio text <br>
  level int <br>
  health int <br>
  exp int <br>
  gold int <br>
  gems int <br>
  head_equip_id id <br>
  main_equip_id id <br>
  armor_equip_id id <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

### tasks {
  id int [pk, increment] <br>
  user_id int <br>
  title varchar <br>
  type varchar <br>
  description text <br>
  difficulty int <br>
  start_date date <br>
  repeats_every int <br>
  due_date date <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

### avatars_equipment {
  id int [pk, increment] <br>
  avatar_id int <br>
  equipment_id int <br>
  equipment_nickname varchar <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

### equipment {
  id int [pk, increment] <br>
  type varchar <br>
  name varchar <br>
  description varchar <br>
  cost int <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

### rewards {
  id int [pk, increment] <br>
  user_id int <br>
  type varchar <br>
  title varchar <br>
  description varchar <br>
  cost int <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

### images {
  id int [pk, increment] <br>
  url varchar <br>
  imageable_id int <br>
  imageable_type varchar <br>
  created_at datetime <br>
  updated_at datetime <br>
} <br>

Ref: "users"."id" - "avatars"."user_id" <br>
Ref: "users"."id" < "tasks"."user_id" <br>
Ref: "users"."id" < "rewards"."user_id" <br>
Ref: "avatars"."id" < "avatars_equipment"."avatar_id" <br>
Ref: "equipment"."id" < "avatars_equipment"."equipment_id" <br>
Ref: "images"."imageable_id" - "avatars"."id" <br>
Ref: "images"."imageable_id" - "equipment"."id" <br>