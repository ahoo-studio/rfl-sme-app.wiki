```javascript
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

_//@ Beware file size limit at 10MB and please implement job queue when upload many files._
**/uploadDocument: POST =>** (image: buffer, extension: string) => url : string;

http://git.animation-genius.com:3002/api/business/claim/uploadDocument

**/submitClaim: POST =>** (company_registration_docs: string[] , authorized_director_citizen_cards: string[], attorney_citizen_cards: string[], authority_docs: string[], business_id: string, user_id: string) => Claim[]

http://git.animation-genius.com:3002/api/business/claim/submitClaim

### Claim business request.
_//(call when business has claimer.)_

**/claim_request: POST =>** (businessId: string, userId: string) : Claim[]

http://git.animation-genius.com:3002/api/business/claim/claim_request

***


**getUnverifyClaim: GET =>**

http://git.animation-genius.com:3002/api/business/claim/getUnverifyClaim

**getAllVerifiedClaim: GET =>** () : Claim[]

http://git.animation-genius.com:3002/api/business/claim/getAllVerifiedClaim

**getVerifyClaim: GET =>** (businessId: string, userId: string) : Claim[]

http://git.animation-genius.com:3002/api/business/claim/getVerifyClaim?businessId=57979e966362fe864d2c8489&userId=57a187bdbe03185a0625d4d1

**getVerifyClaimerByBusinessId: GET =>** (business_id: string) : Claim[]

http://git.animation-genius.com:3002/api/business/claim/getVerifyClaimerByBusinessId?business_id=57626b3e60a7d2b32648c8a5

### All my claim request of any business.
**getMyClaimedBusiness: GET=>** (userId: string) : Claim[]

http://git.animation-genius.com:3002/api/business/claim/getMyClaimedBusiness?userId=57a187bdbe03185a0625d4d1


**/allMyVerifiedClaim: GET=>** (userId: string) : Claim[]
- All my verified claim of any business return any claim object that request status is "Verified".
- http://git.animation-genius.com:3002/api/business/claim/allMyVerifiedClaim?userId=57a17363be03185a0625d4cf
    

### For agent

**approveClaim : POST=>** (claimId: string, agent_id: string) : UpdateResultOps

http://git.animation-genius.com:3002/api/business/claim/approveClaim

**rejectClaim : POST =>** (claimId: string, agent_id: string, reason: string) : Claim[]

http://git.animation-genius.com:3002/api/business/claim/rejectClaim