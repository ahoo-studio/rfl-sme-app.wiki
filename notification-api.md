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
    chat,
    link_request,
    loan_request,
    systemMessage,
}

export class Notification {
    sender: string;
    fromBusiness: string;
    type: NotificationType;
    message: string;
    timestamp: Date;
    receivers: Array<string> | string;
}
```

### send notification for users.
**/api/notification/send : POST =>** (sender :string, fromBusiness :string, message: string, receivers: string[] | string, type :number)

https://git.animation-genius.com:3002/api/notification/send

### get notification for user.
**/api/notification/user : GET =>** (userId: string) : Notification[]

https://git.animation-genius.com:3002/api/notification/user