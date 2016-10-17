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
};

/**
 * UserStatus
 */
export enum UserStatus {
    activated = 1, deactivate = 0, pending = 2,
}