`export default class BusinessFollow {
    _id: mongodb.ObjectID;
    userId: string;
    businessId: string;
}`

**followBusiness:GET => (userId: string, businessId: string):BusinessFollow[]**

**followBusiness:POST => (userId: string, businessId: string):WriteOps**

**getFollowBusinessByBusinessId : GET => (businessId: string):BusinessFollow[]**

**getFollowBusinessByUserId: GET => (userId: string): BusinessFollow[]**