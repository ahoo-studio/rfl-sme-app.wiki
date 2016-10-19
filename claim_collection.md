### A collection name's "claims"

```javascript
/**
 * Copyright 2016 Ahoo Studio.co.th.
 *
 * Author @ nattapon.r@live.com
 */
import mongodb = require("mongodb");

export class Claim {
    _id: mongodb.ObjectID;
    company_registration_docs: string[]; //@ หนังสือจดทะเบียนบริษัท
    authorized_director_citizen_cards: string[]; //@ สำเนาบัตรประชาชน กรรมการผู้มีอํานาจลงนาม
    attorney_citizen_cards: string[]; //@ สำเนาบัตรประชาชนผู้รับมอบอำนาจ
    authority_docs: string[]; //@ หนังสือมอบอำนาจ
    business_id: string;
    user_id: string;
    request_status: RequestStatus;
    remarks: RemarkStatus;
    request_date: Date;
    expire_date: Date;
    aprove_date: Date;
    lastEdit_date: Date;
    claim_type: ClaimType;
}

export enum RequestStatus {
    reject, verified, pending, expire
}

export enum ClaimType {
    claimer = 0, sub_claimer = 1
}

export class RemarkStatus {
    status: string;
    remark: string;
    date: Date;
    agent_id: string;
}
```