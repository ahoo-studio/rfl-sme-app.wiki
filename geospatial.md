### Geospatial api handler all about location base like nearby card feature.

###_**Update user location**_

**/api/location/ : POST =>** (lat: number, lng: number, token) => { Success, UpdateOps }

### _**Request nearby card**_
**/api/location/nearby : GET =>** (lat: number, lng: number, card_id: string, token) => { Success, [{user, card}] }
