### A collection name's "notificationSettings"

"notificationSettings" collection จัดเก็บข้อมูล settings ของยูเซอร์

```javascript
export class INotificationSettings {
    user_id: string;
    Links: true;
    Follow: true;
    Like: true;
    Share: true;
    Chat: true;
    LoanRequest: true;
}
```

### Sample
```json
{
    "_id" : ObjectId("5805b317fdff99909af5164c"),
    "user_id" : "57fb5a7ee53bda3525a55f27",
    "Links" : false,
    "Follow" : true,
    "Like" : false,
    "Share" : false,
    "Chat" : false,
    "LoanRequest" : false
}
```