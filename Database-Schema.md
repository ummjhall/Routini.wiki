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

Table avatars {
  id int [pk]
  ownerId int [ref: - users.id] // inline relationship (one-to-one)
  name varchar
  biography text
  race varchar
  level int
  createdAt datetime
  updatedAt datetime
}

Table stats {
  id int [pk]
  userId int [ref: - users.id] // inline relationship (one-to-one)
  userLevel int
  health int
  experience int
  coins int 
  gems int
  createdAt datetime
  updatedAt datetime
}

Table tasks {
  id int [pk]
  userId int [ref: > users.id] // inline relationship (many-to-one)
  name varchar
  description text
  difficulty int
  recurring string
  due_date int
  createdAt datetime
  updatedAt datetime
}

Table equipment {
  id int [pk]
  type varchar
  name varchar
  strength int
  class int
  rarity varchar
  equipped boolean
  createdAt datetime
  updatedAt datetime
}

Table rewards {
  id int [pk]
  type varchar
  name varchar
  createdAt datetime
  updatedAt datetime
}

Table inventory {
  id int [pk]
  userId int [ref: > users.id]
  equipmentId int [ref: > equipment.id]
  createdAt datetime
  updatedAt datetime
}

Ref: "users"."id" < "rewards"."id"