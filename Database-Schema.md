Table users { <br>
  id int [pk, increment] // auto-increment <br>
  firstName varchar <br>
  lastName varchar <br>
  email varchar <br>
  username varchar <br>
  password varchar <br>
  createdAt datetime <br>
  updatedAt datetime <br>
} <br>

Table avatars { <br>
  id int [pk] <br>
  ownerId int [ref: - users.id] // inline relationship (one-to-one) <br>
  name varchar <br>
  biography text <br>
  race varchar <br>
  level int <br>
  createdAt datetime <br>
  updatedAt datetime <br>
} <br>

Table stats { <br>
  id int [pk] <br>
  userId int [ref: - users.id] // inline relationship (one-to-one) <br>
  userLevel int <br>
  health int <br>
  experience int <br>
  coins int <br>
  gems int <br>
  createdAt datetime <br>
  updatedAt datetime <br>
}

Table tasks { <br>
  id int [pk] <br>
  userId int [ref: > users.id] // inline relationship (many-to-one) <br>
  name varchar <br>
  description text <br>
  difficulty int <br>
  recurring string <br>
  due_date int <br>
  createdAt datetime <br>
  updatedAt datetime <br>
} <br>

Table equipment { <br>
  id int [pk] <br>
  type varchar <br>
  name varchar <br>
  strength int <br>
  class int <br>
  rarity varchar <br>
  equipped boolean <br>
  createdAt datetime <br>
  updatedAt datetime <br>
} <br>

Table rewards { <br>
  id int [pk] <br>
  type varchar <br>
  name varchar <br>
  createdAt datetime <br>
  updatedAt datetime <br>
} <br>

Table inventory { <br>
  id int [pk] <br>
  userId int [ref: > users.id] <br>
  equipmentId int [ref: > equipment.id] <br>
  createdAt datetime <br>
  updatedAt datetime <br>
}

Ref: "users"."id" < "rewards"."id" <br>