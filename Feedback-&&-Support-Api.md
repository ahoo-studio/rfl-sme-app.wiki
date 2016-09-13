### Feedback && Support

```javascript
import mongodb = require("mongodb");

export const FEEDBACK = "Feedback/Suggestions";
export const PROBLEM = "Problem";
export const BUY_REPORT = "Buy Report";
export const BUY_ADS = "Buy Ads";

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

**//@ Upload feedback image.**

**./api/support/uploadImage => POST** (image: buffer, extension: string) : {filename: string}

**//@ Submit Feedback.**

**./api/support/submit => POST** (topic: number, sender_name: string, sender_email: string, message: string, images: string[]) : Feedback[]