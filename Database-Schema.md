### Table users { <br>
  > id int [pk, increment] <br>
  > firstName varchar <br>
  > lastName varchar <br>
  > email varchar <br>
  > username varchar <br>
  > password varchar <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

### Table avatars { <br>
  > id int [pk, increment] <br>
  > userId int <br>
  > name varchar <br>
  > biography text <br>
  > level int <br>
  > health int <br>
  > experience int <br>
  > coins int <br>
  > gems int <br>
  > equip_head varchar <br>
  > equip_main varchar <br>
  > equip_armor varchar <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

### Table tasks { <br>
  > id int [pk, increment] <br>
  > userId int <br>
  > task_name varchar <br>
  > type varchar <br>
  > description text <br>
  > difficulty int <br>
  > start_date date <br>
  > repeats_every int <br>
  > due_date date <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

### Table inventory { <br>
  > id int [pk, increment] <br>
  > avatarId int <br>
  > itemId int <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

### Table items { <br>
  > id int [pk, increment] <br>
  > type varchar <br>
  > name varchar <br>
  > strength int <br>
  > rarity varchar <br>
  > cost int <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

### Table rewards { <br>
  > id int [pk, increment] <br>
  > type varchar <br>
  > name varchar <br>
  > description varchar <br>
  > cost int <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

### Table images { <br>
  > id int [pk, increment] <br>
  > url varchar <br>
  > imageableId int <br>
  > imageableType varchar <br>
  > createdAt datetime <br>
  > updatedAt datetime <br>
} <br>

Ref: "users"."id" - "avatars"."userId" <br>
Ref: "users"."id" < "tasks"."userId" <br>
Ref: "users"."id" < "rewards"."id" <br>
Ref: "avatars"."id" < "inventory"."avatarId" <br>
Ref: "items"."id" < "inventory"."itemId" <br>
Ref: "images"."imageableId" - "avatars"."id" <br>
Ref: "images"."imageableId" - "items"."id" <br>