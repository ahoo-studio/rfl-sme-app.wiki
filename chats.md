### Chats
///@ Specs.
- backoffice can chats with app user.
    - [ ] Mkt_topic : all_agent <--> user
    - [ ] CS_topic : all_agent <--> user
    - [ ] CS_chat : CS_agent <--> user

- App user can chats with user.
    - [x] user <--> user

### Backend-contact.
- ***username.
- _id.
- email.
- avatar.

```javascript
export class Room {
    _id: any;
    name: string;
    type: RoomType;
    members: Member[];
    status: RoomStatus;
    createTime: Date;
}

export class Agent {
    _id: any;
    username: string;
    email: string;
}
```

### fetchChatRoom
http://smelink.animation-genius.com:9000/api/chatroom/?room_id=9b8c419ca4c31d : GET();
### createPrivateGroup
http://smelink.animation-genius.com:9000/api/group/private_group/create : POST({room : ROOM});

### Chatsroom features.
- Mobile App
  - [x] text 
  - [ ] encrypted text
  - [x] image 
  - [ ] video
  - [ ] file
  - [x] location
- Web App
  - [x] text 
  - [x] encrypted text
  - [x] image 
  - [x] video
  - [ ] file
  - [ ] location

### ChatsLog features.
- [x] Lastest message + time.
- [x] Unread message count.
- [x] Chatroom name + avatar.
- [x] Remove chat-log ได้