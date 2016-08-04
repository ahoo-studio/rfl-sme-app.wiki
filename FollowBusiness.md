    class BusinessFollow 
    {
        _id: mongodb.ObjectID;
        userId: string;
        businessId: string;
    }

**followBusiness:GET => (userId: string, businessId: string):BusinessFollow[]**
http://localhost:3002/api/business/businessFollow/followBusiness?userId=1234&businessId=4321

**followBusiness:POST => (userId: string, businessId: string):WriteOps**

http://git.animation-genius.com:3002/api/business/businessFollow/followBusiness

**getFollowBusinessByBusinessId : GET => (businessId: string):BusinessFollow[]**
http://localhost:3002/api/business/businessFollow/getFollowBusinessByBusinessId?businessId=5556

**getFollowBusinessByUserId: GET => (userId: string): BusinessFollow[]**
http://localhost:3002/api/business/businessFollow/getFollowBusinessByUserId?userId=12344