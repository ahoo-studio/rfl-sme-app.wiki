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
    user_id: string;
    business_id: string;
    datetime: Date;
    useragent: string;
}

export enum LogActions {
    RECENT_SEARCH = 0
}
```

### Logs interface...

- IP address
- App/ Platform
- Device information
- Web/ Browser
- Action
- User_id

### Recent Search logs. Inherit from Log.
- Business_id
- Datetime