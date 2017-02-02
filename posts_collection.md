### A collection name's "posts".

This collection keeping a posts message of business contact. 

```javascript
export class Post {
    _id: mongodb.ObjectID;
    business_id : mongodb.ObjectID;
    sender_id : mongodb.ObjectID;
    body: string;
    title: string;
}
```

### Sample

```json
{
    "_id" : ObjectId("57f88c911407923dc0ba0da4"),
    "business_id" : ObjectId("57984c3586ac4435408c4c70"),
    "sender_id" : ObjectId("57f889661407923dc0ba0da1"),
    "body" : "Test send message to business."
}
```