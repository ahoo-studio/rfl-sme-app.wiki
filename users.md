**A collection name is "users"**

```javascript
/**
 * Copyright 2016 Ahoo Studio.co.th.
 *
 * Author @ nattapon.r@live.com
 */

export default class UserModel {
    _id: string;
    email: string;
    password: string;
    gender: string;
    first_name: string;
    last_name: string;
    mobile: string;
    country_code: string;
    avatar: string;
    birthday: string;
    highest_education: string;
    institute: string;
    major: string;
    occupation: string;
    facebookId: string;
    deviceTokens: string[];
    registerDate: Date;
    follower: string[];
    sharedBy: string[];
    defaultCardId: string;
    linkeds: string[];
    link_requests: string[];
    trash_link_requests: string[];
    status: UserStatus;    // [activated, pending, deactivate]
    online_status: boolean;
    lastModified: Date;
    lastLogedin: Date;
    location: NearByCard;
};

/**
 * UserStatus
 */
export enum UserStatus {
    activated = 1, deactivate = 0, pending = 2,
}

export class NearByCard implements GeoJSON {
    type: string;
    coordinates: Array<number>;
    card_id: string;
}

```

###Sample
```json
{
    "_id" : ObjectId("57fd5a6405686a5a06890481"),
    "email" : "test@ahoo.com",
    "password" : "25d55ad283aa400af464c76d713c07ad",
    "status" : 0,
    "first_name" : "Test",
    "last_name" : "Ahoo",
    "facebookId" : "",
    "avatar" : "http://smelink.animation-genius.com/api/dev/uploads/images/34dc5630-8ffa-11e6-8fa1-73e1b69956fd.jpg",
    "mobile" : "830834927",
    "country_code" : "66",
    "birthday" : "10/12/2016",
    "occupation" : "Employee",
    "gender" : "Male",
    "highest_education" : "Lower than Bachelor Degree",
    "institute" : null,
    "major" : null,
    "defaultCardId" : ObjectId("57fd5a7f05686a5a06890482")
}
```