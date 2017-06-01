### Card_api the handler of businessCard.

* /api/card/
* /api/card/utils

**/api/card => GET** (id : string) : Card[]

http://git.animation-genius.com:3002/api/card/?id=57a187bdbe03185a0625d4d1


**'/api/card/utils/getCardForUserByBusinessId' => GET** (businessId: string, userId: string) : Card[]

http://git.animation-genius.com:3002/api/card/utils/getCardForUserByBusinessId?businessId=57979e966362fe864d2c8489&userId=57a187bdbe03185a0625d4d1

### update viewed card number.

**'/api/card/utils/viewedCounter' => POST** (cardId: string) : Card[]

http://git.animation-genius.com:3002/api/card/utils/viewedCounter

### Share card log.

**'/api/card/utils/shared' => POST** : {success : bool}
``` javascript
{
    body : {card_id: string, user_id: string}
    headers : {"x-geoip": "", "x-device-info": ""}
}
```

### Remove business card.
**'/api/card/:id' => DELETE** : (id: string) 
``` javascript
{
    headers : {"x-geoip": "", "x-device-info": "", "x-access-token" : ""}
}
```
- a relations of card_id
   - [x] Employee -> ลบ employee
   - [x] Claim -> ลบ claim
   - *Link -> ไม่ลบ link
- [x] User ต้องไม่ลบ default card.
- [x] Claimer ต้องไม่ลบการ์ด ที่เป็น climer card.

### Shorten card url.
**'/api/card/utils/shortenUrl' => POST** : { result: {kind, id, longUrl}}
``` javascript
{
    headers : {"x-api-key": ""},
    body : { "longUrl": "" }
}
```

### Expand card url.
**'/api/card/utils/expandUrl?shortUrl=${xxxxxx}' => GET** : { result: {kind, id, longUrl, status}}
``` javascript
{
    headers : {"x-api-key": ""}
}
```