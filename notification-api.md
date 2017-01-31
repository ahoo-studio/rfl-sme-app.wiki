# notification-api & features

notification send message to user & claimer for scenarios.

### User.
- When bol agent send some message.
- When linked user send some chat message.
- When business you followed has claimed. **CLOSE**

### Claimer
- When user follow your claimed business. **CLOSE**
- When user request to verify employee. **CLOSE**
- When user claimed your claimed business. **CLOSE**
- When user request relationship with your claimed business. **CLOSE**
- ** Plus user role.

### By default
- User can update readable status. (add self to readers fields) **CLOSE**
- User can remove self out of notification object. (remove self from receivers fields). **CLOSE**


```javascript

export enum NotificationType {
    follow = 0,
    chat,
    link_request,
    loan_request,
    employee_request,
    systemMessage,
    relationship,
    claim_request,
    claim_approve,
    claim_reject,
    link_accepted,
    contact_business,
}

export interface INotiFromBusiness {
    business_name: string;
    business_id: string;
}

export interface INotiSender {
    sender_name: string;
    sender_id: string;
    sender_avatar: string;
}

export class Notification {
    sender: INotiSender;
    fromBusiness: INotiFromBusiness;
    type: NotificationType;
    message: string;
    timestamp: Date;
    receivers: Array<string> | string;
    readers: Array<string>;
}

export class INotificationSettings {
    user_id: string;
    Links: true;
    Follow: true;
    Like: true;
    Share: true;
    Chat: true;
    LoanRequest: true;
}
```

### send notification for users.
**/api/notification/send : POST =>** (sender :string, fromBusiness :string, message: string, receivers: string[] | string, type :number)

https://git.animation-genius.com:3002/api/notification/send

### get notification for user.
**/api/notification/user : GET =>** (userId: string) : Notification[]

https://git.animation-genius.com:3002/api/notification/user

### hide notification for user.
**/api/notification/hide : POST =>** (id: string, token: string) : updateOperation

https://git.animation-genius.com:3002/api/notification/hide

### read notification.
**/api/notification/read : POST =>** (id: string, token: string) : updateOperation

https://git.animation-genius.com:3002/api/notification/read

### notification settings.
**/api/notification/settings : POST =>** ( Links: bool,
    Follow: bool,
    Like: bool,
    Share: bool,
    Chat: bool;
    LoanRequest: bool) : updateOperation

**/api/notification/settings : GET =>** (token: string) : INotificationSettings[]

https://git.animation-genius.com:3002/api/notification/settings