### A business card can link between user to user...

http://git.animation-genius.com:3002/api/link

- User can links each other by card to card.
- User can't links to self card.

```javascript
export class LinkSchema {
    _id: mongodb.ObjectID;
    cards: Array<mongodb.ObjectID>;
}

interface ILinkInfo {
    link: LinkSchema;
    matchCard: CardSchema;
    yourCard: CardSchema;
    matchUser: any;
}

class ILinkGroup {
    Customer = "Customer";
    Supplier = "Supplier";
    Partner = "Partner";
    Friend = "Friend";
    Other = "Other";
    SubClaimer = "Sub Claimer";
    Employee = "Employee";
}
```

- For **cardSchema** plese review at https://github.com/mzget/rfl-sme-app/wiki/Cards


**Get link infomation**
**/api/link/linkInfo : GET =>** (linkId: string, token: string) : **ILinkInfo**

http://git.animation-genius.com:3002/api/link/linkInfo


**- Accept link request**

router.post(/accept_link_request): 

- remove linker from link_request_list.
- add each other to linked_list.
- response success to client.
- client tell rtc-server what happen about linker.
- rtc-server push new data to linker.

**'/qrcode'** GET => (qrcode: string) : Card[]

http://git.animation-genius.com:3002/api/link/qrcode

**'/requestLink'** POST => (target_user_id: string, user_id: string) : UpdateWriteOps

http://git.animation-genius.com:3002/api/link/requestLink
