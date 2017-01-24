```javascript
export interface ILog {
    geoIp: string;
    platform: string;
    os: string;
    version: string;
    browser: string;
    action: string;
    datetime: Date;
    user_id: string;
    useragent: string;
    language: string;
}

export class RecentSearch implements ILog {
    geoIp: string;
    platform: string;
    os: string;
    version: string;
    browser: string;
    action: string;
    datetime: Date;
    useragent: string;
    user_id: string;
    business_id: string;
    language: string;
    search_keyword: string;
    search_type: SearchType;
}

export class SessionLog implements ILog {
    user_id: string;
    geoIp: string;
    platform: string;
    os: string;
    version: string;
    browser: string;
    action: string;
    useragent: string;
    language: string;
    datetime: Date;
}

export enum LogActions {
    RECENT_SEARCH = 0,
    SESSION_LOG = 1,
    LOGIN_LOG,
    LOGOUT_LOG
}

export enum SearchType {
    Business = 0,
    Product = 1,
    Person = 2,
    Post = 3
}
```

### log session when.
- authen success...
- when user offline or logout.

### POST Log recent_search
**/api/log/recentSearch => POST** (business_id: string, keyword : string, search_type: number, token?: string, user_id?: string) : Log[];

http://smelink.animation-genius.com:3002/api/log/recentSearch

### GET Log recent_search

**/api/log/recentSearch => GET** (token: string | user_id : string) : Log[];

http://smelink.animation-genius.com:3002/api/log/recentSearch