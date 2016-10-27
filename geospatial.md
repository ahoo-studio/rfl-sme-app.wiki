### Geospatial api handler all about location base link nearby card feature.

### Update user location
**/api/location/ : POST =>** (lat: number, lng: number, token) => { Success, UpdateOps }

### Request nearby card
**/api/location/nearby : GET =>** (lat: number, lng: number, card_id: string, token) => { Success, User }
