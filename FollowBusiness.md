`export default class BusinessFollow {
    _id: mongodb.ObjectID;
    userId: string;
    businessId: string;
}`

**followBusiness:GET => (userId: string, businessId: string):Array<BusinessFollow>**

**followBusiness:POST => (userId: string, businessId: string):WriteOps**

**getFollowBusinessByBusinessId : GET => (businessId: string):Array<BusinessFollow>**

**getFollowBusinessByUserId: GET => (userId: string): Array<BusinessFollow>**