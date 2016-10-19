### A collection name's "privacySettings"

privacySettings จัดเก็บข้อมูล settings ของยูเซอร์

```javascript
export class IPrivacySettings {
    user_id: string;
    Links: true;
    Chat: true;
    Contact: true;
}
```

### Sample

```json
{
    "_id" : ObjectId("5800cbc5576ee35fdfe3fcf0"),
    "user_id" : "57fb69740d75df4e9e0cd077",
    "Links" : true,
    "Chat" : true,
    "Contact" : true
}
```