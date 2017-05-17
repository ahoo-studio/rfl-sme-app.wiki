```javascript
/**
 * Copyright 2016 Ahoo Studio.co.th.
 *
 * businessCardSchema.ts
 * 
 */

import mongodb = require('mongodb');

/**
 * OfficialContactForm
 */
export class OfficialContactForm {
    level: string = "";
    positionTitle: string = "";
    department: string = "";
    officePhone: string = "";
    officePhone_ext: string = "";
    officeFax: string = "";
    officeFax_ext: string = "";
    officeEmail: string = "";
    website: string = "";
    google_map: string = "";
    facebook_site: string = "";
}

export class CardSchema {
    _id: mongodb.ObjectID;
    _user_id: mongodb.ObjectID;
    _business_id: mongodb.ObjectID;
    addresses: Address;
    logo: string;
    title: string;
    viewed: number;
    links: number;
    verified: boolean;
    officialContact: OfficialContactForm;
    officialBusiness: OfficialBusiness;
    customize: CustomizeCard;
}

export class Address {
    zipcode: string;
    country: string;
    province: string;
    district: string;
    sub_district: string;
    address: string;
}

export class OfficialBusiness {
    business_name: string;
    organization_type: string;
    business_id: string;
    no: string;
    moo: string;
    soi: string;
    floor: string;
    village: string;
    building_name: string;
    industrial_estate: string;
    road: string;
    country: string;
    province: string;
    district: string;
    sub_district: string;
    postal_code: string;

    constructor() {
        this.business_name = "";
    }
}

export class CustomizeCard {
    style: string;
    layout: string;
    fontStyle: string;
    fontColor: string;
    backgroundImage: string;
    backgroundColor: string;
    mobile: string;
    qrcode: string;
    image: string;
    opt_t: string;
    opt_m: string;
    opt_f: string;
    opt_e: string;

    constructor() {
        this.image = "";
    }
}

```

###Sample
```json
{
    "_id" : ObjectId("57f8898d1407923dc0ba0da2"),
    "_user_id" : ObjectId("57f889661407923dc0ba0da1"),
    "_business_id" : ObjectId("57984c3586ac4435408c4c70"),
    "officialBusiness" : {
        "business_name" : "RFL",
        "comp_id" : null,
        "business_id" : "57984c3586ac4435408c4c70",
        "no" : "12",
        "moo" : "123",
        "soi" : "12",
        "floor" : "121",
        "village" : "Software Park Thailand",
        "industrial_estate" : "Select your estate",
        "road" : null,
        "country" : "Thailand",
        "province" : 1070003,
        "district" : 1060062,
        "sub_district" : 1190267,
        "postal_code" : "10100",
        "logo" : "http://smelink.animation-genius.com:3002/uploads/businessLogos/6cf18b50-8c6a-11e6-b31c-a5178fc5568d.jpg"
    },
    "officialContact" : {
        "level" : "Specialist",
        "positionTitle" : "Lord Commander",
        "department" : "Engineering",
        "officePhone" : "",
        "officePhone_ext" : "",
        "officeFax" : "",
        "officeFax_ext" : "",
        "officeEmail" : "",
        "officeMobile" : "",
        "website" : "",
        "google_map" : "",
        "facebook_site" : ""
    },
    "customize" : {
        "style" : "0",
        "layout" : "1",
        "fontStyle" : "serif",
        "fontColor" : "#444444",
        "backgroundImage" : "-",
        "backgroundColor" : "#ffffff",
        "mobile" : "public",
        "qrcode" : "http://bit.ly/2dTB3lm",
        "opt_t" : "private",
        "opt_m" : "private",
        "opt_f" : "private",
        "opt_e" : "private",
        "image_opt" : "http://git.animation-genius.com:3002/uploads/images/57f8898d1407923dc0ba0da2_opt.jpeg",
        "image" : "http://git.animation-genius.com:3002/uploads/images/57f8898d1407923dc0ba0da2.jpeg",
        "last_update" : ISODate("2016-10-11T08:26:09.900Z")
    },
    "viewed" : 7
}
```
