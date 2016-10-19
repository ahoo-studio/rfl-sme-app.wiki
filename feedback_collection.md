```javascript
export enum Topic {
    FEEDBACK = 0,
    PROBLEM,
    BUY_REPORT,
    BUY_ADS
}

export class Feedback {
    _id: mongodb.ObjectID;
    topic: Topic;
    sender_name: string;
    sender_email: string;
    message: string;
    images: string[];
}
```