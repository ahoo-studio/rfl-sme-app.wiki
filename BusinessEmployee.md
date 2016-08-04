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

**requestEmployed: POST =>** (businessId: string, userId, string)

http://git.animation-genius.com:3002/api/business/businessEmployee/requestEmployed