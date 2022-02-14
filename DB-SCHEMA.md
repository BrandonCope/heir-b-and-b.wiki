// Heir B&B Schema

Table users {
  id int [pk, increment]
  username varchar unique
  email varchar unique
  hashedPassword varchar
  createdAt timestamp
  updatedAt timestamp
}

Table spots {
  id int [pk, increment]
  userId int
  address varchar 
  city varchar
  state varchar
  country varchar
  lat decimal
  lng decimal
  name varchar
  price decimal
  createdAt timestamp
  updatedAt timestamp
}

Table bookings {
  id int [pk, increment]
  spotId int
  userId int
  startDate datetime
  endDate datetime
  createdAt timestamp
  updatedAt timestamp
}

Table reviews {
  id int [pk, increment]
  userId int
  spotId int
  unsername varchar
  review text
  createdAt timestamp
  updatedAt timestamp
}

Table images {
  id int
  spotId int
  url varchar
  createdAt timestamp
}

Ref: "users"."id" < "bookings"."userId"

Ref: "users"."id" < "reviews"."userId"

Ref: "reviews"."spotId" < "spots"."id"

Ref: "spots"."userId" < "users"."id"

Ref: "images"."spotId" < "spots"."id"