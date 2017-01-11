```javascript
export interface Log {
    geoIp: string;
    platform: string;
    os: string;
    version: string;
    device_info: string;
    browser: string;
    action: string;
    user_id: string;
    useragent: string;
}

export class RecentSearch implements Log {
    geoIp: string;
    platform: string;
    os: string;
    version: string;
    device_info: string;
    browser: string;
    action: string;
    datetime: Date;
    useragent: string;
    user_id: string;
    business_id: string;
    keyword: string;
}

export enum LogActions {
    RECENT_SEARCH = 0
}
```
### log session when.
- authen success...
- when user offline or logout.

### POST Log recent_search
**/api/log/recentSearch => POST** (business_id: string, keyword : string, token?: string) : Log[];

http://smelink.animation-genius.com:3002/api/log/recentSearch

### GET Log recent_search

**/api/log/recentSearch => GET** (token: string) : Log[];

http://smelink.animation-genius.com:3002/api/log/recentSearch