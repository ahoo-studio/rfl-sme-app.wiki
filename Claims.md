```javascript
export interface IClaim {
    company_registration_doc: string; //@ หนังสือจดทะเบียนบริษัท
    authorized_director_citiczen_card: string; //@ สำเนาบัตรประชาชน กรรมการผู้มีอํานาจลงนาม
    attorney_citizen_card: string; //@ สำเนาบัตรประชาชนผู้รับมอบอำนาจ
    authority_doc: string; //@ หนังสือมอบอำนาจ
    business_id: string;
    user_id: string;
    request_status: RequestStatus;
    remarks: RemarkStatus;
    request_date: Date;
    expire_date: Date;
}

export enum RequestStatus {
    reject, pass, pending, expire
}

export enum RemarkStatus {
    status, remark, date, agent_id
}
```

**uploadDocument: POST =>** (type: string, image: buffer, isVertical: bool, fileSize: any, extension: string)

**submitClaim: POST =>** (company_registration_doc , authorized_director_citiczen_card, attorney_citizen_card, authority_doc, business_id, user_id)

**getUnverifyClaim: GET =>**

**getVerifyClaim: GET =>**

**getVerifyClaimerByBusinessId: GET =>** (business_id: string)

