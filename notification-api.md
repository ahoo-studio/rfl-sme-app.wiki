# notification-api & features

notification send message to user & claimer for scenarios.
### Models
https://github.com/mzget/rfl-sme-app/wiki/notification_collection

### Issue
https://github.com/mzget/rfl-sme-app/issues/20


### By default
- User can update readable status.  **CLOSE**
- User can remove self out of notification object. (remove self from receivers fields). **CLOSE**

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