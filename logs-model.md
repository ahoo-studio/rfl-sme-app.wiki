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

export abstract class ShareCardLog implements ILog {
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
    user_id: string;
    card_id: string;
}

export abstract class ShareBusinessLog implements ILog {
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
    user_id: string;
    business_id: string;
}

export abstract class NearbyCardLog implements ILog {
    geoIp: string;
    platform: string;
    os: string;
    version: string;
    browser: string;
    action: string;
    useragent: string;
    language: string;
    deviceInfo: any;
    datetime: Date;
    user_id: string;
    card_id: string;
    coordinates: number[];
}

export enum LogActions {
    RECENT_SEARCH = 0,
    SESSION_LOG = 1,
    LOGIN_LOG,
    LOGOUT_LOG,
    ACTIVATED_EMAIL,
    SHARE_CARD,
    SHARE_BUSINESS,
    NEARBY_CARD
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
{
    "_id" : ObjectId("587f110397f2d000260c2a3a"),
    "action" : "LOGOUT_LOG",
    "browser" : "newSMELink",
    "datetime" : ISODate("2017-01-18T06:53:55.406Z"),
    "geoIp" : {},
    "os" : "unknown",
    "platform" : "unknown",
    "useragent" : "newSMELink/18 CFNetwork/808.2.16 Darwin/16.4.0",
    "user_id" : "585bd0f47f438233120bcda6",
    "version" : "18",
    "deviceInfo" : null
}
```