### A collection name's "links"

Links collection จัดเก็บ ข้อมูลการลิ้งค์กัน ระหว่างการ์ดของยูเซอร์

```javascript
export class LinkSchema {
    _id: mongodb.ObjectID;
    cards: Array<{ id: string, group: string }>;
    users: Array<string>;
    status: string;
}

export enum LinkStatus {
    pending = 0,
    linked,
    rejected,
    trash,
    waiting_response,
    waiting_accept
}
export interface ILinkInfo {
    link: LinkSchema;
    matchCard: CardSchema;
    yourCard: CardSchema;
    matchUser: { email: string, first_name: string, last_name: string, avatar: string, online_status: boolean };
    claimInfo: ClaimResult;
}
export class ILinkGroup {
    static CUSTOMER = "CUSTOMER";
    static SUPPLIER = "SUPPLIER";
    static PARTNER = "PARTNER";
    static FRIEND = "FRIEND";
    static OTHER = "OTHER";
    static SUBCLAIMER = "SUB CLAIMER";
    static EMPLOYEE = "EMPLOYEE";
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