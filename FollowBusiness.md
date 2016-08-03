`export default class BusinessFollow {
    _id: mongodb.ObjectID;
    userId: string;
    businessId: string;
}`

**followBusiness:GET => (userId: string, businessId: string):BusinessFollow[]**

**followBusiness:POST => (userId: string, businessId: string):WriteOps**

**getFollowBusinessByBusinessId : GET => (businessId: string):BusinessFollow[]**
`http://localhost:3002/api/business/businessFollow/getFollowBusinessByBusinessId?businessId=5556`

**getFollowBusinessByUserId: GET => (userId: string): BusinessFollow[]**
`http://localhost:3002/api/business/businessFollow/getFollowBusinessByUserId?userId=12344`