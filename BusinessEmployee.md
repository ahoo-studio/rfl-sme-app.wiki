```javascript
export class Employee {
    _id: mongodb.ObjectID;
    userId: string;
    businessId: string;
    status: EmployeeStatus
}

export enum EmployeeStatus {
    verified, not_verify
}
```

**requestEmployed: POST =>** (businessId: string, userId, string) : WriteOps

http://git.animation-genius.com:3002/api/business/businessEmployee/requestEmployed

**getVerifiedEmployee: GET =>**(businessId: string) : Employee[]

http://git.animation-genius.com:3002/api/business/businessEmployee/getVerifiedEmployee?businessId=57979e966362fe864d2c8489

**approveEmployee: POST =>**(employeeId: string) : WriteOps

http://git.animation-genius.com:3002/api/business/businessEmployee/approveEmployee

**getAllEmployee: GET =>** (businessId: string) : Employee[]

http://git.animation-genius.com:3002/api/business/businessEmployee/getAllEmployee?businessId=57979e966362fe864d2c8489

**getMyEmployeeStatus: GET** (businessId, userId) : Employee[]

http://git.animation-genius.com:3002/api/business/businessEmployee/getMyEmployeeStatus?userId=57a187bdbe03185a0625d4d1&businessId=57979e966362fe864d2c8489