### A collection name's "notifications"

"notifications" collection จัดเก็บข้อมูลการแจ้งเตือน ของยูเซอร์

```javascript
export enum NotificationType {
    follow = 0,
    chat,
    link_request,
    loan_request,
    employee_request,
    systemMessage,
    relationship,
    claim_request,
    claim_approve,
    claim_reject,
    link_accepted,
    contact_business,
}

export interface INotiFromBusiness {
    business_name: string;
    business_id: string;
}

export interface INotiSender {
    sender_name: string;
    sender_id: string;
    sender_avatar: string;
}

export class Notification {
    sender: INotiSender;
    fromBusiness: INotiFromBusiness;
    type: NotificationType;
    message: { title: string };
    timestamp: Date;
    receivers: Array<string> | string;
    readers: Array<string>;
}
```

### Sample

```json
{
    "_id" : ObjectId("57fb44dc32a57a7fa8f4983d"),
    "sender" : {
        "sender_name" : "Admin Rfl",
        "sender_id" : ObjectId("57fdfd481407fd3dfdfd0dfd"),
        "sender_avatar" : "http://smelink.animation-genius.com:3002/uploads/images/89fdeb30-8d23-11e6-8723-3724af0e2c60.jpg"
    },
    "fromBusiness" : {
        "business_name" : "RFL",
        "business_id" : "57984c3586ac4435408c4c70"
    },
    "message" : {
        "title" : "Followed your business."
    },
    "type" : "0",
    "timestamp" : ISODate("2016-10-10T07:35:56.404Z"),
    "receivers" : [ 
        "57f897481407923dc0ba0da6"
    ]
}
```