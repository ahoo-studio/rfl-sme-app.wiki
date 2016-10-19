### A collection name's "links"

Links collection จัดเก็บ ข้อมูลการลิ้งค์กัน ระหว่างการ์ดของยูเซอร์

```javascript
export class LinkSchema {
    _id: mongodb.ObjectID;
    cards: Array<{ id: string, group: string }>;
    users: Array<string>;
}
```

### Sample
```json
{
    "_id" : ObjectId("57f94f0332a57a7fa8f49834"),
    "cards" : [ 
        {
            "id" : "57f8c7f31407923dc0ba0db3",
            "group" : ""
        }, 
        {
            "id" : "57f8898d1407923dc0ba0da2",
            "group" : ""
        }
    ]
}
```