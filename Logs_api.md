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
    datetime: Date;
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
    RECENT_SEARCH = 0,
    SESSION_LOG = 1,
    LOGIN_LOG,
    LOGOUT_LOG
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