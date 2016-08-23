    class BusinessFollow 
    {
        _id: mongodb.ObjectID;
        userId: string;
        businessId: string;
    }

**followBusiness:GET => (userId: string, businessId: string):BusinessFollow[]**

http://git.animation-genius.com:3002/api/business/businessFollow/followBusiness?userId=57a187bdbe03185a0625d4d1&businessId=57979e966362fe864d2c8489

**followBusiness:POST => (userId: string, businessId: string):WriteOps**

http://git.animation-genius.com:3002/api/business/businessFollow/followBusiness

**unFollowBusiness : POST =>** (followedId: string) : deleteWriteOpResultObject 

http://git.animation-genius.com:3002/api/business/businessFollow/unFollowBusiness

**getFollowBusinessByBusinessId : GET => (businessId: string):BusinessFollow[]**
http://localhost:3002/api/business/businessFollow/getFollowBusinessByBusinessId?businessId=5556

**getFollowBusinessByUserId: GET =>** (userId: string): BusinessFollow[]
http://localhost:3002/api/business/businessFollow/getFollowBusinessByUserId?userId=12344

**getBusinessFollowsCount : GET =>** (businessId: string): number

http://git.animation-genius.com:3002/api/business/businessFollow/getBusinessFollowsCount?businessId=57979e966362fe864d2c8489