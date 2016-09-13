### businessContact-api

```javascript
import mongodb = require("mongodb");

export class Post {
    _id: mongodb.ObjectID;
    business_id : mongodb.ObjectID;
    body: string;
}
```

//Post message to business.

**/api/businessContact/posts => Post** (businessId: string, message : string) : Post[]

http://git.animation-genius.com:3002/api/businessContact/posts