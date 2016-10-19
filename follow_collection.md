### A collection name's "businessFollow"

A collection keep relation between user that follow business.

```javascript
export class BusinessFollow implements INotiable {
    _id: string;
    userId: string;
    businessId: string;
}
```

### Sample
```json
{
    "_id" : ObjectId("57fc65cb32a57a7fa8f49847"),
    "userId" : "57fc5f2832a57a7fa8f49845",
    "businessId" : "57626b4260a7d2b32648cc38"
}
```