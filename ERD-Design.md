# `ERD 설계`

> https://dbdiagram.io/

<img width="1437" alt="image" src="https://github.com/programmers-kdt-full-stack-3rd/live-chat/assets/76763854/1478130a-5aa3-4049-994f-b4ab06cb8bd3">

```plaintext
Table Users {
    id integer [primary key, increment]
    email varchar(255) [unique, not null]
    name varchar(255) [unique, not null]
    password_hash varchar(255) [not null]
    created_at timestamp [default: `CURRENT_TIMESTAMP`]
    updated_at timestamp [default: `CURRENT_TIMESTAMP`]
}

Table Sessions {
    id integer [primary key]
    user_id integer [not null]
    refresh_token varchar(255) [unique, not null]
    expired_at timestamp [not null]
    created_at timestamp [default: `CURRENT_TIMESTAMP`]
    updated_at timestamp [default: `CURRENT_TIMESTAMP`]
}

Table ChatRooms {
  id integer [primary key]
  title varchar(255) [not null]
  content text
  upadated_at timestamp [default: `CURRENT_TIMESTAMP`]
}

Table Messages {
  id integer [primary key]
  user_id integer
  chat_room_id integer
  content text
  sent_at timestamp [default: `CURRENT_TIMESTAMP`]
}

Table User_ChatRoom {
  user_id integer [primary key]
  chat_room_id integer [primary key]
}

Ref: Sessions.user_id > Users.id [delete: cascade]

Ref: User_ChatRoom.user_id > Users.id
Ref: User_ChatRoom.chat_room_id > ChatRooms.id

Ref: Messages.user_id > Users.id
Ref: Messages.chat_room_id > ChatRooms.id
```