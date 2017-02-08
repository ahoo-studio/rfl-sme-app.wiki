**A business card can link between users by link their cards.**
 
http://git.animation-genius.com:3002/api/link

```javascript
export class LinkSchema {
    _id: mongodb.ObjectID;
    cards: Array<{ id: string, group: string }>;
    users: Array<string>;
}
enum LinkStatus {
    pending = 0, linked, rejected, trash
}

interface ILinkInfo {
    link: LinkSchema;
    matchCard: CardSchema;
    yourCard: CardSchema;
    matchUser: { email: string, first_name: string, last_name: string, avatar: string, online_status: boolean };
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

- For **cardSchema** plese review at https://github.com/mzget/rfl-sme-app/wiki/Cards

**Case :**
- User can links each other by card to card. **CLOSE**
- User can accept or reject a link_request. **CLOSE**
- User can unlink a link and it will be live in trash_link. **CLOSE**
- User can unTrash a link from trashList to link_request_list. **Close**
- User can't links to self card. **CLOSE**
- User can group their link by choose a system defined group type. **CLOSE**`

**Special Case :**
- Claimer or Sub-claimer can set group to their team link as "Employee" or "Sub-Claimer".
**Please review at** 

###Get full link information

**/api/link/linkInfo : GET =>** (linkId: string, token: string) : **ILinkInfo**

http://git.animation-genius.com:3002/api/link/linkInfo

###check Link Status

**/api/link/checkLinkStatus: GET =>** (card1: string, card2: string, target_user_id: string) : **LinkStatus**

http://git.animation-genius.com:3002/api/link/checkLinkStatus

### Accept link request

**/api/link/accept_link_request: POST=>** (linkId: string, accepter: string) : **UpdateOps**

http://git.animation-genius.com:3002/api/link/accept_link_request

- remove linker from link_request_list.
- add each other to linked_list.
- response success to client.
- client tell rtc-server what happen about linker.
- rtc-server push new data to linker.

### Reject link_request

**/api/link/reject_link_request: POST=>** (token: string, linkId: string) : **UpdateOps**

http://git.animation-genius.com:3002/api/link/reject_link_request

### Unlink a link.

**/api/link/unlink: POST=>** (token: string, linkId: string) : **UpdateOps**

http://git.animation-genius.com:3002/api/link/unlink

### UnTrash a link.

**/api/link/unTrash: POST=>** (token: string, linkId: string) : **UpdateOps**

http://git.animation-genius.com:3002/api/link/unTrash

### GET qrcode

**'/api/link/qrcode' GET =>**  (qrcode: string) : Card[]

http://git.animation-genius.com:3002/api/link/qrcode

### Request for link card

**'/api/link/requestLink' POST =>**  (targetCardId: string, myCardId: string, requester: string) => LinkSchema

http://git.animation-genius.com:3002/api/link/requestLink

### Request for link many cards.

**'/api/link/requestsLinks' POST =>**  (target_cards_ids: string[], myCardId: string, requester: string) => { Success }

http://git.animation-genius.com:3002/api/link/requestsLinks

### Set group to link card.

**'/api/link/group' POST =>**  (linkId: string, matchCardId: string, group: string) : UpdateWriteOps

http://git.animation-genius.com:3002/api/link/group