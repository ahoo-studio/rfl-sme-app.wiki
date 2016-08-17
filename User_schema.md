**/users/signup**
email :
password :


```
#!javascript

/**
 * Copyright 2016 Ahoo Studio.co.th.
 *
 * Author @ nattapon.r@live.com
 */

export default class UserModel {
    _id: string;
    email: string;
    password: string;
    title: string;
    first_name: string;
    last_name: string;
    mobile: string;
    avatar: string; //!-- mean image url.
    birthday: string;
    highest_education: string;
    institute: string;
    major: string;
    occupation: string;
    facebookId: string;
    deviceTokens: string[];
    companies: string[];
    registerDate: Date;
    linkeds: string[];
    follower: string[];
    sharedBy: string[];
    defaultCardId: string;
    defaultCompany: string;
    link_requests: string[];
    trash_link_requests: string[];
    status: UserStatus;    // [activated, pending, deactivate]
};

/**
 * UserStatus
 */
export enum UserStatus {
    activated = 1, deactivate = 0, pending = 2,
}

```
