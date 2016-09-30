### A business card can link between user to user...

http://git.animation-genius.com:3002/api/link

- User can links each other used card to card.
- User can't links to self card.

```javascript
export class LinkSchema {
    _id: mongodb.ObjectID;
    cards: Array<mongodb.ObjectID>;
}

export class CardSchema {
    _id: mongodb.ObjectID;
    _user_id: mongodb.ObjectID;
    _business_id: mongodb.ObjectID;
    addresses: Address;
    logo: string;
    title: string;
    viewed: number;
    links: number;
    verified: boolean;
    officialContact: OfficialContactForm;
    officialBusiness: OfficialBusiness;
    customize: CustomizeCard;
}

interface ILinkInfo {
    link: LinkSchema;
    matchCard: CardSchema;
    yourCard: CardSchema;
    matchUser: any;
}
```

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
