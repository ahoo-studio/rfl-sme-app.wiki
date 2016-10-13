### Privacy settings api

``` javascript

export class IPrivacySettings {
    user_id: string;
    Links: true;
    Chat: true;
    Contact: true;
}

```


**/api/privacy/settings : POST =>** ( Links: bool, Chat: bool; Contact: bool) : updateOperation

**/api/privacy/settings : GET =>** (token: string) : IPrivacySettings[]

https://git.animation-genius.com:3002/api/privacy/settings