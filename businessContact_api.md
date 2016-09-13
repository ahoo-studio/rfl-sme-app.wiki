### businessContact-api

```javascript
import mongodb = require("mongodb");

export class Post {
    _id: mongodb.ObjectID;
    business_id : mongodb.ObjectID;
    sender_id : mongodb.ObjectID;
    body: string;
}
```

//@ Post message to business.

http://git.animation-genius.com:3002/api/businessContact/posts

**/api/businessContact/posts => Post** (businessId: string, senderId: string, message : string) : Post[]

**/api/businessContact/posts => GET** (businessId: string, lastMessageId : string) : Post[]