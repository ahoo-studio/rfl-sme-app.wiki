# notification-api & features

notification send message to user & claimer for this scenarios.

### User.
- When bol agent send some message.
- When linked user send some chat message.
- When business you followed has claimed.

### Claimer
- When user follow your claimed business.
- When user claimed your claimed business.
- When user request relationship with your claimed business.
- When bol agent send some message.
- When linked user send some chat message.
- When business you followed has claimed.


```javascript
export enum NotificationType {
    follow = 0,
    claim,
    message,
    link_request,
    loan_request,
    system,
}

export class Notification {
    type: NotificationType;
    message: string;
    timestamp: Date;
    receivers: Array<string> | string;
}

```

### send system notification.
** /api/notification/system : POST =>** (message: string, uids: string[] | string)

[http://localhost:3002/api/notification/system](http://localhost:3002/api/notification/system)