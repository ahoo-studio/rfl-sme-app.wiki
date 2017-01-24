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
    deviceInfo: any;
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
    deviceInfo: any;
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
    datetime: Date;
    useragent: string;
    language: string;
    deviceInfo: any;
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

### Sample
``` json

```